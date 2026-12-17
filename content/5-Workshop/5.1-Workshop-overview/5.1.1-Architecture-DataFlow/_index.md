---
title: "Detailed Architecture & Data Flows"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.1.1. </b> "
---

## 1. Detailed Architecture Diagram

The production deployment architecture of **TravelShare** provisions core infrastructure in **ap-southeast-1 (Singapore)**, paired with **ACM SSL (us-east-1)** and **Amazon CloudFront** global edge routing:

![TravelShare AWS Deployment Architecture](images/travelshare_architecture.png)

---

## 2. End-to-End Data Flows

### Flow 1 - HTTPS Web SPA & Backend API Routing (Module 1 - Flows 1, 2, 3 & 7)
1. **(1)** End users resolve the custom HTTPS domain (`https://travelshare-vn.cloud-ip.cc` via **ClouDNS External DNS** or **Route 53**) secured by an SSL/TLS certificate from **AWS Certificate Manager (us-east-1)**.
2. **(2)** **Amazon CloudFront** terminates HTTPS (TLS 1.2) and serves static/media assets through **Origin Access Control (OAC)**:
   * Static SPA (`/*`) -> **S3 Frontend Bucket** (private).
   * Media assets (`/uploads/*`, `/processed/*`) -> **S3 Media Vault Bucket** (private).
3. **(3)** API requests (`/api/*`) traverse CloudFront via **Internet Gateway** (HTTP :80) to the **Application Load Balancer (ALB)** across 2 AZs (`ALB SG`) and forward into **ECS Fargate Tasks** in Private Subnets (`Backend SG :5000`, `DesiredCount = 1`, rolling 100%-200%).
4. **(7)** At startup, the backend container pulls its image from **Amazon ECR**, loads `MONGODB_URI`, `JWT_SECRET`, and `VNPAY_HASH_SECRET` from **AWS Secrets Manager** into memory, and connects to **MongoDB Atlas (M0)** through the **Single NAT Gateway (AZ-a) -> Internet Gateway** (TLS :27017).

### Flow 2 - Event-Driven Media & Moderation Pipeline (Module 2 - Flows 4, 5 & 6)
1. **(4) & (6)** When creating a post, the browser requests a 5-minute **S3 Presigned PUT URL** (`POST /api/upload/presign`) and uploads the image directly to `s3://<MediaBucket>/uploads/`, bypassing the Node.js API. *(The ECS backend accesses both `S3 media-vault` and `S3 rag-knowledge` over AWS internal networking via the **S3 Gateway Endpoint** on the VPC border to avoid NAT data charges).*
2. **(5)** S3 Event Notifications automatically trigger **AWS Lambda (`travelshare-image-processor-production`)**:
   * Uses **Sharp** to generate 3 WebP sizes (`processed/150w`, `processed/600w`, `processed/1200w`).
   * Calls **Amazon Rekognition** (`DetectModerationLabels` for unsafe content screening; `DetectLabels` for scene recognition).
   * Translates detected labels into Vietnamese via **Amazon Translate**, automatically populating `tags` and `category_id` in **MongoDB Atlas**.

### Flow 3 - Direct S3 RAG, Visual Trip Planner, Route Optimization & Comprehend Review AI (Modules 3, 4, 6 - Flow 7)
1. **Travel Guide Retrieval (Direct S3 RAG):** The ECS backend reads 12 curated Vietnam travel guides (`s3://<RAGKnowledgeBucket>/travel-guides/*.md`) through the free **S3 Gateway Endpoint** (cached in memory) to serve grounded ticket prices, opening hours, and local tips with citations.
2. **Visual Trip Planner:** From Private Subnets through the **Single NAT Gateway (7)**, the ECS backend calls **Amazon Rekognition** (`DetectLabels` + `DetectText` with weighted scoring across 12 Vietnam destinations), combining S3 RAG guides, MongoDB Atlas places, and **Amazon Location Service Routes v2** to build optimized itineraries (replacing Amazon Bedrock to avoid daily 429 token limits).
3. **Route Optimization:** On the map view, the backend invokes **Amazon Location Service Routes v2** (`CalculateRouteMatrix`) to calculate actual road distances and durations rendered as Leaflet polylines.
4. **Review Insights:** Below each post, the on-demand *"Analyze Reviews with AI"* button translates Vietnamese comments to English via **Amazon Translate**, invokes **Amazon Comprehend** (`DetectSentiment` + `DetectKeyPhrases`) to extract sentiment, satisfaction %, and key phrases, then translates results back to Vietnamese via **Amazon Translate** (with one-click English toggle).

### Flow 4 - Asynchronous VNPay Fulfillment, SES & Alerting (Module 5 & Observability - Flows 7, 8 & 9)
1. **(8)** VNPay callbacks arrive from the VNPay server at **API Gateway (HTTP API)** (or ECS `/payment/vnpay-return` verification) and enqueue into **Amazon SQS FIFO** using `MessageDeduplicationId = txnRef` for idempotent processing.
2. **AWS Lambda (`travelshare-payment-worker-production`)** consumes queued events, validates HMAC signatures (discarding invalid/fake IPNs without sending them to DLQ), adds +5 VIP AI credits in **MongoDB Atlas**, and sends e-invoice emails via **Amazon SES** *(alongside flow **(7)** where ECS calls **Amazon SES** to send 6-digit registration and password-reset OTPs)*.
3. **(9)** Transient/system failures exceeding 3 attempts (maxReceiveCount = 3) move to the **SQS Dead-Letter Queue (DLQ)**. **Amazon CloudWatch** aggregates logs/metrics from the VPC and pipelines, triggering 3 Alarms (vnpay-dlq-not-empty, moderation-flagged-high, bedrock-high-latency - AI latency monitoring) to Admin email via **Amazon SNS**.
