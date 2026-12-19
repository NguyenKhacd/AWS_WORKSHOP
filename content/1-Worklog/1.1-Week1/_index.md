---
title: "Worklog Week 1"
date: 2026-10-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Objectives of Week 1:
* Attend the orientation session (Onboarding) and clearly understand the regulations, working culture, and 12-week roadmap of the First Cloud AI Journey (FCAJ) program.
* Set up the personal workspace, create an AWS account, and configure foundational security baselines following the AWS Well-Architected Framework.
* Install, configure, and get familiar with both the AWS Management Console and the AWS CLI v2 command-line interface.

### Tasks to be executed this week:
| Day | Task | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Thu | - Meet Mentors and peers in the FCAJ program.<br>- Review internship expectations, security guidelines, organizational rules, and the 12-week progression plan.<br>- Register and connect to internal communication channels (Slack, Discord, GitHub, AWS Study Group). | 01/10/2026 | 01/10/2026 | FCAJ Internship Handbook |
| Fri | - Create an AWS Free Tier / AWS Builder ID account.<br>- Configure foundational IAM security: enable Multi-Factor Authentication (MFA) for the Root account, create an IAM Admin user following the principle of least privilege.<br>- Install and configure AWS CLI v2 on the local environment (Access Key, Secret Key, default region `ap-southeast-1`).<br>- Set up AWS CloudWatch Billing Alarms & AWS Budgets for cost monitoring. | 02/10/2026 | 02/10/2026 | <https://docs.aws.amazon.com/cli/latest/userguide/><br><https://cloudjourney.awsstudygroup.com/> |

### Results achieved in Week 1:
* **Orientation & Workflow:**
  * Comprehended the 12-week objectives and milestone evaluation criteria of the First Cloud AI Journey bootcamp.
  * Successfully set up communication and code repository workflows with mentors and peers.
* **AWS Security & Account Management:**
  * Successfully created and activated an AWS Free Tier account.
  * Secured the Root account using virtual MFA (Authenticator App), following AWS best practices to avoid using root credentials for daily activities.
  * Created an administrative IAM User with MFA enabled and generated secure Access Keys.
  * Configured AWS Budgets with a $0 / $1 threshold to receive automated email alerts for any unexpected charges.
* **AWS CLI Skills:**
  * Installed and verified AWS CLI version 2 locally.
  * Configured credentials using `aws configure` with the default region set to Singapore (`ap-southeast-1`) and `json` output format.
  * Executed initial CLI validation commands:
    * `aws sts get-caller-identity` (to verify active credentials).
    * `aws ec2 describe-regions` (to query available AWS regions).
