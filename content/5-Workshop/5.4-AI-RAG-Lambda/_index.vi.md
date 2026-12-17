---
title: "Cấu hình S3 RAG, Dịch vụ AI AWS & Đóng gói Lambda"
date: 2026-12-10
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

Phần này hướng dẫn tải 12 bộ cẩm nang du lịch Việt Nam lên **Amazon S3 (`RAGKnowledgeBucket`)**, cấp quyền IAM cho tổ hợp dịch vụ AI thuần AWS (**Amazon Comprehend**, **Amazon Rekognition**, **Amazon Translate** - thay thế Amazon Bedrock để tránh giới hạn quota 429), và đóng gói mã nguồn 2 hàm **AWS Lambda** (imageProcessor và paymentWorker) tương thích Linux runtime.

#### Các bước thực hành chi tiết:
1. [5.4.1. Cấu hình S3 RAG & Quyền IAM Dịch vụ AI AWS](5.4.1-Bedrock-KnowledgeBase/)
2. [5.4.2. Đóng gói Docker Linux & Cấu hình 2 Lambda Workers](5.4.2-Lambda-Packaging-Deploy/)
