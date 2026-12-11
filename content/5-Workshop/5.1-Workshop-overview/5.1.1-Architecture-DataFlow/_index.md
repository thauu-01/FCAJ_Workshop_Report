---
title: "Detailed Architecture & Data Flows"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.1.1. </b> "
---

## 1. Detailed Architecture Diagram

The production deployment architecture of **TravelShare** provisions core infrastructure in **`ap-southeast-1` (Singapore)**, paired with **ACM SSL (`us-east-1`)** and **Amazon CloudFront** global edge routing:

![TravelShare AWS Deployment Architecture](images/travelshare_architecture.png)

---

## 2. End-to-End Data Flows

### Flow 1 - HTTPS Web SPA & Backend API Routing
1. End users access the custom HTTPS domain (`https://www.travelshare-vn.cloud-ip.cc` or Route 53 domain) secured by an SSL/TLS certificate from **AWS Certificate Manager (`us-east-1`)**.
2. **Amazon CloudFront** routes requests by path:
   * Static SPA (`/*`) -> **S3 Frontend Bucket** (private, accessed strictly via **Origin Access Control - OAC**).
   * Media assets (`/uploads/*`, `/processed/*`) -> **S3 Media Vault Bucket** (OAC).
   * API requests (`/api/*`) -> **Application Load Balancer (ALB)** in Public Subnets -> **ECS Fargate Tasks** in Private Subnets (2 AZs).
3. At startup, the backend container loads `MONGODB_URI`, `JWT_SECRET`, and `VNPAY_HASH_SECRET` from **AWS Secrets Manager** into memory and connects to **MongoDB Atlas (M0)** through the **NAT Gateway** (TLS `:27017`).

### Flow 2 - Event-Driven Media & Moderation Pipeline (Module 1)
1. When creating a post, the browser requests a 5-minute **S3 Presigned PUT URL** (`POST /api/upload/presign`) and uploads the image directly to `s3://<MediaBucket>/uploads/`, bypassing the Node.js API.
2. S3 Event Notifications automatically trigger **AWS Lambda (`travelshare-image-processor-production`)**:
   * Uses **Sharp** to generate 3 WebP sizes (`processed/150w`, `processed/600w`, `processed/1200w`).
   * Calls **Amazon Rekognition** (`DetectModerationLabels` for unsafe content screening; `DetectLabels` for scene recognition).
   * Translates detected labels into Vietnamese via **Amazon Translate**, automatically populating `tags` and `category_id` in MongoDB Atlas.

### Flow 3 - Multimodal AI, RAG & Route Optimization (Modules 2, 3 & 5)
1. The backend queries **Bedrock Knowledge Base** (`RetrieveAndGenerate` backed by **Amazon S3 Vectors**) over 12 curated Vietnam travel guides (ticket prices, opening hours, local tips).
2. Retrieved RAG context enriches the prompt sent to **Amazon Bedrock (`global.anthropic.claude-haiku-4-5-20251001-v1:0`)** for text or landmark photo planning (Vision), with automatic fallback to Gemini/Groq.
3. On the map view, the backend invokes **Amazon Location Service Routes v2** (`CalculateRouteMatrix`) to calculate actual road distances and durations rendered as Leaflet polylines.
4. Below each post, the on-demand *"Analyze Reviews with AI"* button invokes Bedrock to output structured JSON insights (satisfaction %, Pros/Cons, summary) with optional English translation via **Amazon Translate**.

### Flow 4 - Asynchronous VNPay Fulfillment, SES & Alerting (Module 4 & Flow 9)
1. VNPay callbacks pass through **API Gateway (HTTP API)** (or ECS `/vnpay-return` verification) into **Amazon SQS FIFO** using `MessageDeduplicationId = txnRef` for idempotent processing.
2. **AWS Lambda (`travelshare-payment-worker-production`)** consumes queued events, adds `+5` VIP AI credits in MongoDB Atlas, and sends e-invoice emails via **Amazon SES** (which also delivers 6-digit registration and password-reset OTPs).
3. Messages failing 3 attempts (`maxReceiveCount = 3`) move to the **SQS Dead-Letter Queue (DLQ)**. **Amazon CloudWatch** aggregates logs/metrics and fires 3 Alarms (`vnpay-dlq-not-empty`, `moderation-flagged-high`, `bedrock-high-latency`) to Admin email via **Amazon SNS**.
