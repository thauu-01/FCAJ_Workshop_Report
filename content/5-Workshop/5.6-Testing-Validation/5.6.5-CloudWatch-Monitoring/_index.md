---
title: "CloudWatch Logs, Metrics, Alarms & Troubleshooting"
date: 2026-12-10
weight: 5
chapter: false
pre: " <b> 5.6.5. </b> "
---

## 1. Centralized CloudWatch Logs & SES Diagnostics

Use AWS CLI v2 to stream live execution logs from ECS Fargate, both Lambda functions, and Amazon SES delivery metrics:

```powershell
# 1. Tail ECS Fargate Backend container logs
aws logs tail /ecs/travelshare-backend-production --since 15m --region ap-southeast-1

# 2. Tail Image Processor Lambda logs (Sharp + Rekognition + Translate)
aws logs tail /aws/lambda/travelshare-image-processor-production --since 30m --region ap-southeast-1

# 3. Tail Payment Worker Lambda logs (SQS FIFO + SES)
aws logs tail /aws/lambda/travelshare-payment-worker-production --since 30m --region ap-southeast-1

# 4. Inspect Amazon SES send statistics (Deliveries / Bounces / Rejects)
aws ses get-send-statistics --region ap-southeast-1
```

---

## 2. CloudWatch Alarms & Amazon SNS Alerting

CloudFormation provisions **3 CloudWatch Alarms** routing incident alerts to Admin email via **Amazon SNS (`AdminAlertTopic`)**:

| Alarm Name | Monitored Metric | Threshold | Operational Purpose |
| :--- | :--- | :--- | :--- |
| **`travelshare-vnpay-dlq-not-empty-production`** | `ApproximateNumberOfMessagesVisible` (SQS DLQ) | `> 0` (1 min) | Alerts Admin immediately when any VNPay message fails after 3 retries (`maxReceiveCount = 3`) for manual reconciliation. |
| **`travelshare-moderation-flagged-high-production`** | Custom Metric (`ModerationFlaggedCount`) | `> 5` (5 min) | Flags spikes in unsafe/NSFW uploads detected by Amazon Rekognition. |
| **`travelshare-bedrock-high-latency-production`** | Custom Metric (`BedrockInvokeLatencyMs`) | `> 5000 ms` (5 min) | Monitors cross-region Bedrock inference latency to tune timeouts or trigger fallbacks. |

![CloudWatch Alarms Console showing all 3 alarms in OK state](images/cloudwatch-alarms-ok.png)

---

## 3. Production Troubleshooting Summary

| Issue Encountered | Root Cause | Applied Fix |
| :--- | :--- | :--- |
| VNPay stuck on *"Processing transaction"* | `paymentWorker` enforced `REQUIRE_VNPAY_SIGNATURE=true` on ECS-verified internal SQS JSON | Set `REQUIRE_VNPAY_SIGNATURE = false` on Lambda `paymentWorker`. |
| `/api/ai/routes` returned HTTP 500 | `Languages` parameter is unsupported by Location Routes v2 in `ap-southeast-1` | Removed `Languages` parameter in `backend/src/aws/location.service.js`. |
| CloudFront rewrote API `404` into `200 HTML` | `CustomErrorResponses` maps `404 -> 200 /index.html` for React SPA routing | Standardized `/api/*` business validation errors to return `400 Bad Request`. |
| CloudFront Frontend returned `403 Access Denied` | Manual S3 upload nested files under `dist/` instead of bucket root | Deployed via `aws s3 sync ./frontend/dist s3://<Bucket> --delete` + invalidation `/*`. |
| Gmail silently filtered `.cloud-ip.cc` mail | Gmail anti-spam filtering on free dynamic DNS TLDs | Enabled DKIM/SPF/DMARC, requested SES Production Access, and verified delivery via university email (`@student.hcmute.edu.vn`) / Outlook. |
