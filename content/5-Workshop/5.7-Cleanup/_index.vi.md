---
title: "Dọn dẹp Tài nguyên (Clean-up)"
date: 2026-12-10
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

Chúc mừng anh/bạn đã hoàn tất quá trình triển khai và kiểm thử toàn bộ nền tảng **TravelShare on AWS**!

Để tránh phát sinh chi phí cố định theo giờ từ **NAT Gateway**, **Application Load Balancer (ALB)** và **Amazon ECS Fargate** sau khi hoàn thành demo hoặc bảo vệ đồ án, hãy thực hiện tạm dừng hoặc dọn dẹp tài nguyên theo đúng trình tự dưới đây.

---

## 1. Tạm dừng nhanh ngoài giờ Demo (Giữ nguyên hạ tầng)

Nếu vẫn cần giữ hạ tầng cho các buổi kiểm thử kế tiếp và muốn tạm ngừng chi phí container **ECS Fargate**:
1. Vào **Amazon ECS Console (`ap-southeast-1`) -> Clusters -> `travelshare-cluster-production` -> Services -> `travelshare-backend-service-production`**.
2. Bấm **Update service** -> chỉnh **Desired tasks = `0`** -> bấm **Update**.

*(Lưu ý: `NAT Gateway` và `ALB` vẫn tính phí theo giờ chừng nào CloudFormation Stack còn tồn tại. Để dừng hoàn toàn mọi chi phí cố định, hãy thực hiện Mục 2.)*

---

## 2. Xóa toàn bộ Tài nguyên sau khi Nghiệm thu (Full Teardown)

Thực hiện đúng theo **5 bước** sau để CloudFormation không bị lỗi khi xóa các tài nguyên có chứa dữ liệu:

### Bước 1 - Làm rỗng (Empty) 3 Amazon S3 Buckets
1. Mở **Amazon S3 Console (`ap-southeast-1`)**.
2. Chọn lần lượt cả 3 bucket của dự án:
   * `<FrontendBucketName>`
   * `<MediaBucketName>`
   * `<RAGKnowledgeBucketName>`
3. Với mỗi bucket, bấm **Empty**, nhập `permanently delete` để xác nhận xóa toàn bộ đối tượng bên trong.

### Bước 2 - Xóa Docker Images trong Amazon ECR
1. Mở **Amazon ECR Console (`ap-southeast-1`) -> Repositories -> `travelshare-backend`**.
2. Chọn tất cả Docker images hiện có -> bấm **Delete**.

### Bước 3 - Xóa Amazon Bedrock Knowledge Base & Vector Store
1. Mở **Amazon Bedrock Console (`ap-southeast-1`) -> Build -> Knowledge bases**.
2. Chọn `travelshare-vn-guides-kb` -> bấm **Delete** để giải phóng Knowledge Base và Amazon S3 Vectors liên kết.

### Bước 4 - Xóa CloudFormation Stack chính (`ap-southeast-1`)
1. Mở **AWS CloudFormation Console (`ap-southeast-1`)**.
2. Chọn stack **`travelshare-infra-production`** -> bấm **Delete** -> xác nhận **Delete stack**.
3. Chờ 5 - 10 phút đến khi trạng thái chuyển sang **`DELETE_COMPLETE`** (VPC, NAT Gateway, ALB, ECS Cluster, Lambda, SQS FIFO/DLQ, API Gateway, CloudFront Distribution, Secrets Manager, CloudWatch Alarms và SNS Topic sẽ được gỡ bỏ sạch sẽ).

### Bước 5 - Dọn dẹp Chứng chỉ SSL & Tên miền
1. Chuyển Region sang **`us-east-1` (N. Virginia)** -> mở **AWS Certificate Manager (ACM)** -> chọn chứng chỉ SSL đã tạo -> bấm **Delete**.
2. Nếu có tạo **Route 53 Hosted Zone**, mở **Route 53 -> Hosted zones** -> xóa các bản ghi tùy chỉnh và bấm **Delete zone** (tránh phí `$0.50/tháng`).
3. Nếu dùng **ClouDNS Free Zone**, đăng nhập `cloudns.net` xóa các bản ghi CNAME/TXT hoặc xóa Free Zone không còn dùng.
