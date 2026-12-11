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

Workshop kết hợp mô hình **Hybrid Infrastructure as Code (AWS CloudFormation + AWS Management Console)** cùng nguyên tắc phát triển **Local-First ("Code Once, Switch Anywhere")**, bao gồm **7 phần chính và 17 mục con chuyên sâu**:

1. **[5.1. Tổng quan Workshop](5.1-Workshop-overview/)**
   * [5.1.1. Kiến trúc chi tiết & Luồng dữ liệu](5.1-Workshop-overview/5.1.1-Architecture-DataFlow/)
2. **[5.2. Chuẩn bị & Điều kiện tiên quyết](5.2-Prerequisite/)**
   * [5.2.1. Tài khoản, Quyền hạn IAM & Cơ sở dữ liệu](5.2-Prerequisite/5.2.1-Accounts-Permissions/)
   * [5.2.2. Cài đặt Công cụ Cục bộ & Kiểm thử Local-First](5.2-Prerequisite/5.2.2-Local-Tools-Test/)
3. **[5.3. Dựng Hạ tầng Lõi, Tên miền HTTPS & SES](5.3-Base-Infrastructure/)**
   * [5.3.1. Tên miền (Route 53 / ClouDNS) & Chứng chỉ SSL ACM](5.3-Base-Infrastructure/5.3.1-Domain-ACM-SSL/)
   * [5.3.2. Triển khai CloudFormation & Cấu hình CloudFront](5.3-Base-Infrastructure/5.3.2-CloudFormation-Core/)
   * [5.3.3. Secrets Manager, SNS Alert & Xác minh Amazon SES](5.3-Base-Infrastructure/5.3.3-Secrets-SNS-SES/)
4. **[5.4. Cấu hình Bedrock RAG & Đóng gói AWS Lambda](5.4-AI-RAG-Lambda/)**
   * [5.4.1. Kích hoạt Amazon Bedrock & Đồng bộ Knowledge Base](5.4-AI-RAG-Lambda/5.4.1-Bedrock-KnowledgeBase/)
   * [5.4.2. Đóng gói Docker Linux & Cấu hình 2 Lambda Workers](5.4-AI-RAG-Lambda/5.4.2-Lambda-Packaging-Deploy/)
5. **[5.5. Triển khai Backend ECS Fargate & Frontend CloudFront](5.5-Deploy-ECS-Frontend/)**
   * [5.5.1. Build Docker Image & Push lên Amazon ECR](5.5-Deploy-ECS-Frontend/5.5.1-ECR-Docker-Push/)
   * [5.5.2. Cập nhật ECS Task Definition & Khởi chạy Service](5.5-Deploy-ECS-Frontend/5.5.2-ECS-Task-Service/)
   * [5.5.3. Build React SPA, Sync S3 & Xóa Cache CloudFront](5.5-Deploy-ECS-Frontend/5.5.3-Frontend-S3-CloudFront/)
6. **[5.6. Kiểm thử, Giám sát & Minh chứng Thực tế](5.6-Testing-Validation/)**
   * [5.6.1. Kiểm thử Module 1 - S3 Direct Upload, Lambda Sharp & Rekognition](5.6-Testing-Validation/5.6.1-Media-Pipeline-Test/)
   * [5.6.2. Kiểm thử Module 2 - Amazon Bedrock & Knowledge Base RAG](5.6-Testing-Validation/5.6.2-Bedrock-RAG-Test/)
   * [5.6.3. Kiểm thử Module 3 & 5 - Location Routes v2 & Review AI](5.6-Testing-Validation/5.6.3-Location-Review-Test/)
   * [5.6.4. Kiểm thử Module 4 - Thanh toán VNPay SQS FIFO & Amazon SES](5.6-Testing-Validation/5.6.4-Payment-SES-Test/)
   * [5.6.5. Giám sát Logs, Metrics, CloudWatch Alarms & Troubleshooting](5.6-Testing-Validation/5.6.5-CloudWatch-Monitoring/)
7. **[5.7. Dọn dẹp Tài nguyên (Clean-up)](5.7-Cleanup/)**
   * [5.7.1. Tạm dừng nhanh ngoài giờ Demo (ECS DesiredCount = 0)](5.7-Cleanup/5.7.1-Pause-ECS/)
   * [5.7.2. Xóa toàn bộ Tài nguyên sau Nghiệm thu (Full Teardown)](5.7-Cleanup/5.7.2-Full-Teardown/)
