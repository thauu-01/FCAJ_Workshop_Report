---
title: "Tên miền & Chứng chỉ SSL ACM"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
---

Trong bước này, anh/bạn chuẩn bị tên miền và xin chứng chỉ SSL/TLS miễn phí từ **AWS Certificate Manager (ACM)** tại **`us-east-1`** để gắn cho CloudFront Distribution.

---

## Phương án A - Dùng Amazon Route 53 Hosted Zone

1. Mở **Route 53 Console (Global) -> Hosted zones -> Create hosted zone**.
2. Nhập tên miền (ví dụ `travelshare.vn`), chọn **Public hosted zone** -> bấm **Create hosted zone**.
3. Ghi lại **`Hosted zone ID`** và cập nhật 4 bản ghi **`NS`** sang nhà đăng ký tên miền.

![Tạo Public Hosted Zone trên Amazon Route 53](images/route53-hosted-zone.png)

*(Lưu ý: Route 53 không hỗ trợ đăng ký trực tiếp tên miền `.vn` và phí đăng ký tên miền mới trên Route 53 không trừ vào AWS Credits. Nếu muốn triển khai miễn phí 100%, sử dụng Phương án B bên dưới.)*

---

## Phương án B - Miễn phí 100% bằng ClouDNS Free Zone + ACM (`us-east-1`)

### Bước 1 - Tạo Free Domain trên ClouDNS
1. Đăng ký tài khoản miễn phí tại `cloudns.net` -> vào Dashboard bấm **Create Zone -> Free zone**.
2. Nhập tên miền `travelshare-vn`, chọn đuôi miễn phí `.cloud-ip.cc`, **bỏ tick `Activate Dynamic DNS`** -> bấm **CREATE**.

![Tạo tên miền miễn phí travelshare-vn.cloud-ip.cc trên ClouDNS Free Zone](images/cloudns-create-zone.png)

### Bước 2 - Yêu cầu Chứng chỉ SSL trên ACM (`us-east-1`)
1. Chuyển Region trên góc phải AWS Console sang **`US East (N. Virginia) us-east-1`** *(bắt buộc cho CloudFront)*.
2. Mở **Certificate Manager (ACM) -> Request -> Public certificate -> Next**.
3. Mục **Domain names**: nhập **2 tên miền** là `travelshare-vn.cloud-ip.cc` và `www.travelshare-vn.cloud-ip.cc`, chọn **DNS validation -> Request**.
4. Mở chi tiết chứng chỉ vừa tạo -> tại bảng **Domain validation (2)** lấy 2 cặp bản ghi `CNAME name` và `CNAME value`:

![Bảng CNAME validation cho 2 tên miền trên AWS Certificate Manager](images/acm-validation-cname.png)

### Bước 3 - Thêm 2 bản ghi CNAME xác thực vào ClouDNS
1. Quay lại **ClouDNS -> `+ Add new record` -> Type: `CNAME`**.
2. Dán phần đầu của `CNAME name` vào ô **Host** *(bắt buộc xóa đuôi `.travelshare-vn.cloud-ip.cc.` ở cuối vì ClouDNS tự nối sẵn)* và dán `CNAME value` vào ô **Points to** (bỏ dấu chấm `.` cuối nếu có) -> **Save**:

![Quản lý bản ghi DNS và xác thực CNAME trên ClouDNS](images/cloudns-zone-records.png)

3. Chờ 3 - 5 phút tải lại ACM đến khi trạng thái chuyển thành **`Issued`**:

![Chứng chỉ SSL trên AWS Certificate Manager đạt trạng thái Issued](images/acm-certificate-issued.png)
