# TravelShare on AWS - Bản Tóm tắt Kỹ thuật (Proposal & Workshop Summary)

> **Dự án:** TravelShare - Nền tảng Mạng xã hội Du lịch & Trợ lý Lập Lịch trình Thông minh trên AWS  
> **Sinh viên thực hiện:** Nguyễn Trung Hậu (MSSV: 23110212 - Trường ĐH Công nghệ Kỹ thuật TP.HCM - HCMUTE)  
> **Chương trình:** AWS First Cloud AI Journey (FCAJ) Workforce Bootcamp 2026  
> **Region triển khai chính:** ap-southeast-1 (Asia Pacific - Singapore) kết hợp us-east-1 (ACM SSL cho CloudFront) và Global Edge (CloudFront / DNS)  
> **Công nghệ nền tảng:** Node.js/Express, React 19 (Vite SPA), MongoDB Atlas (M0), Docker, AWS CloudFormation & AWS SDK v3

---

## 1. Problem Statement

**TravelShare** là ứng dụng mạng xã hội du lịch kết hợp lập lịch trình thông minh bằng AI và nạp lượt VIP trực tuyến qua cổng thanh toán VNPay. Ở phiên bản nguyên khối (monolith) ban đầu, hệ thống tồn tại 5 nhóm vấn đề kỹ thuật và vận hành cốt lõi cần giải quyết khi mở rộng lên môi trường Production:

1. **Nghẽn cổ chai xử lý media & thiếu kiểm duyệt nội dung:**
   - Luồng tải ảnh đi trực tiếp qua server Node.js tiêu tốn băng thông và RAM, dễ gây timeout khi nhiều người dùng tải ảnh dung lượng lớn đồng thời.
   - Lưu trữ phụ thuộc vào dịch vụ bên thứ ba (Cloudinary), người dùng phải tự nhập thẻ (tag) và chọn danh mục thủ công, đồng thời chưa có cơ chế tự động phát hiện và chặn ảnh nhạy cảm/vi phạm trước khi hiển thị.
2. **AI lập lịch trình dễ sai lệch thực tế (Hallucination) & thiếu đa phương tiện:**
   - Việc gọi mô hình AI thuần văn bản không có dữ liệu tham chiếu khiến lịch trình gợi ý dễ sai giá vé, sai giờ mở cửa hoặc gợi ý địa điểm không có thật.
   - Chưa hỗ trợ tìm kiếm và sinh lịch trình từ ảnh chụp địa danh thực tế (Multimodal Vision).
3. **Bản đồ chỉ hiển thị tĩnh, chưa tối ưu lộ trình di chuyển:**
   - Bản đồ Leaflet hiện tại chỉ gắn ghim (marker) cố định, không tính được ma trận khoảng cách (Route Matrix), thời gian di chuyển theo đường phố thực tế ở Việt Nam hay sắp xếp thứ tự ghé thăm tối ưu.
4. **Rủi ro thất thoát giao dịch thanh toán & giới hạn gửi email:**
   - Webhook VNPay IPN gọi đồng bộ trực tiếp vào backend Node.js; nếu backend đang restart hoặc cơ sở dữ liệu quá tải, giao dịch có nguy cơ bị rớt dẫn đến khách hàng bị trừ tiền nhưng không được cộng lượt AI.
   - Gửi mã OTP đăng ký/quên mật khẩu qua Gmail SMTP cá nhân dễ bị chặn hạn mức (quota) hoặc rơi vào hộp thư rác.
5. **Hạn chế về phân tầng bảo mật mạng, quản lý bí mật & giám sát:**
   - Chưa tách biệt tầng mạng Public/Private, quản lý khóa bí mật qua file .env tĩnh tiềm ẩn nguy cơ rò rỉ thông tin nhạy cảm (`MONGODB_URI`, `JWT_SECRET`, `VNPAY_HASH_SECRET`).
   - Người dùng gặp khó khăn khi đọc hàng trăm bình luận dài trên mỗi bài viết để đánh giá ưu/nhược điểm, và thiếu hệ thống cảnh báo tập trung khi có sự cố.

---

## 2. Proposed Solution

Giải pháp đề xuất hiện đại hóa toàn diện **TravelShare** lên hệ sinh thái **AWS Cloud** theo mô hình **Hybrid Infrastructure as Code (AWS CloudFormation + AWS Management Console)** kết hợp phương pháp phát triển **Local-First ("Code Once, Switch Anywhere")**.

### 2.1. Phân tầng kiến trúc tổng thể trên AWS
- **Tầng Edge, DNS & CDN (Global + us-east-1):** Quản lý tên miền HTTPS qua **Amazon Route 53** hoặc **ClouDNS Free Zone** kết hợp chứng chỉ SSL từ **AWS Certificate Manager (ACM)** tại us-east-1; phân phối SPA React (S3 Frontend), ảnh media (S3 Media Vault) qua **Amazon CloudFront (OAC)** và định tuyến `/api/*` về **ALB**.
- **Tầng Mạng & Compute (ap-southeast-1, VPC Multi-AZ):** Tách biệt **Public Subnets** (chứa ALB, NAT Gateway, Internet Gateway) và **Private Subnets** (chứa **Amazon ECS on AWS Fargate** và **S3 Gateway Endpoint** miễn phí). Backend Node.js/Express kéo image từ **Amazon ECR**, nạp biến mật khẩu vào RAM từ **AWS Secrets Manager** và kết nối **MongoDB Atlas (M0)** qua NAT Gateway (TLS :27017).
- **Tầng Xử lý Hướng sự kiện, AI & Giám sát:** Tách riêng luồng xử lý ảnh bất đồng bộ (**S3 Event -> Lambda -> Rekognition/Translate**), luồng AI & bản đồ (**S3 Direct RAG + Rekognition Vision + Comprehend/Translate + Location Routes v2**, thay thế Bedrock để tránh giới hạn quota 429), luồng thanh toán bất đồng bộ (**API Gateway -> SQS FIFO + DLQ -> Lambda -> Amazon SES**) và tầng quan sát (**CloudWatch Logs/Metrics/Alarms -> Amazon SNS**).

### 2.2. Thiết kế theo 6 Module tích hợp AWS

| Module | Dịch vụ AWS sử dụng | Chức năng & Cơ chế kỹ thuật |
| :--- | :--- | :--- |
| **Module 1 - Hạ tầng Lõi, Compute, Custom Domain & Giám sát** | Amazon VPC (2 AZ), ALB, NAT Gateway, S3 Gateway Endpoint, Amazon ECS on AWS Fargate, Amazon ECR, AWS Secrets Manager, Route 53 / ClouDNS + ACM (us-east-1), Amazon CloudFront (OAC) + S3 Frontend, Amazon CloudWatch, Amazon SNS | Phân phối React SPA (`S3 Frontend`) và proxy `/api/*` qua **CloudFront (OAC)** tới **ALB** và container **ECS Fargate** trong **Private Subnets** (không có Public IP). Nạp secret vào RAM từ **Secrets Manager**, kết nối S3 qua **S3 Gateway Endpoint** miễn phí và MongoDB Atlas M0 qua **NAT Gateway**. Giám sát bằng CloudWatch Logs/Metrics và 3 Alarm (vnpay-dlq-not-empty, moderation-flagged-high, bedrock-high-latency) gửi cảnh báo qua SNS. |
| **Module 2 - Media Pipeline hướng sự kiện** | Amazon S3 (Private Bucket), AWS Lambda (imageProcessor), Amazon Rekognition, Amazon Translate, Amazon CloudFront (OAC) | Trình duyệt xin **Presigned PUT URL** và tải ảnh trực tiếp lên S3 uploads/ (không qua backend). S3 Event kích hoạt Lambda dùng **Sharp** (biên dịch trên Docker Amazon Linux) tạo 3 bản WebP (150w, 600w, 1200w) vào processed/, gọi **Rekognition** (`DetectLabels` + `DetectModerationLabels`), dịch nhãn sang tiếng Việt qua **Translate**, tự động gắn tags & `category_id` vào MongoDB Atlas và phân phối ảnh qua **CloudFront OAC**. |
| **Module 3 - AI Đa phương tiện & S3 Direct RAG** | Amazon S3 (`RAGKnowledgeBucket/travel-guides/`), Amazon Rekognition (`DetectLabels` + `DetectText`), Amazon Location Service | Đọc trực tiếp **12 bộ cẩm nang du lịch Việt Nam** (`aws/rag-data/*.md`) từ Amazon S3 qua S3 Gateway Endpoint miễn phí (không tốn phí Vector DB); nhận diện địa danh từ ảnh tải lên qua **Amazon Rekognition** (bộ chấm điểm trọng số 12 địa danh) kết hợp dữ liệu DB để lập lịch trình tối ưu (thay thế Bedrock tránh lỗi 429). |
| **Module 4 - Tối ưu lộ trình bản đồ** | Amazon Location Service (Routes API v2 - `@aws-sdk/client-geo-routes`) | Gọi `CalculateRouteMatrix` tính khoảng cách và thời gian di chuyển thực tế giữa các điểm tham quan, áp dụng thuật toán sắp xếp lộ trình tối ưu và vẽ tuyến đường bám theo đường phố thực tế (Polyline) trên bản đồ Leaflet. |
| **Module 5 - Thanh toán bất đồng bộ & Email giao dịch** | Amazon API Gateway (HTTP API), Amazon SQS FIFO, SQS Dead-Letter Queue (maxReceiveCount = 3), AWS Lambda (paymentWorker), Amazon SES | Đệm sự kiện thanh toán VNPay vào **SQS FIFO** (dùng `txnRef` làm `MessageDeduplicationId` để đảm bảo xử lý lũy đẳng - idempotent). **Lambda Payment Worker** cộng credit vào MongoDB Atlas và gọi **Amazon SES** (đã xác thực Easy DKIM RSA_2048_BIT, SPF, DMARC) gửi hóa đơn điện tử và mã OTP 6 số. |
| **Module 6 - Phân tích đánh giá AI & Dịch thuật** | Amazon Comprehend (`DetectSentiment`, `DetectKeyPhrases`), Amazon Translate | Dưới mỗi bài viết có nút bấm theo yêu cầu (*"Phân tích Đánh giá bằng AI"*), dịch bình luận tiếng Việt sang tiếng Anh bằng **Amazon Translate**, gọi **Amazon Comprehend** phân tích cảm xúc và cụm từ khóa nổi bật, sau đó dịch kết quả ngược về tiếng Việt qua **Amazon Translate** (hỗ trợ xem bản tiếng Anh trực tiếp). |

### 2.3. Nguyên tắc Local-First ("Code Once, Switch Anywhere")
Toàn bộ dịch vụ AWS SDK ở backend được đóng gói trong thư mục `backend/src/aws/` cùng biến kiểm soát môi trường (`USE_AWS_MOCK` / `isAWSEnabled`):
- Khi phát triển cục bộ (`USE_AWS_MOCK=true`): Tự động trả dữ liệu mock đúng schema JSON để phát triển và chạy toàn bộ **bộ kiểm thử tự động (automated tests)** mà không phát sinh chi phí AWS.
- Khi triển khai lên AWS thật (`USE_AWS_MOCK=false` + ECS Task Role STS): Tự động kích hoạt toàn bộ AWS SDK thật mà không cần sửa mã nguồn nghiệp vụ.

---

## 3. End-to-End Workflow

### 3.1. Luồng vận hành dữ liệu (Runtime Data Flows)

1. **Luồng truy cập Web & API (HTTPS):**
   - Người dùng truy cập tên miền HTTPS (Route 53 hoặc ClouDNS Free Zone gắn chứng chỉ ACM us-east-1) -> **Amazon CloudFront**.
   - Request tĩnh (/*) -> **S3 Frontend Bucket** (React SPA qua OAC).
   - Request ảnh (/uploads/*, /processed/*) -> **S3 Media Bucket** (qua OAC).
   - Request API (`/api/*`) -> **Application Load Balancer (Public Subnets)** -> **ECS Fargate Backend (Private Subnets)** -> truy vấn **MongoDB Atlas (M0)** qua NAT Gateway (TLS :27017).
2. **Luồng tải ảnh & kiểm duyệt tự động (Event-Driven Media):**
   - Browser gọi `POST /api/upload/presign` -> nhận Presigned PUT URL (hết hạn 5 phút) -> PUT ảnh trực tiếp lên S3 uploads/.
   - S3 tự động kích hoạt **Lambda imageProcessor** -> tạo 3 ảnh WebP (150w, 600w, 1200w) -> gọi **Rekognition** (nếu vi phạm nội dung sẽ gắn cờ cảnh báo; nếu hợp lệ sẽ nhận diện nhãn) -> dịch sang tiếng Việt qua **Translate** -> ghi tags và `category_id` vào MongoDB Atlas.
3. **Luồng lập lịch trình AI (S3 Direct RAG + Rekognition Vision + Routes v2):**
   - Người dùng chọn điểm đến hoặc tải ảnh địa danh -> ECS Backend đọc trực tiếp 12 file cẩm nang từ **S3 (`travel-guides/*.md`)** qua **S3 Gateway Endpoint**, kết hợp **Amazon Rekognition** (`DetectLabels` + `DetectText`) nhận diện địa danh và gọi **Amazon Location Routes v2** tối ưu thứ tự tham quan -> trừ lượt AI của tài khoản VIP và lưu lịch trình.
   - Khi xem bản đồ, Frontend gọi `/api/ai/route-matrix` -> Backend gọi **Amazon Location Routes v2** tính ma trận khoảng cách -> Leaflet vẽ lộ trình tối ưu theo đường thực tế.
   - Dưới mỗi bài viết, nút *"Phân tích Đánh giá bằng AI"* gọi **Amazon Translate (`vi -> en`) -> Amazon Comprehend -> Amazon Translate (`en -> vi`)** để trả về điểm cảm xúc và ưu/nhược điểm.
4. **Luồng thanh toán VNPay bất đồng bộ & Email SES:**
   - VNPay gửi IPN tới **API Gateway (HTTP API)** (hoặc Backend xác thực `/vnpay-return`) -> đẩy thông điệp vào **SQS FIFO Queue** (chống trùng lặp bằng `txnRef`).
   - **Lambda paymentWorker** lấy thông điệp từ SQS FIFO -> kiểm tra tính lũy đẳng -> cộng lượt AI vào MongoDB Atlas -> gọi **Amazon SES** gửi hóa đơn điện tử. Nếu xử lý lỗi quá 3 lần (maxReceiveCount = 3), bản ghi chuyển sang **SQS Dead-Letter Queue (DLQ)** và kích hoạt **CloudWatch Alarm -> Amazon SNS -> Email Admin**.

### 3.2. Quy trình triển khai Workshop thực tế (Hybrid IaC + Console)

```mermaid
flowchart TD
    S1["1. Chuẩn bị Docker, Node.js 20+, AWS CLI v2 & MongoDB Atlas"] --> S2["2. DNS & SSL (us-east-1): Route 53 hoặc ClouDNS Free Zone + ACM"]
    S2 --> S3["3. CloudFormation Console (ap-southeast-1): Deploy travelshare-phase1-base-infra.yml (DesiredCount=0)"]
    S3 --> S4["4. Console: Điền Secrets Manager, Confirm SNS Email & Verify Amazon SES (DKIM/SPF/DMARC)"]
    S4 --> S5["5. Console: Upload 12 file RAG lên S3 & Cấp quyền IAM Comprehend / Rekognition / Translate"]
    S5 --> S6["6. Đóng gói 2 Lambda qua Docker Amazon Linux & Upload ZIP (Handler: handler.handler)"]
    S6 --> S7["7. Build/Push ECR, Cập nhật ECS Task Revision (DesiredCount=1), Build & Sync Frontend S3 + CloudFront Invalidation"]
    S7 --> S8["8. Kiểm thử E2E 6 Module, Giám sát CloudWatch Alarms & Dọn dẹp tài nguyên sau Demo"]
```

---

## 4. Additional (Optional)

### 4.1. Tuân thủ bảo mật (AWS Well-Architected Security Pillar)
- **Không lưu khóa tĩnh (Zero Hardcoded Secrets):** ECS Fargate sử dụng **IAM Task Role** (credential tạm thời qua STS) và **IAM Task Execution Role** tách biệt; toàn bộ chuỗi kết nối DB, JWT secret và VNPay secret được lưu trong **AWS Secrets Manager** (`travelshare/production/credentials`) và nạp trực tiếp vào RAM khi khởi động container.
- **Cô lập mạng (Network Isolation):** Toàn bộ Backend chạy trong **Private Subnets** (2 AZ), Security Group của ECS chỉ nhận lưu lượng từ Security Group của ALB. Cả 3 S3 Bucket đều bật **Block Public Access 100%** và chỉ cho phép đọc qua **CloudFront Origin Access Control (OAC)**.
- **Quyền tối thiểu (Least Privilege):** Tách quyền theo từng vai trò (ECS Task Role, ImageProcessor Lambda Role, PaymentWorker Lambda Role), giới hạn đúng action và ARN cần thiết.

### 4.2. Các lưu ý kỹ thuật & Xử lý sự cố thực tế trong quá trình triển khai
| Vấn đề gặp phải thực tế | Nguyên nhân gốc rễ | Giải pháp đã áp dụng thành công |
| :--- | :--- | :--- |
| **Amazon Bedrock lỗi `429: Too many tokens per day`** | Tài khoản AWS mới / gói sinh viên bị AWS giới hạn quota token theo ngày trên Bedrock. | Thay thế Bedrock bằng tổ hợp AWS thuần **Amazon Comprehend + Rekognition + Translate + S3 Direct RAG** (`AI_PROVIDER = aws-native`) vừa chạy thật 100% vừa có Free Tier. |
| **Stack CloudFormation bị treo lần đầu** | ECSService để **DesiredCount = 1** khi ECR chưa có image và Secrets chưa điền giá trị thật. | Khởi tạo stack lần đầu với **DesiredCount = 0**, đẩy Docker image lên ECR và điền Secrets xong mới nâng lên 1. |
| **Lambda imageProcessor lỗi thư viện Sharp** | Cài `npm install` trên Windows tạo binary không tương thích môi trường Linux của Lambda; symlink `node_modules/.bin` gây lỗi `Compress-Archive`. | Cài dependencies bằng Docker Amazon Linux (`public.ecr.aws/lambda/nodejs:20 --entrypoint npm`), xóa `node_modules/.bin` trước khi nén ZIP và đặt Handler là `handler.handler`. |
| **Giao dịch VNPay treo ở trạng thái "Đang xử lý"** | Lambda paymentWorker bật `REQUIRE_VNPAY_SIGNATURE=true` nên từ chối JSON nội bộ do ECS xác thực và đẩy vào SQS FIFO. | Đặt `REQUIRE_VNPAY_SIGNATURE = false` cho luồng nội bộ đã được ECS xác thực (vẫn tự động xác thực HMAC nếu payload từ API Gateway có kèm `vnp_SecureHash`). |
| **CloudFront SPA rewrite xung đột API 404** | CloudFront dùng `CustomErrorResponses` đổi 404 -> 200 + /index.html khiến lỗi nghiệp vụ API trả 404 bị biến thành 200 OK HTML. | Quy chuẩn mọi lỗi nghiệp vụ dưới `/api/*` trả mã 400 Bad Request thay vì 404. |
| **Lỗi 403 khi mở Frontend trên CloudFront** | Upload thủ công lên S3 bị bọc nhầm trong thư mục dist/ thay vì đưa index.html ra ngoài gốc bucket. | Cấu hình `frontend/.env.production` (`VITE_API_URL=/api`) và triển khai bằng `aws s3 sync ./frontend/dist s3://<FrontendBucket> --delete` kèm `aws cloudfront create-invalidation --paths "/*"`. |
| **Location Routes v2 lỗi tham số ở Singapore** | Tham số `Languages` không được hỗ trợ tại ap-southeast-1. | Loại bỏ tham số `Languages` trong `backend/src/aws/location.service.js` và kiểm tra `isMock: false` qua Chrome DevTools Network. |
| **Email SES từ tên miền miễn phí .cloud-ip.cc** | Gmail có thể chặn ngầm email từ đuôi tên miền động miễn phí dù đã đủ DKIM/SPF/DMARC. | Gửi đơn **Request production access (Transactional)**, thêm đầy đủ bản ghi DKIM/SPF/DMARC và kiểm thử nhận OTP/hóa đơn bằng Outlook hoặc email sinh viên (@student.hcmute.edu.vn). |

### 4.3. Tiêu chí kiểm thử & Dọn dẹp tài nguyên sau Demo
- **Kiểm thử xác nhận chạy AWS thật:** Kiểm tra `https://<domain>/api/health` trả 200 OK, S3 sinh đủ 3 thư mục processed/150w|600w|1200w, MongoDB Atlas tự cập nhật tags tiếng Việt và `category_id`, CloudWatch log không còn nhãn [Mock], Network tab trả `isMock: false` cho Location Routes v2, hộp thư nhận đủ OTP & hóa đơn SES, và cả 3 CloudWatch Alarms hiển thị trạng thái OK.
- **Quy trình dọn dẹp (Cleanup):**
  1. Tạm dừng nhanh ngoài giờ demo: đặt **Desired tasks = 0** trên ECS Service.
  2. Xóa toàn bộ sau nghiệm thu: làm rỗng (Empty) 3 S3 buckets -> xóa images trong ECR -> xóa CloudFormation stack `travelshare-infra-production` tại ap-southeast-1 -> xóa chứng chỉ ACM tại us-east-1 và bản ghi DNS.

---

## 5. Cost

Bảng dự toán chi phí vận hành liên tục 24/7 tại Region **Asia Pacific (Singapore) ap-southeast-1** được lập bằng [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=37e3d553ad18fff3f1e8396b9d0c262bb86383e0) (xuất ngày 17/12/2026):

| STT | Dịch vụ AWS | Thông số cấu hình ước tính (Tháng) | Chi phí / tháng (USD) |
| :-: | :--- | :--- | :---: |
| 1 | **Amazon VPC (NAT Gateway)** | VPC 2 AZ, S3 Gateway Endpoint & 1 Regional NAT Gateway hoạt động 1 AZ | **$43.66** |
| 2 | **Elastic Load Balancing (ALB)** | 1 Application Load Balancer bắc ngang 2 AZ | **$18.98** |
| 3 | **AWS Fargate (ECS)** | Linux x86, 1 task/ngày chạy 24h, 20 GB ephemeral storage | **$11.25** |
| 4 | **Amazon Location Service** | 3 origins, 3 destinations, 1.000 Core Route Calls, 2.000 Core Routes Calculated | **$5.50** |
| 5 | **Amazon Rekognition** | 1.000 ảnh Detect Labels + 1.000 ảnh Content Moderation + 200 ảnh Detect Text | **$2.86** |
| 6 | **Amazon CloudWatch** | 2 GB Standard Logs ingested, 3 Standard Alarms, 70 mobile OTEL events/spans | **$1.71** |
| 7 | **Amazon CloudFront** | 10 GB Data Transfer Out ra Internet | **$0.85** |
| 8 | **Amazon Translate** | 50.000 ký tự Real-Time Translation (VI -> EN reviews & EN -> VI tags) | **$0.75** |
| 9 | **AWS Secrets Manager** | 1 secret lưu trữ 30 ngày, 1 API call/tháng | **$0.40** |
| 10 | **Amazon Comprehend** | 500 tài liệu đồng bộ (tb 200 ký tự) + 200 tài liệu đồng bộ (tb 500 ký tự) | **$0.25** |
| 11 | **Amazon S3** | 5 GB S3 Standard, 5.000 PUT/COPY/POST/LIST, 2.000 GET/SELECT (Frontend, Media & S3 RAG) | **$0.15** |
| 12 | **Amazon SES** | 1.000 email giao dịch (OTP & hóa đơn) | **$0.10** |
| 13 | **Amazon ECR** | 1 GB lưu trữ Docker image backend | **$0.10** |
| 14 | **Amazon SQS** | FIFO queue (~5.000 requests/tháng) | **$0.01** |
| 15 | **Amazon API Gateway** | HTTP API (~5.000 requests/tháng) | **$0.01** |
| 16 | **AWS Lambda** | 1.500 requests/tháng, 512 MB ephemeral storage (trong hạn mức Free Tier) | **$0.00** |
| - | **MongoDB Atlas (M0)** | Cluster miễn phí ngoài AWS kết nối qua TLS :27017 | **$0.00** |
| | **Tổng cộng (Upfront: $0.00)** | **Vận hành liên tục 24/7 trong 1 tháng / 12 tháng** | **$86.58 / tháng** (**$1,038.96 / năm**) |

### Chiến lược tối ưu chi phí (FinOps)
- **Tỷ trọng chi phí chính:** 3 dịch vụ tính phí cố định theo giờ là **NAT Gateway ($43.66)**, **ALB ($18.98)** và **ECS Fargate ($11.25)** chiếm khoảng **85%** tổng hóa đơn nếu chạy liên tục 24/7. Toàn bộ phần AI mới thay thế Bedrock (**Amazon Comprehend $0.25 + Amazon Translate $0.75 + DetectText Rekognition $0.26**) chỉ tăng thêm **$1.26/tháng**.
- **Tối ưu kiến trúc:**
  - Dùng **S3 Direct RAG** (đọc file `.md` trực tiếp qua **S3 Gateway Endpoint** miễn phí) thay cho OpenSearch Serverless hay Amazon Kendra (giảm hàng trăm USD/tháng).
  - Gắn **S3 Gateway Endpoint** (miễn phí $0) giúp luồng giao tiếp S3 đi qua mạng nội bộ AWS, không tốn phí xử lý dữ liệu qua NAT Gateway.
  - Dùng **ClouDNS Free Zone + ACM SSL (us-east-1)** cho tên miền HTTPS miễn phí khi không cần mua tên miền riêng trên Route 53.
- **Tối ưu vận hành lab/demo:** Phát triển và kiểm thử hoàn chỉnh ở chế độ **Local-First Mock**, chỉ chạy hạ tầng AWS trong khung giờ triển khai/nghiệm thu, giảm **DesiredCount = 0** khi tạm nghỉ và xóa CloudFormation Stack sau khi hoàn tất bảo vệ để giữ chi phí thực tế ở mức thấp nhất.
