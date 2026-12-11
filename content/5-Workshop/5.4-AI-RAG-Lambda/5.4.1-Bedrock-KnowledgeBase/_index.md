---
title: "Amazon Bedrock Access & Knowledge Base"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

## Step 1 - Enable Claude Haiku 4.5 Access (`ap-southeast-1`)

1. Open **Amazon Bedrock Console (`ap-southeast-1`) -> Model access** (or **Playgrounds -> Chat/Text**).
2. Enable **Anthropic Claude Haiku 4.5** (invoked via Inference Profile `global.anthropic.claude-haiku-4-5-20251001-v1:0`).
3. Run a test message in the Chat Playground. *(Note: newly created AWS accounts hitting `429 Too many tokens per day` can submit a free Service Quotas increase while TravelShare's built-in Gemini/Groq fallback keeps AI features running seamlessly).*

---

## Step 2 - Upload 12 Vietnam Travel Guides to S3

1. Open **Amazon S3 Console (`ap-southeast-1`)** -> open `<RAGKnowledgeBucketName>`.
2. Create folder `travel-guides/` and upload all **12 Markdown documents** from `aws/rag-data/` via Console or AWS CLI:
   ```powershell
   aws s3 sync .\aws\rag-data s3://<RAGKnowledgeBucketName>/travel-guides/ --region ap-southeast-1
   ```

---

## Step 3 - Create & Sync Bedrock Knowledge Base (Amazon S3 Vectors)

1. Go to **Amazon Bedrock Console (`ap-southeast-1`) -> Build -> Knowledge bases -> Create -> Knowledge base with vector store**.
2. **Step 1:** Name it `travelshare-vn-guides-kb` -> **Next**.
3. **Step 2:** Select **Amazon S3** pointing to `s3://<RAGKnowledgeBucketName>/travel-guides/`.
4. **Step 3:** Configure low-cost vector indexing:
   * **Embeddings model:** `Titan Text Embeddings v2`
   * **Vector database:** **Quick create a new vector store -> Amazon S3 Vectors** *(avoids OpenSearch Serverless baseline costs)*.
5. Click **Create knowledge base**, open **Data source -> Sync**, wait until **`Complete`**, and copy **`Knowledge Base ID`** for Step 5.5.2.
