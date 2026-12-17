---
title: "Proposal"
date: 2026-12-09
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# TravelShare on AWS
## Cloud-Native Travel Social Network & Intelligent Itinerary Platform on AWS Infrastructure

---

### 1. Executive Summary

**TravelShare** is a travel social networking platform featuring AI-assisted trip planning and online VIP credit payments (via VNPay), authored independently with **Node.js/Express**, **React 19 (SPA)**, and **MongoDB Atlas**. In its initial standalone version, the application faced common architectural bottlenecks: media storage coupled to a third-party SaaS (Cloudinary), text-only AI prompts prone to hallucinating outdated venue details, lack of automated image moderation, synchronous VNPay IPN processing vulnerable to transaction drops under load, and Gmail SMTP rate limits for OTP delivery.

This proposal outlines the migration and modernization of **TravelShare** onto **AWS Cloud (ap-southeast-1 - Singapore Region)** using a **Hybrid Infrastructure as Code (AWS CloudFormation + AWS Management Console)** workflow and a **Local-First ("Code Once, Switch Anywhere")** engineering approach:
* **Secure Compute & Networking:** Containerizes the Backend API on **Amazon ECS on AWS Fargate** inside **Private Subnets (2 AZs)** behind an **Application Load Balancer (ALB)**, paired with a zero-cost **S3 Gateway Endpoint** and a **NAT Gateway** for controlled internet egress.
* **Event-Driven Media Pipeline:** Browsers upload images directly to a private **Amazon S3 Media Vault** via **Presigned PUT URLs**, triggering an **AWS Lambda** worker powered by **Amazon Rekognition** (automated tagging, category classification, and content moderation) and **Sharp** (generating 150w, 600w, 1200w WebP thumbnails) served globally through **Amazon CloudFront (OAC)**.
* **AWS-Native Multimodal AI, RAG & Sentiment Analysis:** Replaces Amazon Bedrock (avoiding daily 429 token limits on new AWS accounts) with three AWS-native services: **Direct S3 RAG** (reading 12 curated Vietnam travel guides via S3 Gateway Endpoint), **Amazon Rekognition** (`DetectLabels` + `DetectText` with weighted scoring across 12 destinations) + **Amazon Location Service Routes v2** for visual/text trip planning, and **Amazon Comprehend** (`DetectSentiment` + `DetectKeyPhrases`) + **Amazon Translate** for multilingual review analysis.
* **Asynchronous Payments & Observability:** Buffers **VNPay IPN** callbacks through **Amazon API Gateway (HTTP API) -> Amazon SQS FIFO** (backed by a **Dead-Letter Queue**) for idempotent credit fulfillment via **Lambda Payment Worker** and transactional email delivery (OTP & e-invoices) via **Amazon SES**, monitored end-to-end by **Amazon CloudWatch Alarms & Amazon SNS**.

---

### 2. Objectives & Scope

#### Core Objectives
1. **Align with the AWS Well-Architected Framework:** Satisfy all core pillars across Security (Least-Privilege IAM, Private Subnets, AWS Secrets Manager), Reliability (SQS FIFO + DLQ, Multi-AZ ALB & ECS Rolling Deployment), Performance Efficiency (CloudFront CDN, S3 Direct Upload), Cost Optimization (Direct S3 RAG instead of hourly Vector DBs, CloudFormation pause/teardown controls), and Operational Excellence (CloudWatch Logs, Metrics, Alarms).
2. **Seamless Local-to-Cloud Parity:** Wrap every AWS SDK integration with an **Environment Guard** supporting local **Mock/Fallback** execution so the entire system can be tested locally without AWS credentials and switched to live AWS solely via environment variables (`USE_AWS_MOCK=false`).
3. **End-to-End IaC + Console Deployment Mastery:** Automate core networking, compute, IAM, and queues via CloudFormation templates while executing visual configurations (Secrets, S3 RAG guide uploads, Comprehend/Rekognition/Translate IAM policies, SES domain verification, Lambda ZIP deployment, DNS/SSL) via the AWS Console and CLI.

#### Project Scope
* **In-Scope:**
  * Core VPC & security infrastructure in ap-southeast-1 (Multi-AZ VPC, Public/Private Subnets, ALB, NAT Gateway, S3 Gateway Endpoint, Security Groups, IAM Task/Execution Roles, Secrets Manager).
  * 6 complete AWS integration modules: (1) Core Networking/ECS, Web SPA/API, Custom HTTPS Domain via Route 53 or ClouDNS Free Zone + ACM (us-east-1) & Monitoring; (2) S3 Presigned Upload + Lambda Image Processor + Rekognition + CloudFront; (3) Direct S3 RAG (12 travel guides) + Rekognition Visual Trip Planner (DetectLabels/DetectText); (4) Amazon Location Service Routes v2 + Leaflet Map; (5) VNPay IPN via API Gateway + SQS FIFO + DLQ + Lambda Payment Worker + Amazon SES (OTP & E-invoice); (6) On-demand AI Review Sentiment Analysis via Amazon Comprehend & Amazon Translate.
  * Observability stack with CloudWatch Log Groups, Dashboard, and 3 CloudWatch Alarms (vnpay-dlq-not-empty, moderation-flagged-high, bedrock-high-latency - AI latency monitoring) notifying Admin via Amazon SNS.
* **Out-of-Scope:**
  * Migrating the primary database from MongoDB Atlas (M0) to Amazon DocumentDB (kept on Atlas M0 free tier to fit the internship budget).
  * Multi-Region Active-Active compute failover.

---

### 3. Problems to Solve

| Domain | Pre-AWS Bottleneck & Pain Points | Proposed AWS Solution |
| :--- | :--- | :--- |
| **Media Storage & Moderation** | Uploading images through the Node.js server consumes API memory/bandwidth; dependency on Cloudinary; manual tagging and no automated NSFW/unsafe image screening. | Issue **S3 Presigned PUT URLs** for direct browser-to-S3 uploads; **S3 Event -> Lambda** invokes **Amazon Rekognition** for automated Vietnamese tags, category matching, and moderation, optimizes WebP sizes via Sharp, and serves via **CloudFront OAC**. |
| **AI Trip Planning & RAG** | Text-only LLM calls hallucinate ticket prices or venue hours; new AWS accounts hit Bedrock quota throttling (`Error 429`). | Combine **Direct S3 RAG** (reading 12 curated guides via free S3 Gateway Endpoint) with **Amazon Rekognition** (`DetectLabels` + `DetectText` weighted scoring for 12 destinations) and **Amazon Location Routes v2** without Vector DB costs. |
| **Route Optimization** | Leaflet maps only render static markers without real road distances, travel times, or optimal visiting sequence. | Integrate **Amazon Location Service Routes v2** (`CalculateRouteMatrix`) to compute real road distances/durations and plot optimized polylines on Leaflet. |
| **Payments & Email Delivery** | Synchronous VNPay IPN handling risks losing paid credits if the backend restarts or DB stalls; personal Gmail SMTP faces strict quota blocks. | Buffer IPN webhooks through **API Gateway -> SQS FIFO + DLQ**, process idempotently via **Lambda Payment Worker**, and deliver OTP/e-invoices through **Amazon SES** (DKIM/SPF/DMARC). |
| **Review Insights & Security** | Users struggle to digest long comment threads; static .env secrets risk credential exposure; flat local hosting lacks network segmentation. | Add on-demand Pros/Cons sentiment insights via **Amazon Comprehend** (`DetectSentiment` + `DetectKeyPhrases`) + **Amazon Translate** (`vi <-> en`); isolate **ECS Fargate** in Private Subnets using **IAM STS** temporary credentials and **Secrets Manager**. |

---

### 4. Preliminary Solution Architecture

The target deployment architecture of **TravelShare** on AWS (ap-southeast-1, paired with global edge CDN/DNS and us-east-1 ACM SSL) is illustrated below:

![TravelShare AWS Deployment Architecture](images/travelshare_architecture.png)

#### AWS Services Used
1. **Edge, DNS & Content Delivery:**
   * **Amazon Route 53 / ClouDNS Free Zone + AWS Certificate Manager (ACM - us-east-1):** Custom domain routing and managed HTTPS/TLS certificates.
   * **Amazon CloudFront (CDN + OAC):** Serves the React SPA build from S3 Frontend, delivers media securely from private S3 Media Vault, and proxies `/api/*` traffic to the ALB.
2. **Networking, Compute & Security (Multi-AZ VPC):**
   * **Amazon VPC (2 Availability Zones):** Separates **Public Subnets** (ALB, Single NAT Gateway in AZ-a, Internet Gateway) from **Private Subnets** (ECS Fargate API tasks and S3 Gateway Endpoint on VPC border).
   * **Amazon ECS on AWS Fargate + Application Load Balancer (ALB) + Amazon ECR:** Hosts the containerized Node.js/Express backend API (`DesiredCount = 1`, 100%-200% rolling deployment across 2 AZs) with `/api/health` checks.
   * **AWS Secrets Manager & IAM Roles:** Injects `MONGODB_URI`, `JWT_SECRET`, and `VNPAY_HASH_SECRET` into container memory at boot; enforces `ecsTaskExecutionRole` and least-privilege `TaskRole` (STS, zero static keys).
3. **Storage & Event-Driven Media Processing:**
   * **Amazon S3 (3 Private Buckets):** FrontendBucket (React static build), MediaBucket (uploads/ and processed/, Block Public Access enabled), and RAGKnowledgeBucket (12 Markdown travel guide documents).
   * **AWS Lambda (ImageProcessorFunction) + Amazon Rekognition:** Generates 3 WebP sizes (150w, 600w, 1200w), detects labels/categories, and flags unsafe content.
4. **AI, Location & Translation Services:**
   * **Direct S3 RAG & Amazon Rekognition (`DetectLabels` + `DetectText`):** Reads 12 Markdown guides directly from `RAGKnowledgeBucket/travel-guides/` through S3 Gateway Endpoint and identifies landmarks from uploaded photos for grounded itinerary generation (replacing Bedrock to eliminate 429 quota limits).
   * **Amazon Comprehend (`DetectSentiment` + `DetectKeyPhrases`):** Extracts sentiment scores, positive percentage, and key phrases from post comments.
   * **Amazon Location Service (Routes API v2):** Computes real road route matrices and travel durations.
   * **Amazon Translate:** Translates Rekognition tags (EN -> VI) and provides bidirectional (`vi <-> en`) translation for Comprehend review analysis.
5. **Asynchronous Payments, Email & Observability:**
   * **Amazon API Gateway (HTTP API) + Amazon SQS FIFO + Dead-Letter Queue (maxReceiveCount = 3) + AWS Lambda (PaymentWorkerFunction) + Amazon SES:** Guarantees reliable, idempotent VNPay credit fulfillment and transactional email delivery.
   * **Amazon CloudWatch + Amazon SNS:** Centralizes logs, metrics, dashboarding, and triggers Admin email alerts for DLQ messages, moderation spikes, or high AI latency.

---

### 5. Implementation Plan & Timeline

The project aligns with the **12-week AWS First Cloud Journey Internship (October 1, 2026 - January 1, 2027)** across three structured engineering phases:

| Phase | Timeline | Key Activities & Deliverables |
| :--- | :--- | :--- |
| **Phase 0 - Research & Architecture** | Weeks 1 - 4 | - Audit existing TravelShare codebase (backend/ & frontend/) and refactor into clean layered modules (Routes, Controllers, Services, Repositories).<br>- Design the multi-AZ AWS architecture and build the AWS Pricing Calculator cost model. |
| **Phase 1 - Local-First Development (Mock/Fallback)** | Weeks 5 - 8 | - Implement `backend/src/aws/` wrappers with Environment Guard (`USE_AWS_MOCK`) across all AWS integrations (S3 Presign, Direct S3 RAG, Rekognition, Comprehend, Translate, Location Routes v2, SQS FIFO + SES).<br>- Author both Lambda handlers (imageProcessor, paymentWorker), 12 travel guide files (`aws/rag-data/`), CloudFormation template `travelshare-phase1-base-infra.yml`, and validate automated tests locally. |
| **Phase 2 - Live AWS Deployment & Validation** | Weeks 9 - 12 | - **Week 9:** Configure MongoDB Atlas access, set up ClouDNS Free Zone & ACM SSL (us-east-1), and deploy the base CloudFormation stack (DesiredCount=0).<br>- **Week 10:** Populate Secrets Manager, confirm SNS subscription, verify Amazon SES domain (DKIM/SPF/DMARC + Production Access), upload 12 RAG files to S3 `travel-guides/`, and attach IAM policy `TravelShareAwsAiAccess` (Comprehend, Rekognition, Translate).<br>- **Week 11:** Package both Lambdas via Docker Amazon Linux (`public.ecr.aws/lambda/nodejs:20`), push backend image to ECR, scale ECS Fargate to DesiredCount=1, and sync React frontend dist/ to S3 + CloudFront invalidation.<br>- **Week 12:** Execute end-to-end verification across all 6 modules over HTTPS, inspect CloudWatch logs/alarms, and clean up hourly resources after defense. |

---

### 6. Cost Estimation & Budget

The monthly cost estimate for continuous 24/7 operation in **Asia Pacific (Singapore) ap-southeast-1** is published on the [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=37e3d553ad18fff3f1e8396b9d0c262bb86383e0) (exported December 17, 2026) and available as the downloadable [Budget Estimation File](attachments/budget_estimation.pdf).

| # | AWS Service | Estimated Monthly Usage / Configuration | Monthly Cost (USD) |
| :-: | :--- | :--- | :---: |
| 1 | **Amazon VPC (NAT Gateway)** | 2-AZ VPC, S3 Gateway Endpoint & 1 Regional NAT Gateway active in 1 AZ (cost-optimized) | **$43.66** |
| 2 | **Elastic Load Balancing (ALB)** | 1 Application Load Balancer across 2 AZs | **$18.98** |
| 3 | **AWS Fargate (ECS)** | Linux x86, 1 task/day (24h average), 20 GB ephemeral storage | **$11.25** |
| 4 | **Amazon Location Service** | 3 origins, 3 destinations, 1k Core Route Calls, 2k Core Routes Calculated | **$5.50** |
| 5 | **Amazon Rekognition** | 1,000 Detect Labels + 1,000 Content Moderation + 200 Detect Text API calls (Vision AI) | **$2.86** |
| 6 | **Amazon CloudWatch** | 2 GB Standard Logs ingested, 3 Standard Alarms, 70 mobile OTEL events/spans | **$1.71** |
| 7 | **Amazon CloudFront** | 10 GB data transfer out to internet | **$0.85** |
| 8 | **Amazon Translate** | 50,000 characters Standard Real-Time Translation (VI -> EN reviews & EN -> VI tags) | **$0.75** |
| 9 | **AWS Secrets Manager** | 1 secret stored for 30 days, 1 API call/month | **$0.40** |
| 10 | **Amazon Comprehend** | 500 synchronous documents (avg 200 chars) + 200 synchronous documents (avg 500 chars) | **$0.25** |
| 11 | **Amazon S3** | 5 GB Standard storage, 5,000 PUT/COPY/POST/LIST, 2,000 GET/SELECT (Frontend, Media & S3 RAG) | **$0.15** |
| 12 | **Amazon SES** | 1,000 transactional emails sent | **$0.10** |
| 13 | **Amazon ECR** | 1 GB Docker image stored | **$0.10** |
| 14 | **Amazon SQS** | FIFO queue (~5,000 requests/month) | **$0.01** |
| 15 | **Amazon API Gateway** | HTTP API (~5,000 requests/month) | **$0.01** |
| 16 | **AWS Lambda** | 1,500 requests/month, 512 MB ephemeral storage (Free Tier) | **$0.00** |
| - | **MongoDB Atlas (M0)** | External SaaS free tier over TLS :27017 | **$0.00** |
| | **Total (Upfront: $0.00)** | **Continuous 24/7 operation (Monthly / 12-Month Total)** | **$86.58 / month** (**$1,038.96 / year**) |

> **Internship FinOps Strategy:**
> * **Cost Breakdown:** Roughly **85%** of the 24/7 estimate comes from hourly infrastructure (**NAT Gateway $43.66**, **ALB $18.98**, **ECS Fargate $11.25**). Replacing Bedrock and managed Vector DBs with **Amazon Comprehend ($0.25) + Amazon Translate ($0.75) + Rekognition DetectText delta ($0.26)** adds only **$1.26/month** while eliminating persistent Vector DB fees.
> * **Operational Cost Controls:** Complete functional testing in **Local-First Mock mode** first; outside active demo windows, set **DesiredCount = 0** on ECS to stop Fargate charges, and delete the CloudFormation Stack right after evaluation to terminate hourly NAT Gateway and ALB billing.

---

### 7. Risk Assessment & Mitigation Strategies

| Risk Category | Technical / Operational Risk Description | Severity | Mitigation & Contingency Plan |
| :--- | :--- | :---: | :--- |
| **Budget Overrun** | NAT Gateway, ALB, and ECS Fargate accrue hourly charges 24/7 if left running; OpenSearch Serverless or Amazon Kendra adds hundreds of dollars per month. | High | Replace managed Vector DBs with **Direct S3 RAG** (reading `.md` files over zero-cost **S3 Gateway Endpoint**); enable AWS Budget Alerts and scale ECS DesiredCount = 0 or tear down the stack after demos. |
| **CloudFormation Drift & Creation Hang** | Manual Console edits to VPC/IAM cause template drift; launching with DesiredCount = 1 before pushing an ECR image stalls stack creation. | Medium | Deploy initial stack with DesiredCount = 0; enforce clear ownership boundaries (core networking/IAM in .yml, Secrets/RAG data/code deploys via Console/CLI). |
| **Lambda Native Binary & Packaging Errors** | Building sharp on Windows causes Linux runtime crashes on AWS Lambda; `node_modules/.bin` symlinks trigger Windows ZIP permission errors. | Medium | Install dependencies inside the official Amazon Linux container (`public.ecr.aws/lambda/nodejs:20 --entrypoint npm`), remove `node_modules/.bin` before archiving, and set Console Handler to `handler.handler`. |
| **VNPay & CloudFront SPA Conflicts** | CloudFront `CustomErrorResponses` (404 -> 200 /index.html) can mask `/api/*` 404 responses; paymentWorker re-verifying `vnp_SecureHash` on internal SQS payloads stalls transactions. | High | Return 400 Bad Request instead of 404 on `/api/*` business errors; set `REQUIRE_VNPAY_SIGNATURE = false` for ECS-validated internal SQS payloads; protect processing with DLQ (maxReceiveCount = 3) and CloudWatch Alarms. |
| **SES Sandbox & Free Domain Deliverability** | Route 53 domain purchases charge credit cards directly outside AWS Credits; Gmail silently drops mail from free dynamic domains like .cloud-ip.cc. | Medium | Pair **ClouDNS Free Zone** with us-east-1 ACM SSL for zero-cost HTTPS; configure Easy DKIM (RSA_2048_BIT), SPF, DMARC, and submit Request production access (Transactional); test OTP delivery via Outlook or university email (@student.hcmute.edu.vn). |
| **AI Quota & Regional API Differences** | New accounts hit Bedrock token throttling (`Error 429`); `.webp` uploads fail Rekognition byte analysis; `Languages` in Location Routes v2 is unsupported in ap-southeast-1. | Medium | Migrate AI stack to AWS-native services (**Amazon Comprehend + Rekognition + Translate + Direct S3 RAG** via `AI_PROVIDER = aws-native`); test Visual Trip Planner with `.jpg`/`.png` photos using weighted destination scoring; omit `Languages` in `location.service.js`. |

---

### 8. Expected Outcomes

* **Technical Transformation:** Deliver a production-ready cloud-native **TravelShare** platform featuring event-driven media moderation/optimization, AWS-native AI (Direct S3 RAG, Rekognition Vision, Comprehend + Translate), real road route optimization, resilient asynchronous VNPay fulfillment, and full CloudWatch observability.
* **Professional Readiness:** Gain hands-on mastery of AWS architecture design, FinOps budgeting, hybrid CloudFormation + Console operations, and live production troubleshooting in preparation for the **AWS Certified Solutions Architect - Associate (SAA-C03)** certification.
