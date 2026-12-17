---
title: "Cập nhật ECS Task Definition & Khởi chạy Service"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.5.2. </b> "
---

## Bước 1 - Tạo Revision mới cho ECS Task Definition

1. Mở **Amazon ECS Console (ap-southeast-1) -> Task definitions -> `travelshare-backend-task`**:

![Danh sách Task definition revisions của travelshare-backend-task trên ECS Console](images/ecs-task-definitions.png)

2. Chọn revision đang **Active** mới nhất -> bấm **Create new revision**.
3. Trong container `travelshare-backend`, giữ nguyên các biến **ValueFrom** trỏ về **AWS Secrets Manager** (`MONGODB_URI`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, `VNPAY_HASH_SECRET`, `VNPAY_TMN_CODE`) và cập nhật các biến **Value** vận hành thật:
   * `USE_AWS_MOCK` = `false`
   * `AI_PROVIDER` = `aws-native` *(chạy tổ hợp Amazon Comprehend + Rekognition + Translate + S3 RAG thay cho Bedrock)*
   * `S3_RAG_BUCKET` = `<RAGKnowledgeBucketName>`
   * `SES_DOMAIN` = `travelshare-vn.cloud-ip.cc`
   * `SES_FROM_EMAIL` = `TravelShare <noreply@travelshare-vn.cloud-ip.cc>`
   * `APP_URL` = `https://travelshare-vn.cloud-ip.cc`
   * `CORS_STRICT` = `true`
4. Bấm **Create** để lưu Revision mới (LATEST).

![Cấu hình biến môi trường Value và ValueFrom Secrets Manager trong ECS Task Definition](images/ecs-task-env.jpg)

---

## Bước 2 - Cập nhật ECS Service & Khởi chạy Container (DesiredCount = 1)

1. Vào **Amazon ECS Console -> Clusters -> `travelshare-cluster-production` -> Services -> `travelshare-backend-service-production` -> Update service**.
2. Tick chọn **Force new deployment**, chọn **Task definition revision (LATEST)** và nâng **Desired tasks** từ 0 lên **1** -> bấm **Update**.

![Cập nhật ECS Service nâng Desired tasks lên 1 và Force new deployment](images/ecs-update-service.png)

3. Kiểm tra trang chi tiết Service xác nhận trạng thái **Active**, Running tasks: 1/1 và Target Group vượt qua health check `/api/health`:

![ECS Service travelshare-backend-service-production chạy ổn định 1/1 task](images/ecs-service-running.jpg)

4. *(Hoặc kiểm tra nhanh qua AWS CLI:)*
   ```powershell
   aws ecs describe-services --cluster travelshare-cluster-production --services travelshare-backend-service-production --region ap-southeast-1 --query "services[0].deployments[*].{Status:status,Rollout:rolloutState,Running:runningCount,Desired:desiredCount}" --output table
   ```
