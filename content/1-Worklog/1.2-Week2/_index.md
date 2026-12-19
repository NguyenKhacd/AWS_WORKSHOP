---
title: "Worklog Week 2"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Objectives of Week 2:
* Master the architecture and operational principles of Amazon Elastic Compute Cloud (EC2).
* Understand block storage management using Amazon Elastic Block Store (EBS), including volume types, attaching/mounting, and snapshot backups.
* Gain in-depth knowledge of AWS Identity and Access Management (IAM Roles, Policies, Instance Profiles), and master modern secure instance connectivity methods (SSH, AWS Systems Manager Session Manager).

### Tasks to be executed this week:
| Day | Task | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Mon | - Overview of Amazon EC2 and instance lifecycle states (running, stopping, terminated).<br>- Differentiate EC2 Instance Types (General Purpose, Compute/Memory/Storage Optimized) and pricing models (On-Demand, Spot, Reserved Instances).<br>- Study Amazon Machine Images (AMI): AWS Public AMIs, Custom AMIs, AWS Marketplace. | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/> |
| Tue | - Explore Amazon EBS block storage: compare volume characteristics (gp3, gp2, io2, st1, sc1).<br>- **Hands-on:** Launch an Amazon Linux 2023 EC2 instance, provision and attach a secondary gp3 EBS volume.<br>- Format filesystem (`mkfs.xfs`) and mount the volume onto the Linux filesystem hierarchy.<br>- Create an EBS Snapshot and practice restoring a new volume from the snapshot. | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/ebs/latest/userguide/> |
| Wed | - Study server authentication and security: EC2 Key Pairs and Security Groups (stateful firewall rules).<br>- Hands-on connecting to EC2 via standard SSH client.<br>- Configure and establish secure browser/CLI access via AWS Systems Manager (SSM) Session Manager (without opening port 22 and without public IPs). | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html> |
| Thu | - Deep dive into AWS IAM: Users, Groups, Roles, and Policies.<br>- Learn how EC2 Instance Profiles securely deliver temporary IAM credentials.<br>- **Hands-on:** Create an IAM Role with `AmazonS3ReadOnlyAccess`, attach it to an EC2 instance, and verify S3 access via AWS CLI without static credentials. | 08/10/2026 | 08/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/> |
| Fri | - **Hands-on:** Deploy a simple web server (Nginx) using an EC2 User Data bootstrap script.<br>- Allocate and associate an Elastic IP (EIP) for public IP persistence.<br>- Validate web delivery via browser and clean up all deployed resources (terminate instances, release EIP) to prevent unintended charges. | 09/10/2026 | 09/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Results achieved in Week 2:
* **Amazon EC2 Compute Management:**
  * Understood instance sizing and selection criteria for various workloads (specifically t2/t3.micro within the Free Tier).
  * Proficient in provisioning EC2 instances via both the AWS Management Console and CLI.
  * Successfully automated bootstrap processes using User Data scripts (installing Nginx and configuring dynamic landing pages).
* **Amazon EBS Storage Operations:**
  * Mastered the decoupling of compute and storage architectures in AWS.
  * Formatted and mounted secondary EBS volumes into the Linux filesystem.
  * Verified point-in-time snapshot creation and reliable volume restoration.
* **Security & Infrastructure Connectivity:**
  * Acquired solid proficiency with Security Group rules and inbound/outbound evaluation mechanics.
  * Configured AWS SSM Session Manager for secure instance administration, eliminating public SSH port vulnerabilities.
  * Implemented IAM Instance Profiles following security best practices (zero hardcoded credentials on instances).
