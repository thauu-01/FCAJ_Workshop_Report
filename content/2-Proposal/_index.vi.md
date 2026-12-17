---
title: "Bản đề xuất"
date: 2026-12-09
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# TravelShare on AWS
## Giải pháp Nền tảng Mạng xã hội Du lịch & Trợ lý Lập Lịch trình Thông minh trên Hạ tầng AWS

---

### 1. Tổng quan bài toán & giải pháp (Executive Summary)

**TravelShare** là nền tảng mạng xã hội du lịch kết hợp lập lịch trình thông minh và thanh toán trực tuyến (mua lượt AI VIP qua VNPay), được xây dựng hoàn toàn độc lập bằng **Node.js/Express**, **React 19 (SPA)** và **MongoDB Atlas**. Trong giai đoạn đầu, ứng dụng gặp các giới hạn điển hình của kiến trúc nguyên khối truyền thống: lưu trữ ảnh phụ thuộc dịch vụ bên thứ ba (Cloudinary), gọi AI thuần văn bản dễ sai lệch thông tin thực tế, thiếu kiểm duyệt ảnh tự động, thanh toán VNPay IPN xử lý đồng bộ dễ mất giao dịch khi quá tải và gửi email OTP qua Gmail SMTP dễ bị giới hạn quota.

Giải pháp đề xuất chuyển đổi và nâng cấp toàn bộ **TravelShare** lên hệ sinh thái **AWS Cloud (Region ap-southeast-1 - Singapore)** theo hướng **Hybrid Infrastructure as Code (AWS CloudFormation + AWS Management Console)** và phương pháp phát triển **Local-First ("Code Once, Switch Anywhere")**:
* **Compute & Networking an toàn:** Đóng gói Backend API chạy trên **Amazon ECS on AWS Fargate** đặt trong **Private Subnets (2 AZ)** sau **Application Load Balancer (ALB)**, kết hợp **S3 Gateway Endpoint** miễn phí và **NAT Gateway** cho luồng ra Internet.
* **Pipeline truyền thông hướng sự kiện:** Người dùng tải ảnh trực tiếp từ trình duyệt lên **Amazon S3 (Private Bucket)** bằng **Presigned PUT URL**, kích hoạt **AWS Lambda** dùng **Amazon Rekognition** (tự động gắn tag tiếng Việt, phân loại danh mục, kiểm duyệt nội dung nhạy cảm) kết hợp thư viện **Sharp** tạo 3 kích thước WebP (150w, 600w, 1200w) và phân phối qua **Amazon CloudFront (OAC)**.
* **AI đa phương tiện, RAG & Phân tích cảm xúc thuần AWS:** Thay thế Amazon Bedrock (tránh giới hạn quota 429 trên tài khoản mới) bằng tổ hợp dịch vụ AWS gốc **S3 Direct RAG** (đọc 12 bộ cẩm nang du lịch Việt Nam trực tiếp từ S3 qua S3 Gateway Endpoint), **Amazon Rekognition** (`DetectLabels` + `DetectText` chấm điểm có trọng số cho 12 điểm đến) kết hợp **Amazon Location Service Routes v2** cho lập lịch trình từ ảnh/văn bản, cùng **Amazon Comprehend** (`DetectSentiment` + `DetectKeyPhrases`) và **Amazon Translate** cho phân tích đánh giá đa ngôn ngữ.
* **Thanh toán bất đồng bộ & Giám sát:** Đệm webhook **VNPay IPN** qua **Amazon API Gateway (HTTP API) -> Amazon SQS FIFO** (kèm **Dead-Letter Queue**) để **Lambda Payment Worker** xử lý cộng credit bất đồng bộ và gửi hóa đơn/OTP qua **Amazon SES**; toàn hệ thống được theo dõi qua **Amazon CloudWatch Alarms & Amazon SNS**.

---

### 2. Mục tiêu & Phạm vi (Objectives & Scope)

#### Mục tiêu chính
1. **Hiện đại hóa hạ tầng theo chuẩn AWS Well-Architected Framework:** Đáp ứng 5 trụ cột về An ninh (Least Privilege IAM, Private Subnets, AWS Secrets Manager), Độ tin cậy (SQS FIFO + DLQ, Multi-AZ ALB & ECS Rolling Deployment), Hiệu năng (CloudFront CDN, S3 Direct Upload), Tối ưu chi phí (S3 Direct RAG thay Vector DB trả phí theo giờ, CloudFormation pause/teardown) và Vận hành xuất sắc (CloudWatch Logs, Metrics, Alarms).
2. **Triển khai thực tế End-to-End không gián đoạn:** Xây dựng lớp wrapper AWS SDK hỗ trợ **Mock/Fallback cục bộ** khi chưa có tài khoản AWS thật và tự động chuyển sang dịch vụ AWS thật chỉ qua biến môi trường (`USE_AWS_MOCK=false`).
3. **Làm chủ toàn bộ vòng đời triển khai (IaC + Console):** Kết hợp template CloudFormation để dựng hạ tầng lõi và thao tác chuẩn xác trên AWS Console/CLI cho Secrets, upload cẩm nang S3 RAG, cấp quyền AI (Comprehend/Rekognition/Translate), SES, Lambda và CloudFront/DNS.

#### Phạm vi thực hiện
* **Trong phạm vi (In-Scope):**
  * Hạ tầng mạng & bảo mật tại Region ap-southeast-1 (VPC Multi-AZ, Public/Private Subnets, ALB, NAT Gateway, S3 Gateway Endpoint, Security Groups, IAM Task Role/Execution Role, Secrets Manager).
  * 6 Module tích hợp AWS hoàn chỉnh: (1) Hạ tầng Lõi, Web SPA/API, Custom Domain HTTPS qua Route 53 hoặc ClouDNS Free Zone + ACM (us-east-1) & Giám sát; (2) S3 Presigned Upload + Lambda Image Processor + Rekognition + CloudFront; (3) S3 Direct RAG (12 cẩm nang du lịch) + Rekognition Visual Trip Planner (DetectLabels/DetectText); (4) Amazon Location Service Routes v2 + Leaflet Map; (5) VNPay IPN qua API Gateway + SQS FIFO + DLQ + Lambda Payment Worker + Amazon SES (OTP & E-invoice); (6) Phân tích đánh giá bài viết bằng Amazon Comprehend & Amazon Translate.
  * Hệ thống giám sát CloudWatch Dashboard, Log Groups và 3 CloudWatch Alarms (vnpay-dlq-not-empty, moderation-flagged-high, bedrock-high-latency - giám sát độ trễ AI) gửi cảnh báo về email Admin qua SNS.
* **Ngoài phạm vi (Out-of-Scope):**
  * Chuyển đổi cơ sở dữ liệu MongoDB Atlas (M0) sang Amazon DocumentDB (giữ MongoDB Atlas M0 để tiết kiệm chi phí theo ngân sách thực tập).
  * Triển khai Multi-Region Active-Active cho tầng Compute.

---

### 3. Vấn đề cần giải quyết (Problems to Solve)

| Lĩnh vực | Hiện trạng & Vấn đề trước khi tích hợp AWS | Giải pháp khắc phục trên AWS |
| :--- | :--- | :--- |
| **Lưu trữ & Xử lý ảnh** | Upload ảnh đi qua server Node.js gây nghẽn băng thông/RAM; phụ thuộc Cloudinary; người dùng phải tự gõ tag thủ công và thiếu kiểm duyệt nội dung nhạy cảm. | Cấp **S3 Presigned PUT URL** cho trình duyệt tải thẳng lên S3 Private Bucket; **S3 Event -> Lambda** gọi **Rekognition** tự động gắn tag tiếng Việt, kiểm duyệt nội dung, nén WebP và phát qua **CloudFront OAC**. |
| **AI Lập lịch trình & RAG** | Gọi AI thuần văn bản dễ bị "ảo giác" (sai giá vé, giờ mở cửa, địa điểm không tồn tại); tài khoản AWS mới bị giới hạn quota Bedrock (`Error 429`). | Kết hợp **S3 Direct RAG** (đọc 12 bộ cẩm nang du lịch Việt Nam qua S3 Gateway Endpoint miễn phí) với **Amazon Rekognition** (`DetectLabels` + `DetectText` chấm điểm trọng số 12 địa danh) và **Amazon Location Routes v2** để lập lịch trình thực tế, không tốn phí Vector DB. |
| **Lộ trình bản đồ** | Bản đồ Leaflet chỉ hiển thị ghim tĩnh, không tính được ma trận quãng đường hay thứ tự ghé thăm tối ưu. | Dùng **Amazon Location Service Routes v2** (`CalculateRouteMatrix`) tính quãng đường/thời gian di chuyển thực tế và vẽ đường đi tối ưu trên bản đồ. |
| **Thanh toán & Email** | VNPay IPN xử lý đồng bộ dễ thất thoát giao dịch nếu backend restart hoặc DB chậm; Gmail SMTP cá nhân dễ bị khóa/rớt email OTP. | Đệm sự kiện qua **API Gateway -> SQS FIFO + DLQ**, **Lambda Worker** xử lý lũy đẳng (idempotent) cộng credit và **Amazon SES** (DKIM/SPF/DMARC) gửi OTP & hóa đơn điện tử. |
| **Phân tích đánh giá & Bảo mật** | Người dùng khó đọc hết hàng trăm bình luận dài; secret cấu hình dễ lộ nếu quản lý qua file .env tĩnh; backend chạy cục bộ không phân tầng mạng. | Bổ sung nút phân tích Pros/Cons bằng **Amazon Comprehend** (`DetectSentiment` + `DetectKeyPhrases`) kết hợp **Amazon Translate** (`vi <-> en`); chạy **ECS Fargate** trong Private Subnet dùng **IAM STS** và **Secrets Manager**. |

---

### 4. Kiến trúc giải pháp sơ bộ (Preliminary Solution Architecture)

Kiến trúc triển khai thực tế của **TravelShare** trên AWS (ap-southeast-1 kết hợp tầng Edge toàn cầu và ACM tại us-east-1) được thể hiện trong sơ đồ sau:

![TravelShare AWS Deployment Architecture](images/travelshare_architecture.png)

#### Các nhóm dịch vụ AWS sử dụng
1. **Tầng Edge, DNS & CDN:**
   * **Amazon Route 53 / ClouDNS Free Zone + AWS Certificate Manager (ACM - us-east-1):** Quản lý tên miền tùy chỉnh và chứng chỉ SSL/TLS hợp lệ.
   * **Amazon CloudFront (CDN + OAC):** Phân phối SPA React build từ S3 Frontend, phân phối ảnh tối ưu từ S3 Media Vault và định tuyến `/api/*` về ALB.
2. **Tầng Mạng, Compute & Bảo mật (VPC Multi-AZ):**
   * **Amazon VPC (2 Availability Zones):** Tách biệt **Public Subnets** (chứa ALB, Single NAT Gateway ở AZ-a, Internet Gateway) và **Private Subnets** (chứa ECS Fargate Tasks và S3 Gateway Endpoint đặt trên biên VPC).
   * **Amazon ECS on AWS Fargate + Application Load Balancer (ALB) + Amazon ECR:** Vận hành container Node.js/Express Backend API (`DesiredCount = 1`, rolling deployment 100%-200% qua 2 AZ) và kiểm tra sức khỏe `/api/health`.
   * **AWS Secrets Manager & IAM Roles:** Nạp `MONGODB_URI`, `JWT_SECRET`, `VNPAY_HASH_SECRET` vào RAM khi khởi động; tách biệt `ecsTaskExecutionRole` và `TaskRole` cấp credential tạm thời qua STS.
3. **Tầng Lưu trữ & Xử lý Media Hướng sự kiện:**
   * **Amazon S3 (3 Buckets):** FrontendBucket (React build), MediaBucket (lưu uploads/ và processed/, bật Block Public Access 100%) và RAGKnowledgeBucket (12 file Markdown cẩm nang du lịch).
   * **AWS Lambda (ImageProcessorFunction) + Amazon Rekognition:** Tự động resize 3 kích thước (150w, 600w, 1200w), nhận diện nhãn, phân loại danh mục và kiểm duyệt nội dung nhạy cảm.
4. **Tầng AI, Địa lý & Dịch thuật:**
   * **S3 Direct RAG & Amazon Rekognition (`DetectLabels` + `DetectText`):** Đọc trực tiếp 12 bộ cẩm nang từ `RAGKnowledgeBucket/travel-guides/` qua S3 Gateway Endpoint và nhận diện địa danh từ ảnh tải lên để sinh lịch trình thực tế (thay thế Bedrock nhằm tránh giới hạn quota 429).
   * **Amazon Comprehend (`DetectSentiment` + `DetectKeyPhrases`):** Phân tích cảm xúc tổng thể, tỷ lệ tích cực và cụm từ khóa nổi bật cho bình luận bài viết.
   * **Amazon Location Service (Routes API v2):** Tính toán lộ trình và ma trận khoảng cách di chuyển thực tế.
   * **Amazon Translate:** Dịch nhãn Rekognition (EN -> VI) và chuyển ngữ hai chiều (`vi <-> en`) cho luồng phân tích bình luận Comprehend.
5. **Tầng Thanh toán Bất đồng bộ, Email & Giám sát:**
   * **Amazon API Gateway (HTTP API) + Amazon SQS FIFO + Dead-Letter Queue (maxReceiveCount = 3) + AWS Lambda (PaymentWorkerFunction) + Amazon SES:** Xử lý VNPay IPN an toàn, chống trùng lặp và gửi OTP/hóa đơn điện tử.
   * **Amazon CloudWatch + Amazon SNS:** Thu thập logs, metrics, dashboard và gửi email cảnh báo khi DLQ có tin nhắn lỗi, số ảnh vi phạm tăng cao hoặc độ trễ AI tăng cao.

---

### 5. Kế hoạch & Timeline thực hiện (Implementation Plan & Timeline)

Dự án được thực hiện song song và nối tiếp theo lộ trình **12 tuần thực tập tại AWS First Cloud Journey (01/10/2026 - 01/01/2027)**, chia thành 3 giai đoạn kỹ thuật rõ ràng:

| Giai đoạn | Thời gian | Nội dung & Sản phẩm đầu ra (Deliverables) |
| :--- | :--- | :--- |
| **Giai đoạn 0 - Chuẩn bị & Khảo sát** | Tuần 1 - Tuần 4 | - Thiết kế kiến trúc tổng thể, rà soát mã nguồn TravelShare hiện tại (backend/ & frontend/), tái cấu trúc theo chuẩn Routes/Controllers/Services/Repositories.<br>- Nghiên cứu dịch vụ VPC, IAM, S3, CloudFront, ECS Fargate, Rekognition, Comprehend, Translate, SQS và lập bảng ước tính chi phí AWS Pricing Calculator. |
| **Giai đoạn 1 - Phát triển Local-First (Mock/Fallback)** | Tuần 5 - Tuần 8 | - Xây dựng lớp `backend/src/aws/` với cơ chế Environment Guard (`USE_AWS_MOCK`) cho đầy đủ các tích hợp AWS (S3 Presign, S3 Direct RAG, Rekognition, Comprehend, Translate, Location Routes v2, SQS FIFO + SES).<br>- Viết sẵn code 2 AWS Lambda (imageProcessor, paymentWorker), 12 bộ dữ liệu cẩm nang `aws/rag-data/`, template CloudFormation `travelshare-phase1-base-infra.yml` và kiểm thử toàn bộ luồng logic trên môi trường local bằng bộ kiểm thử tự động. |
| **Giai đoạn 2 - Triển khai lên AWS thật & Kiểm thử** | Tuần 9 - Tuần 12 | - **Tuần 9:** Cấu hình MongoDB Atlas Network Access, tạo ClouDNS Free Zone & cấp SSL Certificate ACM (us-east-1), deploy CloudFormation stack lõi (DesiredCount=0).<br>- **Tuần 10:** Cấu hình Secrets Manager, SNS Alert, xác minh tên miền Amazon SES (DKIM/SPF/DMARC + Production Access), tải 12 file RAG lên S3 `travel-guides/` và cấp IAM policy `TravelShareAwsAiAccess` cho Comprehend, Rekognition, Translate.<br>- **Tuần 11:** Đóng gói 2 Lambda qua Docker Linux (`public.ecr.aws/lambda/nodejs:20`), build & push Docker image backend lên ECR, nâng DesiredCount=1 trên ECS Fargate, build & sync Frontend lên S3 + CloudFront Invalidation.<br>- **Tuần 12:** Kiểm thử end-to-end 6 module trên domain HTTPS thật, đo lường log/metric trên CloudWatch, tối ưu cấu hình & dọn dẹp tài nguyên sau nghiệm thu. |

---

### 6. Bảng dự toán ngân sách & chi phí (Cost Estimation)

Chi phí ước tính cho môi trường vận hành liên tục 24/7 tại Region **Asia Pacific (Singapore) ap-southeast-1** được lập trên [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=37e3d553ad18fff3f1e8396b9d0c262bb86383e0) (ngày xuất `17/12/2026`) và có thể tải trực tiếp tại [tệp ước tính ngân sách](attachments/budget_estimation.pdf).

| STT | Dịch vụ AWS | Thông số cấu hình ước tính (Tháng) | Chi phí / tháng (USD) |
| :-: | :--- | :--- | :---: |
| 1 | **Amazon VPC (NAT Gateway)** | VPC 2 AZ, S3 Gateway Endpoint & 1 Regional NAT Gateway hoạt động 1 AZ (cost-optimized) | **$43.66** |
| 2 | **Elastic Load Balancing (ALB)** | 1 Application Load Balancer bắc ngang 2 AZ | **$18.98** |
| 3 | **AWS Fargate (ECS)** | Linux x86, 1 task/ngày chạy 24h, 20 GB ephemeral storage | **$11.25** |
| 4 | **Amazon Location Service** | 3 origins, 3 destinations, 1.000 Core Route Calls, 2.000 Core Routes Calculated | **$5.50** |
| 5 | **Amazon Rekognition** | 1.000 ảnh Detect Labels + 1.000 ảnh Content Moderation + 200 ảnh Detect Text (Vision AI) | **$2.86** |
| 6 | **Amazon CloudWatch** | 2 GB Standard Logs ingested, 3 Standard Alarms, 70 mobile OTEL events/spans | **$1.71** |
| 7 | **Amazon CloudFront** | 10 GB Data Transfer Out ra Internet | **$0.85** |
| 8 | **Amazon Translate** | 50.000 ký tự Real-Time Translation (dịch đánh giá VI -> EN và nhãn Rekognition EN -> VI) | **$0.75** |
| 9 | **AWS Secrets Manager** | 1 secret lưu trữ 30 ngày, 1 API call/tháng | **$0.40** |
| 10 | **Amazon Comprehend** | 500 tài liệu đồng bộ (tb 200 ký tự) + 200 tài liệu đồng bộ (tb 500 ký tự) | **$0.25** |
| 11 | **Amazon S3** | 5 GB S3 Standard, 5.000 PUT/COPY/POST/LIST, 2.000 GET/SELECT (Frontend, Media & S3 RAG) | **$0.15** |
| 12 | **Amazon SES** | 1.000 email giao dịch (OTP & hóa đơn điện tử) | **$0.10** |
| 13 | **Amazon ECR** | 1 GB lưu trữ Docker image backend | **$0.10** |
| 14 | **Amazon SQS** | FIFO queue (~5.000 requests/tháng) | **$0.01** |
| 15 | **Amazon API Gateway** | HTTP API (~5.000 requests/tháng) | **$0.01** |
| 16 | **AWS Lambda** | 1.500 requests/tháng, 512 MB ephemeral storage (trong hạn mức Free Tier) | **$0.00** |
| - | **MongoDB Atlas (M0)** | Cluster miễn phí ngoài AWS kết nối qua TLS :27017 | **$0.00** |
| | **Tổng cộng (Upfront: $0.00)** | **Vận hành liên tục 24/7 trong 1 tháng / 12 tháng** | **$86.58 / tháng** (**$1,038.96 / năm**) |

> **Chiến lược quản trị ngân sách thực tập (FinOps):**
> * **Cơ cấu chi phí hạ tầng:** Khoảng **85%** hóa đơn ước tính 24/7 đến từ 3 thành phần tính phí cố định theo giờ là **NAT Gateway ($43.66)**, **ALB ($18.98)** và **ECS Fargate ($11.25)**. Trong khi đó, toàn bộ tổ hợp AI thuần AWS thay thế Bedrock (**Amazon Comprehend $0.25 + Amazon Translate $0.75 + Rekognition DetectText phần tăng thêm $0.26**) chỉ tốn thêm **$1.26/tháng** và loại bỏ hoàn toàn chi phí duy trì cụm Vector DB.
> * **Kiểm soát chi phí thực tế:** Luôn phát triển và kiểm thử trước ở chế độ **Local-First Mock**; khi không demo, đặt **DesiredCount = 0** trên ECS Service để ngừng phí Fargate và xóa CloudFormation Stack sau khi bảo vệ để chấm dứt phí theo giờ của NAT Gateway và ALB.

---

### 7. Rủi ro & Phương án giảm thiểu (Risks & Mitigation Strategies)

| Nhóm rủi ro | Mô tả rủi ro kỹ thuật / vận hành | Mức độ | Phương án giảm thiểu & xử lý thực tế |
| :--- | :--- | :---: | :--- |
| **Chi phí vượt ngân sách** | NAT Gateway (~1.100đ/giờ), ALB và ECS Fargate tính phí liên tục 24/7 nếu quên tắt sau giờ lab; chọn OpenSearch Serverless hay Amazon Kendra cho RAG gây tốn hàng trăm USD/tháng. | Cao | Thay Vector DB đắt đỏ bằng **S3 Direct RAG** (đọc file `.md` từ S3 qua **S3 Gateway Endpoint** miễn phí); thiết lập AWS Budgets Alert và giảm DesiredCount = 0 hoặc xóa Stack khi kết thúc demo. |
| **Xung đột CloudFormation & Drift** | Chỉnh sửa trực tiếp mạng/IAM trên Console làm lệch trạng thái so với template .yml, hoặc để DesiredCount=1 ngay lần đầu tạo Stack khi ECR chưa có image làm Stack bị treo. | Trung bình | Lần đầu tạo Stack luôn đặt DesiredCount = 0; tuân thủ nguyên tắc tách bạch: hạ tầng lõi quản lý qua .yml, còn Secrets, dữ liệu RAG và code deploy thực hiện qua Console/CLI. |
| **Đóng gói Lambda & Lỗi Runtime** | Thư viện xử lý ảnh sharp biên dịch trên Windows sẽ lỗi khi chạy trên AWS Lambda Linux; symlink trong `node_modules/.bin` gây lỗi PermissionDenied khi nén ZIP. | Trung bình | Đóng gói bằng container Docker Amazon Linux (`public.ecr.aws/lambda/nodejs:20 --entrypoint npm`), xóa `node_modules/.bin` trước khi `Compress-Archive` và đổi Handler sang `handler.handler`. |
| **Lỗi tích hợp VNPay & CloudFront SPA** | CloudFront dùng `CustomErrorResponses` chuyển 404 -> 200 /index.html có thể làm sai lệch mã lỗi API `/api/*`; Lambda paymentWorker kiểm tra lại `vnp_SecureHash` trên payload nội bộ khiến giao dịch bị treo. | Cao | Quy chuẩn các API dưới `/api/*` trả mã 400 Bad Request thay vì 404; cấu hình `REQUIRE_VNPAY_SIGNATURE = false` cho payload nội bộ đã được ECS xác thực trước khi đưa vào SQS FIFO; kích hoạt DLQ (maxReceiveCount = 3) + CloudWatch Alarm. |
| **Hạn chế Email SES & Tên miền miễn phí** | Route 53 tính phí đăng ký tên miền trực tiếp bằng thẻ; Amazon SES mặc định ở Sandbox và Gmail thường chặn ngầm email từ đuôi tên miền động miễn phí .cloud-ip.cc. | Trung bình | Dùng **ClouDNS Free Zone** kết hợp ACM (us-east-1) để có HTTPS miễn phí 100%; cấu hình đủ Easy DKIM (RSA_2048_BIT), SPF, DMARC và gửi đơn Request production access (Transactional); kiểm thử nhận mail bằng Outlook hoặc email sinh viên (@student.hcmute.edu.vn). |
| **Giới hạn Quota AI & Khác biệt Region** | Tài khoản AWS mới bị giới hạn quota Bedrock (`Error 429`); ảnh tải lên ở định dạng `.webp` làm Rekognition không đọc được; tham số `Languages` trên Amazon Location Routes v2 không hỗ trợ ở Singapore. | Trung bình | Chuyển sang tổ hợp AWS thuần **Amazon Comprehend + Rekognition + Translate + S3 Direct RAG** (`AI_PROVIDER = aws-native`); kiểm thử Visual Trip Planner bằng ảnh `.jpg`/`.png` kèm bộ chấm điểm có trọng số; loại bỏ tham số `Languages` trong `location.service.js`. |

---

### 8. Kết quả kỳ vọng (Expected Outcomes)

* **Về mặt kỹ thuật:** Hoàn thiện chuyển đổi **TravelShare** thành một hệ thống phân tán chuẩn Production trên AWS Cloud với kiến trúc Event-Driven, bảo mật nhiều lớp (Private Subnet, IAM STS, Secrets Manager, OAC), tích hợp dịch vụ AI thuần AWS (S3 Direct RAG, Rekognition Vision, Comprehend + Translate), tối ưu lộ trình (Location Routes v2) và thanh toán bất đồng bộ tin cậy (SQS FIFO + DLQ + SES).
* **Về mặt giá trị nghề nghiệp:** Làm chủ quy trình thiết kế kiến trúc, ước tính FinOps, triển khai IaC kết hợp AWS Console và vận hành/gỡ lỗi thực tế trên đám mây AWS, tạo nền tảng vững chắc cho mục tiêu chinh phục chứng chỉ **AWS Certified Solutions Architect - Associate (SAA-C03)**.
