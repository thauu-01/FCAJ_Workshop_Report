---
title: "Tổng quan & Kiến trúc chi tiết"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## 1. Tổng quan Workshop

Workshop này hướng dẫn từng bước triển khai **TravelShare** từ mã nguồn cục bộ (**Node.js/Express**, **React 19 SPA**, **MongoDB Atlas**) lên kiến trúc đám mây AWS đạt chuẩn **Well-Architected Framework**.

* **Phương pháp phát triển Local-First ("Code Once, Switch Anywhere"):** Toàn bộ SDK AWS ở backend (`backend/src/aws/`) đều được bọc lớp kiểm tra biến môi trường (`USE_AWS_MOCK`). Khi chạy cục bộ không cần AWS thật, hệ thống tự trả mock đúng cấu trúc để chạy `42/42` test cases; khi triển khai lên AWS (`USE_AWS_MOCK=false`), ứng dụng tự động sử dụng AWS SDK thật qua **IAM Task Role (STS)** mà không sửa code nghiệp vụ.
* **Nguyên tắc phối hợp Hybrid IaC + AWS Console (tránh CloudFormation Drift):**
  * **CloudFormation (`.yml`)** chịu trách nhiệm dựng hạ tầng lõi: VPC, Subnets, IGW, NAT Gateway, S3 Gateway Endpoint, Security Groups, IAM Roles, ALB, ECS Cluster/Service, 3 S3 Buckets, CloudFront OAC, SQS FIFO/DLQ, API Gateway, SNS và 3 CloudWatch Alarms.
  * **AWS Management Console / CLI** dùng cho các cấu hình động hoặc cần tương tác trực quan: điền giá trị **Secrets Manager**, xác nhận **SNS**, xác minh **SES DKIM / Production Access**, bật **Bedrock Model Access + Knowledge Base (S3 Vectors)**, upload ZIP Lambda và sync build Frontend lên S3.

---

## 2. Sơ đồ Kiến trúc Chi tiết (Architecture Diagram)

![TravelShare AWS Deployment Architecture](images/travelshare_architecture.png)

---

## 3. Phân tích Luồng Dữ liệu (End-to-End Data Flows)

### Luồng 1 - Truy cập Web SPA & Backend API (HTTPS)
1. Người dùng truy cập tên miền HTTPS (`https://www.travelshare-vn.cloud-ip.cc` hoặc domain Route 53) được cấp chứng chỉ SSL từ **AWS Certificate Manager (`us-east-1`)**.
2. **Amazon CloudFront** định tuyến:
   * Đường dẫn tĩnh `/*` -> **S3 Frontend Bucket** (private, truy cập độc quyền qua **Origin Access Control - OAC**).
   * Đường dẫn media `/uploads/*`, `/processed/*` -> **S3 Media Vault Bucket** (OAC).
   * Đường dẫn API `/api/*` -> **Application Load Balancer (ALB)** tại Public Subnets -> **ECS Fargate Tasks** tại Private Subnets (2 AZ).
3. Container Backend nạp bí mật (`MONGODB_URI`, `JWT_SECRET`, `VNPAY_HASH_SECRET`) từ **AWS Secrets Manager** vào RAM khi khởi động và truy vấn **MongoDB Atlas (M0)** qua **NAT Gateway** (TLS `:27017`).

### Luồng 2 - Pipeline Xử lý Ảnh & Kiểm duyệt Hướng sự kiện (Module 1)
1. Khi đăng bài viết có ảnh, trình duyệt gọi `POST /api/upload/presign` để nhận **S3 Presigned PUT URL** (hết hạn 5 phút), sau đó `PUT` ảnh trực tiếp từ trình duyệt lên `s3://<MediaBucket>/uploads/` mà không đi qua server Node.js.
2. S3 Event Notification tự động kích hoạt **AWS Lambda (`travelshare-image-processor-production`)**:
   * Dùng thư viện **Sharp** nén và sinh 3 ảnh WebP (`processed/150w`, `processed/600w`, `processed/1200w`).
   * Gọi **Amazon Rekognition** (`DetectModerationLabels` kiểm duyệt nội dung nhạy cảm; `DetectLabels` trích xuất nhãn cảnh vật).
   * Dùng **Amazon Translate** dịch nhãn sang tiếng Việt, tự động gắn `tags` và `category_id` vào bản ghi bài viết trên MongoDB Atlas.

### Luồng 3 - Lập Lịch trình Đa phương tiện, RAG & Lộ trình Bản đồ (Module 2, 3, 5)
1. Backend gọi **Bedrock Knowledge Base** (`RetrieveAndGenerate` trên **Amazon S3 Vectors**) truy xuất dữ liệu thực tế từ 12 bộ cẩm nang du lịch Việt Nam (giá vé, giờ mở cửa, đặc sản).
2. Dữ liệu RAG được nhúng vào prompt gọi **Amazon Bedrock (`global.anthropic.claude-haiku-4-5-20251001-v1:0`)** hỗ trợ cả văn bản lẫn ảnh chụp địa danh (Vision), kèm chuỗi fallback sang Gemini/Groq nếu cần.
3. Khi xem bản đồ hoặc bấm tối ưu lộ trình, Backend gọi **Amazon Location Service Routes v2** (`CalculateRouteMatrix`) trả về ma trận khoảng cách thực tế để Leaflet vẽ tuyến đường bám theo đường phố.
4. Dưới mỗi bài viết, nút *"Phân tích Đánh giá bằng AI"* gọi Bedrock phân tích bình luận tiếng Việt thành JSON (tỷ lệ hài lòng, Pros/Cons, tóm tắt) và hỗ trợ dịch sang tiếng Anh bằng **Amazon Translate**.

### Luồng 4 - Thanh toán VNPay Bất đồng bộ, Email SES & Giám sát (Module 4 & Luồng 9)
1. Giao dịch VNPay đi qua **API Gateway (HTTP API)** (hoặc xác thực `/vnpay-return` từ ECS) rồi đẩy vào **Amazon SQS FIFO** với `MessageDeduplicationId = txnRef` để đảm bảo xử lý lũy đẳng (idempotent).
2. **AWS Lambda (`travelshare-payment-worker-production`)** tiêu thụ tin nhắn, cộng `+5` lượt AI VIP vào MongoDB Atlas và gọi **Amazon SES** gửi hóa đơn điện tử (cũng như gửi OTP 6 số cho Đăng ký & Quên mật khẩu).
3. Nếu xử lý lỗi quá 3 lần (`maxReceiveCount = 3`), tin nhắn được chuyển vào **SQS Dead-Letter Queue (DLQ)**. Toàn bộ logs/metrics đẩy về **Amazon CloudWatch**; 3 Alarm (`vnpay-dlq-not-empty`, `moderation-flagged-high`, `bedrock-high-latency`) sẽ gửi cảnh báo qua **Amazon SNS** tới email quản trị viên.
