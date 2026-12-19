---
title: "Worklog Week 7"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Objectives of Week 7:
* Integrate Amazon Bedrock Generative AI (Anthropic Claude 3 Haiku / Amazon Titan) to enrich analytics: automatically synthesize feedback summaries and draft actionable customer resolutions.
* Optimize Amazon DynamoDB schemas with Global Secondary Indexes (GSIs) for real-time reporting queries.
* Exploit DynamoDB Streams paired with AWS Lambda to establish instantaneous alerting on severe negative feedback entries.

### Tasks to be executed this week:
| Day | Task | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Mon | - Overview of Amazon Bedrock Generative AI: Foundation Model (FM) capabilities, configuring Model Access permissions (Anthropic Claude 3 Haiku, Amazon Titan Text).<br>- Research Prompt Engineering techniques to instruct the LLM to generate concise 1-2 sentence summaries and professional remediation suggestions. | 09/11/2026 | 09/11/2026 | <https://docs.aws.amazon.com/bedrock/latest/userguide/> |
| Tue | - **Hands-on AI Integration:**<br>&emsp;+ Develop a Python Boto3 module invoking Bedrock InvokeModel / Converse APIs.<br>&emsp;+ Harmonize sentiment scoring from Amazon Comprehend with deeper generative insights from Bedrock.<br>&emsp;+ Package the Lambda handler with least-privilege IAM permissions (`bedrock:InvokeModel`). | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/bedrock/latest/userguide/inference.html> |
| Wed | - Enhance the DynamoDB `CustomerFeedback` schema: create Global Secondary Indexes (GSIs) `Channel-Timestamp-Index` (querying by intake channel) and `Sentiment-Timestamp-Index` (filtering NEGATIVE reviews rapidly).<br>- Validate query performance improvements versus costly table scans. | 11/11/2026 | 11/11/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html> |
| Thu | - Study change-data-capture mechanisms with Amazon DynamoDB Streams.<br>- **Hands-on:** Enable DynamoDB Streams (`NEW_AND_OLD_IMAGES` view type) on the `CustomerFeedback` table.<br>- Deploy a specialized Lambda consumer listening to stream records: automatically detect `CRITICAL_NEGATIVE` records and broadcast urgent alerts via SNS to support teams. | 12/11/2026 | 12/11/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html> |
| Fri | - Implement Unit Tests (using PyTest) and end-to-end integration tests validating AI execution and stream triggers.<br>- Measure AI inference latency and record Bedrock token consumption metrics for operational cost estimation.<br>- Clean up test artifacts and commit integration test suites to the repository. | 13/11/2026 | 13/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Results achieved in Week 7:
* **Generative AI Applied to Cloud Solutions:**
  * Mastered the invocation and runtime orchestration of Large Language Models (LLMs) via Amazon Bedrock inside serverless environments.
  * Significantly enhanced business value by delivering automated root-cause summarization and resolution drafting alongside raw sentiment classification.
* **Advanced NoSQL Database Engineering:**
  * Implemented performant Global Secondary Indexes (GSIs), achieving single-digit millisecond query latencies while cutting Read Capacity Unit consumption.
  * Engineered real-time reactive workflows using DynamoDB Streams without burdening primary write paths.
* **Code Reliability & Cost Awareness:**
  * Established automated test coverage and benchmarked token utilization patterns for accurate ongoing operational expenditure modeling.
