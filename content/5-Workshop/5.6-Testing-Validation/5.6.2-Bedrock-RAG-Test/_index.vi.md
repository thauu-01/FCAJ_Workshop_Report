---
title: "Kiểm thử Module 3 - Bedrock & Knowledge Base RAG"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
---

## 1. Tra cứu Cẩm nang Du lịch Thực tế (Knowledge Base RAG trên S3 Vectors)

Khi chọn điểm đến (ví dụ *Phú Quốc*), hệ thống truy vấn **Amazon Bedrock Knowledge Base** (`RetrieveAndGenerate` trên 12 file dữ liệu trong S3 Vectors) để hiển thị chính xác giờ mở cửa, giá vé cáp treo Hòn Thơm, giá vé Grand World / VinWonders và các món đặc sản địa phương:

![Tra cứu cẩm nang thực tế từ Amazon Bedrock Knowledge Base trên TravelShare](images/bedrock-rag-ui.png)

---

## 2. Trợ lý AI Lập Lịch trình & Trừ lượt VIP

Khi khởi tạo lịch trình mới (qua văn bản hoặc ảnh chụp địa danh Vision) bằng **Amazon Bedrock (`global.anthropic.claude-haiku-4-5-20251001-v1:0`)** kèm chuỗi fallback tự động sang Gemini/Groq, hệ thống trừ đúng -1 lượt AI trong tài khoản VIP và hiển thị số lượt còn lại (VIP • Còn 5 lượt sử dụng) cùng nút + Nạp thêm lượt kết nối cổng thanh toán VNPay:

![Giao diện Trợ lý AI tạo lịch trình TravelShare dùng Bedrock Claude Haiku 4.5 + RAG](images/bedrock-trip-planner.png)

*(Có thể kiểm tra log chi tiết gọi model trên CloudWatch Log Group `/ecs/travelshare-backend-production`.)*
