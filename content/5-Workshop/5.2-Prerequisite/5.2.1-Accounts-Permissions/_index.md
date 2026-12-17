---
title: "Accounts, IAM Permissions & Database Setup"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.2.1. </b> "
---

## 1. AWS Account & IAM Permissions

1. Sign in to the [AWS Management Console](https://console.aws.amazon.com/) with an IAM User holding AdministratorAccess to provision CloudFormation, IAM Roles, VPC, ECS Fargate, S3, CloudFront, Lambda, SQS, API Gateway, Rekognition, Comprehend, Translate, Location Service, SES, Secrets Manager, CloudWatch, SNS, and ACM.
2. **Strict Region Rule:**
   * Use **us-east-1 (N. Virginia)** solely when requesting the **ACM SSL Certificate** for CloudFront.
   * Use **ap-southeast-1 (Singapore)** for all core infrastructure, AI services, Lambdas, and monitoring.
3. **Enable MFA & Generate CLI Access Keys:**
   * Enable **Multi-factor authentication (MFA)** to secure the AWS account.
   * Navigate to **IAM -> Security credentials -> Access keys -> Create access key**, select **Command Line Interface (CLI)**, and download the .csv with Access Key ID (AKIA...) and Secret Access Key:

![IAM Security credentials page showing active MFA device and CLI Access key](images/iam-security-credentials.jpg)

---

## 2. MongoDB Atlas (M0 Free Tier)

1. Log in to MongoDB Atlas and create an M0 cluster with database travelshare.
2. Go to **Network Access -> Add IP Address -> Allow Access from Anywhere (`0.0.0.0/0`) -> Confirm** so both ECS Fargate (via NAT Gateway) and both AWS Lambdas can connect over TLS :27017.
3. Copy the production `MONGODB_URI` connection string for AWS Secrets Manager in Step 5.3.3.

---

## 3. VNPay Sandbox & Domain Name

* Prepare VNPay Sandbox credentials (`VNPAY_TMN_CODE` and `VNPAY_HASH_SECRET`).
* Prepare either a custom domain (Route 53) or a 100% free **ClouDNS Free Zone** (cloudns.net) for HTTPS and Amazon SES verification.
