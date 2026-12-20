# TravelShare on AWS - Bản Tóm tắt Kỹ thuật (Proposal & Workshop Summary)

> Dự án: TravelShare - Nền tảng Mạng xã hội Du lịch & Trợ lý Lập Lịch trình Thông minh trên AWS  
> Sinh viên thực hiện: Nguyễn Trung Hậu (MSSV: 23110212 - Trường ĐH Công nghệ Kỹ thuật TP.HCM - HCMUTE)  
> Chương trình: AWS First Cloud AI Journey (FCAJ) Workforce Bootcamp 2026  
> Region triển khai chính: ap-southeast-1 (Asia Pacific - Singapore) kết hợp us-east-1 (ACM SSL cho CloudFront) và Global Edge (CloudFront / DNS)  
> Công nghệ nền tảng: Node.js 20 / Express, React 19 (Vite SPA), MongoDB Atlas (M0), Docker, AWS CloudFormation & AWS SDK v3

---

## 1. Problem Statement

TravelShare là ứng dụng mạng xã hội du lịch kết hợp lập lịch trình thông minh bằng AI và nạp lượt VIP trực tuyến qua cổng thanh toán VNPay. Ở phiên bản nguyên khối (monolith) ban đầu, hệ thống tồn tại 5 nhóm vấn đề kỹ thuật và vận hành cốt lõi cần giải quyết khi đưa lên môi trường Production:

1. Nghẽn cổ chai xử lý media & thiếu kiểm duyệt nội dung:
   - Luồng tải ảnh đi trực tiếp qua server Node.js tiêu tốn băng thông và RAM, dễ gây timeout khi nhiều người dùng tải ảnh dung lượng lớn đồng thời.
   - Lưu trữ phụ thuộc dịch vụ bên thứ ba (Cloudinary), người dùng phải tự nhập thẻ (tag) và chọn danh mục thủ công, đồng thời chưa có cơ chế tự động phát hiện và chặn ảnh nhạy cảm/vi phạm trước khi hiển thị.
2. AI lập lịch trình dễ sai lệch thực tế (Hallucination), thiếu đa phương tiện & giới hạn quota:
   - Gọi mô hình AI thuần văn bản không có dữ liệu tham chiếu khiến lịch trình gợi ý dễ sai giá vé, sai giờ mở cửa hoặc gợi ý địa điểm không có thật; chưa hỗ trợ nhận diện địa danh từ ảnh chụp thực tế.
   - Trên tài khoản AWS mới/gói sinh viên, gọi Amazon Bedrock thường gặp giới hạn hạn mức token theo ngày (Error 429: Too many tokens per day), đòi hỏi kiến trúc AI bản địa AWS ổn định và tiết kiệm hơn.
3. Bản đồ chỉ hiển thị tĩnh, chưa tối ưu lộ trình di chuyển:
   - Bản đồ Leaflet hiện tại chỉ gắn ghim (marker) cố định, chưa tính được ma trận khoảng cách (Route Matrix), thời gian di chuyển theo mạng lưới đường phố thực tế ở Việt Nam hay sắp xếp thứ tự ghé thăm tối ưu.
4. Rủi ro thất thoát giao dịch thanh toán & giới hạn gửi email:
   - Webhook VNPay IPN gọi đồng bộ trực tiếp vào backend Node.js; nếu backend đang restart hoặc cơ sở dữ liệu quá tải, giao dịch có nguy cơ bị rớt dẫn đến khách hàng bị trừ tiền nhưng không được cộng lượt AI.
   - Gửi mã OTP đăng ký/quên mật khẩu qua Gmail SMTP cá nhân dễ bị giới hạn quota hoặc rơi vào hộp thư rác.
5. Hạn chế về phân tầng bảo mật mạng, quản lý bí mật & giám sát:
   - Chưa tách biệt tầng mạng Public/Private, quản lý khóa bí mật qua file .env tĩnh tiềm ẩn nguy cơ rò rỉ thông tin nhạy cảm (MONGODB_URI, JWT_SECRET, VNPAY_HASH_SECRET).
   - Người dùng gặp khó khăn khi đọc nhiều bình luận dài trên mỗi bài viết để tổng hợp ưu/nhược điểm, và hệ thống thiếu cơ chế giám sát/cảnh báo tập trung khi có sự cố.

---

## 2. Proposed Solution

Giải pháp hiện đại hóa toàn diện TravelShare lên hệ sinh thái AWS Cloud theo mô hình Hybrid Infrastructure as Code (AWS CloudFormation + AWS Management Console/CLI) kết hợp phương pháp phát triển Local-First ("Code Once, Switch Anywhere").

### 2.1. Phân tầng kiến trúc tổng thể trên AWS
- Tầng Edge, DNS & CDN (Global + us-east-1): Phân giải tên miền HTTPS (www.travelshare-vn.cloud-ip.cc qua ClouDNS External DNS hoặc Amazon Route 53) gắn chứng chỉ SSL/TLS từ AWS Certificate Manager (ACM) tại us-east-1. Amazon CloudFront chấm dứt TLS 1.2 tại Edge, phân phối React SPA (S3 Frontend) và ảnh media (S3 Media Vault) qua Origin Access Control (OAC), đồng thời định tuyến `/api/*` qua HTTP :80 tới Application Load Balancer (ALB).
- Tầng Mạng & Compute (ap-southeast-1, VPC 10.0.0.0/16 - 2 AZs): Tách biệt Public Subnets (10.0.1.0/24 ở AZ-a, 10.0.2.0/24 ở AZ-b chứa ALB bắc ngang 2 AZ, Internet Gateway và Single NAT Gateway đặt tại AZ-a) với Private Subnets (10.0.11.0/24, 10.0.12.0/24 chứa ECS Fargate Tasks cấu hình 0.25 vCPU / 512 MB RAM, port 5000, DesiredCount = 1 ở AZ-a và dự phòng failover sang AZ-b). S3 Gateway Endpoint đặt trên biên VPC giúp toàn bộ lưu lượng ECS tới S3 đi nội bộ AWS miễn phí ($0 NAT data).
- Tầng Xử lý Hướng sự kiện, AI bản địa AWS & Giám sát: Tách riêng luồng xử lý ảnh bất đồng bộ (S3 Event -> Lambda Sharp -> Rekognition + Translate), luồng AI & bản đồ thuần AWS (`AI_PROVIDER=aws-native`: S3 Direct RAG + Rekognition Vision + Location Routes v2 + Comprehend/Translate), luồng thanh toán bất đồng bộ (API Gateway HTTP API -> SQS FIFO + DLQ -> Lambda Payment Worker -> Amazon SES) và tầng quan sát (CloudWatch Logs/Metrics/3 Alarms -> Amazon SNS).

### 2.2. Thiết kế theo 6 Module tích hợp AWS

| Module | Dịch vụ AWS sử dụng | Chức năng & Cơ chế kỹ thuật |
| :--- | :--- | :--- |
| Module 1 - Hạ tầng Lõi, Compute, Custom Domain & Giám sát | VPC (2 AZ), IGW, Single NAT Gateway, S3 Gateway Endpoint, ALB, ECS Fargate, ECR, Secrets Manager, IAM Roles (STS), ClouDNS/Route 53 + ACM (us-east-1), CloudFront (OAC) + S3 Frontend, CloudWatch, SNS | Phân phối React SPA và proxy `/api/*` qua CloudFront -> ALB -> ECS Fargate trong Private Subnets (không gắn Public IP). Nạp secret vào RAM từ Secrets Manager khi boot, kết nối S3 qua S3 Gateway Endpoint miễn phí và MongoDB Atlas M0 qua Single NAT Gateway (TLS :27017). Giám sát bằng CloudWatch Logs/Metrics và 3 Alarm gửi email qua SNS. |
| Module 2 - Media Pipeline hướng sự kiện | Amazon S3 (Media Vault Private Bucket), AWS Lambda (imageProcessor), Amazon Rekognition, Amazon Translate, Amazon CloudFront (OAC) | Trình duyệt xin S3 Presigned PUT URL (`POST /api/upload/presign`, hết hạn 300s) tải ảnh thẳng lên S3 uploads/. S3 Event kích hoạt Lambda dùng Sharp sinh 3 ảnh WebP (150w, 600w, 1200w) vào processed/, gọi Rekognition (DetectModerationLabels + DetectLabels), ánh xạ từ điển kết hợp Translate (en -> vi), tự động ghi tags (nếu chưa có) và category_id vào MongoDB Atlas. |
| Module 3 - AI Đa phương tiện & S3 Direct RAG | Amazon S3 (RAGKnowledgeBucket / travel-guides/), Amazon Rekognition (DetectLabels + DetectText), Amazon Location Service | Đọc trực tiếp 12 bộ cẩm nang du lịch Việt Nam (`aws/rag-data/*.md`) từ S3 qua S3 Gateway Endpoint và cache 10 phút trong RAM (`provider: amazon-s3-rag`, không tốn phí Vector DB). Tải ảnh địa danh gọi Rekognition DetectLabels + DetectText chấm điểm có trọng số cho 12 điểm đến kết hợp dữ liệu MongoDB để lập lịch trình thực tế. |
| Module 4 - Tối ưu lộ trình bản đồ | Amazon Location Service Routes API v2 (`@aws-sdk/client-geo-routes`) | Gọi CalculateRouteMatrix và CalculateRoutes (hỗ trợ Car, Scooter, Pedestrian, tối đa 25 điểm dừng) tính khoảng cách/thời gian di chuyển thực tế, tối ưu thứ tự ghé thăm và vẽ tuyến đường bám theo đường phố thật (Polyline + turn-by-turn) trên bản đồ Leaflet. |
| Module 5 - Thanh toán bất đồng bộ & Email giao dịch | Amazon API Gateway (HTTP API), Amazon SQS FIFO, SQS Dead-Letter Queue (maxReceiveCount = 3), AWS Lambda (paymentWorker), Amazon SES | Đệm sự kiện VNPay IPN vào SQS FIFO dùng txnRef làm MessageDeduplicationId để đảm bảo xử lý lũy đẳng (idempotent). Lambda Payment Worker xác thực chữ ký HMAC-SHA512 (chủ động bỏ qua IPN sai chữ ký không đẩy DLQ), cộng +5 lượt AI VIP vào MongoDB Atlas và gọi Amazon SES (Easy DKIM RSA_2048_BIT, SPF, DMARC) gửi hóa đơn điện tử cùng OTP 6 số. |
| Module 6 - Phân tích đánh giá AI & Dịch thuật | Amazon Comprehend (DetectSentiment, DetectKeyPhrases), Amazon Translate | Dưới mỗi bài viết có nút bấm theo yêu cầu ("Phân tích Đánh giá bằng AI"), gom tối đa 25 bình luận (cắt an toàn <= 4.500 bytes UTF-8 để tránh vượt ngưỡng 5.000 bytes của Comprehend), dịch vi -> en qua Translate, gọi Comprehend kết hợp hiệu chỉnh ngữ cảnh du lịch tiếng Việt, rồi dịch ngược en -> vi (hỗ trợ chuyển đổi xem bản tiếng Anh trực tiếp). |

### 2.3. Nguyên tắc Local-First ("Code Once, Switch Anywhere")
Toàn bộ dịch vụ AWS SDK ở backend được đóng gói trong `backend/src/aws/` với hàm kiểm tra môi trường `isAWSEnabled()` (`USE_AWS_MOCK` + phát hiện `AWS_REGION` cùng IAM/ECS Task Role):
- Khi chạy cục bộ (`USE_AWS_MOCK=true`): Tự động trả dữ liệu mock chuẩn cấu trúc JSON để phát triển và chạy toàn bộ bộ kiểm thử tự động (unit/integration tests) mà không phát sinh chi phí AWS.
- Khi triển khai lên AWS thật (`USE_AWS_MOCK=false` + ECS Task Role STS): Tự động kích hoạt toàn bộ AWS SDK thật mà không cần sửa mã nguồn nghiệp vụ.

---

## 3. End-to-End Workflow

### 3.1. Luồng vận hành dữ liệu (Runtime Data Flows - 9 Luồng chính)

1. Luồng 1, 2, 3, 7 - Truy cập Web SPA & Backend API (HTTPS):
   - (1) Người dùng phân giải tên miền `https://www.travelshare-vn.cloud-ip.cc` qua ClouDNS / Route 53, gắn chứng chỉ SSL từ ACM (us-east-1).
   - (2) Amazon CloudFront chấm dứt HTTPS và định tuyến qua OAC: đường dẫn tĩnh `/*` vào S3 Frontend Bucket (React SPA, private); đường dẫn ảnh `/uploads/*`, `/processed/*` vào S3 Media Vault Bucket (private).
   - (3) Lưu lượng API (`/api/*`) đi từ CloudFront qua Internet Gateway (HTTP :80) tới ALB (Public Subnets, 2 AZ) và chuyển tiếp vào ECS Fargate Tasks tại Private Subnets (port 5000).
   - (7) Khi khởi động, ECS Agent kéo image từ Amazon ECR và nạp bí mật từ AWS Secrets Manager vào RAM (`ecsTaskExecutionRole`); ứng dụng kết nối MongoDB Atlas M0 qua Single NAT Gateway (AZ-a) -> Internet Gateway (TLS :27017).
2. Luồng 4, 5, 6 - Tải ảnh trực tiếp & kiểm duyệt hướng sự kiện:
   - (4) & (6) Khi đăng bài viết có ảnh, trình duyệt gọi `POST /api/upload/presign` nhận Presigned PUT URL (hết hạn 5 phút) và tải ảnh thẳng lên `s3://<MediaBucket>/uploads/`. (ECS Backend truy cập S3 nội bộ qua S3 Gateway Endpoint để không tốn phí NAT data).
   - (5) S3 Event Notification tự động kích hoạt Lambda `travelshare-image-processor-production` -> dùng Sharp tạo 3 phiên bản WebP (`processed/150w`, `600w`, `1200w`) -> gọi Amazon Rekognition (`DetectModerationLabels` + `DetectLabels`) -> dịch nhãn sang tiếng Việt qua Amazon Translate -> ghi tags tiếng Việt (nếu bài viết chưa có tags) và metadata vào MongoDB Atlas.
3. Luồng 7 - S3 Direct RAG, Visual Trip Planner, Tối ưu bản đồ & Phân tích đánh giá:
   - Tra cứu cẩm nang: ECS đọc trực tiếp 12 file Markdown trong `s3://<RAGKnowledgeBucket>/travel-guides/` qua S3 Gateway Endpoint và cache 10 phút trong RAM.
   - Lập lịch trình từ ảnh: ECS gọi Amazon Rekognition (`DetectLabels` + `DetectText`) qua NAT Gateway để nhận diện địa danh, kết hợp S3 RAG + dữ liệu MongoDB + Amazon Location Routes v2 tạo hành trình và trừ lượt AI VIP.
   - Bản đồ khám phá: Frontend gọi `/api/ai/route-matrix` và `/api/ai/routes` -> Backend gọi Amazon Location Routes v2 (`CalculateRouteMatrix`, `CalculateRoutes`) trả ma trận khoảng cách và hình học tuyến đường thực tế cho Leaflet.
   - Phân tích bình luận: Nút "Phân tích Đánh giá bằng AI" dưới mỗi bài viết gọi Amazon Translate (`vi -> en`) -> Amazon Comprehend (`DetectSentiment` + `DetectKeyPhrases`) -> Amazon Translate (`en -> vi`) trả JSON cảm xúc, tỷ lệ hài lòng và ưu/nhược điểm.
4. Luồng 7, 8, 9 - Thanh toán VNPay bất đồng bộ, Email SES & Cảnh báo:
   - (8) Máy chủ VNPay gọi IPN tới API Gateway HTTP API (`POST /payment/vnpay-ipn`) hoặc ECS xác thực `/payment/vnpay-return` rồi đẩy tin nhắn vào Amazon SQS FIFO (`MessageDeduplicationId = txnRef`).
   - Lambda `travelshare-payment-worker-production` tiêu thụ tin nhắn từ SQS FIFO -> kiểm tra chữ ký HMAC-SHA512 (chủ động bỏ qua IPN giả/sai chữ ký, không đẩy DLQ) -> cộng +5 lượt AI VIP vào MongoDB Atlas (idempotent) -> gọi Amazon SES gửi hóa đơn điện tử. Song song đó, ECS gọi Amazon SES gửi mã OTP 6 số cho Đăng ký và Quên mật khẩu.
   - (9) Nếu xử lý gặp lỗi hệ thống vượt quá 3 lần thử (`maxReceiveCount = 3`), tin nhắn chuyển sang SQS Dead-Letter Queue (DLQ). Toàn bộ logs và metrics đổ về Amazon CloudWatch; 3 CloudWatch Alarms (`vnpay-dlq-not-empty`, `moderation-flagged-high`, `bedrock-high-latency`) kích hoạt Amazon SNS gửi email cảnh báo tới quản trị viên.

### 3.2. Quy trình triển khai Workshop thực tế (Hybrid IaC + Console)

```mermaid
flowchart TD
    S1["1. Chuẩn bị Docker, Node.js 20+, AWS CLI v2 & MongoDB Atlas"] --> S2["2. DNS & SSL (us-east-1): ClouDNS Free Zone / Route 53 + ACM"]
    S2 --> S3["3. CloudFormation Console (ap-southeast-1): Deploy travelshare-phase1-base-infra.yml (DesiredCount=0)"]
    S3 --> S4["4. Console: Điền Secrets Manager, Confirm SNS Email & Verify Amazon SES (DKIM/SPF/DMARC)"]
    S4 --> S5["5. Console: Upload 12 file RAG lên S3 & Cấp quyền IAM Comprehend / Rekognition / Translate"]
    S5 --> S6["6. Đóng gói 2 Lambda qua Docker Amazon Linux & Upload ZIP (Handler: handler.handler)"]
    S6 --> S7["7. Build/Push ECR, Cập nhật ECS Task Revision (DesiredCount=1), Build & Sync Frontend S3 + CloudFront Invalidation"]
    S7 --> S8["8. Kiểm thử E2E 6 Module, Giám sát CloudWatch Alarms & Dọn dẹp tài nguyên sau Demo"]
```

---

## 4. AWS Service Responsibilities

Bảng dưới đây phân tách rõ trách nhiệm kỹ thuật, phạm vi mạng/region và vai trò kiến trúc của từng dịch vụ AWS được triển khai thực tế trong dự án TravelShare:

| Nhóm dịch vụ | Dịch vụ AWS | Region / Phạm vi | Trách nhiệm cụ thể trong hệ thống TravelShare |
| :--- | :--- | :--- | :--- |
| Edge, DNS & Bảo mật truyền tải | Amazon CloudFront (+ OAC) | Global Edge | Chấm dứt HTTPS (TLS 1.2), cache và phân phối React SPA (`/*`) cùng ảnh media (`/uploads/*`, `/processed/*`) từ S3 Private Buckets qua OAC; định tuyến `/api/*` về ALB; xử lý SPA Custom Error Response (403/404 -> 200 `/index.html`). |
| Edge, DNS & Bảo mật truyền tải | AWS Certificate Manager (ACM) | us-east-1 | Cấp và tự động gia hạn chứng chỉ SSL/TLS công khai miễn phí (Amazon RSA 2048) gắn cho CloudFront Distribution (bắt buộc tạo ở us-east-1). |
| Edge, DNS & Bảo mật truyền tải | Amazon Route 53 / ClouDNS | Global DNS | Phân giải tên miền tùy chỉnh (`www.travelshare-vn.cloud-ip.cc`), lưu các bản ghi CNAME xác thực ACM, bản ghi trỏ CloudFront và các bản ghi Easy DKIM / SPF / DMARC cho Amazon SES. |
| Mạng (Networking) | Amazon VPC (Subnets, IGW, Single NAT GW, S3 Gateway Endpoint) | ap-southeast-1 | Tạo mạng cô lập `10.0.0.0/16` trên 2 AZ: Public Subnets cho ALB & Single NAT Gateway (AZ-a), Private Subnets cho ECS Fargate; S3 Gateway Endpoint định tuyến ECS <-> S3 nội bộ miễn phí ($0 NAT data). |
| Cân bằng tải & Compute | Application Load Balancer (ALB) | ap-southeast-1 (2 AZ) | Tiếp nhận lưu lượng `/api/*` từ CloudFront trên cổng HTTP :80, kiểm tra sức khỏe định kỳ `GET /api/health` và phân phối tải vào ECS Fargate Tasks ở Private Subnets qua Security Group cổng :5000. |
| Cân bằng tải & Compute | Amazon ECS on AWS Fargate | ap-southeast-1 (Private Subnets) | Chạy container Backend Node.js/Express không cần quản trị EC2 (0.25 vCPU, 512 MB RAM, DesiredCount = 1, rolling deployment 100%-200% qua 2 AZ, không gắn Public IP). |
| Cân bằng tải & Compute | Amazon ECR | ap-southeast-1 | Lưu trữ Docker image riêng tư của Backend (`travelshare-backend`) để ECS Fargate kéo về mỗi lần khởi chạy hoặc cập nhật phiên bản mới. |
| Lưu trữ (Storage) | Amazon S3 (3 Private Buckets) | ap-southeast-1 | Bật Block Public Access 100% cho cả 3 bucket: (1) FrontendBucket lưu React build tĩnh; (2) MediaVaultBucket nhận ảnh Presigned PUT (`uploads/`) và ảnh WebP đa kích thước (`processed/150w|600w|1200w`); (3) RAGKnowledgeBucket lưu 12 bộ cẩm nang Markdown (`travel-guides/*.md`). |
| Điện toán Serverless & Hàng đợi | AWS Lambda (2 Functions) | ap-southeast-1 | (1) `imageProcessor` (`aws/lambda/imageProcessor`): nhận S3 Event, nén WebP bằng Sharp, gọi Rekognition + Translate và cập nhật tags vào MongoDB; (2) `paymentWorker` (`aws/lambda/paymentWorker`): tiêu thụ SQS FIFO, xác thực HMAC-SHA512, cộng +5 lượt AI và gửi hóa đơn qua SES. |
| Điện toán Serverless & Hàng đợi | Amazon API Gateway (HTTP API) | ap-southeast-1 | Tiếp nhận webhook IPN trực tiếp từ máy chủ VNPay (`POST /payment/vnpay-ipn`) với throttling mặc định và tích hợp đẩy thẳng thông điệp vào SQS FIFO. |
| Điện toán Serverless & Hàng đợi | Amazon SQS FIFO (+ DLQ) | ap-southeast-1 | Đệm giao dịch thanh toán bất đồng bộ giúp tách tải và chống trùng lặp nhờ `MessageDeduplicationId = txnRef`; đẩy các lỗi hệ thống vượt 3 lần retry (`maxReceiveCount = 3`) sang Dead-Letter Queue để xử lý lại. |
| AI, Ngôn ngữ & Bản đồ | Amazon Rekognition | ap-southeast-1 | Thực hiện 3 tác vụ thị giác máy tính: `DetectModerationLabels` (kiểm duyệt ảnh nhạy cảm), `DetectLabels` (tự động gắn tag bài viết & nhận diện cảnh quan) và `DetectText` (đọc chữ trên ảnh cho Visual Trip Planner). |
| AI, Ngôn ngữ & Bản đồ | Amazon Comprehend | ap-southeast-1 | Thực hiện phân tích ngôn ngữ tự nhiên cho bình luận bài viết (`DetectSentiment` đo cảm xúc/tỷ lệ hài lòng và `DetectKeyPhrases` trích xuất cụm từ khóa nổi bật). |
| AI, Ngôn ngữ & Bản đồ | Amazon Translate | ap-southeast-1 | Dịch nhãn Rekognition (`en -> vi`) cho bài viết và chuyển ngữ hai chiều (`vi <-> en`) phục vụ phân tích bình luận tiếng Việt trên Comprehend (vì Comprehend chưa hỗ trợ trực tiếp tiếng Việt). |
| AI, Ngôn ngữ & Bản đồ | Amazon Location Service (Routes v2) | ap-southeast-1 | Tính toán ma trận khoảng cách (`CalculateRouteMatrix`) và tuyến đường bám đường phố thật kèm chỉ dẫn từng chặng (`CalculateRoutes`) cho Car, Scooter, Pedestrian trên bản đồ Leaflet. |
| Email giao dịch | Amazon SES | ap-southeast-1 | Gửi email giao dịch có độ tin cậy cao (đã bật Production Access, Easy DKIM RSA_2048_BIT, SPF, DMARC) gồm mã OTP 6 số (Đăng ký/Quên mật khẩu) từ ECS và hóa đơn điện tử VNPay từ Lambda. |
| Bảo mật & Danh tính | AWS Secrets Manager | ap-southeast-1 | Lưu trữ tập trung và mã hóa tập biến bí mật sản xuất (`travelshare/production/credentials`: `MONGODB_URI`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, `ADMIN_SECRET_KEY`, `VNPAY_TMN_CODE`, `VNPAY_HASH_SECRET`) để nạp vào RAM container khi khởi động. |
| Bảo mật & Danh tính | AWS IAM (Roles & Policies) | Global | Thực thi Least Privilege và Zero Static Keys: tách riêng `ecsTaskExecutionRole` (kéo ảnh ECR, ghi log, đọc Secrets), `ecsTaskRole` (STS gọi S3/Rekognition/Comprehend/Translate/Location/SES/SQS) và 2 Role riêng cho từng hàm Lambda. |
| Giám sát & Cảnh báo | Amazon CloudWatch & Amazon SNS | ap-southeast-1 | CloudWatch thu thập log nhóm ECS/Lambda, custom metrics và vận hành 3 Alarms (`vnpay-dlq-not-empty`, `moderation-flagged-high`, `bedrock-high-latency`); khi có bất thường, Amazon SNS lập tức gửi email cảnh báo tới quản trị viên. |
| Hạ tầng dưới dạng mã (IaC) | AWS CloudFormation | ap-southeast-1 | Khởi tạo và quản lý đồng bộ hạ tầng lõi qua template `aws/cloudformation/travelshare-phase1-base-infra.yml`, hỗ trợ dọn dẹp sạch tài nguyên (Teardown) sau khi nghiệm thu. |
| Cơ sở dữ liệu (Ngoài AWS) | MongoDB Atlas (M0 Free Tier) | Cloud ngoài AWS | Cơ sở dữ liệu chính lưu người dùng, bài viết, địa điểm, bình luận, lịch trình và giao dịch; kết nối từ ECS (qua Single NAT Gateway) và 2 Lambda qua TLS `:27017`. |

---

## 5. Additional (Optional)

### 5.1. Tuân thủ bảo mật (AWS Well-Architected Security Pillar)
- Không lưu khóa tĩnh (Zero Hardcoded Secrets): ECS Fargate sử dụng IAM Task Role (credential tạm thời qua STS) và IAM Task Execution Role tách biệt; toàn bộ chuỗi kết nối DB, JWT secret và VNPay secret được lưu trong AWS Secrets Manager (`travelshare/production/credentials`) và nạp trực tiếp vào RAM khi khởi động container.
- Cô lập mạng (Network Isolation): Toàn bộ Backend chạy trong Private Subnets (2 AZ), Security Group của ECS chỉ nhận lưu lượng cổng 5000 từ Security Group của ALB. Cả 3 S3 Bucket đều bật Block Public Access 100% và chỉ cho phép đọc qua CloudFront Origin Access Control (OAC).
- Quyền tối thiểu (Least Privilege): Tách quyền theo từng vai trò (ECS Task Role, ECS Execution Role, ImageProcessor Lambda Role, PaymentWorker Lambda Role), giới hạn đúng action và phạm vi tài nguyên cần thiết.

### 5.2. Hạn chế hiện tại & Hướng nâng cấp Production
- CloudFront -> ALB hiện dùng HTTP :80: TLS 1.2 hiện chấm dứt tại CloudFront Edge vì ACM không cấp chứng chỉ cho tên miền mặc định `*.elb.amazonaws.com`. Hướng nâng cấp: gắn bản ghi phụ `api-origin.<domain>` cùng chứng chỉ ACM tại `ap-southeast-1` cho ALB Listener `:443` (End-to-End TLS), giới hạn Inbound ALB bằng CloudFront Managed Prefix List, xác thực header `X-Origin-Verify` và bật AWS WAF.
- Kết nối MongoDB Atlas M0 qua Single NAT Gateway: Gói Atlas M0 miễn phí chưa hỗ trợ AWS PrivateLink nên kết nối qua Internet có mã hóa TLS `:27017`; khi lên Atlas M10+, có thể bật AWS PrivateLink để cô lập hoàn toàn lưu lượng CSDL.
- Single NAT Gateway (AZ-a): Chọn 1 NAT Gateway để tiết kiệm ~$43.66/tháng so với chạy 2 NAT Gateway; trong hệ thống Production yêu cầu High Availability tuyệt đối theo từng AZ, cần bố trí mỗi AZ 1 NAT Gateway riêng.

### 5.3. Các lưu ý kỹ thuật & Xử lý sự cố thực tế trong quá trình triển khai
| Vấn đề gặp phải thực tế | Nguyên nhân gốc rễ | Giải pháp đã áp dụng thành công |
| :--- | :--- | :--- |
| Amazon Bedrock lỗi 429: Too many tokens per day | Tài khoản AWS mới / gói sinh viên bị AWS giới hạn quota token theo ngày trên Bedrock. | Chuyển sang tổ hợp AWS bản địa: Amazon Comprehend + Rekognition + Translate + S3 Direct RAG (`AI_PROVIDER=aws-native`), chạy thật 100% và tối ưu chi phí. |
| Stack CloudFormation bị treo lần đầu | ECSService để `DesiredCount=1` khi ECR chưa có image và Secrets chưa điền giá trị thật. | Khởi tạo stack lần đầu với `DesiredCount=0`, đẩy Docker image lên ECR và điền Secrets xong mới nâng lên 1. |
| Lambda imageProcessor lỗi thư viện Sharp | Cài `npm install` trên Windows tạo binary không tương thích môi trường Linux của Lambda; symlink `node_modules/.bin` gây lỗi `Compress-Archive`. | Cài dependencies bằng Docker Amazon Linux (`public.ecr.aws/lambda/nodejs:20 --entrypoint npm`), xóa `node_modules/.bin` trước khi nén ZIP và đặt Handler là `handler.handler`. |
| Giao dịch VNPay treo ở trạng thái "Đang xử lý" | Lambda paymentWorker bật `REQUIRE_VNPAY_SIGNATURE=true` nên từ chối JSON nội bộ do ECS xác thực và đẩy vào SQS FIFO. | Đặt `REQUIRE_VNPAY_SIGNATURE=false` cho payload nội bộ từ ECS; payload từ API Gateway có kèm `vnp_SecureHash` vẫn được kiểm tra HMAC-SHA512 và chủ động loại bỏ nếu sai chữ ký. |
| CloudFront SPA rewrite xung đột API 404 | CloudFront dùng CustomErrorResponses đổi 404 -> 200 `/index.html` khiến lỗi nghiệp vụ API trả 404 bị biến thành HTML. | Quy chuẩn mọi lỗi nghiệp vụ dưới `/api/*` trả mã 400 Bad Request thay vì 404. |
| Lỗi 403 khi mở Frontend trên CloudFront | Upload thủ công lên S3 bị bọc nhầm trong thư mục `dist/` thay vì đưa `index.html` ra ngoài gốc bucket. | Cấu hình `frontend/.env.production` (`VITE_API_URL=/api`), triển khai bằng `aws s3 sync ./frontend/dist s3://<FrontendBucket> --delete` kèm `aws cloudfront create-invalidation --paths "/*"`. |
| Location Routes v2 lỗi tham số ở Singapore | Tham số `Languages` không được hỗ trợ tại `ap-southeast-1`. | Loại bỏ tham số `Languages` trong `backend/src/aws/location.service.js` và kiểm chứng `isMock: false` qua DevTools Network. |
| Email SES từ tên miền miễn phí .cloud-ip.cc | Gmail có thể lọc ngầm email từ tên miền động miễn phí dù đã đủ DKIM/SPF/DMARC. | Gửi đơn Request production access (Transactional), cấu hình đủ Easy DKIM/SPF/DMARC và kiểm thử nhận OTP/hóa đơn bằng Outlook hoặc email sinh viên (`@student.hcmute.edu.vn`). |

### 5.4. Tiêu chí kiểm thử & Dọn dẹp tài nguyên sau Demo
- Kiểm thử xác nhận chạy AWS thật: Kiểm tra `https://www.travelshare-vn.cloud-ip.cc/api/health` trả HTTP 200 OK qua CloudFront; S3 Media Vault sinh đủ 3 thư mục `processed/150w|600w|1200w`; MongoDB Atlas tự cập nhật tags tiếng Việt và `category_id`; DevTools Network trả `isMock: false` cho Location Routes v2 (`route-matrix`, `routes`) và Comprehend (`analyze-reviews`, `provider: amazon-comprehend`); hộp thư nhận đủ OTP 6 số và hóa đơn SES; cả 3 CloudWatch Alarms hoạt động đúng trạng thái OK/ALARM.
- Quy trình dọn dẹp (Cleanup):
  1. Tạm dừng nhanh ngoài giờ demo: đặt `DesiredCount = 0` trên ECS Service để ngừng ngay chi phí Fargate.
  2. Xóa toàn bộ sau nghiệm thu: làm rỗng (Empty) 3 S3 buckets -> xóa images trong ECR -> xóa CloudFormation stack `travelshare-infra-production` tại `ap-southeast-1` (ngừng phí theo giờ của NAT Gateway và ALB) -> xóa chứng chỉ ACM tại `us-east-1` và bản ghi DNS.

---

## 6. Cost

Bảng dự toán chi phí vận hành liên tục 24/7 tại Region Asia Pacific (Singapore) ap-southeast-1 được lập bằng [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=37e3d553ad18fff3f1e8396b9d0c262bb86383e0) (xuất ngày 17/12/2026):

| STT | Dịch vụ AWS | Thông số cấu hình ước tính (Tháng) | Chi phí / tháng (USD) |
| :-: | :--- | :--- | :---: |
| 1 | Amazon VPC (NAT Gateway) | VPC 2 AZ, S3 Gateway Endpoint & 1 Single NAT Gateway hoạt động 1 AZ | $43.66 |
| 2 | Elastic Load Balancing (ALB) | 1 Application Load Balancer bắc ngang 2 AZ | $18.98 |
| 3 | AWS Fargate (ECS) | Linux x86, 1 task/ngày chạy 24h (0.25 vCPU, 0.5 GB RAM), 20 GB ephemeral storage | $11.25 |
| 4 | Amazon Location Service | 3 origins, 3 destinations, 1.000 Core Route Calls, 2.000 Core Routes Calculated | $5.50 |
| 5 | Amazon Rekognition | 1.000 ảnh Detect Labels + 1.000 ảnh Content Moderation + 200 ảnh Detect Text | $2.86 |
| 6 | Amazon CloudWatch | 2 GB Standard Logs ingested, 3 Standard Alarms, 70 mobile OTEL events/spans | $1.71 |
| 7 | Amazon CloudFront | 10 GB Data Transfer Out ra Internet | $0.85 |
| 8 | Amazon Translate | 50.000 ký tự Real-Time Translation (VI -> EN reviews & EN -> VI tags) | $0.75 |
| 9 | AWS Secrets Manager | 1 secret lưu trữ 30 ngày, 1 API call/tháng | $0.40 |
| 10 | Amazon Comprehend | 500 tài liệu đồng bộ (tb 200 ký tự) + 200 tài liệu đồng bộ (tb 500 ký tự) | $0.25 |
| 11 | Amazon S3 | 5 GB S3 Standard, 5.000 PUT/COPY/POST/LIST, 2.000 GET/SELECT (Frontend, Media & S3 RAG) | $0.15 |
| 12 | Amazon SES | 1.000 email giao dịch (OTP & hóa đơn) | $0.10 |
| 13 | Amazon ECR | 1 GB lưu trữ Docker image backend | $0.10 |
| 14 | Amazon SQS | FIFO queue (~5.000 requests/tháng) | $0.01 |
| 15 | Amazon API Gateway | HTTP API (~5.000 requests/tháng) | $0.01 |
| 16 | AWS Lambda | 1.500 requests/tháng, 512 MB ephemeral storage (trong hạn mức Free Tier) | $0.00 |
| - | MongoDB Atlas (M0) | Cluster miễn phí ngoài AWS kết nối qua TLS :27017 | $0.00 |
| | Tổng cộng (Upfront: $0.00) | Vận hành liên tục 24/7 trong 1 tháng / 12 tháng | $86.58 / tháng ($1,038.96 / năm) |

### Chiến lược tối ưu chi phí (FinOps)
- Tỷ trọng chi phí chính: 3 dịch vụ tính phí cố định theo giờ là Single NAT Gateway ($43.66), ALB ($18.98) và ECS Fargate ($11.25) chiếm khoảng 85% tổng hóa đơn nếu chạy liên tục 24/7. Toàn bộ phần AI bản địa AWS thay thế Bedrock (Amazon Comprehend $0.25 + Amazon Translate $0.75 + DetectText Rekognition $0.26) chỉ tăng thêm $1.26/tháng.
- Tối ưu kiến trúc:
  - Dùng S3 Direct RAG (đọc file .md trực tiếp qua S3 Gateway Endpoint miễn phí và cache 10 phút trong RAM) thay cho OpenSearch Serverless hay Amazon Kendra (giảm hàng trăm USD/tháng).
  - Gắn S3 Gateway Endpoint (miễn phí $0) giúp luồng giao tiếp S3 đi qua mạng nội bộ AWS, không tốn phí xử lý dữ liệu qua NAT Gateway.
  - Dùng ClouDNS Free Zone + ACM SSL (us-east-1) cho tên miền HTTPS miễn phí khi không cần mua tên miền riêng trên Route 53.
- Tối ưu vận hành lab/demo: Phát triển và kiểm thử hoàn chỉnh ở chế độ Local-First Mock, chỉ chạy hạ tầng AWS trong khung giờ triển khai/nghiệm thu, giảm `DesiredCount = 0` khi tạm nghỉ và xóa CloudFormation Stack sau khi hoàn tất bảo vệ để giữ chi phí thực tế ở mức thấp nhất.
