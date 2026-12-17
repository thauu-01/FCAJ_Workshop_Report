---
title: "Kiến trúc chi tiết & Luồng dữ liệu"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.1.1. </b> "
---

## 1. Sơ đồ Kiến trúc Chi tiết (Architecture Diagram)

Kiến trúc triển khai thực tế của **TravelShare** đặt hạ tầng chính tại **ap-southeast-1 (Singapore)**, kết hợp chứng chỉ SSL trên **ACM (us-east-1)** và mạng phân phối nội dung toàn cầu **Amazon CloudFront**:

![TravelShare AWS Deployment Architecture](images/travelshare_architecture.png)

---

## 2. Phân tích Luồng Dữ liệu (End-to-End Data Flows)

### Luồng 1 - Truy cập Web SPA & Backend API (Module 1 - Luồng 1, 2, 3, 7)
1. **(1)** Người dùng phân giải tên miền HTTPS (`https://travelshare-vn.cloud-ip.cc` qua **ClouDNS External DNS** hoặc **Route 53**) gắn chứng chỉ SSL từ **AWS Certificate Manager (us-east-1)**.
2. **(2)** **Amazon CloudFront** chấm dứt kết nối HTTPS (TLS 1.2) và phân phối nội dung tĩnh/media qua **Origin Access Control (OAC)**:
   * Đường dẫn tĩnh `/*` -> **S3 Frontend Bucket** (React SPA, private).
   * Đường dẫn media `/uploads/*`, `/processed/*` -> **S3 Media Vault Bucket** (private).
3. **(3)** Lưu lượng API (`/api/*`) đi từ CloudFront qua **Internet Gateway** (HTTP :80) tới **Application Load Balancer (ALB)** bắc ngang 2 AZ (`ALB SG`) và chuyển tiếp vào **ECS Fargate Tasks** tại Private Subnets (`Backend SG :5000`, `DesiredCount = 1`, rolling 100%-200%).
4. **(7)** Khi khởi động, container kéo image từ **Amazon ECR**, nạp bí mật (`MONGODB_URI`, `JWT_SECRET`, `VNPAY_HASH_SECRET`) từ **AWS Secrets Manager** vào RAM và kết nối **MongoDB Atlas (M0)** qua **Single NAT Gateway (AZ-a) -> Internet Gateway** (TLS :27017).

### Luồng 2 - Pipeline Xử lý Ảnh & Kiểm duyệt Hướng sự kiện (Module 2 - Luồng 4, 5, 6)
1. **(4) & (6)** Khi đăng bài viết có ảnh, trình duyệt xin **S3 Presigned PUT URL** (`POST /api/upload/presign`, hết hạn 5 phút) rồi tải ảnh trực tiếp lên `s3://<MediaBucket>/uploads/` mà không đi qua server Node.js. *(ECS Backend truy cập cả `S3 media-vault` lẫn `S3 rag-knowledge` nội bộ qua **S3 Gateway Endpoint** đặt trên biên VPC để không tốn phí NAT data).*
2. **(5)** S3 Event Notification tự động kích hoạt **AWS Lambda (`travelshare-image-processor-production`)**:
   * Dùng thư viện **Sharp** nén và sinh 3 ảnh WebP (`processed/150w`, `processed/600w`, `processed/1200w`).
   * Gọi **Amazon Rekognition** (`DetectModerationLabels` kiểm duyệt nội dung nhạy cảm; `DetectLabels` trích xuất nhãn cảnh vật).
   * Dùng **Amazon Translate** dịch nhãn sang tiếng Việt, tự động gắn `tags` và `category_id` vào bản ghi bài viết trên **MongoDB Atlas**.

### Luồng 3 - S3 Direct RAG, Visual Trip Planner, Lộ trình Bản đồ & Comprehend Review AI (Module 3, 4, 6 - Luồng 7)
1. **Tra cứu Cẩm nang (Direct S3 RAG):** ECS Backend đọc trực tiếp 12 bộ cẩm nang du lịch Việt Nam (`s3://<RAGKnowledgeBucket>/travel-guides/*.md`) qua **S3 Gateway Endpoint** (miễn phí, không qua NAT) và cache tại bộ nhớ ứng dụng để trả về giá vé, giờ mở cửa và đặc sản kèm trích dẫn.
2. **Nhận diện ảnh địa danh & Lập lịch trình (Visual Trip Planner):** Từ Private Subnets qua **Single NAT Gateway (7)**, ECS Backend gọi **Amazon Rekognition** (`DetectLabels` + `DetectText`, chấm điểm có trọng số cho 12 điểm đến trọng điểm Việt Nam), kết hợp dữ liệu từ S3 RAG, MongoDB Atlas và **Amazon Location Service Routes v2** để tạo hành trình thực tế tối ưu (thay thế hoàn toàn Amazon Bedrock để tránh giới hạn quota 429).
3. **Tối ưu Lộ trình Bản đồ:** Khi xem bản đồ hoặc bấm tối ưu lộ trình, Backend gọi **Amazon Location Service Routes v2** (`CalculateRouteMatrix`) trả về ma trận khoảng cách thực tế để Leaflet vẽ tuyến đường bám theo đường phố.
4. **Phân tích Đánh giá AI (Review Insights):** Dưới mỗi bài viết, nút *"Phân tích Đánh giá bằng AI"* dịch bình luận tiếng Việt sang tiếng Anh bằng **Amazon Translate**, gọi **Amazon Comprehend** (`DetectSentiment` + `DetectKeyPhrases`) phân tích cảm xúc, tỷ lệ hài lòng và cụm từ khóa nổi bật, sau đó dịch ngược sang tiếng Việt qua **Amazon Translate** (kèm tùy chọn xem bản tiếng Anh trực tiếp).

### Luồng 4 - Thanh toán VNPay Bất đồng bộ, Email SES & Giám sát (Module 5 & Giám sát - Luồng 7, 8, 9)
1. **(8)** Máy chủ VNPay gửi IPN tới **API Gateway (HTTP API)** (hoặc ECS xác thực `/payment/vnpay-return`) rồi đẩy vào **Amazon SQS FIFO** với `MessageDeduplicationId = txnRef` để đảm bảo xử lý lũy đẳng (idempotent).
2. **AWS Lambda (`travelshare-payment-worker-production`)** tiêu thụ tin nhắn, xác thực chữ ký HMAC (chủ động bỏ qua các IPN rác/sai chữ ký không đẩy DLQ), cộng +5 lượt AI VIP vào **MongoDB Atlas** và gọi **Amazon SES** gửi hóa đơn điện tử *(song song với luồng **(7)** ECS gọi **Amazon SES** gửi OTP 6 số cho Đăng ký & Quên mật khẩu)*.
3. **(9)** Nếu xảy ra lỗi hệ thống quá 3 lần (maxReceiveCount = 3), tin nhắn được chuyển vào **SQS Dead-Letter Queue (DLQ)**. Toàn bộ logs/metrics từ VPC và các pipeline đổ về **Amazon CloudWatch**; 3 Alarm (vnpay-dlq-not-empty, moderation-flagged-high, bedrock-high-latency - giám sát độ trễ AI) sẽ gửi cảnh báo qua **Amazon SNS** tới email quản trị viên.
