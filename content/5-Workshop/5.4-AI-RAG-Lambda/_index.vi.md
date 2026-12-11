---
title: "Cấu hình Bedrock RAG & Đóng gói AWS Lambda"
date: 2026-12-10
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

Phần này hướng dẫn kích hoạt **Amazon Bedrock (Claude Haiku 4.5)**, đồng bộ dữ liệu cẩm nang du lịch Việt Nam vào **Bedrock Knowledge Base (Amazon S3 Vectors)** và đóng gói mã nguồn 2 hàm **AWS Lambda** (`imageProcessor` và `paymentWorker`) tương thích Linux runtime.

#### Các bước thực hành chi tiết:
1. [5.4.1. Kích hoạt Amazon Bedrock & Đồng bộ Knowledge Base](5.4.1-Bedrock-KnowledgeBase/)
2. [5.4.2. Đóng gói Docker Linux & Cấu hình 2 Lambda Workers](5.4.2-Lambda-Packaging-Deploy/)
