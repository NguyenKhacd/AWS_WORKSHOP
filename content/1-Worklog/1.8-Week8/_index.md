---
title: "Worklog Week 8"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Objectives of Week 8:
* Develop an intuitive Web Dashboard (Next.js / React) allowing administrators to track sentiment metrics, inspect tickets, and manage remediation statuses.
* Establish secure user authentication and identity management using Amazon Cognito (User Pools & App Clients).
* Secure RESTful endpoints with a Cognito JWT Authorizer and deploy the frontend application on AWS Amplify / S3 accelerated by Amazon CloudFront CDN.

### Tasks to be executed this week:
| Day | Task | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Mon | - Explore authentication with Amazon Cognito: configure a Cognito User Pool, enforce robust password policies, and enable Multi-Factor Authentication (MFA).<br>- Create a SPA-tailored App Client without a client secret for public browser security. | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/cognito/latest/developerguide/> |
| Tue | - **API Gateway Security Hardening:**<br>&emsp;+ Configure a Cognito User Pool Authorizer on Amazon API Gateway.<br>&emsp;+ Attach the Authorizer to administrative endpoints (`GET /feedbacks`, `PATCH /feedback/{id}/resolve`).<br>&emsp;+ Verify Bearer ID Token injection in authorization headers: ensure unauthenticated requests are strictly rejected with HTTP 401 Unauthorized responses. | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html> |
| Wed | - Build the Frontend Dashboard interface (Next.js / Tailwind CSS):<br>&emsp;+ Sign-In / Sign-Out flows utilizing the AWS Amplify Auth SDK.<br>&emsp;+ Summary KPI cards (Total Feedback, Customer Satisfaction Index, Open Critical Issues).<br>&emsp;+ Time-series Sentiment Trend visualization charts.<br>&emsp;+ Paginated ticket table with channel/sentiment filters and AI-generated insights. | 18/11/2026 | 18/11/2026 | <https://docs.amplify.aws/> |
| Thu | - Deploy frontend application to AWS infrastructure:<br>&emsp;+ Connect GitHub repository to AWS Amplify Hosting.<br>&emsp;+ Configure deployment environment variables (User Pool ID, Client ID, API Base URL) and verify automated build and continuous deployment triggers on commit.<br>&emsp;+ Validate worldwide content distribution via Amazon CloudFront CDN over secure HTTPS/SSL. | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/amplify/latest/userguide/> |
| Fri | - Conduct comprehensive End-to-End User Acceptance Testing:<br>&emsp;+ Register administrator credentials, complete email verification, and log in.<br>&emsp;+ Submit a new customer review via API and observe real-time dashboard state updates.<br>&emsp;+ Polish responsive UI layouts and eliminate minor presentation defects. | 20/11/2026 | 20/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Results achieved in Week 8:
* **Industry-Standard Identity & Access Security:**
  * Deployed a production-ready authentication subsystem with Amazon Cognito complying with OpenID Connect / OAuth 2.0 standards.
  * Secured RESTful APIs at the gateway layer with zero custom authentication code required inside Lambda functions.
* **Full-Stack Cloud Application Delivery:**
  * Successfully engineered and launched a responsive, data-driven Web Dashboard visualizing live customer sentiment analytics.
  * Automated frontend CI/CD delivery pipelines via AWS Amplify, delivering ultra-low latency worldwide through Amazon CloudFront CDN caching.
