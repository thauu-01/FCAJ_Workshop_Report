---
title: "Bedrock RAG & AWS Lambda Packaging"
date: 2026-12-10
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

In this step, I enable **Amazon Bedrock (Claude Haiku 4.5)**, index 12 Vietnam travel guides inside **Bedrock Knowledge Base (Amazon S3 Vectors)**, and package/deploy both **AWS Lambda** functions (`imageProcessor` and `paymentWorker`) using Docker Amazon Linux.

---

## Step 1 - Enable Amazon Bedrock & Build Knowledge Base (S3 Vectors)

### 1.1. Enable Claude Haiku 4.5 Access (`ap-southeast-1`)
1. Open **Amazon Bedrock Console (`ap-southeast-1`) -> Model access** (or **Playgrounds -> Chat/Text**).
2. Enable **Anthropic Claude Haiku 4.5** (`global.anthropic.claude-haiku-4-5-20251001-v1:0`) and run a quick test prompt in the Chat Playground.

### 1.2. Upload 12 Vietnam Travel Guide Documents to S3
1. Open **Amazon S3 Console (`ap-southeast-1`)** -> open `<RAGKnowledgeBucketName>`.
2. Create folder `travel-guides/` and upload all **12 Markdown files** from `aws/rag-data/` (covering venues, ticket prices, opening hours, and cuisine across Vietnam).
   *(Or sync via AWS CLI:)*
   ```powershell
   aws s3 sync .\aws\rag-data s3://<RAGKnowledgeBucketName>/travel-guides/ --region ap-southeast-1
   ```

### 1.3. Create & Sync Bedrock Knowledge Base
1. Go to **Amazon Bedrock Console -> Build -> Knowledge bases -> Create -> Knowledge base with vector store**.
2. Name it `travelshare-vn-guides-kb` and point the **Amazon S3** data source to `s3://<RAGKnowledgeBucketName>/travel-guides/`.
3. Configure Embeddings & Vector Store:
   * **Embeddings model:** `Titan Text Embeddings v2`
   * **Vector database:** choose **Quick create a new vector store -> Amazon S3 Vectors** *(dramatically lower cost compared to OpenSearch Serverless)*.
4. Click **Create knowledge base**, then open **Data source -> Sync** until **Complete**, and record the **`Knowledge Base ID`** for Step 5.5.

---

## Step 2 - Package Both AWS Lambdas Using Docker Amazon Linux

{{% notice warning %}}
**Important Windows Packaging Note:** `sharp` in `imageProcessor` installs OS-specific native binaries. Running `npm install` on Windows breaks AWS Lambda Linux execution. Always override `--entrypoint npm` on `public.ecr.aws/lambda/nodejs:20` and delete `node_modules\.bin` before running `Compress-Archive` to avoid Windows symlink permission errors.
{{% /notice %}}

Run in PowerShell from the project root (`d:\1`):

```powershell
# 1. Package imageProcessor (Sharp + Rekognition + Translate + MongoDB)
Push-Location .\aws\lambda\imageProcessor
docker run --rm --entrypoint npm -v "${PWD}:/var/task" -w /var/task public.ecr.aws/lambda/nodejs:20 install --omit=dev
Pop-Location
Remove-Item -Recurse -Force .\aws\lambda\imageProcessor\node_modules\.bin -ErrorAction SilentlyContinue
Compress-Archive -Path .\aws\lambda\imageProcessor\* -DestinationPath .\aws\lambda\imageProcessor.zip -Force

# 2. Package paymentWorker (SQS FIFO + Idempotent Credit + Amazon SES)
Push-Location .\aws\lambda\paymentWorker
docker run --rm --entrypoint npm -v "${PWD}:/var/task" -w /var/task public.ecr.aws/lambda/nodejs:20 install --omit=dev
Pop-Location
Remove-Item -Recurse -Force .\aws\lambda\paymentWorker\node_modules\.bin -ErrorAction SilentlyContinue
Compress-Archive -Path .\aws\lambda\paymentWorker\* -DestinationPath .\aws\lambda\paymentWorker.zip -Force
```

---

## Step 3 - Upload ZIPs & Configure Handlers on Lambda Console

### 3.1. Configure `travelshare-image-processor-production`
1. Open **AWS Lambda Console (`ap-southeast-1`) -> Functions -> `travelshare-image-processor-production`**.
2. Under **Code -> Upload from -> .zip file**, upload `imageProcessor.zip` -> **Save**.
3. Under **Runtime settings -> Edit**, change **Handler** from `index.handler` to **`handler.handler`** -> **Save**.
4. Under **Configuration -> Environment variables -> Edit**, add `MONGODB_URI` -> **Save**.

### 3.2. Configure `travelshare-payment-worker-production`
1. Open **AWS Lambda Console -> Functions -> `travelshare-payment-worker-production`**.
2. Upload `paymentWorker.zip` and update **Handler** to **`handler.handler`**.
3. Configure **Environment variables**:
   * `MONGODB_URI`: `<MongoDB Atlas URI>`
   * `VNPAY_HASH_SECRET`: `<VNPay Hash Secret>`
   * `SES_DOMAIN`: `travelshare-vn.cloud-ip.cc`
   * `SES_FROM_EMAIL`: `TravelShare <noreply@travelshare-vn.cloud-ip.cc>`
   * `REQUIRE_VNPAY_SIGNATURE`: **`false`** *(prevents transaction stalls when ECS pushes pre-verified internal JSON payloads to SQS FIFO, while still validating `vnp_SecureHash` whenever raw IPN payloads arrive via API Gateway)*.
