---
title: "Testing, Observability & Live Demo Evidence"
date: 2026-12-10
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Live Production Evidence (Demo Link & Video)

* **Live HTTPS Application (CloudFront + ACM):** [https://www.travelshare-vn.cloud-ip.cc](https://www.travelshare-vn.cloud-ip.cc) *(note: ECS/NAT infrastructure may be scaled to `DesiredCount = 0` outside active demo windows to minimize hourly costs)*
* **API Health Check:** `https://www.travelshare-vn.cloud-ip.cc/api/health` -> returns `HTTP 200 OK` via `server: cloudfront`.
* **Demo Recordings:** End-to-end deployment and verification recordings across all 6 AWS modules (`2026-12-07` & `2026-12-08`).

---

## Detailed Validation & Monitoring Sub-sections:
1. [5.6.1. Module 1 Test - S3 Direct Upload, Lambda Sharp & Rekognition](5.6.1-Media-Pipeline-Test/)
2. [5.6.2. Module 2 Test - Amazon Bedrock & Knowledge Base RAG](5.6.2-Bedrock-RAG-Test/)
3. [5.6.3. Modules 3 & 5 Test - Location Routes v2 & Review AI](5.6.3-Location-Review-Test/)
4. [5.6.4. Module 4 Test - VNPay SQS FIFO & Amazon SES](5.6.4-Payment-SES-Test/)
5. [5.6.5. CloudWatch Logs, Metrics, Alarms & Troubleshooting](5.6.5-CloudWatch-Monitoring/)
