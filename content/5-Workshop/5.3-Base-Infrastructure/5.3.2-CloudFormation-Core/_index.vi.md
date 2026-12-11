---
title: "Triển khai CloudFormation & Cấu hình CloudFront"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

## Bước 1 - Upload Template CloudFormation (`ap-southeast-1`)

1. Chuyển Region trên AWS Console về **`Asia Pacific (Singapore) ap-southeast-1`**.
2. Mở **CloudFormation -> Create stack -> With new resources (standard)**.
3. Chọn **Choose an existing template -> Upload a template file**, tải lên `aws/cloudformation/travelshare-phase1-base-infra.yml` -> bấm **Next**.

![Màn hình Upload template CloudFormation Create stack](images/cfn-create-stack.png)

4. Điền **Stack name**: `travelshare-infra-production` và các **Parameters**:
   * **`DesiredCount`**: đổi từ `1` thành **`0`** cho lần khởi tạo đầu tiên *(bắt buộc để tránh `ECSService` không kéo được image do ECR chưa có Docker image và Secrets Manager chưa có giá trị thật, dẫn đến CloudFormation bị lỗi `ROLLBACK_IN_PROGRESS` và xóa lại tài nguyên như hình bên dưới)*.
   * **`AlertEmail`**: nhập email quản trị viên nhận cảnh báo CloudWatch Alarms.

![Trạng thái ROLLBACK_IN_PROGRESS khi để DesiredCount=1 lúc ECR chưa có Docker image](images/cfn-rollback-delete.png)

5. Ở bước Review, tick chọn **`I acknowledge that AWS CloudFormation might create IAM resources with custom names`** -> bấm **Submit**.

![Tiến trình khởi tạo CloudFormation Stack travelshare-infra-production](images/cfn-stack-events.png)

6. Chờ 5 - 10 phút tới khi stack đạt **`CREATE_COMPLETE`**, sau đó vào tab **Outputs** lưu lại các giá trị: `CloudFrontDomainName`, `CloudFrontDistributionId`, `FrontendBucketName`, `MediaBucketName`, `RAGKnowledgeBucketName`, `ECRRepositoryUri`, `ECSClusterName`, `ECSServiceName`, `VNPayIpnApiEndpoint`.

---

## Bước 2 - Kiểm tra 3 Amazon S3 Buckets & CloudFront Distribution

1. Mở **Amazon S3 Console (`ap-southeast-1`)** xác nhận đã có đủ 3 Private Buckets (Frontend, Media Vault và RAG Knowledge):

![3 Amazon S3 Buckets được khởi tạo tự động bởi CloudFormation](images/s3-buckets-created.png)

2. Mở **Amazon CloudFront Console (Global) -> Distributions**, chọn Distribution vừa tạo (trạng thái `Enabled`, mặc định trỏ tới domain `dXXXXX.cloudfront.net`):

![Danh sách CloudFront Distribution được tạo cho TravelShare](images/cloudfront-distribution.png)

---

## Bước 3 - Gắn Tên miền Tùy chỉnh & SSL ACM vào CloudFront

1. Trong trang chi tiết Distribution -> tab **General -> Settings -> Edit**:
   * **Alternate domain name (CNAME):** bấm **Add item** thêm `travelshare-vn.cloud-ip.cc` và `www.travelshare-vn.cloud-ip.cc` *(nếu để trống mục này, trình duyệt sẽ báo lỗi `ERR_SSL_VERSION_OR_CIPHER_MISMATCH`)*.
   * **Custom SSL certificate:** chọn chứng chỉ ACM đã `Issued` ở bước 5.3.1 -> **Save changes**.

![Gắn Alternate domain name CNAME và chứng chỉ SSL ACM vào CloudFront](images/cloudfront-edit-cname-ssl.png)

2. Quay lại **ClouDNS -> `+ Add new record` -> Type: `CNAME`**, thêm bản ghi **`Host: www`** trỏ tới **`Points to: <CloudFrontDomainName>`** (ví dụ `d22sk1cf6badnf.cloudfront.net`). *(Lưu ý: gói Free ClouDNS không có bản ghi `ALIAS` cho root domain nên người dùng sẽ truy cập qua **`https://www.travelshare-vn.cloud-ip.cc`**).*

![Thông số CloudFront Distribution sau khi gắn tên miền tùy chỉnh và chứng chỉ SSL](images/cloudfront-details.png)
