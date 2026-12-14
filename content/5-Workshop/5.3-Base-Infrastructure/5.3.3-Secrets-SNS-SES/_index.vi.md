---
title: "Secrets Manager, SNS Alert & Xác minh Amazon SES"
date: 2026-12-10
weight: 3
chapter: false
pre: " <b> 5.3.3. </b> "
---

## Bước 1 - Điền thông tin bí mật vào AWS Secrets Manager

1. Mở **AWS Secrets Manager Console (`ap-southeast-1`)** -> chọn secret **`travelshare/production/credentials`**:

![Chi tiết Secret travelshare/production/credentials trên AWS Secrets Manager](images/secrets-manager-overview.png)

2. Bấm **Retrieve secret value -> Edit**, thay các giá trị giữ chỗ `PENDING_CONFIG` bằng dữ liệu thật:
   * `MONGODB_URI`: chuỗi kết nối MongoDB Atlas M0.
   * `JWT_SECRET`, `JWT_REFRESH_SECRET`, `ADMIN_SECRET_KEY`: chuỗi bảo mật ngẫu nhiên `>= 32` ký tự.
   * `VNPAY_TMN_CODE`, `VNPAY_HASH_SECRET`: thông số Merchant VNPay Sandbox.
3. Bấm **Save** *(lưu ý các giá trị bí mật trong ảnh minh họa bên dưới đã được làm mờ để đảm bảo an toàn)*:

![Cập nhật giá trị bí mật trên cửa sổ Edit secret value của AWS Secrets Manager](images/secrets-manager-edit.png)

---

## Bước 2 - Xác nhận Email Cảnh báo Amazon SNS

Kiểm tra hộp thư của `AlertEmail` đã nhập ở CloudFormation -> mở email có tiêu đề **AWS Notification - Subscription Confirmation** và bấm **Confirm subscription** để kích hoạt luồng nhận cảnh báo từ CloudWatch Alarms:

![Email xác nhận đăng ký nhận cảnh báo từ Amazon SNS Topic travelshare-admin-alerts-production](images/sns-confirm-subscription.png)

---

## Bước 3 - Tạo Identity & Xác minh Easy DKIM trên Amazon SES

1. Mở **Amazon SES Console (`ap-southeast-1`) -> Identities -> Create identity**.
2. Chọn **Domain** -> nhập `travelshare-vn.cloud-ip.cc`, giữ cấu hình **Easy DKIM** và **RSA_2048_BIT** *(nếu dùng ClouDNS thì bỏ tick `Publish DNS records to Route53`)* -> bấm **Create identity**.

![Tạo Domain Identity với Easy DKIM trên Amazon SES](images/ses-create-identity.png)

3. Sao chép **3 bản ghi `CNAME` DKIM** sang ClouDNS (*xóa đuôi `.travelshare-vn.cloud-ip.cc` ở ô Host*) và thêm 2 bản ghi `TXT`:
   * **SPF:** Type `TXT`, Host *(để trống)*, Points to: `v=spf1 include:amazonses.com ~all`
   * **DMARC:** Type `TXT`, Host `_dmarc`, Points to: `v=DMARC1; p=none;`

![3 bản ghi CNAME DKIM được Amazon SES cấp để cấu hình DNS](images/ses-dkim-records.png)

*(Trường hợp chạy thử trong chế độ Sandbox chưa gắn tên miền, Amazon SES cho phép xác minh nhanh bằng địa chỉ email cá nhân qua liên kết xác nhận gửi về Gmail như hình dưới:)*

![Email xác minh địa chỉ người gửi từ Amazon SES tại ap-southeast-1](images/ses-email-verification-request.png)

---

## Bước 4 - Xin Production Access trên Amazon SES

1. Khi trạng thái Identity chuyển thành **`Verified`**, mở **SES -> Account dashboard** (hoặc **Get set up**) -> bấm **Request production access**.

![Amazon SES Dashboard xác nhận Identity Verified và sẵn sàng xin Production Access](images/ses-verified-dashboard.png)

2. Điền thông tin đăng ký thoát Sandbox để gửi được email OTP & hóa đơn tới mọi người dùng:
   * **Mail type:** `Transactional`
   * **Website URL:** `https://www.travelshare-vn.cloud-ip.cc`
   * **Use case description:** Nêu rõ chỉ gửi email giao dịch theo thao tác người dùng (OTP 6 số đăng ký/quên mật khẩu và hóa đơn VNPay, `< 200` email/ngày).
   * Tick chọn **Acknowledgement** -> bấm **Submit request**.

![Gửi yêu cầu mở Production Access trên Amazon SES](images/ses-production-access.png)
