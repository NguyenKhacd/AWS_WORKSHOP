---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “Workshop Cloud Mastery (FCAJ x FPTU)”

### Event Details

- **Event Name:** Workshop Cloud Mastery (FCAJ x FPTU)
- **Date & Time:** 09:00 – 12:00, Saturday, December 12, 2026
- **Location:** 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward (former District 1), Ho Chi Minh City
- **Role:** Attendee (First Cloud AI Journey Intern)

---

### Event Objectives

- Provide an in-depth, practical perspective on modern enterprise cloud infrastructure transformation, co-hosted by **FCAJ** and **FPT University (FPTU)**.
- Systematize four core pillars of production Cloud Engineering:
  1. Source-code security (*Shift Left Security*) and safe release strategies (*Deployment vs. Release*).
  2. CloudOps automation following the **Build – Break – Heal** loop toward AIOps / Agentic Ops.
  3. Multi-VPC and multi-account network architectures for enterprises and banking workloads.
  4. Designing **High Availability (HA)** systems and verifying real-world resilience.
- Share production metrics, architectural trade-offs, and common AWS configuration pitfalls from practicing engineers.

---

### Speakers

- **Duy Khanh** – Admin Member, FCJ Team *(Secure Coding with Snyk, CloudOps Governance & Safe Release Strategies with Feature Flags)*
- **Phuc Khang** – Member, FCJ Team *(CloudOps Automation Journey: Build – Break – Heal)*
- **Luc** – Cloud Native Engineer at LBC Corporation *(Multi-VPC Connectivity with VPC Peering in Enterprise/Banking Environments)*
- **Nguyen Van Duy Khiem** – DevOps Engineer at Style Solution *(Multi-Account Network Architecture with AWS Transit Gateway)*
- **Hieu** – CloudOps Engineer *(Designing & Operating High Availability (HA) Systems in Production)*

---

### Key Highlights

#### 1. Source Code Security & Safe Release Strategies (Duy Khanh)
- **CloudOps Governance:** Standardize provisioning via security-vetted **Infrastructure as Code (IaC)** templates, enforce **Service Control Policies (SCPs)** to restrict unauthorized AWS Regions, and mandate resource tagging with **AWS Config**.
- **Shift Left Security with Snyk:** Shift security scanning directly to commit and Pull Request stages inside CI/CD pipelines to minimize remediation costs: **SAST** (detecting SQL Injection and Prompt Injection), **Dependency Scanning** (CVE detection), **Container Security**, and **IaC Security**.
- **Deployment Strategies & Feature Flags:** Compared *Big Bang*, *Rolling*, *Blue/Green*, and *Canary* deployments; emphasized using **Feature Flags** (e.g., *LaunchDarkly*) to decouple **Deploy** from **Release**, enabling instant feature rollbacks without redeploying binaries.

#### 2. CloudOps Automation: “Build – Break – Heal” (Phuc Khang)
In a mid-sized engineering org (~50 developers, 20 microservices), manual environment provisioning can consume up to **75% of CloudOps capacity** (150/200 hours/week). A closed-loop automation model addresses this:
- **BUILD (Self-Service & Ephemeral Envs):** Build an Internal Developer Platform (IDP) with **Backstage** on AWS offering standardized *Golden Paths*; authenticate CI/CD securely via **GitHub OIDC** instead of long-lived Access Keys; spin up **Ephemeral Environments** on **AWS ECS Fargate** per Pull Request and tear them down automatically on PR close or TTL expiration.
- **BREAK (Chaos Engineering with AWS FIS):** Proactively inject controlled faults in 4 steps (*Steady State → Hypothesis → Inject Fault → Observe*), bounded by strict *Blast Radius* limits and CloudWatch Alarm *Stop Conditions*.
- **HEAL (Self-Healing Loop):** Automate *Detect → Decide → Act → Verify*:
  - `CloudWatch Alarm (Error Rate %)` → `Amazon EventBridge` → `AWS Step Functions` → `AWS Lambda / SSM Automation` → `ECS Task Definition Rollback`.
- **Operational Evolution:** Progressing from rule-based *Automation* to *AIOps* (correlating logs/metrics for root-cause hints) and *Agentic Ops* (AI Agents + RAG recommending remediations under Least Privilege).

#### 3. Multi-VPC & Multi-Account Networking in Banking (Luc & Nguyen Van Duy Khiem)
- **Compliance & AWS Nitro Foundation:** Banks isolate business domains (Mobile App, Payment, Fraud Detection, etc.) into separate AWS accounts. At the hardware layer, **Nitro Card for VPC** encrypts inter-VPC traffic with zero host CPU overhead. Note: AWS reserves 5 IPs per `/24` subnet (leaving **251 usable IPs**).
- **VPC Peering vs. AWS Transit Gateway (TGW):**
  - **VPC Peering (Luc):** Direct non-transitive connection; peering count grows quadratically as $N(N-1)/2$ (10 VPCs = 45 peerings; 20 VPCs = 190 peerings). Best for small footprints ($\le 3$ VPCs, ~$10/month).
  - **AWS Transit Gateway (Duy Khiem):** *Hub-and-Spoke* router supporting up to 5,000 attachments, isolating Dev/Prod via dedicated TGW Route Tables (*Association & Propagation*) and sharing across AWS Organizations via **AWS RAM**. At 10 VPCs, TGW costs ~$541/month in AWS fees but requires only 10 attachments, drastically reducing operational overhead.
- **Centralized Egress & Inspection VPC:** Route outbound and inspected traffic through a central Inspection VPC (Firewall VM / GWLB) with **Appliance Mode** enabled on TGW to preserve AZ symmetry and prevent dropped packets; connect on-premises datacenters via **Site-to-Site VPN** or **AWS Direct Connect**.

#### 4. Designing High Availability (HA) & Real-World Resilience (Hieu)
- **Availability Math & Failure Modes:** Chaining 5 services each at `99.9%` availability reduces composite availability to `99.5%` (~43.7 hours of downtime/year). The most dangerous failure mode is **Grey Failure**, where an application degrades or fails logically while health checks still report *Healthy*.
- **Core Reliability Metrics:** $\text{Availability} = \frac{\text{MTBF}}{\text{MTBF} + \text{MTTR}}$, alongside **RTO**, **RPO**, and **SLO**.
- **Static Stability & Data Plane vs. Control Plane:** Never rely on reactive Auto Scaling (*Control Plane*, prone to congestion during large outages) for incident recovery. Provision static capacity using the $N/(N-1)$ rule (e.g., across 3 AZs, any 2 AZs must handle 100% of peak load immediately) and keep recovery paths strictly within the **Data Plane**.
- **Production Configuration Pitfalls:**
  - Avoid ALB Health Checks accepting HTTP `200–499` (treating `401/403/404` as Healthy causes Grey Failures).
  - Watch out for the **ASG Default Health Check Grace Period** of `300 seconds` (5 minutes), which delays detecting broken application startups.
  - Validate resilience continuously using **AWS FIS**, **AWS Resilience Hub**, and **Route 53 ARC Zonal Shift**.

---

### Key Takeaways

#### Enterprise Architecture & Operational Mindset
- **Optimize for Total Cost of Ownership (TCO):** A lower AWS bill on paper (like VPC Peering) can become an operational bottleneck as VPC counts scale.
- **Design for real failures, not happy paths:** Theoretical HA diagrams fail in production if *Grey Failures*, *Control Plane congestion*, and default service timers are overlooked.

#### Deep Technical Skills
- Learned how to implement **Shift Left Security** with Snyk, keyless CI/CD via **GitHub OIDC**, and decoupled releases via **Feature Flags**.
- Understood the **Build – Break – Heal** loop combining Backstage, AWS FIS, EventBridge, and Step Functions for automated ECS rollbacks.
- Clarified when to choose **VPC Peering** vs. **Transit Gateway**, why **Appliance Mode** matters in Inspection VPCs, and how **Static Stability** $N/(N-1)$ protects availability.

---

### Applying to Work & Internship Project

- **Hardening my internship project (*Multi-Channel Automated Customer Feedback Analysis Pipeline*):**
  - Integrate **Snyk / IaC Security** checks and **GitHub OIDC** authentication into GitHub Actions CI/CD pipelines to eliminate static AWS Access Keys.
  - Configure **CloudWatch Alarms on error rate (%)** paired with Amazon EventBridge for accurate anomaly detection in asynchronous feedback processing.
  - Audit health-check thresholds (strictly HTTP `200`) and ensure multi-AZ **Data Plane** resilience to prevent Grey Failures.

---

### Event Experience

**Workshop Cloud Mastery (FCAJ x FPTU)** stood out as one of the most technically dense and production-focused sessions I attended at the 26th Floor Bitexco AWS office:

- **Grounded in real production numbers:** All five speakers shared concrete lessons from enterprise and banking systems—from `75% CloudOps time` bottlenecks and `$541` vs `$10` TGW trade-offs to the `300s ASG Grace Period` trap.
- **Bridging lab skills and enterprise reality:** Hearing both FCJ members (Duy Khanh, Phuc Khang) and industry engineers (Luc, Duy Khiem, Hieu) clarified the gap between getting a prototype running and operating a resilient production platform.
- **Career perspective:** The progression from *Automation* to *AIOps* and *Agentic Ops* highlighted how essential strong CloudOps fundamentals are before layering AI onto operations.

#### Some event photos
![Event 3 Photo 1](/images/4-EventParticipated/4.3-Event3/image.png)
![Event 3 Photo 2](/images/4-EventParticipated/4.3-Event3/image-1.png)
> Overall, **Workshop Cloud Mastery (FCAJ x FPTU)** equipped me with actionable engineering principles across **Shift Left Security**, **CloudOps Automation**, **Enterprise Multi-Account Networking**, and **High Availability**, directly strengthening how I design and defend my internship project.
