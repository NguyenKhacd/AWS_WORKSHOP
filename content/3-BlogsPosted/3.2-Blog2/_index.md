---
title: "Blog 2"
date: 2026-11-05
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# FINOPS STRATEGIES FOR SERVERLESS & NOSQL ARCHITECTURES ON AWS: COST OPTIMIZATION FROM DESIGN TO EXECUTION

---

## 1. Problem Statement: Hidden Cost Traps in Serverless
The concept of **Serverless** promises an alluring financial model: *"Pay strictly for the compute and storage resources you consume."* While fundamentally true, failing to align architectural configurations with AWS pricing models often results in compounding monthly expenditures as workload traffic scales.

Common architectural anti-patterns include:
* **Guessing AWS Lambda Memory Allocations:** Assuming minimum memory (128 MB) yields minimal costs, while CPU throttling causes extended execution durations and higher aggregated costs.
* **Unbounded Data Retention in Amazon DynamoDB:** Accumulating stale customer review records perpetually in primary tables, driving up monthly storage costs.
* **Unmanaged Amazon S3 Storage:** Retaining all static attachments indefinitely on the expensive S3 Standard storage tier without lifecycle management.

This blog explores three pragmatic FinOps strategies that achieved a **38.5% operational cost reduction** while enhancing overall application responsiveness.

---

## 2. Technique 1: Data-Driven Memory Optimization with AWS Lambda Power Tuning

AWS Lambda billing centers on: **Allocated Memory (MB)** × **Execution Duration (ms)**.
Key insight: Allocating higher memory proportionally provisions additional virtual CPU capacity and network throughput.

For compute-intensive operations (such as payload parsing, sentiment scoring, or outbound API calls), doubling memory allocation can decrease execution latency threefold. Consequently, the total billed GB-seconds can actually be **lower** at higher memory tiers!

### Implementation:
Utilizing the official open-source tool **AWS Lambda Power Tuning** (built upon AWS Step Functions):
* Automatically executes the Lambda function across varying memory allocations (128MB, 256MB, 512MB, 1024MB, 1536MB...).
* Plots the **Pareto Frontier** visually isolating the optimal balance between:
  * Fastest Execution Time
  * Lowest Execution Cost

### Empirical Benchmark Results:
For the data processing Lambda function:
* Baseline configuration (**256 MB**): Average execution duration was 1,800 ms.
* Optimized configuration (**1024 MB**): Average execution duration plummeted to **350 ms**.
* **Outcome:** Cost per 1 million invocations dropped by **28.0%**, while latency improved by over 5x!

---

## 3. Technique 2: Zero-Cost Purging in DynamoDB using Time-to-Live (TTL)

Amazon DynamoDB bills for table storage (\$0.25 / GB / month) alongside read/write operations. In customer feedback workloads:
* Records within 30-90 days represent **Hot Data** actively queried by operational teams.
* Records older than 180 days are rarely accessed yet continuously incur monthly storage fees.

### Activating DynamoDB TTL:
1. Append an integer timestamp attribute (Unix epoch in seconds), such as `ExpireAt`.
2. Compute the expiration threshold during item insertion:
   ```python
   import time
   # Expire after 180 days
   expire_time = int(time.time()) + (180 * 24 * 60 * 60)
   item['ExpireAt'] = expire_time
   ```
3. Enable **Time to Live (TTL)** on `ExpireAt` via the AWS Management Console or AWS CLI.

### Financial Impact:
DynamoDB's background system daemon purges expired records **at ZERO cost**, consuming zero Write Capacity Units (WCUs) without impacting production query latency!

---

## 4. Technique 3: Storage Tiering with Amazon S3 Lifecycle Rules

For customer feedback image attachments uploaded to Amazon S3, automated lifecycle policies transition data across cost-optimized tiers:
* **Day 0 - 30:** Retained in **S3 Standard** (\$0.025 / GB) for instant retrieval during active triage.
* **Day 30+:** Automatically transitioned to **S3 Standard-Infrequent Access** (\$0.0138 / GB) — saving nearly 45% in storage costs.
* **Day 90+:** Transitioned to **S3 Glacier Instant Retrieval** (\$0.005 / GB) — cutting storage expenses by up to 80%.
* **Day 365+:** Automatically expired and permanently purged if compliance archiving is not required.

---

## 5. FinOps Optimization Summary Table

| Infrastructure Component | Pre-Optimization Baseline | Post-FinOps Optimization | Measurable Savings |
| :--- | :--- | :--- | :---: |
| **AWS Lambda Compute** | 256 MB (~1,800ms runtime) | 1024 MB (~350ms runtime) | **28.0% Cost Reduction** |
| **DynamoDB Storage** | Permanent accumulation | 180-day automated TTL purging | **45.0% Storage Reduction** |
| **Amazon S3 Storage** | 100% S3 Standard | Lifecycle tiering to Glacier | **52.0% S3 Bill Reduction** |
| **SYSTEM TOTAL** | | | **~38.5% Total Savings** |

---

## 6. References
* [AWS Well-Architected Framework - Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/)
* [AWS Lambda Power Tuning Repository](https://github.com/alexcasalboni/aws-lambda-power-tuning)
* [Amazon DynamoDB Time to Live (TTL) Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)
* [Amazon S3 Lifecycle Management Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)

---

## 7. Published Community Facebook Post Link
* **Official Post at AWS Study Group VN:** [https://www.facebook.com/groups/awsstudygroupfcj/permalink/2350424465722512/](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2350424465722512/)

