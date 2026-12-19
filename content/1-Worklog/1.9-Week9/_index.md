---
title: "Worklog Week 9"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Objectives of Week 9:
* Transform all manually provisioned cloud resources into version-controlled Infrastructure as Code (IaC) templates using Terraform or AWS Cloud Development Kit (CDK).
* Implement continuous integration and continuous deployment (CI/CD) pipelines using GitHub Actions to streamline software release cycles.
* Execute stress testing to evaluate the auto-scaling characteristics and concurrency performance of the serverless architecture.

### Tasks to be executed this week:
| Day | Task | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Mon | - Study Infrastructure as Code (IaC) methodologies: evaluate CloudFormation, AWS CDK, and HashiCorp Terraform.<br>- Configure remote state storage on Amazon S3 and implement concurrency state locking with Amazon DynamoDB to support collaborative engineering. | 23/11/2026 | 23/11/2026 | <https://developer.hashicorp.com/terraform/docs> |
| Tue | - **Author IaC Resource Definitions:**<br>&emsp;+ Identity & Security: IAM execution roles, Cognito User Pool.<br>&emsp;+ Storage & Messaging: DynamoDB table with GSIs/Streams, SQS queue with DLQ, SNS alerting topic.<br>&emsp;+ Compute & Ingestion: AWS Lambda functions (defining memory, timeouts, environment variables), Amazon API Gateway REST API. | 24/11/2026 | 24/11/2026 | <https://docs.aws.amazon.com/cdk/v2/guide/home.html> |
| Wed | - Execute syntax validation and automated deployment via CLI (`terraform plan` & `apply` or `cdk deploy`).<br>- Verify system-wide resource state integrity post-deployment, ensuring complete functional parity with previous manual configurations. | 25/11/2026 | 25/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu | - **Build CI/CD Pipeline with GitHub Actions:**<br>&emsp;+ Establish automated workflows triggered on pull requests and pushes to `main`.<br>&emsp;+ Integrate code quality checks (flake8/black) and automated unit test executions.<br>&emsp;+ Automate Lambda code packaging and AWS deployments securely via GitHub OIDC federation (eliminating long-term AWS static credentials). | 26/11/2026 | 26/11/2026 | <https://github.com/features/actions> |
| Fri | - Execute load and stress testing using Locust / Artillery, dispatching 1,000+ concurrent feedback requests.<br>- Inspect API Gateway latency profiles and Lambda concurrency auto-scaling dynamics; observe DynamoDB On-Demand capacity responsiveness.<br>- Document performance findings and finalize IaC maintenance guides. | 27/11/2026 | 27/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/monitoring-concurrency.html> |

### Results achieved in Week 9:
* **Production-Grade Infrastructure as Code (IaC):**
  * Automated 100% of cloud resource lifecycle management through modular, version-controlled IaC codebases.
  * Achieved rapid environment replication capabilities, drastically eliminating human configuration errors.
* **DevSecOps-Aligned CI/CD Automation:**
  * Established secure continuous deployment workflows via GitHub Actions and AWS IAM OpenID Connect (OIDC) authentication.
  * Embedded automated testing and linting gates prior to production deployments.
* **Proven Serverless Elasticity:**
  * Confirmed that the architecture effortlessly absorbs high burst loads, scaling automatically without operational intervention or service degradation.
