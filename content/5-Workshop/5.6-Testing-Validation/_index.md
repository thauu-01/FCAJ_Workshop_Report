---
title: "Testing, Observability & Live Demo Evidence"
date: 2026-12-10
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## 1. Live Production Evidence (Demo Link & Video)

* **Live HTTPS Application (CloudFront + ACM):** [https://www.travelshare-vn.cloud-ip.cc](https://www.travelshare-vn.cloud-ip.cc) *(note: ECS/NAT infrastructure may be scaled to `DesiredCount = 0` outside active demo windows to minimize hourly costs)*
* **API Health Check:** `https://www.travelshare-vn.cloud-ip.cc/api/health` -> returns `HTTP 200 OK` via `server: cloudfront`.
* **Demo Recordings:** Complete screen recordings documenting live deployment and end-to-end testing of all 6 AWS modules (`2026-12-07` & `2026-12-08`).

---

## 2. End-to-End Validation Across All 6 Modules

### 2.1. Module 1 - S3 Direct Upload, Lambda Sharp & Rekognition Auto-Tagging
1. **Direct Browser-to-S3 Upload (Presigned PUT URL):** Images upload directly from the browser to the private S3 Media Vault without traversing the Node.js server:

![Direct image upload to Amazon S3 via Presigned PUT URL](images/s3-presigned-upload.png)

2. **Automated WebP Optimization via Lambda `imageProcessor`:** Inspecting **S3 Console (`<MediaBucketName>/processed/`)** verifies automated generation of `150w/`, `600w/`, and `1200w/` folders:

![S3 Media Vault processed folders containing 150w, 600w, and 1200w variants](images/s3-processed-folders.png)

3. **Automated Vietnamese Tagging & Moderation (Rekognition + Translate):** Inspecting **MongoDB Atlas (`travelshare.posts`)** confirms `is_moderated: true`, `moderation_labels: []`, and auto-populated Vietnamese `tags`:

![MongoDB Atlas showing is_moderated and auto-generated Rekognition tags](images/atlas-rekognition-tags.png)

---

### 2.2. Module 2 - Amazon Bedrock (Claude Haiku 4.5) & Bedrock Knowledge Base (RAG)
1. **Grounded Travel Guide Retrieval (S3 Vectors RAG):** Selecting a destination (e.g., *Phu Quoc*) retrieves real opening hours, Grand World / VinWonders ticket prices, and local tips from the S3 Vectors Knowledge Base:

![Real travel data retrieved from Amazon Bedrock Knowledge Base RAG](images/bedrock-rag-ui.png)

2. **AI Trip Generator & VIP Credit Management:** Displays remaining VIP credits (`VIP • 5 credits left`), deducts credits per generation, and provides instant `+ Top-up` via VNPay:

![TravelShare AI Trip Planner powered by Bedrock Claude Haiku + RAG](images/bedrock-trip-planner.png)

---

### 2.3. Modules 3 & 5 - Amazon Location Service Routes v2 & Review AI + Translate
* **Location Routes v2:** Computing routes on `/explore` or `/trips` (including GPS origin routing) plots real Vietnamese road geometry. Inspecting **Chrome DevTools (`F12`) -> Network -> `route-matrix` / `routes`** verifies **`isMock: false`**.
* **Review AI + Amazon Translate:** Clicking *"Analyze Reviews with AI"* under any post renders structured Pros/Cons and satisfaction percentages from Bedrock, with one-click English translation powered by **Amazon Translate**.

---

### 2.4. Module 4 - Asynchronous VNPay Payments (SQS FIFO + Lambda) & Amazon SES
1. **VNPay Sandbox Checkout:** Purchasing the `5 VIP Credits - 50,000 VND` bundle using the NCB sandbox card:

![VNPay Sandbox checkout for 50,000 VND VIP package](images/vnpay-checkout.png)

2. **Instant Non-Blocking Credit Fulfillment:** After VNPay OTP verification, `/payment/vnpay-return` displays **"Payment Successful"** and adds **`+5 VIP credits`** asynchronously via `SQS FIFO -> Lambda paymentWorker`:

![Payment confirmation screen crediting 5 VIP AI generations](images/vnpay-success.png)

3. **6-Digit OTP Emails via Amazon SES:** Users receive 6-digit registration/password-reset OTP codes from `noreply@travelshare-vn.cloud-ip.cc` and verify directly in the UI:

![6-digit Email OTP verification UI powered by Amazon SES](images/ses-otp-verify-ui.png)

![Password reset OTP email delivered via Amazon SES](images/ses-otp-email.png)

4. **Automated E-Invoice Emails via Lambda `paymentWorker` & Amazon SES:** Inbox receives formatted transaction confirmations with order ID, credits granted, and total amount:

![Automated VNPay e-invoice email delivered by Amazon SES](images/ses-einvoice-email.png)

---

## 3. Observability: Logs, Metrics & Alerting

### 3.1. Centralized CloudWatch Logs & SES Diagnostics
```powershell
# Tail ECS Fargate Backend logs
aws logs tail /ecs/travelshare-backend-production --since 15m --region ap-southeast-1

# Tail Image Processor Lambda logs (Sharp + Rekognition + Translate)
aws logs tail /aws/lambda/travelshare-image-processor-production --since 30m --region ap-southeast-1

# Check Amazon SES send statistics (deliveries / bounces / rejects)
aws ses get-send-statistics --region ap-southeast-1
```

### 3.2. CloudWatch Alarms & Amazon SNS Notifications
CloudFormation provisions **3 CloudWatch Alarms** routing alerts to the Admin email via **Amazon SNS (`AdminAlertTopic`)**:

| Alarm Name | Monitored Metric | Threshold | Operational Purpose |
| :--- | :--- | :--- | :--- |
| **`vnpay-dlq-not-empty`** | `ApproximateNumberOfMessagesVisible` (SQS DLQ) | `> 0` | Immediately alerts Admin if any VNPay message fails after 3 retries (`maxReceiveCount = 3`) for manual reconciliation. |
| **`moderation-flagged-high`** | Custom Metric (`ModerationFlaggedCount`) | `> 5` | Flags spikes in unsafe/NSFW uploads detected by Amazon Rekognition. |
| **`bedrock-high-latency`** | Custom Metric (`BedrockLatencyMs`) | Above threshold | Monitors cross-region Bedrock inference latency to tune timeouts or fallbacks. |

---

## 4. Production Troubleshooting Summary

| Issue Encountered | Root Cause | Applied Fix |
| :--- | :--- | :--- |
| VNPay stuck on *"Processing transaction"* | `paymentWorker` enforced `REQUIRE_VNPAY_SIGNATURE=true` on ECS-verified internal SQS JSON | Set `REQUIRE_VNPAY_SIGNATURE = false` on Lambda `paymentWorker`. |
| `/api/ai/routes` returned HTTP 500 | `Languages` parameter is unsupported by Location Routes v2 in `ap-southeast-1` | Removed `Languages` parameter in `backend/src/aws/location.service.js`. |
| CloudFront rewrote API `404` into `200 HTML` | `CustomErrorResponses` maps `404 -> 200 /index.html` for React SPA routing | Standardized `/api/*` business validation errors to return `400 Bad Request`. |
| CloudFront Frontend returned `403 Access Denied` | Manual S3 upload nested files under `dist/` instead of bucket root | Deployed via `aws s3 sync ./frontend/dist s3://<Bucket> --delete` + invalidation `/*`. |
| Gmail silently filtered `.cloud-ip.cc` mail | Gmail anti-spam filtering on free dynamic DNS TLDs | Enabled DKIM/SPF/DMARC, requested SES Production Access, and verified delivery via university email (`@student.hcmute.edu.vn`) / Outlook. |
