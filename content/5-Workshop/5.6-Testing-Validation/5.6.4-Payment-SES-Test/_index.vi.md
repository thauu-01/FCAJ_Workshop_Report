---
title: "Kiểm thử Module 5 - Thanh toán VNPay & Amazon SES"
date: 2026-12-10
weight: 4
chapter: false
pre: " <b> 5.6.4. </b> "
---

## 1. Thanh toán VNPay Sandbox & Xử lý Bất đồng bộ qua SQS FIFO + Lambda

1. Khi hết lượt AI (hoặc bấm + Nạp thêm lượt), người dùng chọn gói 5 Lượt VIP - 50.000 VNĐ và thực hiện thanh toán qua cổng VNPay Sandbox (thẻ test NCB):

![Thanh toán gói 5 lượt VIP qua cổng VNPay Sandbox](images/vnpay-checkout.png)

2. Sau khi xác nhận OTP ngân hàng test, máy chủ VNPay gọi IPN tới **API Gateway (HTTP API)** (hoặc ECS xác thực `/payment/vnpay-return`) đẩy vào **Amazon SQS FIFO** (dùng `MessageDeduplicationId = txnRef` để chống trùng lặp) cho **Lambda `travelshare-payment-worker-production`** cộng **+5 lượt AI VIP** và hiển thị **"Thanh Toán Thành Công"**:

![Xác nhận thanh toán thành công và cộng 5 lượt VIP từ SQS FIFO](images/vnpay-success.png)

3. Kiểm tra trang **Admin Panel -> Lịch sử giao dịch** xác nhận các giao dịch được ghi nhận đầy đủ (8 đơn - 40 lượt - 400.000 đ):

![Trang Admin Panel thống kê lịch sử giao dịch VNPay thành công](images/admin-transactions.png)

---

## 2. Kiểm thử Gửi Email OTP & Hóa đơn Điện tử qua Amazon SES

1. **Email OTP 6 số (Đăng ký & Quên mật khẩu):** Người dùng nhận mã OTP gửi từ `noreply@travelshare-vn.cloud-ip.cc` trực tiếp vào Hộp thư đến (ví dụ mã OTP `9 8 1 4 9 5`) và nhập xác thực trên giao diện web (hiệu lực 10 phút):

![Giao diện xác thực mã OTP 6 số qua Amazon SES](images/ses-otp-verify-ui.png)

![Email mã OTP đặt lại mật khẩu gửi thành công vào Hộp thư đến từ Amazon SES](images/ses-otp-email.png)

2. **Email Hóa đơn Điện tử VNPay:** Ngay khi Lambda paymentWorker cộng credit thành công, hệ thống tự động gọi **Amazon SES** gửi email xác nhận giao dịch vào Hộp thư đến kèm mã đơn (ví dụ `#TS17972359497276`), số lượt AI nhận được và tổng tiền:

![Email hóa đơn giao dịch VNPay gửi tự động qua Amazon SES](images/ses-einvoice-email.png)

3. **Chỉ số gửi email Amazon SES (Account Dashboard):** Kiểm tra biểu đồ thống kê thực tế tại ap-southeast-1 cho thấy các lượt gửi email thành công (Sends), tỷ lệ bị từ chối (Rejects) bằng 0% và tỷ lệ gửi thành công ổn định sau khi kích hoạt Production Access + DKIM/SPF/DMARC:

![Bảng chỉ số Sends và Rejects trên Amazon SES Account Dashboard](images/ses-account-metrics.png)
