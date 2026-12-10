---
title: "Prerequisites & Setup"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

Before deploying the production architecture onto AWS, ensure all required accounts, IAM permissions, database access, and local tools are properly configured.

---

## 1. Accounts & Permissions

1. **AWS Account:**
   * Sign in with an IAM User holding `AdministratorAccess` (or permissions to manage CloudFormation, VPC, ECS, ECR, S3, CloudFront, Lambda, SQS, API Gateway, Bedrock, SES, Secrets Manager, CloudWatch, SNS, ACM, and IAM).
   * **Critical Region Rule:**
     * Use **`us-east-1` (N. Virginia)** exclusively when requesting the **ACM SSL Certificate** for CloudFront.
     * Use **`ap-southeast-1` (Singapore)** for all application infrastructure, AI services, and Lambda functions.
2. **MongoDB Atlas (M0 Free Tier):**
   * Provision an `M0` cluster with database `travelshare`.
   * Navigate to **Network Access -> Add IP Address -> Allow Access from Anywhere (`0.0.0.0/0`) -> Confirm** so both ECS Fargate (via NAT Gateway) and both AWS Lambda workers can connect over TLS `:27017`.
   * Save the production `MONGODB_URI` connection string for Secrets Manager.
3. **VNPay Sandbox & Custom Domain:**
   * VNPay Sandbox merchant credentials (`VNPAY_TMN_CODE`, `VNPAY_HASH_SECRET`).
   * A custom domain (Route 53) or a 100% free **ClouDNS Free Zone** (`cloudns.net`) for HTTPS and Amazon SES domain verification.

---

## 2. Local Tooling Requirements

| Tool | Required Version | Purpose in Workshop |
| :--- | :--- | :--- |
| **Node.js & npm** | Node.js `20.x`+ | Install packages, execute backend tests (`42/42`), and build the React 19 SPA (`vite build`). |
| **Docker Desktop** | Latest (Engine running) | Build backend images for Amazon ECR and package Linux-compatible `sharp` Lambda dependencies using `public.ecr.aws/lambda/nodejs:20`. |
| **AWS CLI v2** | `2.x` | Authenticate to ECR, sync frontend `dist/` to S3, create CloudFront invalidations, inspect ECS rollouts, and tail CloudWatch logs. |
| **Git** | `2.x` | Manage source code and CloudFormation templates (`aws/cloudformation/travelshare-phase1-base-infra.yml`). |

---

## 3. Installing & Configuring AWS CLI v2 (Windows PowerShell)

1. **Install AWS CLI v2 via `winget`:**
   ```powershell
   winget install -e --id Amazon.AWSCLI
   ```
   *(Restart PowerShell after installation so the `aws` binary is recognized.)*

2. **Create CLI Access Keys in AWS Console:**
   * Go to **IAM -> Users -> select IAM User -> Security credentials -> Access keys -> Create access key**.
   * Choose **Command Line Interface (CLI)** and download the `.csv` containing your `Access Key ID` (`AKIA...`) and `Secret Access Key`.

3. **Configure AWS CLI:**
   ```powershell
   aws configure
   ```
   Provide:
   * `AWS Access Key ID`: `<AKIA...>`
   * `AWS Secret Access Key`: `<Secret...>`
   * `Default region name`: `ap-southeast-1`
   * `Default output format`: `json`

4. **Local-First Sanity Check:**
   Verify the TravelShare backend passes all automated tests in local mock mode prior to AWS deployment:
   ```powershell
   npm --prefix backend test
   ```
   Expected result: **42/42 tests pass** cleanly.
