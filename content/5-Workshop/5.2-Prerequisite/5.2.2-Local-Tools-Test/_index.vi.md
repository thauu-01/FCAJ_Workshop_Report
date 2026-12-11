---
title: "Cài đặt Công cụ Cục bộ & Kiểm thử Local-First"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.2.2. </b> "
---

## 1. Bộ công cụ cần thiết trên máy cục bộ

| Công cụ | Phiên bản | Vai trò |
| :--- | :--- | :--- |
| **Node.js & npm** | `20.x`+ | Cài đặt package, chạy unit/integration tests và build React 19 SPA. |
| **Docker Desktop** | Mới nhất (Engine running) | Build Backend image push lên ECR và đóng gói binary Linux cho Lambda (`sharp`). |
| **AWS CLI v2** | `2.x` | Đăng nhập ECR, sync Frontend S3, xóa cache CloudFront và xem CloudWatch Logs. |
| **Git** | `2.x` | Quản lý mã nguồn và template CloudFormation (`aws/cloudformation/travelshare-phase1-base-infra.yml`). |

---

## 2. Cài đặt & Cấu hình AWS CLI v2 trên Windows PowerShell

1. Chạy lệnh cài đặt AWS CLI v2 qua `winget`:
   ```powershell
   winget install -e --id Amazon.AWSCLI
   ```

![Cài đặt AWS CLI v2 thành công trên Windows PowerShell](images/aws-cli-install.png)

2. Mở lại PowerShell và đăng nhập bằng Access Key đã tạo ở bước 5.2.1:
   ```powershell
   aws configure
   # AWS Access Key ID: <AKIA...>
   # AWS Secret Access Key: <Secret...>
   # Default region name: ap-southeast-1
   # Default output format: json
   ```

3. Kiểm tra Docker Desktop đang ở trạng thái Engine Running để sẵn sàng build image `travelshare-backend` và chạy container `public.ecr.aws/lambda/nodejs:20`:

![Docker Desktop quản lý image travelshare-backend trên máy cục bộ](images/docker-desktop-image.png)

---

## 3. Kiểm thử Local-First Mock trước khi lên AWS

Chạy bộ test tự động ở chế độ `USE_AWS_MOCK=true` để xác nhận toàn bộ nghiệp vụ Backend (Presigned URL, Rekognition Mock, Bedrock Mock, Location Mock, SQS/SES Mock) hoạt động chuẩn xác:

```powershell
npm --prefix backend test
```

Kết quả kỳ vọng: **42/42 test cases pass** hoàn toàn.
