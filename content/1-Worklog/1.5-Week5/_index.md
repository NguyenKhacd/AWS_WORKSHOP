---
title: "Worklog Week 5"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Objectives of Week 5:
* Master RESTful API design using Amazon API Gateway and integrate seamlessly with AWS Lambda.
* Explore and implement AWS AI/ML services (Amazon Comprehend / Amazon Bedrock) for automated Sentiment Analysis on incoming customer feedback.
* Build a functional Proof of Concept (PoC) for the internship project: **"Multi-channel Automated Customer Feedback Analysis Pipeline"** and finalize the Workshop Proposal.

### Tasks to be executed this week:
| Day | Task | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Mon | - Overview of Amazon API Gateway: REST vs HTTP APIs, Lambda Proxy Integration, stage deployments, and Cross-Origin Resource Sharing (CORS).<br>- **Hands-on:** Build a REST API endpoint `POST /feedback` that receives JSON payloads from clients and routes them directly to an AWS Lambda backend. | 26/10/2026 | 26/10/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/> |
| Tue | - Explore AWS AI Services: Amazon Comprehend (Natural Language Processing - NLP) and Amazon Bedrock (Foundation Models).<br>- Test Amazon Comprehend APIs: `DetectSentiment` (classifying POSITIVE, NEGATIVE, NEUTRAL, MIXED) and `DetectKeyPhrases` (extracting core entities).<br>- Write Python Boto3 scripts to analyze sample customer review texts. | 27/10/2026 | 27/10/2026 | <https://docs.aws.amazon.com/comprehend/latest/dg/> |
| Wed | - **Hands-on: Build an end-to-end Serverless Pipeline:**<br>&emsp;+ API Gateway receives customer reviews.<br>&emsp;+ AWS Lambda parses input and invokes Amazon Comprehend for sentiment detection.<br>&emsp;+ Store full review data and analysis scores into an Amazon DynamoDB table.<br>&emsp;+ If detected sentiment is `NEGATIVE` or indicates critical urgency, Lambda publishes an urgent alert to an Amazon SNS Topic / Webhook. | 28/10/2026 | 28/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu | - Configure observability and logging with Amazon CloudWatch Logs & Metrics.<br>- Monitor request volume, latency, and error rates (4XX/5XX) for both API Gateway and Lambda.<br>- Set up a CloudWatch Alarm triggered by sudden surges in negative feedback entries.<br>- Perform end-to-end verification via Postman and cURL. | 29/10/2026 | 29/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/> |
| Fri | - Synthesize technical research and design the full architecture for the internship project: **Multi-channel Automated Customer Feedback Analysis Pipeline**.<br>- Draft the system architecture diagram and complete the Workshop Proposal documentation.<br>- Present the proposal to Mentors, receiving constructive feedback to guide subsequent weeks. | 30/10/2026 | 30/10/2026 | AWS Architecture Center<br>FCAJ Proposal Guidelines |

### Results achieved in Week 5:
* **API Gateway & Serverless Integration:**
  * Successfully designed and deployed a secure REST API with Amazon API Gateway utilizing Lambda Proxy Integration.
  * Mastered JSON payload handling and CORS configuration for smooth web frontend integration.
* **Applied Cloud AI Services:**
  * Acquired solid hands-on experience with Amazon Comprehend for automated sentiment scoring and key phrase extraction.
  * Demonstrated how managed AI services can be composed within serverless architectures without expensive model training overhead.
* **Internship Project PoC Implementation:**
  * Successfully constructed an end-to-end automated pipeline: Client feedback -> API Gateway -> Lambda -> AI Sentiment Analysis -> DynamoDB Persistence -> Immediate Alerting via SNS.
  * Implemented robust observability using CloudWatch Logs and Alarms.
  * Finalized a distinctive, production-aligned Workshop Proposal approved by Mentors for the remaining internship duration.
