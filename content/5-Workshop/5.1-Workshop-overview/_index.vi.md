---
title: "Tổng quan Workshop"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

Workshop này hướng dẫn từng bước triển khai **TravelShare** từ mã nguồn cục bộ (**Node.js/Express**, **React 19 SPA**, **MongoDB Atlas**) lên kiến trúc đám mây AWS đạt chuẩn **AWS Well-Architected Framework**.

### 1. Phương pháp phát triển Local-First ("Code Once, Switch Anywhere")
* Toàn bộ lời gọi AWS SDK ở backend được đóng gói trong thư mục `backend/src/aws/` với biến kiểm soát môi trường (`USE_AWS_MOCK` / `isAWSEnabled`).
* Khi chạy cục bộ trên máy cá nhân (`USE_AWS_MOCK=true`), hệ thống tự động dùng **Mock/Fallback** trả dữ liệu chuẩn cấu trúc để phát triển và chạy toàn bộ **bộ kiểm thử tự động (automated tests)** mà không tốn chi phí AWS.
* Khi triển khai lên AWS (`USE_AWS_MOCK=false`), ứng dụng tự động kích hoạt AWS SDK thật qua **IAM Task Role (STS)** mà không cần sửa code nghiệp vụ.

### 2. Nguyên tắc phối hợp Hybrid IaC + AWS Console
Để tránh xung đột trạng thái (*CloudFormation Drift*) trong quá trình triển khai thực tế:

| Nhóm tài nguyên | Phương thức thao tác | Lý do kỹ thuật |
| :--- | :--- | :--- |
| **Mạng & Hạ tầng lõi** (VPC, Subnets, IGW, NAT, ALB, ECS, 3 S3 Buckets, CloudFront OAC, SQS FIFO/DLQ, API Gateway, SNS, Alarms) | **AWS CloudFormation (.yml)** | Tự động hóa đồng bộ toàn bộ hạ tầng phức tạp, dễ tái tạo và xóa sạch sau demo. |
| **Bí mật & Dữ liệu** (Secrets Manager values, xác nhận SNS email, 12 file rag-data) | **AWS Management Console** | Không lưu mật khẩu trong template .yml; thao tác Console an toàn khi Update Stack. |
| **AI & Domain mở rộng** (Upload 12 file S3 RAG, quyền IAM Comprehend/Rekognition/Translate, SES DKIM & Production Access) | **AWS Console + CLI** | Cần tương tác trực quan (upload dữ liệu S3, cấp policy AI, xác minh DNS/DKIM và xin Production Access). |
| **Code Ứng dụng** (Upload ZIP 2 Lambda, Docker push ECR, ECS Revision, Sync Frontend S3) | **AWS CLI + AWS Console** | Cập nhật code ứng dụng độc lập với phần hạ tầng lõi. |

#### Mục con trong phần này:
* [5.1.1. Kiến trúc chi tiết & Luồng dữ liệu](5.1.1-Architecture-DataFlow/)
