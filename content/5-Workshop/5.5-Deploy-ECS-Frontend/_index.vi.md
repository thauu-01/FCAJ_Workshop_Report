---
title: "Triển khai Backend ECS Fargate & Frontend CloudFront"
date: 2026-12-10
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Sau khi hạ tầng lõi, Secrets Manager, Bedrock Knowledge Base và 2 Lambda đã sẵn sàng, bước này tiến hành cập nhật cấu hình **ECS Task Definition**, đẩy Docker image Backend lên **Amazon ECR**, bật **ECS Fargate Service** và đồng bộ bản build **React 19 Frontend** lên **S3 + CloudFront**.

---

## Bước 1 - Cập nhật biến môi trường trên ECS Task Definition

1. Mở **Amazon ECS Console (`ap-southeast-1`) -> Task definitions -> `travelshare-backend-task`**.
2. Chọn revision đang `Active` mới nhất -> bấm **Create new revision**.
3. Trong container `travelshare-backend`, kiểm tra và bổ sung các biến môi trường:
   * Giữ nguyên **`ValueFrom`** cho các biến bí mật đã gắn ARN từ **AWS Secrets Manager** (`MONGODB_URI`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, `VNPAY_HASH_SECRET`, `VNPAY_TMN_CODE`).
   * Chọn **`Value`** cho các biến cấu hình vận hành thật:
     * `USE_AWS_MOCK` = `false`
     * `BEDROCK_KNOWLEDGE_BASE_ID` = `<Knowledge Base ID từ bước 5.4>`
     * `BEDROCK_MODEL_ID` = `global.anthropic.claude-haiku-4-5-20251001-v1:0`
     * `SES_DOMAIN` = `travelshare-vn.cloud-ip.cc`
     * `SES_FROM_EMAIL` = `TravelShare <noreply@travelshare-vn.cloud-ip.cc>`
     * `APP_URL` = `https://www.travelshare-vn.cloud-ip.cc`
     * `CORS_STRICT` = `true`
4. Bấm **Create** để lưu Revision mới (`LATEST`).

![Cấu hình Environment Variables (Value và ValueFrom Secrets Manager) trên ECS Task Definition](images/ecs-task-env.png)

---

## Bước 2 - Build & Push Backend Docker Image lên Amazon ECR

Mở PowerShell tại thư mục gốc dự án (`d:\1`, đảm bảo Docker Desktop đang chạy) và thực thi chuỗi lệnh đẩy image (thay `<AccountId>` bằng AWS Account ID 12 số):

```powershell
aws ecr get-login-password --region ap-southeast-1 | docker login --username AWS --password-stdin <AccountId>.dkr.ecr.ap-southeast-1.amazonaws.com
docker build -t travelshare-backend ./backend
docker tag travelshare-backend:latest <AccountId>.dkr.ecr.ap-southeast-1.amazonaws.com/travelshare-backend:latest
docker push <AccountId>.dkr.ecr.ap-southeast-1.amazonaws.com/travelshare-backend:latest
```

---

## Bước 3 - Khởi chạy ECS Fargate Service (`DesiredCount = 1`)

1. Vào **Amazon ECS Console -> Clusters -> `travelshare-cluster-production` -> Services -> `travelshare-backend-service-production` -> Update service**.
2. Tại mục **Deployment configuration**:
   * Tick chọn **Force new deployment**.
   * **Task definition revision:** chọn bản mới nhất **`(LATEST)`**.
   * **Desired tasks:** nâng từ `0` lên **`1`** -> bấm **Update**.

![Cập nhật ECS Service nâng Desired tasks lên 1 và bật Force new deployment](images/ecs-update-service.png)

3. Theo dõi trạng thái rollout qua AWS CLI cho đến khi chỉ còn duy nhất 1 dòng **`PRIMARY | COMPLETED | 1 | 1`**:
   ```powershell
   aws ecs describe-services --cluster travelshare-cluster-production --services travelshare-backend-service-production --region ap-southeast-1 --query "services[0].deployments[*].{Status:status,Rollout:rolloutState,Running:runningCount,Desired:desiredCount,UpdatedAt:updatedAt}" --output table
   ```

---

## Bước 4 - Build React Frontend, Sync S3 & Xóa Cache CloudFront

1. Đảm bảo file `frontend/.env.production` cấu hình gọi API cùng domain CloudFront (tránh lỗi CORS gọi nhầm `localhost:5000`):
   ```env
   VITE_API_URL=/api
   VITE_SOCKET_URL=
   ```
2. Build bản production, sync trực tiếp vào gốc `FrontendBucket` (tránh lỗi `403 Access Denied` do bọc nhầm thư mục `dist/`) và xóa cache CloudFront:
   ```powershell
   npm --prefix frontend run build
   aws s3 sync ./frontend/dist s3://<FrontendBucketName> --delete
   aws cloudfront create-invalidation --distribution-id <CloudFrontDistributionId> --paths "/*"
   ```
3. Kiểm tra nhanh DNS và endpoint sức khỏe của Backend sau khi triển khai:
   ```powershell
   Resolve-DnsName www.travelshare-vn.cloud-ip.cc
   curl.exe -I https://www.travelshare-vn.cloud-ip.cc/api/health
   ```
   Kết quả kỳ vọng: **`HTTP/2 200`** trả về qua `server: cloudfront`.
