---
title: "Kiểm thử Module 3 - S3 RAG & Rekognition Visual Trip Planner"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
---

## 1. Tra cứu Cẩm nang Du lịch Thực tế (Amazon S3 Direct RAG)

Khi chọn điểm đến trên `/trips/ai` (ví dụ *Hội An*), Backend ECS đọc trực tiếp 12 tệp cẩm nang từ **Amazon S3 (`s3://<RAGKnowledgeBucketName>/travel-guides/*.md`)** qua **S3 Gateway Endpoint** (miễn phí truyền tải nội bộ, trả về `isMock: false`, `provider: "amazon-s3-rag"`) để hiển thị chính xác giờ mở cửa, giá vé tham quan phố cổ (`80.000đ` / `120.000đ`), đặc sản Cao lầu (`35.000 - 55.000đ`) kèm nguồn trích dẫn:

![Tra cứu cẩm nang thực tế từ Amazon S3 RAG trên TravelShare](images/bedrock-rag-ui.png)

---

## 2. Trợ lý AI Lập Lịch trình & Nhận diện Địa danh từ Ảnh (Amazon Rekognition + Location)

Giao diện `/trips/ai` hiển thị số lượt sử dụng của tài khoản VIP (`VIP • Còn 13 lượt sử dụng`), nút **+ Nạp thêm lượt** kết nối VNPay và 2 chế độ tạo lịch trình (**Chọn Điểm Đến** hoặc **Ảnh Địa Danh Vision AI** dùng **Amazon Rekognition**):

![Giao diện Trợ lý AI tạo lịch trình TravelShare dùng Rekognition, Location và S3 RAG](images/bedrock-trip-planner.png)

Khi tải lên một bức ảnh địa danh (`.jpg` / `.png`, ví dụ ảnh cầu Rồng / thành phố Đà Nẵng), **Amazon Rekognition** (`DetectLabels` + `DetectText`) phân tích nhãn ảnh và chấm điểm có trọng số để nhận diện chính xác điểm đến **Đà Nẵng**, kết hợp cẩm nang **Amazon S3 RAG**, dữ liệu địa điểm trên **MongoDB Atlas** và **Amazon Location Service Routes v2** để tạo hành trình 3N2Đ chi tiết (và trừ đúng -1 lượt VIP):

![Kết quả Hành trình Đà Nẵng 3N2Đ tạo từ ảnh bằng Amazon Rekognition và S3 RAG](images/vision-trip-rekognition-result.png)

*(Có thể kiểm tra log gọi dịch vụ AWS thực tế trên CloudWatch Log Group `/ecs/travelshare-backend-production`.)*
