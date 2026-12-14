---
title: "Đóng gói Docker Linux & Cấu hình 2 Lambda Workers"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

## Bước 1 - Đóng gói 2 file ZIP bằng Docker Amazon Linux

{{% notice warning %}}
**Lưu ý trên Windows:** Thư viện **sharp** trong imageProcessor phụ thuộc binary hệ điều hành. Bắt buộc cài node_modules trong container **`public.ecr.aws/lambda/nodejs:20`** (ghi đè `--entrypoint npm`) và xóa `node_modules\.bin` trước khi nén `Compress-Archive` để tránh lỗi symlink PermissionDenied.
{{% /notice %}}

Chạy các lệnh sau trong PowerShell tại thư mục gốc `d:\1`:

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

## Bước 2 - Upload Code & Cấu hình ImageProcessorFunction

1. Mở **AWS Lambda Console (ap-southeast-1) -> Functions -> `travelshare-image-processor-production`**.
2. Tab **Code -> Update -> Update from a .zip file** -> chọn `imageProcessor.zip` -> **Save**:

![Upload file imageProcessor.zip trong tab Code của Lambda travelshare-image-processor-production](images/lambda-image-processor-upload.png)

3. Mục **Runtime settings -> Edit** -> đổi **Handler** từ `index.handler` thành **`handler.handler`** -> **Save**.
4. Tab **Configuration -> Environment variables -> Edit** -> thêm biến `MONGODB_URI` -> **Save**:

![Cấu hình S3 trigger và biến môi trường MONGODB_URI trên Lambda travelshare-image-processor-production](images/lambda-image-processor-env.png)

---

## Bước 3 - Upload Code & Cấu hình PaymentWorkerFunction

1. Mở **`travelshare-payment-worker-production`**, xác nhận Trigger đã gắn sẵn với hàng đợi **SQS FIFO**:

![Tổng quan Lambda travelshare-payment-worker-production kết nối trigger SQS FIFO](images/lambda-payment-worker-sqs.png)

2. Tab **Code -> Update from -> .zip file** -> tải lên `paymentWorker.zip`, sau đó đổi **Handler** sang **`handler.handler`**:

![Chọn Update from a .zip file trong tab Code của AWS Lambda Console](images/lambda-upload-zip.png)
3. Tab **Configuration -> Environment variables -> Edit** -> thêm đầy đủ các biến:
   * `MONGODB_URI` & `VNPAY_HASH_SECRET`
   * `SES_DOMAIN`: `travelshare-vn.cloud-ip.cc`
   * `SES_FROM_EMAIL`: `TravelShare <noreply@travelshare-vn.cloud-ip.cc>`
   * `REQUIRE_VNPAY_SIGNATURE`: **`false`** *(bắt buộc đặt `false` khi ECS Backend đã verify chữ ký VNPay và đẩy JSON nội bộ qua SQS FIFO; nếu webhook đến từ API Gateway kèm `vnp_SecureHash`, Lambda vẫn tự động kiểm tra chữ ký HMAC)*.

![Cấu hình Environment variables trên Lambda travelshare-payment-worker-production](images/lambda-env-vars.png)
