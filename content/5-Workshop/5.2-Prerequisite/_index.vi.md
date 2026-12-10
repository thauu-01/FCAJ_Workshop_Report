---
title: "Chuẩn bị & Điều kiện tiên quyết"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

Trước khi tiến hành triển khai hạ tầng thực tế lên AWS, cần chuẩn bị đầy đủ tài khoản, phân quyền, cơ sở dữ liệu và bộ công cụ trên máy cục bộ.

---

## 1. Tài khoản & Quyền hạn (Accounts & Permissions)

1. **Tài khoản AWS (AWS Account):**
   * Sử dụng IAM User có quyền `AdministratorAccess` (hoặc quyền tạo CloudFormation, VPC, ECS, ECR, S3, CloudFront, Lambda, SQS, API Gateway, Bedrock, SES, Secrets Manager, CloudWatch, SNS, ACM, IAM).
   * **Lưu ý Region cực kỳ quan trọng:**
     * Chỉ riêng bước cấp chứng chỉ SSL trên **ACM** cho CloudFront thực hiện tại **`us-east-1` (N. Virginia)**.
     * Toàn bộ hạ tầng ứng dụng, AI và Lambda triển khai tại **`ap-southeast-1` (Singapore)**.
2. **Tài khoản MongoDB Atlas (M0 Free Tier):**
   * Tạo Cluster `M0` và database `travelshare`.
   * Vào **Network Access -> Add IP Address -> Allow Access from Anywhere (`0.0.0.0/0`) -> Confirm** để cả ECS Fargate (qua NAT Gateway) lẫn 2 AWS Lambda (`imageProcessor` và `paymentWorker`) đều kết nối được qua TLS `:27017`.
   * Ghi lại chuỗi kết nối `MONGODB_URI` cho bước Secrets Manager.
3. **Tài khoản VNPay Sandbox & Tên miền:**
   * Tài khoản Merchant VNPay Sandbox để lấy `VNPAY_TMN_CODE` và `VNPAY_HASH_SECRET`.
   * Tên miền riêng (qua Route 53) hoặc tài khoản **ClouDNS Free Zone** (`cloudns.net`) miễn phí 100% để cấp HTTPS và xác minh Amazon SES.

---

## 2. Công cụ cần cài đặt trên máy cục bộ (Local Tooling)

| Công cụ | Phiên bản yêu cầu | Mục đích sử dụng trong Workshop |
| :--- | :--- | :--- |
| **Node.js & npm** | Node.js `20.x` trở lên | Cài đặt thư viện, chạy unit test (`42/42` tests) và build giao diện React 19 (`vite build`). |
| **Docker Desktop** | Bản mới nhất (Engine running) | Build Docker image backend đẩy lên Amazon ECR và chạy container `public.ecr.aws/lambda/nodejs:20` để đóng gói thư viện native `sharp` trên Amazon Linux. |
| **AWS CLI v2** | `2.x` | Đăng nhập ECR, sync Frontend `dist/` lên S3, tạo CloudFront Invalidation, kiểm tra ECS rollout và xem log CloudWatch (`aws logs tail`). |
| **Git** | `2.x` | Quản lý mã nguồn và template CloudFormation (`aws/cloudformation/travelshare-phase1-base-infra.yml`). |

---

## 3. Cài đặt & Cấu hình AWS CLI v2 (Windows PowerShell)

1. **Cài đặt AWS CLI v2 bằng `winget`:**
   ```powershell
   winget install -e --id Amazon.AWSCLI
   ```
   *(Sau khi cài đặt hoàn tất, đóng và mở lại cửa sổ PowerShell để hệ thống nhận lệnh `aws`.)*

2. **Tạo Access Key trên AWS Console:**
   * Vào **IAM -> Users -> chọn IAM User -> tab Security credentials -> Access keys -> Create access key**.
   * Chọn mục đích **Command Line Interface (CLI)**, tải file `.csv` chứa `Access Key ID` (20 ký tự bắt đầu bằng `AKIA...`) và `Secret Access Key`.

3. **Đăng nhập AWS CLI:**
   ```powershell
   aws configure
   ```
   Nhập lần lượt:
   * `AWS Access Key ID`: `<AKIA...>`
   * `AWS Secret Access Key`: `<Secret...>`
   * `Default region name`: `ap-southeast-1`
   * `Default output format`: `json`

4. **Kiểm tra trạng thái cục bộ (Local-First Check):**
   Đảm bảo mã nguồn TravelShare chạy ổn định ở chế độ Mock trước khi chuyển lên AWS:
   ```powershell
   npm --prefix backend test
   ```
   Kết quả kỳ vọng: toàn bộ **42/42 test cases pass** không phát sinh lỗi hồi quy.
