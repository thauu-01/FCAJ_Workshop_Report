---
title: "Cấu hình Bedrock RAG & Đóng gói AWS Lambda"
date: 2026-12-10
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

Trong bước này, em kích hoạt mô hình **Amazon Bedrock (Claude Haiku 4.5)**, nạp 12 bộ cẩm nang du lịch Việt Nam vào **Bedrock Knowledge Base (Amazon S3 Vectors)**, đồng thời đóng gói và triển khai 2 hàm **AWS Lambda** (`imageProcessor` và `paymentWorker`) bằng Docker Amazon Linux.

---

## Bước 1 - Kích hoạt Amazon Bedrock & Tạo Knowledge Base (S3 Vectors)

### 1.1. Mở quyền truy cập Model Claude Haiku 4.5 (`ap-southeast-1`)
1. Mở **Amazon Bedrock Console (`ap-southeast-1`) -> Model access** (hoặc **Playgrounds -> Chat/Text**).
2. Kích hoạt quyền gọi **Anthropic Claude Haiku 4.5** (`global.anthropic.claude-haiku-4-5-20251001-v1:0`) và thử gửi một câu hỏi mẫu trên Chat Playground để xác nhận model phản hồi bình thường.

### 1.2. Upload 12 file Cẩm nang Du lịch Việt Nam lên S3
1. Mở **Amazon S3 Console (`ap-southeast-1`)** -> truy cập bucket `<RAGKnowledgeBucketName>`.
2. Tạo thư mục `travel-guides/` và tải lên toàn bộ **12 file Markdown** trong `aws/rag-data/` (chứa địa chỉ, giá vé, giờ mở cửa và ẩm thực đặc sản của các tỉnh thành như Đà Nẵng, Phú Quốc, Đà Lạt, Hà Nội, TP.HCM...).
   *(Hoặc chạy nhanh bằng AWS CLI:)*
   ```powershell
   aws s3 sync .\aws\rag-data s3://<RAGKnowledgeBucketName>/travel-guides/ --region ap-southeast-1
   ```

### 1.3. Khởi tạo & Sync Bedrock Knowledge Base
1. Quay lại **Amazon Bedrock Console -> Build -> Knowledge bases -> Create -> Knowledge base with vector store**.
2. Đặt tên `travelshare-vn-guides-kb` -> chọn nguồn dữ liệu **Amazon S3** trỏ tới `s3://<RAGKnowledgeBucketName>/travel-guides/`.
3. Cấu hình Embeddings & Vector Store:
   * **Embeddings model:** `Titan Text Embeddings v2`
   * **Vector database:** chọn **Quick create a new vector store -> Amazon S3 Vectors** *(chi phí cực thấp, tránh chọn OpenSearch Serverless vì tốn hàng trăm USD/tháng)*.
4. Bấm **Create knowledge base**, sau khi tạo xong mở tab **Data source -> Sync** đến khi báo **Complete** và sao chép **`Knowledge Base ID`** để điền vào ECS ở mục 5.5.

---

## Bước 2 - Đóng gói 2 AWS Lambda bằng Docker Amazon Linux

{{% notice warning %}}
**Lưu ý kỹ thuật quan trọng trên Windows:** Thư viện xử lý ảnh **`sharp`** trong `imageProcessor` biên dịch binary theo hệ điều hành. Nếu chạy `npm install` trực tiếp trên Windows rồi nén ZIP, AWS Lambda (chạy Amazon Linux) sẽ báo lỗi runtime. Ngoài ra cần thêm **`--entrypoint npm`** cho image `public.ecr.aws/lambda/nodejs:20` và xóa `node_modules\.bin` trước khi dùng `Compress-Archive` để tránh lỗi symlink `PermissionDenied`.
{{% /notice %}}

Chạy các lệnh sau trong PowerShell tại thư mục gốc dự án (`d:\1`):

```powershell
# 1. Đóng gói imageProcessor (Sharp + Rekognition + Translate + MongoDB)
Push-Location .\aws\lambda\imageProcessor
docker run --rm --entrypoint npm -v "${PWD}:/var/task" -w /var/task public.ecr.aws/lambda/nodejs:20 install --omit=dev
Pop-Location
Remove-Item -Recurse -Force .\aws\lambda\imageProcessor\node_modules\.bin -ErrorAction SilentlyContinue
Compress-Archive -Path .\aws\lambda\imageProcessor\* -DestinationPath .\aws\lambda\imageProcessor.zip -Force

# 2. Đóng gói paymentWorker (SQS FIFO + Idempotent Credit + Amazon SES)
Push-Location .\aws\lambda\paymentWorker
docker run --rm --entrypoint npm -v "${PWD}:/var/task" -w /var/task public.ecr.aws/lambda/nodejs:20 install --omit=dev
Pop-Location
Remove-Item -Recurse -Force .\aws\lambda\paymentWorker\node_modules\.bin -ErrorAction SilentlyContinue
Compress-Archive -Path .\aws\lambda\paymentWorker\* -DestinationPath .\aws\lambda\paymentWorker.zip -Force
```

---

## Bước 3 - Upload ZIP & Cấu hình Handler trên Lambda Console

### 3.1. Cấu hình `travelshare-image-processor-production`
1. Mở **AWS Lambda Console (`ap-southeast-1`) -> Functions -> `travelshare-image-processor-production`**.
2. Tab **Code -> Upload from -> .zip file** -> chọn `imageProcessor.zip` -> **Save**.
3. Mục **Runtime settings -> Edit** -> đổi **Handler** từ `index.handler` sang **`handler.handler`** -> **Save**.
4. Tab **Configuration -> Environment variables -> Edit** -> thêm biến `MONGODB_URI` trỏ tới MongoDB Atlas -> **Save**.

### 3.2. Cấu hình `travelshare-payment-worker-production`
1. Mở **AWS Lambda Console -> Functions -> `travelshare-payment-worker-production`**.
2. Tab **Code -> Upload from -> .zip file** -> chọn `paymentWorker.zip` -> **Save**.
3. Mục **Runtime settings -> Edit** -> đổi **Handler** sang **`handler.handler`** -> **Save**.
4. Tab **Configuration -> Environment variables -> Edit** -> thêm các biến:
   * `MONGODB_URI`: `<chuỗi kết nối MongoDB Atlas>`
   * `VNPAY_HASH_SECRET`: `<VNPay Hash Secret>`
   * `SES_DOMAIN`: `travelshare-vn.cloud-ip.cc`
   * `SES_FROM_EMAIL`: `TravelShare <noreply@travelshare-vn.cloud-ip.cc>`
   * `REQUIRE_VNPAY_SIGNATURE`: **`false`** *(quan trọng: giúp Lambda chấp nhận payload nội bộ đã được ECS Backend xác thực chữ ký VNPay trước khi đẩy vào SQS FIFO, tránh treo màn hình "Đang xử lý giao dịch"; nếu payload từ API Gateway có kèm `vnp_SecureHash`, Lambda vẫn tự động kiểm tra chữ ký HMAC-SHA512)*.
