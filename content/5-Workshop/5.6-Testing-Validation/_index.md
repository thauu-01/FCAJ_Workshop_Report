---
title: "Testing, Observability & Live Demo Evidence"
date: 2026-12-10
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Live Production Evidence (Module 1 - HTTPS & API Demo)

* **Live HTTPS Application (CloudFront + ACM):** [https://travelshare-vn.cloud-ip.cc](https://travelshare-vn.cloud-ip.cc) *(note: ECS/NAT infrastructure may be scaled to DesiredCount = 0 outside active demo windows to minimize hourly costs)*
* **API Health Check:** `https://travelshare-vn.cloud-ip.cc/api/health` -> returns HTTP 200 OK via `server: cloudfront`.
* **Demo Recordings:** End-to-end deployment and verification recordings across all 6 AWS modules (2026-12-07, 2026-12-08, 2026-12-14, 2026-12-16 & 2026-12-17).

![Live TravelShare HTTPS homepage served over CloudFront on production domain](images/live-https-homepage.png)

![ACM SSL/TLS certificate (Amazon RSA 2048) issued for travelshare-vn.cloud-ip.cc](images/live-ssl-certificate.png)

---

## Detailed Validation & Monitoring Sub-sections:
1. [5.6.1. Module 2 Test - S3 Direct Upload, Lambda Sharp & Rekognition](5.6.1-Media-Pipeline-Test/)
2. [5.6.2. Module 3 Test - Amazon S3 RAG & Rekognition Visual Trip Planner](5.6.2-Bedrock-RAG-Test/)
3. [5.6.3. Modules 4 & 6 Test - Location Routes v2 & Comprehend Review AI](5.6.3-Location-Review-Test/)
4. [5.6.4. Module 5 Test - VNPay SQS FIFO & Amazon SES](5.6.4-Payment-SES-Test/)
5. [5.6.5. CloudWatch Logs, Metrics, Alarms & Troubleshooting (Cross-Module Observability)](5.6.5-CloudWatch-Monitoring/)
