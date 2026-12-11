---
title: "Kích hoạt Amazon Bedrock & Knowledge Base"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

## Bước 1 - Kích hoạt Model Claude Haiku 4.5 (`ap-southeast-1`)

1. Mở **Amazon Bedrock Console (`ap-southeast-1`) -> Model access** (hoặc **Playgrounds -> Chat/Text**).
2. Mở quyền truy cập cho **Anthropic Claude Haiku 4.5** (sử dụng qua Cross-Region Inference Profile `global.anthropic.claude-haiku-4-5-20251001-v1:0`).
3. Kiểm thử nhanh một câu prompt trong Bedrock Chat Playground để xác nhận model phản hồi thành công. *(Lưu ý: nếu tài khoản AWS mới mở bị giới hạn `429 Too many tokens per day`, hãy gửi ticket mở hạn mức hoặc dùng chuỗi fallback Gemini/Groq được tích hợp sẵn trong khi chờ duyệt).*

---

## Bước 2 - Upload 12 file Cẩm nang Du lịch lên S3

1. Mở **Amazon S3 Console (`ap-southeast-1`)** -> truy cập bucket `<RAGKnowledgeBucketName>`.
2. Tạo thư mục `travel-guides/` và tải lên toàn bộ **12 file Markdown** trong `aws/rag-data/` (chứa giá vé, giờ mở cửa, địa điểm đặc sản tại Đà Nẵng, Phú Quốc, Đà Lạt, Hà Nội, TP.HCM...).
   ```powershell
   aws s3 sync .\aws\rag-data s3://<RAGKnowledgeBucketName>/travel-guides/ --region ap-southeast-1
   ```

---

## Bước 3 - Tạo & Sync Bedrock Knowledge Base (Amazon S3 Vectors)

1. Vào **Amazon Bedrock Console (`ap-southeast-1`) -> Build -> Knowledge bases -> Create -> Knowledge base with vector store**.
2. **Step 1:** Đặt tên `travelshare-vn-guides-kb` -> **Next**.
3. **Step 2:** Chọn nguồn **Amazon S3** trỏ tới `s3://<RAGKnowledgeBucketName>/travel-guides/`.
4. **Step 3:** Cấu hình Vector Store tiết kiệm chi phí:
   * **Embeddings model:** chọn `Titan Text Embeddings v2`.
   * **Vector database:** chọn **Quick create a new vector store -> Amazon S3 Vectors** *(chi phí cực thấp so với OpenSearch Serverless)*.
5. Bấm **Create knowledge base**, sau khi tạo xong vào mục **Data source -> Sync** và chờ trạng thái **`Complete`**.
6. Sao chép **`Knowledge Base ID`** để điền vào ECS Task Definition ở mục 5.5.2.
