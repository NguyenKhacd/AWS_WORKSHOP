---
title: "Self-Assessment"
date: 2026-12-19
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During my internship at **Amazon Web Services Vietnam Co., Ltd.** through the **Workforce Bootcamp – First Cloud AI Journey (FCAJ)** program from **October 1, 2026** to **January 1, 2027**, I had the opportunity to learn, practice, and apply my Information Technology knowledge from **Ho Chi Minh City University of Technology and Education (HCMUTE)** to a real-world cloud environment.

In our team project **AgriPulse AI** (a serverless weather monitoring, coffee price tracking, and agronomy decision-support platform deployed in AWS `ap-southeast-1`), I served as **Member 2 (TV2) – Analytics Engine & Transactional Outbox**. My core responsibilities and deliverables included:

* Designing and implementing the `AnalysisEngine` AWS Lambda function (Python 3.12) with **6 domain engines** (`price_analytics`, `weather_window`, `water_balance`, `verification`, `rule_engine`, `reliability`), **5 `APPROVED` WASI agronomic rules**, and a **Reliability Gate** to control data freshness and advice safety.
* Building the `Configuration` and `RegionalInsights` Amazon DynamoDB tables (with the `OutboxIndex` GSI), configuring **DynamoDB Streams** with server-side `FilterCriteria` to ignore `HEALTH`/`SNAPSHOT#` records, and implementing the **Transactional Outbox** pattern for reliable delivery to TV4's Amazon SQS queue.
* Managing infrastructure as code with **AWS SAM (`template.yaml`)** across isolated `DEV` and integrated `INT` environments, scheduling automated `tick` (15-minute) and `digest` (06:30 Vietnam time) jobs with **EventBridge Scheduler**, writing **19/19 passing `pytest` unit tests**, and collaborating on end-to-end integration with TV1, TV3, and TV4.

Through this internship, I significantly improved my skills in event-driven serverless architecture, Python cloud development, Infrastructure as Code (IaC), automated testing, cloud log inspection, and cross-module teamwork based on integration contracts.

In terms of work ethic, I strove to deliver assigned milestones on time, proactively align inputs/outputs with teammates, follow cloud security practices (keeping AWS credentials out of Git), and stay open to feedback both at the office and in online team discussions.

To reflect objectively on my performance throughout the internship, I evaluate myself across the following 12 criteria:

| No. | Criteria | Description | Good | Fair | Average |
| --- | --- | --- | --- | --- | --- |
| 1 | **Professional knowledge & skills** | Applied AWS serverless services (`Lambda`, `DynamoDB Streams`, `SQS`, `EventBridge Scheduler`, `SAM`) to deliver TV2 with clean code and `19/19` passing tests | ✅ | ☐ | ☐ |
| 2 | **Ability to learn** | Quickly picked up new concepts (IaC, Transactional Outbox, Data Contracts) and applied them in practice | ☐ | ✅ | ☐ |
| 3 | **Proactiveness** | Built an isolated `DEV` environment with local fixtures to progress in parallel without being completely blocked by upstream modules | ✅ | ☐ | ☐ |
| 4 | **Sense of responsibility** | Met TV2 integration milestones, handed over required Outputs/ARNs, and supported end-to-end verification with TV1, TV3, and TV4 | ✅ | ☐ | ☐ |
| 5 | **Discipline** | Followed Git branching workflow, AWS security hygiene, and program rules; still working on better balancing university coursework and project timelines | ☐ | ✅ | ☐ |
| 6 | **Progressive mindset** | Openly received feedback from mentors and teammates when reviewing architecture diagrams, payloads, and Workshop documentation | ☐ | ✅ | ☐ |
| 7 | **Communication** | Shared technical updates and integration needs with the team, though clarity and conciseness in reporting and documentation can still be sharper | ☐ | ✅ | ☐ |
| 8 | **Teamwork** | Collaborated closely with all 3 teammates (TV1, TV3, TV4) to align contracts, merge branches, and verify cross-module workflows | ✅ | ☐ | ☐ |
| 9 | **Professional conduct** | Respected mentors, teammates, and workplace standards at AWS Vietnam | ✅ | ☐ | ☐ |
| 10 | **Problem-solving skills** | Resolved practical issues such as preventing DynamoDB Stream loops, filtering noisy events, and guaranteeing notification delivery via Outbox; still improving upfront risk anticipation | ☐ | ✅ | ☐ |
| 11 | **Contribution to project/team** | Delivered the core `AnalysisEngine` module for AgriPulse AI, contributed automated tests, and helped complete the team's Workshop documentation | ✅ | ☐ | ☐ |
| 12 | **Overall** | Overall self-evaluation of the entire FCAJ internship period | ✅ | ☐ | ☐ |

### Needs Improvement

* **Technical communication and presentation:** Practice summarizing problems, inputs/outputs, and integration contracts more concisely from the very beginning of design to minimize rework later.
* **Time management and discipline:** Plan weekly milestones more systematically while balancing university coursework at HCMUTE alongside team project deadlines.
* **Systematic cloud debugging:** Build a more structured troubleshooting habit across DynamoDB Streams, Event Source Mappings, IAM Roles, and SQS DLQs rather than diagnosing issues piece by piece.
* **Deeper operations, CI/CD, and FinOps skills:** Gain stronger hands-on practice in CloudWatch observability (dashboards, Logs Insights), automated CI/CD pipelines with GitHub Actions, and proactive AWS cost optimization from the design stage.
