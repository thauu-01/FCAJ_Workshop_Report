---
title: "Local Tooling & Local-First Verification"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.2.2. </b> "
---

## 1. Required Local Development Tools

| Tool | Version | Purpose |
| :--- | :--- | :--- |
| **Node.js & npm** | `20.x`+ | Install packages, execute automated tests, and build the React 19 SPA. |
| **Docker Desktop** | Latest (Engine running) | Build backend images for ECR and compile Linux-native Lambda binaries (`sharp`). |
| **AWS CLI v2** | `2.x` | Log in to ECR, sync frontend `dist/` to S3, invalidate CloudFront, and tail CloudWatch Logs. |
| **Git** | `2.x` | Version control for application code and CloudFormation templates. |

---

## 2. Installing & Configuring AWS CLI v2 (Windows PowerShell)

1. Install AWS CLI v2 via `winget`:
   ```powershell
   winget install -e --id Amazon.AWSCLI
   ```

![Installing AWS CLI v2 on Windows PowerShell](images/aws-cli-install.png)

2. Restart PowerShell and configure credentials from Step 5.2.1:
   ```powershell
   aws configure
   # AWS Access Key ID: <AKIA...>
   # AWS Secret Access Key: <Secret...>
   # Default region name: ap-southeast-1
   # Default output format: json
   ```

3. Ensure Docker Desktop is running to build `travelshare-backend` and package Lambda functions with `public.ecr.aws/lambda/nodejs:20`:

![Docker Desktop showing local travelshare-backend container image](images/docker-desktop-image.png)

---

## 3. Local-First Mock Verification Before Cloud Deployment

Run the backend test suite in `USE_AWS_MOCK=true` mode to validate all AWS wrapper schemas locally:

```powershell
npm --prefix backend test
```

Expected output: **42/42 tests pass** with zero regressions.
