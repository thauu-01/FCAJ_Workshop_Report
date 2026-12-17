---
title: "Tài khoản, Quyền hạn IAM & Cơ sở dữ liệu"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.2.1. </b> "
---

## 1. Tài khoản AWS & Quyền hạn IAM

1. Đăng nhập [AWS Management Console](https://console.aws.amazon.com/) bằng IAM User có quyền AdministratorAccess để có thể tạo CloudFormation Stack, IAM Roles, VPC, ECS Fargate, S3, CloudFront, Lambda, SQS, API Gateway, Rekognition, Comprehend, Translate, Location Service, SES, Secrets Manager, CloudWatch, SNS và ACM.
2. **Quy tắc chọn Region xuyên suốt Workshop:**
   * Chỉ bước xin chứng chỉ SSL trên **ACM** cho CloudFront thực hiện tại **us-east-1 (N. Virginia)**.
   * Toàn bộ hạ tầng chính, dịch vụ AI (Comprehend, Rekognition, Translate), Lambda và CloudWatch triển khai tại **ap-southeast-1 (Singapore)**.
3. **Tạo Access Key & Bật MFA bảo mật tài khoản AWS:**
   * Bật **Multi-factor authentication (MFA)** để bảo vệ tài khoản khỏi truy cập trái phép.
   * Vào **IAM -> Security credentials -> Access keys -> Create access key**, chọn mục đích **Command Line Interface (CLI)**, lưu file .csv chứa Access Key ID (AKIA...) và Secret Access Key:

![Trang IAM Security credentials hiển thị MFA và Access key đang hoạt động](images/iam-security-credentials.jpg)

---

## 2. Cấu hình MongoDB Atlas (M0 Free Tier)

1. Đăng nhập MongoDB Atlas, khởi tạo Cluster M0 và database travelshare.
2. Mở menu **Network Access -> Add IP Address -> Allow Access from Anywhere (`0.0.0.0/0`) -> Confirm** để cả ECS Fargate (đi qua NAT Gateway) lẫn 2 AWS Lambda (imageProcessor, paymentWorker) đều kết nối được qua TLS :27017.
3. Lưu lại chuỗi kết nối `MONGODB_URI` để nạp vào **AWS Secrets Manager** ở mục 5.3.3.

---

## 3. Tài khoản VNPay Sandbox & Tên miền

* Đăng ký thông số Merchant Test VNPay để lấy `VNPAY_TMN_CODE` và `VNPAY_HASH_SECRET`.
* Chuẩn bị một tên miền riêng (Route 53) hoặc đăng ký miễn phí 100% trên **ClouDNS Free Zone** (cloudns.net) để gắn HTTPS và xác minh Amazon SES.
