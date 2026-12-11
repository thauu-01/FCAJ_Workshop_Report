---
title: "Dựng Hạ tầng Lõi, Tên miền HTTPS & SES"
date: 2026-12-10
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

Phần này hướng dẫn thiết lập tên miền HTTPS (**Route 53 / ClouDNS Free Zone + ACM `us-east-1`**), triển khai hạ tầng mạng & dịch vụ lõi bằng **AWS CloudFormation (`ap-southeast-1`)**, điền bí mật vào **Secrets Manager**, kích hoạt **SNS** và xác minh gửi email trên **Amazon SES**.

#### Các bước thực hành chi tiết:
1. [5.3.1. Tên miền (Route 53 / ClouDNS) & Chứng chỉ SSL ACM (`us-east-1`)](5.3.1-Domain-ACM-SSL/)
2. [5.3.2. Triển khai CloudFormation & Cấu hình CloudFront](5.3.2-CloudFormation-Core/)
3. [5.3.3. Secrets Manager, SNS Alert & Xác minh Amazon SES](5.3.3-Secrets-SNS-SES/)
