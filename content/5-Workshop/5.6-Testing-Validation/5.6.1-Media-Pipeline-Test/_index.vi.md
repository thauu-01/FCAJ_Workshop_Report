---
title: "Kiểm thử Module 1 - Media Pipeline & Rekognition"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.6.1. </b> "
---

## 1. Tải ảnh trực tiếp từ trình duyệt lên S3 (Presigned PUT URL)

Khi đăng bài viết mới trên TravelShare, trình duyệt gọi `POST /api/upload/presign` lấy Presigned PUT URL (hết hạn 5 phút) và đẩy ảnh thẳng lên `s3://<MediaBucketName>/uploads/` mà không đi qua Backend ECS:

![Tải ảnh trực tiếp từ trình duyệt lên Amazon S3 qua Presigned PUT URL](images/s3-presigned-upload.png)

---

## 2. Kiểm tra 3 kích thước WebP trên Amazon S3 (`processed/`)

Mở **Amazon S3 Console (`ap-southeast-1`) -> `<MediaBucketName>/processed/`** xác nhận **Lambda `imageProcessor`** đã tự động nén và sinh đủ 3 phiên bản kích thước `150w/`, `600w/`, `1200w/`:

![Thư mục processed trên S3 Media Vault chứa 3 kích thước 150w, 600w, 1200w](images/s3-processed-folders.png)

---

## 3. Kiểm tra Log thực thi Lambda `imageProcessor` trên CloudWatch

Chạy lệnh `aws logs tail /aws/lambda/travelshare-image-processor-production --since 30m --region ap-southeast-1` xác nhận Lambda khởi chạy thành công (`Duration: ~3457 ms`, `Max Memory Used: 142 MB`):

![Log thực thi Lambda travelshare-image-processor-production từ CloudWatch](images/lambda-image-logs.png)

---

## 4. Xác nhận Auto-Tagging & Kiểm duyệt trên MongoDB Atlas & Giao diện Web

1. Kiểm tra bản ghi bài viết trên **MongoDB Atlas (`travelshare.posts`)** xác nhận `is_moderated: true`, `moderation_labels: []` và mảng `tags` tiếng Việt đã được **Rekognition + Amazon Translate** ghi nhận tự động:

![MongoDB Atlas ghi nhận is_moderated và mảng tags tự động từ Rekognition](images/atlas-rekognition-tags.png)

2. Kiểm tra bài viết *Đà Nẵng* trên giao diện web xác nhận ảnh tải nhanh qua CloudFront OAC kèm thẻ vị trí và danh mục được gắn tự động:

![Bài viết Đà Nẵng hiển thị trên TravelShare sau khi xử lý qua S3, Lambda và CloudFront](images/post-published-tags.png)
