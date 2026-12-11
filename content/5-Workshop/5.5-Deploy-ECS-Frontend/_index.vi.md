---
title: "Triển khai Backend ECS Fargate & Frontend CloudFront"
date: 2026-12-10
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Phần này hướng dẫn build Docker image Backend API đẩy lên **Amazon ECR**, cập nhật biến môi trường trên **ECS Task Definition**, khởi chạy container trên **AWS Fargate (`DesiredCount = 1`)** và đồng bộ bản build **React 19 Frontend** lên **Amazon S3 + CloudFront**.

#### Các bước thực hành chi tiết:
1. [5.5.1. Build Docker Image & Push lên Amazon ECR](5.5.1-ECR-Docker-Push/)
2. [5.5.2. Cập nhật ECS Task Definition & Khởi chạy Fargate Service](5.5.2-ECS-Task-Service/)
3. [5.5.3. Build React SPA, Sync S3 & Xóa Cache CloudFront](5.5.3-Frontend-S3-CloudFront/)
