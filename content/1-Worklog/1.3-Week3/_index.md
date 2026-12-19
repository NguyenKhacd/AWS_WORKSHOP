---
title: "Worklog Week 3"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Objectives of Week 3:
* Gain fundamental knowledge of cloud networking using Amazon Virtual Private Cloud (VPC).
* Design and implement a secure, multi-tier Custom VPC isolating Public and Private subnets across multiple Availability Zones.
* Master core routing and network security components: Internet Gateway (IGW), Route Tables, NAT Gateway, Bastion Hosts, Security Groups, and Network ACLs.

### Tasks to be executed this week:
| Day | Task | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Mon | - Overview of Amazon VPC: IPv4 CIDR notation, subnetting, Multi-AZ high availability.<br>- Analyze standard AWS networking models: Public Subnets vs Private Subnets in 2-tier and 3-tier architectures. | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/> |
| Tue | - Study routing mechanisms with Route Tables and Internet Gateways (IGW).<br>- **Hands-on:** Build a Custom VPC (`10.0.0.0/16`) spanning 2 Availability Zones (`ap-southeast-1a` and `ap-southeast-1b`).<br>- Provision 2 Public Subnets and 2 Private Subnets.<br>- Create and attach an Internet Gateway, then configure the Public Route Table to route `0.0.0.0/0` outbound traffic through the IGW. | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed | - Understand NAT Gateway functionality: allowing private instances outbound access for software patches while preventing inbound public connections.<br>- Evaluate NAT Gateway high availability and cost considerations.<br>- **Hands-on:** Launch a NAT Gateway in the Public Subnet (with Elastic IP attached), configure the Private Route Table default route (`0.0.0.0/0`) pointing to the NAT Gateway. | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html> |
| Thu | - Compare AWS network security layers: Security Groups (stateful, instance/ENI level) vs Network ACLs (stateless, subnet level).<br>- **Hands-on:** Provision a Bastion Host (Jump Box) in the Public Subnet.<br>- Launch an isolated EC2 instance in the Private Subnet without a public IP.<br>- Perform SSH jump connectivity (Local -> Bastion -> Private EC2) and verify outbound internet access via NAT Gateway. | 15/10/2026 | 15/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Security.html> |
| Fri | - Perform end-to-end network verification and connectivity troubleshooting.<br>- Conceptual introduction to advanced networking: VPC Peering and VPC Endpoints.<br>- Resource teardown (delete NAT Gateway, release Elastic IP, terminate instances, delete VPC) to prevent costs. | 16/10/2026 | 16/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Results achieved in Week 3:
* **Cloud Network Architecture Design:**
  * Mastered IPv4 CIDR blocks and subnet segmentation best practices on AWS.
  * Successfully built a resilient, production-ready Multi-AZ Custom VPC from scratch.
* **Routing & Secure Internet Access:**
  * Mastered the operational workflows of Internet Gateways and NAT Gateways.
  * Configured isolated route tables, verifying that private subnet instances access external software repositories without exposing inbound entry points.
* **Network Defense & Isolated Host Administration:**
  * Clearly distinguished between stateful Security Groups and stateless Network ACLs.
  * Successfully set up and utilized a Bastion Host for secure private subnet server administration.
  * Developed practical troubleshooting techniques for route tables, CIDR collisions, and security group filtering.
