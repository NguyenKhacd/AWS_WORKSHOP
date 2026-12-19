---
title: "Worklog Week 6"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Objectives of Week 6:
* Formulate detailed architectural specifications (High-Level Architecture & Low-Level Design) for the internship project.
* Implement asynchronous decoupling principles using Amazon Simple Queue Service (SQS) and Amazon EventBridge to absorb customer feedback traffic spikes.
* Establish the project repository on GitHub, enforcing GitFlow branching strategies and standardized serverless directory structures.

### Tasks to be executed this week:
| Day | Task | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Mon | - Draft detailed project architecture diagrams: define end-to-end data flows and JSON schema specifications for incoming customer feedback payloads.<br>- Initialize the project repository on GitHub, configure branching strategies (main, develop, feature branches), and establish standardized serverless project scaffolding. | 02/11/2026 | 02/11/2026 | AWS Architecture Center |
| Tue | - Study Amazon Simple Queue Service (SQS): distinguish Standard vs FIFO queues, visibility timeouts, short vs long polling, and message retention limits.<br>- Understand fault tolerance mechanisms using Dead Letter Queues (DLQ). | 03/11/2026 | 03/11/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/> |
| Wed | - **Hands-on SQS Implementation:**<br>&emsp;+ Provision a Dead Letter Queue `FeedbackProcessingDLQ` for failed message containment.<br>&emsp;+ Launch an SQS Standard Queue `FeedbackProcessingQueue`, attaching the DLQ with an explicit redrive policy (maxReceiveCount = 3).<br>&emsp;+ Configure the API Gateway / Lambda ingestion layer to publish incoming messages directly to SQS asynchronously. | 04/11/2026 | 04/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu | - Explore event orchestration using Amazon EventBridge: Event Buses, Rules, and Targets.<br>- **Hands-on:** Create a custom EventBus `CustomerFeedbackBus` to filter and route diverse feedback classes (critical complaints, technical issues, service praise) to designated consumers. | 05/11/2026 | 05/11/2026 | <https://docs.aws.amazon.com/eventbridge/latest/userguide/> |
| Fri | - Develop an AWS Lambda consumer function triggered by SQS batch message events.<br>- Perform load testing simulating sudden surges of concurrent review submissions: verify batch drain rates and ensure poisoned messages are accurately routed to the DLQ.<br>- Clean up test resources and document findings on fault-tolerant system design. | 06/11/2026 | 06/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html> |

### Results achieved in Week 6:
* **System Design & Source Control:**
  * Completed the Low-Level Design (LLD) document and standardized JSON data contract formats across the pipeline.
  * Established a clean, maintainable Git repository following production-grade branching guidelines.
* **Distributed Asynchronous Decoupling:**
  * Mastered the design of highly scalable and fault-tolerant serverless architectures on AWS.
  * Successfully decoupled the ingestion tier from downstream analytical processing with Amazon SQS, preventing system bottlenecks during traffic spikes.
  * Implemented an automated Dead Letter Queue (DLQ) mechanism to preserve data integrity during downstream errors.
* **Event-Driven Orchestration:**
  * Configured Amazon EventBridge rules enabling modular expansion of consumer applications without modifying the core ingestion logic.
