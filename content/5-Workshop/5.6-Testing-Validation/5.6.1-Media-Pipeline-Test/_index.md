---
title: "Module 1 Test - Media Pipeline & Rekognition"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.6.1. </b> "
---

## 1. Direct Browser-to-S3 Upload (Presigned PUT URL)

When publishing a new post on TravelShare, the browser fetches a 5-minute Presigned PUT URL (`POST /api/upload/presign`) and uploads the image directly to `s3://<MediaBucketName>/uploads/`, bypassing the ECS backend:

![Direct image upload to Amazon S3 via Presigned PUT URL](images/s3-presigned-upload.png)

---

## 2. Verifying 3 WebP Variants in Amazon S3 (`processed/`)

In **Amazon S3 Console (`ap-southeast-1`) -> `<MediaBucketName>/processed/`**, **Lambda `imageProcessor`** automatically generates `150w/`, `600w/`, and `1200w/` resized variants:

![S3 Media Vault processed folders containing 150w, 600w, and 1200w variants](images/s3-processed-folders.png)

---

## 3. Verifying `imageProcessor` Execution Logs in CloudWatch

Running `aws logs tail /aws/lambda/travelshare-image-processor-production --since 30m --region ap-southeast-1` confirms successful invocation (`Duration: ~3457 ms`, `Max Memory Used: 142 MB`):

![CloudWatch execution logs for travelshare-image-processor-production](images/lambda-image-logs.png)

---

## 4. Verifying Auto-Tagging & Moderation in MongoDB Atlas & Live UI

1. Inspecting **MongoDB Atlas (`travelshare.posts`)** verifies `is_moderated: true`, `moderation_labels: []`, and auto-populated Vietnamese `tags` produced by **Rekognition + Amazon Translate**:

![MongoDB Atlas recording is_moderated and auto-generated Rekognition tags](images/atlas-rekognition-tags.png)

2. Opening the published *Da Nang* post confirms fast media delivery via CloudFront OAC along with automated categorization:

![Published Da Nang post served via CloudFront after Lambda media processing](images/post-published-tags.png)
