---
title: "Xóa toàn bộ Tài nguyên sau Nghiệm thu"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.7.2. </b> "
---

Thực hiện đúng theo **5 bước** sau để AWS CloudFormation xóa sạch toàn bộ tài nguyên mà không gặp lỗi phụ thuộc dữ liệu:

### Bước 1 - Làm rỗng (Empty) 3 Amazon S3 Buckets
1. Mở **Amazon S3 Console (`ap-southeast-1`)**.
2. Chọn lần lượt cả 3 bucket của dự án: `<FrontendBucketName>`, `<MediaBucketName>`, `<RAGKnowledgeBucketName>`.
3. Bấm **Empty**, nhập `permanently delete` và xác nhận xóa toàn bộ đối tượng.

### Bước 2 - Xóa Docker Images trong Amazon ECR
1. Mở **Amazon ECR Console (`ap-southeast-1`) -> Repositories -> `travelshare-backend`**.
2. Chọn toàn bộ Docker images đang lưu trữ -> bấm **Delete**.

### Bước 3 - Xóa Amazon Bedrock Knowledge Base & Vector Store
1. Mở **Amazon Bedrock Console (`ap-southeast-1`) -> Build -> Knowledge bases**.
2. Chọn `travelshare-vn-guides-kb` -> bấm **Delete** để giải phóng Knowledge Base và Amazon S3 Vectors liên kết.

### Bước 4 - Xóa CloudFormation Stack chính (`ap-southeast-1`)
1. Mở **AWS CloudFormation Console (`ap-southeast-1`)**.
2. Chọn stack **`travelshare-infra-production`** -> bấm **Delete -> Delete stack**.
3. Chờ 5 - 10 phút tới khi trạng thái đạt **`DELETE_COMPLETE`** (toàn bộ VPC, NAT Gateway, ALB, ECS Cluster, Lambda, SQS FIFO/DLQ, API Gateway, CloudFront Distribution, Secrets Manager, CloudWatch Alarms và SNS Topic sẽ được gỡ bỏ hoàn toàn).

### Bước 5 - Dọn dẹp Chứng chỉ SSL & Tên miền
1. Chuyển Region sang **`us-east-1` (N. Virginia)** -> mở **AWS Certificate Manager (ACM)** -> xóa chứng chỉ SSL đã tạo.
2. Nếu có tạo **Route 53 Hosted Zone**, xóa toàn bộ bản ghi tùy chỉnh và bấm **Delete zone** (tránh phí `$0.50/tháng`).
3. Nếu dùng **ClouDNS Free Zone**, đăng nhập `cloudns.net` xóa các bản ghi CNAME/TXT hoặc xóa Free Zone không còn sử dụng.
