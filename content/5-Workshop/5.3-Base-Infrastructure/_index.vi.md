---
title: "Dựng Hạ tầng Lõi, Tên miền HTTPS & SES"
date: 2026-12-10
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

Trong bước này, em tiến hành cấu hình tên miền HTTPS (**Route 53 / ClouDNS + ACM `us-east-1`**), triển khai toàn bộ hạ tầng lõi bằng **AWS CloudFormation (`ap-southeast-1`)**, thiết lập **AWS Secrets Manager**, xác nhận **Amazon SNS** và xác minh tên miền gửi email giao dịch trên **Amazon SES**.

---

## Bước 1 - Thiết lập Tên miền & Chứng chỉ SSL ACM (`us-east-1`)

Người thực hiện có thể chọn một trong hai phương án: dùng **Amazon Route 53** (nếu đã có tên miền riêng) hoặc phương án miễn phí 100% bằng **ClouDNS Free Zone**.

### Phương án A - Dùng Amazon Route 53 Hosted Zone
1. Mở **Route 53 Console (Global) -> Hosted zones -> Create hosted zone**, nhập tên miền (ví dụ `travelshare.vn`), chọn **Public hosted zone**.
2. Sao chép 4 giá trị bản ghi `NS` cập nhật tại nhà đăng ký tên miền.

![Tạo Public Hosted Zone trên Amazon Route 53](images/route53-hosted-zone.png)

### Phương án B - Miễn phí 100% bằng ClouDNS Free Zone + ACM (`us-east-1`)
1. Đăng ký tài khoản miễn phí tại `cloudns.net` -> **Create Zone -> Free zone**, tạo tên miền `travelshare-vn.cloud-ip.cc` (bỏ chọn `Activate Dynamic DNS`).
2. Chuyển Region trên AWS Console sang **`us-east-1` (N. Virginia)** -> mở **AWS Certificate Manager (ACM) -> Request -> Public certificate**:
   * Nhập đủ 2 tên miền: `travelshare-vn.cloud-ip.cc` và `www.travelshare-vn.cloud-ip.cc`.
   * Chọn phương thức **DNS validation -> Request**.
3. Copy cả **2 bản ghi CNAME** xác thực từ ACM sang ClouDNS (*lưu ý xóa đuôi `.travelshare-vn.cloud-ip.cc.` ở ô Host vì ClouDNS tự nối sẵn*).
4. Chờ 3 - 5 phút tải lại ACM đến khi trạng thái chuyển thành **`Issued`**:

![Chứng chỉ SSL trên AWS Certificate Manager (us-east-1) đạt trạng thái Issued](images/acm-certificate-issued.png)

*(Sau khi tạo CloudFront ở Bước 2, vào **CloudFront -> Distribution -> Settings -> Edit**, điền cả 2 tên miền vào **Alternate domain name (CNAME)**, chọn chứng chỉ ACM vừa `Issued`, rồi thêm bản ghi `CNAME www -> <CloudFrontDomainName>` trên ClouDNS để truy cập tại `https://www.travelshare-vn.cloud-ip.cc`.)*

---

## Bước 2 - Triển khai Hạ tầng Lõi qua CloudFormation Console (`ap-southeast-1`)

1. Chuyển Region trên AWS Console về **`Asia Pacific (Singapore) ap-southeast-1`**.
2. Vào **CloudFormation -> Create stack -> With new resources (standard) -> Upload a template file**, chọn file `aws/cloudformation/travelshare-phase1-base-infra.yml`.
3. Đặt **Stack name**: `travelshare-infra-production` và cấu hình **Parameters**:
   * **`DesiredCount`**: đổi từ `1` thành **`0`** cho lần tạo đầu tiên *(tránh Stack bị treo ở `ECSService` do ECR chưa có Docker image và Secrets Manager chưa có giá trị thật)*.
   * **`AlertEmail`**: nhập email quản trị viên để nhận cảnh báo từ CloudWatch Alarms qua SNS.
4. Ở bước cuối, tick **`I acknowledge that AWS CloudFormation might create IAM resources with custom names`** -> bấm **Submit** và chờ 5 - 10 phút đến khi trạng thái đạt **`CREATE_COMPLETE`**.

![Tiến trình khởi tạo tài nguyên CloudFormation Stack travelshare-infra-production](images/cfn-stack-events.png)

5. Mở tab **Outputs** của stack để lưu lại các giá trị quan trọng: `CloudFrontDomainName`, `CloudFrontDistributionId`, `FrontendBucketName`, `MediaBucketName`, `RAGKnowledgeBucketName`, `ECRRepositoryUri`, `ECSClusterName`, `ECSServiceName`, `VNPayIpnApiEndpoint`.

---

## Bước 3 - Điền Secrets Manager & Xác nhận Email Cảnh báo SNS

1. **AWS Secrets Manager (`ap-southeast-1`):**
   * Mở secret `travelshare/production/credentials` -> **Retrieve secret value -> Edit**.
   * Thay các giá trị giữ chỗ `PENDING_CONFIG` bằng thông số thật: `MONGODB_URI`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, `ADMIN_SECRET_KEY`, `VNPAY_TMN_CODE`, `VNPAY_HASH_SECRET` -> bấm **Save**.
2. **Amazon SNS:**
   * Kiểm tra hộp thư của `AlertEmail`, mở email từ **AWS Notifications** và bấm **Confirm subscription** để kích hoạt nhận cảnh báo tự động.

---

## Bước 4 - Xác minh Tên miền Amazon SES & Xin Production Access

1. Mở **Amazon SES Console (`ap-southeast-1`) -> Identities -> Create identity**:
   * Chọn **Domain** -> nhập `travelshare-vn.cloud-ip.cc`.
   * Giữ **Easy DKIM** và **RSA_2048_BIT**; nếu dùng ClouDNS thì bỏ tick `Publish DNS records to Route53` -> bấm **Create identity**.
2. Copy **3 bản ghi `CNAME` DKIM** sang ClouDNS (bỏ đuôi `.travelshare-vn.cloud-ip.cc` ở ô Host) và bổ sung thêm 2 bản ghi `TXT` (**SPF**: `v=spf1 include:amazonses.com ~all`, **DMARC**: `_dmarc` -> `v=DMARC1; p=none;`).

![Cấu hình Easy DKIM và 3 bản ghi CNAME xác thực trên Amazon SES](images/ses-dkim-records.png)

3. Sau khi trạng thái Identity chuyển thành **`Verified`**, vào **SES -> Account dashboard -> Request production access** để thoát khỏi Sandbox:
   * **Mail type:** `Transactional`
   * **Website URL:** `https://www.travelshare-vn.cloud-ip.cc`
   * Mô tả rõ hệ thống chỉ gửi email giao dịch theo hành động người dùng (OTP 6 số đăng ký/quên mật khẩu và hóa đơn điện tử VNPay, lưu lượng `< 200` email/ngày) -> tick xác nhận -> bấm **Submit request**.

![Gửi yêu cầu mở Production Access trên Amazon SES](images/ses-production-access.png)
