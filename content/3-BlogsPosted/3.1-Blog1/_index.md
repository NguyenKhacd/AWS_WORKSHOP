---
title: "Blog 1"
date: 2026-10-15
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# API GATEWAY + VPC LINK + INTERNAL ALB: MOVING BACKENDS INTO PRIVATE SUBNETS INSTEAD OF EXPOSING PUBLIC IPS

---

## 1. Why Avoid Exposing a Public ALB Behind API Gateway?
When deploying backend microservices on EC2 or ECS, teams frequently configure an internet-facing Application Load Balancer (ALB) in Public Subnets so Amazon API Gateway can invoke it over a public DNS endpoint. While easy to set up, this introduces three critical drawbacks:
1. **Expanded Attack Surface:** The ALB requires a public IP and an Internet Gateway route. Anyone discovering the ALB DNS name can send requests directly to it, bypassing API Gateway controls (Rate Limiting, API Keys, Cognito/Lambda Authorizers).
2. **Complex Anti-Bypass Workarounds:** Blocking direct ALB access requires injecting custom secret headers (`X-Origin-Verify`) and maintaining ALB listener rules—or duplicating AWS WAF rules across both API Gateway and the ALB, increasing cost and secret-rotation overhead.
3. **Public Internet Routing:** Traffic leaves the AWS edge and routes over the public internet rather than remaining entirely within the AWS private network backbone.

---

## 2. VPC Link & Packet Flow (Under the Hood)
**Amazon API Gateway VPC Link** enables direct private integrations with backend workloads residing entirely in isolated Private Subnets (zero Public IPs, no Internet Gateway):

```
User / Browser ──(HTTPS :443)──► API Gateway ──(Private Integration)──► VPC Link (ENI) ──(HTTP :80)──► Internal ALB ──(HTTP :8080)──► Private EC2/ECS
```

An end-to-end request traverses 4 stages:
1. **Edge Layer:** The client sends `HTTPS (:443)` requests to Amazon API Gateway (`api.example.com`), which handles TLS termination, JWT validation (Cognito), and rate throttling.
2. **Private Bridge:** API Gateway routes the request via a **Private Integration** over a **VPC Link**. Under the hood, AWS provisions Elastic Network Interfaces (ENIs) with private VPC IP addresses (e.g., `10.0.1.x`, `10.0.2.x`) directly inside your Private Subnets.
3. **Internal Routing:** From the VPC Link ENI, traffic travels entirely over the private VPC network (`HTTP :80` or internal HTTPS) to the **Internal ALB** (`Scheme: internal`).
4. **Application Tier:** The Internal ALB performs health checks and load-balances traffic across `EC2 / ECS Backend 1 (10.0.1.10:8080)` in AZ-a and `Backend 2 (10.0.2.20:8080)` in AZ-b.

---

## 3. HTTP API (v2) vs REST API (v1) with VPC Link
Choosing the right API Gateway type involves an important architectural trade-off:
* **REST API (v1):** Mandates a **Network Load Balancer (NLB)** as the VPC Link target. If your backend requires Layer 7 ALB routing, you must chain `API Gateway -> VPC Link -> NLB -> ALB -> EC2`, incurring fixed NLB costs (~$16–$20/month) and an extra network hop.
* **HTTP API (v2):** Connects **directly to an Internal ALB** (or AWS Cloud Map) through VPC Link ENIs without an intermediate NLB—eliminating NLB costs, lowering latency, and cutting API Gateway costs by up to ~70%.
* **Trade-off to Note:** HTTP APIs omit certain REST API enterprise features such as complex request schema validation, API Gateway response caching, and Private API resource policies. When you only need JWT/Cognito auth, throttling, and private ALB integration, HTTP API (v2) is the optimal choice.

---

## 4. Defense-in-Depth & 3 Common Production Pitfalls
Enforce least privilege using **Security Group Chaining**:
* **VPC Link ENI Security Group:** Permits outbound traffic solely to port `80`/`443` of the Internal ALB Security Group.
* **Internal ALB Security Group:** Denies `0.0.0.0/0` and avoids opening the whole VPC CIDR `10.0.0.0/16`—restricts inbound exclusively to the VPC Link ENI Security Group.
* **EC2/ECS Backend Security Group:** Restricts inbound application port (`HTTP :8080`) exclusively to the Internal ALB Security Group.

**Three common pitfalls causing `503 Service Unavailable` or `504 Gateway Timeout`:**
1. **Misconfigured Health Checks:** The Internal ALB probes `/health` on port `8080`. If the path returns `404`/`302` instead of `200`, or the backend SG omits ALB health-check access, all targets go `Unhealthy` and API Gateway returns `503`.
2. **Single-AZ VPC Link:** Placing the VPC Link in only one subnet creates a single point of failure and risks ENI IP exhaustion. Always attach at least 2 Private Subnets across 2 AZs.
3. **30s Timeout & 10 MB Payload Limits:** API Gateway enforces a hard 30-second integration timeout and 10 MB payload cap. Long-running tasks (>30s) should be offloaded to asynchronous pipelines (SQS/Lambda).

---

## 5. Reference Configuration (AWS CLI) & Review Checklist

```bash
# 1. Provision a VPC Link across Private Subnets (Multi-AZ)
aws apigatewayv2 create-vpc-link \
  --name private-backend-vpclink \
  --subnet-ids subnet-0aaa1111 subnet-0bbb2222 \
  --security-group-ids sg-vpclink123

# 2. Create a Private Integration targeting the Internal ALB Listener ARN
aws apigatewayv2 create-integration \
  --api-id <API_ID> \
  --integration-type HTTP_PROXY \
  --integration-method ANY \
  --connection-type VPC_LINK \
  --connection-id <VPC_LINK_ID> \
  --integration-uri arn:aws:elasticloadbalancing:ap-southeast-1:123456789012:listener/app/internal-alb/abc/def
```

**4 Architecture Review Questions:**
1. Is the backend ALB configured as `internal` rather than `internet-facing`?
2. Are VPC Link ENIs distributed across at least 2 Availability Zones with sufficient available private IPs?
3. Does the Internal ALB Security Group restrict inbound solely to the VPC Link Security Group rather than the entire VPC CIDR `10.0.0.0/16`?
4. Have you selected HTTP API (v2) to connect directly to the Internal ALB without an NLB, and validated the 30s timeout limit?

---

## 6. References
* [Amazon API Gateway - Working with VPC links for HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vpc-links.html)
* [Amazon API Gateway - Private integrations for HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-private.html)
* [Elastic Load Balancing - Internal Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-application-load-balancer.html)
* [Amazon API Gateway - Choosing between HTTP APIs and REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
* [AWS Architecture Center - Building Private Microservices with API Gateway](https://aws.amazon.com/architecture/)
