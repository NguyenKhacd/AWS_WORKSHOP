---
title: "Worklog Week 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Objectives of Week 10:
* Conduct a comprehensive architectural review against the six pillars of the AWS Well-Architected Framework.
* Execute operational cost optimizations (FinOps), implement data lifecycles (DynamoDB TTL), and fine-tune compute efficiency using AWS Lambda Power Tuning.
* Consolidate secrets management with AWS Systems Manager Parameter Store and begin authoring the Hugo step-by-step hands-on Workshop documentation.

### Tasks to be executed this week:
| Day | Task | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Mon | - Execute a formal architecture review using the AWS Well-Architected Tool across all 6 pillars (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability).<br>- Catalog identified high/medium risk items and formulate concrete remediation steps. | 30/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/userguide/> |
| Tue | - **Cost Optimization & Performance Engineering (FinOps):**<br>&emsp;+ Configure Time-to-Live (TTL) on the Amazon DynamoDB table: automatically expire older feedback records past 180 days to minimize storage costs.<br>&emsp;+ Execute the open-source AWS Lambda Power Tuning state machine to discover optimal memory allocations balancing latency and execution costs. | 01/12/2026 | 01/12/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html> |
| Wed | - **Security Hardening & Observability:**<br>&emsp;+ Migrate configuration variables and external credentials into encrypted AWS Systems Manager Parameter Store parameters (SecureString).<br>&emsp;+ Enable distributed tracing with AWS X-Ray across API Gateway and Lambda functions to analyze end-to-end downstream latency bottlenecks via Service Maps. | 02/12/2026 | 02/12/2026 | <https://docs.aws.amazon.com/xray/latest/devguide/> |
| Thu | - Initialize structured hands-on tutorial chapters within the `content/5-Workshop/` directory of the Hugo report.<br>- Author Chapter 5.1: Introduction to project architecture, business challenges, system workflow, and technology choices.<br>- Author Chapter 5.2: Step-by-step prerequisite setups (AWS account prerequisites, CLI, Node.js, and Python local environments). | 03/12/2026 | 03/12/2026 | AWS Study Group Workshop Guides |
| Fri | - Deliver a progress report and live end-to-end system demonstration to Mentors: showcase incoming feedback ingestion, dashboard visualizations, and cost audit summaries.<br>- Incorporate mentor feedback to guide the detailed lab implementation chapters scheduled for Weeks 11 and 12. | 04/12/2026 | 04/12/2026 | FCAJ Mentorship Program |

### Results achieved in Week 10:
* **Well-Architected Alignment:**
  * Systematically evaluated and resolved architectural risks, bringing the deployment in line with AWS enterprise best practices.
* **FinOps Savings & Compute Tuning:**
  * Minimized long-term storage overhead with automatic DynamoDB record expiration via TTL.
  * Optimized Lambda execution memory profiles, accelerating compute runtimes while reducing execution fees.
* **Centralized Configuration & Distributed Observability:**
  * Hardened credentials using SSM Parameter Store encryption, eliminating hardcoded variables entirely.
  * Gained comprehensive request tracing visibility through AWS X-Ray Service Maps.
* **Successful Workshop Documentation Kickoff:**
  * Established a clear, educational foundation for the Workshop section, preparing for a high-impact final internship presentation.
