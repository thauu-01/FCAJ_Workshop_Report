---
title: "Build React SPA, Sync S3 & Xóa Cache CloudFront"
date: 2026-12-10
weight: 3
chapter: false
pre: " <b> 5.5.3. </b> "
---

## Bước 1 - Cấu hình `frontend/.env.production`

Đảm bảo bản build React gọi API qua cùng domain HTTPS của CloudFront (tránh lỗi CORS gọi nhầm `http://localhost:5000` từ file `.env` cục bộ):

```env
VITE_API_URL=/api
VITE_SOCKET_URL=
```

---

## Bước 2 - Build, Sync S3 & Tạo CloudFront Invalidation

{{% notice warning %}}
**Tránh lỗi `403 Access Denied`:** Không kéo-thả cả thư mục `dist/` lên S3 Console vì sẽ tạo cấu trúc `dist/index.html`. Luôn dùng lệnh `aws s3 sync ./frontend/dist s3://<FrontendBucketName> --delete` để đặt `index.html` ở ngoài cùng gốc bucket, sau đó xóa cache CloudFront với `/*`.
{{% /notice %}}

Chạy các lệnh sau trong PowerShell tại `d:\1`:

```powershell
# 1. Build gói tĩnh React 19 SPA
npm --prefix frontend run build

# 2. Đồng bộ nội dung dist/ vào gốc S3 Frontend Bucket
aws s3 sync ./frontend/dist s3://<FrontendBucketName> --delete

# 3. Xóa cache CloudFront để nhận bản giao diện mới ngay lập tức
aws cloudfront create-invalidation --distribution-id <CloudFrontDistributionId> --paths "/*"
```

![Tạo CloudFront Invalidation /* thành công qua AWS CLI](images/cloudfront-invalidation.png)

---

## Bước 3 - Kiểm tra DNS & Endpoint Sức khỏe Backend

```powershell
Resolve-DnsName www.travelshare-vn.cloud-ip.cc
curl.exe -I https://www.travelshare-vn.cloud-ip.cc/api/health
```

Kết quả mong đợi: **`HTTP/2 200`** trả về qua `server: cloudfront`.
