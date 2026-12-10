---
title: "Workshop"
date: 2026-12-10
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Triển khai Nền tảng Mạng xã hội Du lịch TravelShare lên Hạ tầng AWS

#### Tổng quan Workshop

Trong bài thực hành (Workshop) này, em trình bày toàn bộ quy trình chuyển đổi và triển khai dự án **TravelShare** (ứng dụng mạng xã hội du lịch tích hợp AI lập lịch trình và thanh toán VNPay) lên hệ sinh thái **AWS Cloud** tại Region **`ap-southeast-1` (Singapore)** kết hợp tầng Edge toàn cầu (**Amazon CloudFront**, **ACM `us-east-1`**, **Route 53 / ClouDNS**).

Workshop kết hợp mô hình **Hybrid Infrastructure as Code (AWS CloudFormation + AWS Management Console)** cùng nguyên tắc phát triển **Local-First ("Code Once, Switch Anywhere")**, giúp người thực hiện nắm vững trọn vẹn 6 nhóm bài toán thực tế trên AWS:
1. **Hạ tầng mạng & Container an toàn:** VPC Multi-AZ, Public/Private Subnets, Application Load Balancer (ALB), NAT Gateway, S3 Gateway Endpoint, **Amazon ECS on AWS Fargate**, **Amazon ECR** và **AWS Secrets Manager**.
2. **Pipeline xử lý ảnh hướng sự kiện:** **S3 Presigned PUT URL** -> **AWS Lambda (`imageProcessor` + Sharp)** -> **Amazon Rekognition** (tự động gắn tag tiếng Việt, phân loại danh mục, kiểm duyệt nội dung nhạy cảm) -> **Amazon CloudFront (OAC)**.
3. **AI Đa phương tiện & RAG thực tế:** **Amazon Bedrock (Claude Haiku 4.5)** kết hợp **Bedrock Knowledge Base + Amazon S3 Vectors** trên 12 bộ cẩm nang du lịch Việt Nam.
4. **Tối ưu lộ trình bản đồ:** **Amazon Location Service Routes v2** tính ma trận khoảng cách và vẽ đường đi thực tế trên Leaflet.
5. **Thanh toán bất đồng bộ & Email giao dịch:** **Amazon API Gateway (HTTP API)** -> **Amazon SQS FIFO + Dead-Letter Queue** -> **AWS Lambda (`paymentWorker`)** -> **Amazon SES** (OTP 6 số & hóa đơn điện tử).
6. **Giám sát, Kiểm thử & Dọn dẹp:** **Amazon CloudWatch (Logs, Metrics, 3 Alarms)** -> **Amazon SNS** và quy trình tối ưu chi phí / teardown tài nguyên.

#### Nội dung chi tiết

1. [Tổng quan & Kiến trúc chi tiết](5.1-Workshop-overview/)
2. [Chuẩn bị & Điều kiện tiên quyết](5.2-Prerequisite/)
3. [Dựng Hạ tầng Lõi, Tên miền HTTPS & SES](5.3-Base-Infrastructure/)
4. [Cấu hình Bedrock RAG & Đóng gói AWS Lambda](5.4-AI-RAG-Lambda/)
5. [Triển khai Backend ECS Fargate & Frontend CloudFront](5.5-Deploy-ECS-Frontend/)
6. [Kiểm thử, Giám sát & Minh chứng Thực tế](5.6-Testing-Validation/)
7. [Dọn dẹp Tài nguyên (Clean-up)](5.7-Cleanup/)
