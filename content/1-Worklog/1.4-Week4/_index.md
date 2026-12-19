---
title: "Worklog Week 4"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Objectives of Week 4:
* Master object storage with Amazon Simple Storage Service (S3), access controls (Bucket Policies, Block Public Access), and data lifecycle management.
* Understand relational database management with Amazon RDS and NoSQL concepts with Amazon DynamoDB.
* Get introduced to event-driven Serverless architectures using AWS Lambda and messaging notifications via Amazon Simple Notification Service (SNS).

### Tasks to be executed this week:
| Day | Task | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Mon | - Overview of Amazon S3: Buckets, Objects, and Storage Classes (Standard, Intelligent-Tiering, Standard-IA, Glacier).<br>- S3 Security: Block Public Access, JSON Bucket Policies, and Server-Side Encryption (SSE-S3, SSE-KMS).<br>- **Hands-on:** Create an S3 Bucket, configure Object Versioning and Lifecycle Rules to transition older objects to Glacier.<br>- Configure static website hosting on S3. | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/> |
| Tue | - Explore Amazon Relational Database Service (RDS): Multi-AZ deployments, Read Replicas, Automated Backups & Snapshots.<br>- **Hands-on:** Provision an Amazon RDS MySQL instance within a private DB Subnet Group spanning 2 AZs.<br>- Configure Security Group inbound rules allowing database traffic (port 3306) only from the EC2 web layer; test database connectivity. | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/> |
| Wed | - Study Amazon DynamoDB NoSQL database: Key-Value & Document models, Partition Keys, Sort Keys, Global Secondary Indexes (GSIs).<br>- Analyze pricing modes: On-Demand vs Provisioned throughput.<br>- **Hands-on:** Create a DynamoDB table `CustomerFeedback` with Partition Key `FeedbackID` (String) and Sort Key `Timestamp` (Number).<br>- Perform PutItem, GetItem, and Query operations using the AWS Console and Boto3 Python SDK. | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/> |
| Thu | - Introduction to Serverless computing on AWS: Event-driven execution model with AWS Lambda.<br>- Understand Lambda lifecycle: event sources, execution IAM roles, memory sizing, timeouts, and concurrency.<br>- **Hands-on:** Develop a basic event-processing Lambda function in Python 3.12. | 22/10/2026 | 22/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/> |
| Fri | - Study asynchronous messaging with Amazon Simple Notification Service (SNS).<br>- **Hands-on:** Create an SNS Topic `CustomerAlertTopic`, subscribe a personal email endpoint, and confirm the subscription.<br>- Program an AWS Lambda function to publish alert messages to the SNS Topic upon event triggers.<br>- Verify email delivery and clean up RDS/Lambda resources to avoid unexpected charges. | 23/10/2026 | 23/10/2026 | <https://docs.aws.amazon.com/sns/latest/dg/> |

### Results achieved in Week 4:
* **Object Storage with Amazon S3:**
  * Understood storage lifecycle optimization rules and versioning protection mechanisms.
  * Formulated secure JSON Bucket Policies adhering to the principle of least privilege.
* **Database Management (RDS & DynamoDB):**
  * Deployed a production-style, secure relational database in private subnets with Multi-AZ capability.
  * Designed scalable NoSQL table schemas with effective partition/sort key combinations in DynamoDB.
  * Successfully integrated Python Boto3 scripts to interact with DynamoDB tables programmatically.
* **Serverless Foundations & Messaging:**
  * Built foundational proficiency in AWS Lambda event handling and IAM execution roles.
  * Configured end-to-end automated push notifications using Amazon SNS topics and email subscriptions.
  * Assembled the building blocks required for the upcoming automated customer feedback processing pipeline.
