---
title: "Kiểm thử, Giám sát & Minh chứng Thực tế"
date: 2026-12-10
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Minh chứng Sản phẩm Chạy Thực tế (Module 1 - Live Demo HTTPS & API)

* **Website chạy trực tiếp (HTTPS / CloudFront + ACM):** [https://travelshare-vn.cloud-ip.cc](https://travelshare-vn.cloud-ip.cc) *(lưu ý: hạ tầng ECS/NAT có thể tạm dừng DesiredCount = 0 ngoài giờ demo để tối ưu chi phí)*
* **API Health Check:** `https://travelshare-vn.cloud-ip.cc/api/health` -> trả về HTTP 200 OK qua `server: cloudfront`.
* **Video Demo:** Toàn bộ quá trình triển khai và kiểm thử end-to-end 6 module đã được quay video kiểm chứng thực tế (2026-12-07, 2026-12-08, 2026-12-14, 2026-12-16 & 2026-12-17).

![Trang chủ TravelShare chạy HTTPS thực tế trên domain production qua CloudFront](images/live-https-homepage.png)

![Chứng chỉ SSL/TLS Amazon RSA 2048 cấp bởi ACM cho tên miền travelshare-vn.cloud-ip.cc](images/live-ssl-certificate.png)

---

## Các mục Kiểm thử & Giám sát Chi tiết:
1. [5.6.1. Kiểm thử Module 2 - S3 Direct Upload, Lambda Sharp & Rekognition](5.6.1-Media-Pipeline-Test/)
2. [5.6.2. Kiểm thử Module 3 - Amazon S3 RAG & Rekognition Visual Trip Planner](5.6.2-Bedrock-RAG-Test/)
3. [5.6.3. Kiểm thử Module 4 & 6 - Location Routes v2 & Comprehend Review AI](5.6.3-Location-Review-Test/)
4. [5.6.4. Kiểm thử Module 5 - Thanh toán VNPay SQS FIFO & Amazon SES](5.6.4-Payment-SES-Test/)
5. [5.6.5. Giám sát Logs, Metrics, Alarms & Troubleshooting (Toàn hệ thống)](5.6.5-CloudWatch-Monitoring/)
