---
title: "Deploying Backend ECS Fargate & Frontend CloudFront"
date: 2026-12-10
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

With core infrastructure, Secrets Manager, Bedrock Knowledge Base, and both Lambdas ready, this step updates the **ECS Task Definition**, pushes the backend Docker image to **Amazon ECR**, starts the **ECS Fargate Service**, and deploys the **React 19 Frontend** to **S3 + CloudFront**.

---

## Step 1 - Update ECS Task Definition Environment Variables

1. Open **Amazon ECS Console (`ap-southeast-1`) -> Task definitions -> `travelshare-backend-task`**.
2. Select the latest `Active` revision -> click **Create new revision**.
3. Inside the `travelshare-backend` container:
   * Keep **`ValueFrom`** entries mapped to **AWS Secrets Manager** ARNs (`MONGODB_URI`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, `VNPAY_HASH_SECRET`, `VNPAY_TMN_CODE`).
   * Add/update **`Value`** environment variables:
     * `USE_AWS_MOCK` = `false`
     * `BEDROCK_KNOWLEDGE_BASE_ID` = `<Knowledge Base ID from Step 5.4>`
     * `BEDROCK_MODEL_ID` = `global.anthropic.claude-haiku-4-5-20251001-v1:0`
     * `SES_DOMAIN` = `travelshare-vn.cloud-ip.cc`
     * `SES_FROM_EMAIL` = `TravelShare <noreply@travelshare-vn.cloud-ip.cc>`
     * `APP_URL` = `https://www.travelshare-vn.cloud-ip.cc`
     * `CORS_STRICT` = `true`
4. Click **Create** to publish the new revision (`LATEST`).

![Configuring Value and Secrets Manager ValueFrom variables in ECS Task Definition](images/ecs-task-env.png)

---

## Step 2 - Build & Push Backend Docker Image to Amazon ECR

From PowerShell at the project root (`d:\1`, with Docker Desktop running), authenticate and push the container image (replace `<AccountId>` with your 12-digit AWS Account ID):

```powershell
aws ecr get-login-password --region ap-southeast-1 | docker login --username AWS --password-stdin <AccountId>.dkr.ecr.ap-southeast-1.amazonaws.com
docker build -t travelshare-backend ./backend
docker tag travelshare-backend:latest <AccountId>.dkr.ecr.ap-southeast-1.amazonaws.com/travelshare-backend:latest
docker push <AccountId>.dkr.ecr.ap-southeast-1.amazonaws.com/travelshare-backend:latest
```

---

## Step 3 - Launch ECS Fargate Service (`DesiredCount = 1`)

1. Open **Amazon ECS Console -> Clusters -> `travelshare-cluster-production` -> Services -> `travelshare-backend-service-production` -> Update service**.
2. Under **Deployment configuration**:
   * Check **Force new deployment**.
   * Set **Task definition revision** to **`(LATEST)`**.
   * Increase **Desired tasks** from `0` to **`1`** -> click **Update**.

![Updating ECS Service to Desired tasks 1 with Force new deployment](images/ecs-update-service.png)

3. Verify rollout completion via AWS CLI until only a single **`PRIMARY | COMPLETED | 1 | 1`** row remains:
   ```powershell
   aws ecs describe-services --cluster travelshare-cluster-production --services travelshare-backend-service-production --region ap-southeast-1 --query "services[0].deployments[*].{Status:status,Rollout:rolloutState,Running:runningCount,Desired:desiredCount,UpdatedAt:updatedAt}" --output table
   ```

---

## Step 4 - Build React Frontend, Sync to S3 & Invalidate CloudFront

1. Ensure `frontend/.env.production` points API calls to the same CloudFront origin (preventing CORS requests to `localhost:5000`):
   ```env
   VITE_API_URL=/api
   VITE_SOCKET_URL=
   ```
2. Build production assets, sync directly to the root of `FrontendBucket` (preventing `403 Access Denied` from a nested `dist/` folder), and invalidate CloudFront cache:
   ```powershell
   npm --prefix frontend run build
   aws s3 sync ./frontend/dist s3://<FrontendBucketName> --delete
   aws cloudfront create-invalidation --distribution-id <CloudFrontDistributionId> --paths "/*"
   ```
3. Verify DNS resolution and the live HTTPS health check:
   ```powershell
   Resolve-DnsName www.travelshare-vn.cloud-ip.cc
   curl.exe -I https://www.travelshare-vn.cloud-ip.cc/api/health
   ```
   Expected result: **`HTTP/2 200`** served via `server: cloudfront`.
