---
title: "Update ECS Task Definition & Launch Fargate Service"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.5.2. </b> "
---

## Step 1 - Create a New ECS Task Definition Revision

1. Open **Amazon ECS Console (`ap-southeast-1`) -> Task definitions -> `travelshare-backend-task`**:

![ECS Task definition revisions for travelshare-backend-task](images/ecs-task-definitions.png)

2. Select the latest **`Active`** revision -> click **Create new revision**.
3. Inside `travelshare-backend`, preserve **`ValueFrom`** Secrets Manager ARNs (`MONGODB_URI`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, `VNPAY_HASH_SECRET`, `VNPAY_TMN_CODE`) and set **`Value`** operational variables:
   * `USE_AWS_MOCK` = `false`
   * `BEDROCK_KNOWLEDGE_BASE_ID` = `<Knowledge Base ID from Step 5.4.1>`
   * `BEDROCK_MODEL_ID` = `global.anthropic.claude-haiku-4-5-20251001-v1:0`
   * `SES_DOMAIN` = `travelshare-vn.cloud-ip.cc`
   * `SES_FROM_EMAIL` = `TravelShare <noreply@travelshare-vn.cloud-ip.cc>`
   * `APP_URL` = `https://www.travelshare-vn.cloud-ip.cc`
   * `CORS_STRICT` = `true`
4. Click **Create** to save the latest revision.

![Configuring Value and Secrets Manager ValueFrom environment variables in ECS Task Definition](images/ecs-task-env.jpg)

---

## Step 2 - Update ECS Service & Start Fargate Tasks (`DesiredCount = 1`)

1. Open **Amazon ECS Console -> Clusters -> `travelshare-cluster-production` -> Services -> `travelshare-backend-service-production` -> Update service**.
2. Check **Force new deployment**, choose the **`(LATEST)`** task revision, and set **Desired tasks** from `0` to **`1`** -> click **Update**.

![Updating ECS Service to Desired tasks 1 with Force new deployment](images/ecs-update-service.png)

3. Confirm the service reports **`Active`** with `Running tasks: 1/1` passing `/api/health`:

![ECS Service running 1/1 Fargate task healthily behind ALB](images/ecs-service-running.jpg)

4. *(Or verify deployment status via AWS CLI:)*
   ```powershell
   aws ecs describe-services --cluster travelshare-cluster-production --services travelshare-backend-service-production --region ap-southeast-1 --query "services[0].deployments[*].{Status:status,Rollout:rolloutState,Running:runningCount,Desired:desiredCount}" --output table
   ```
