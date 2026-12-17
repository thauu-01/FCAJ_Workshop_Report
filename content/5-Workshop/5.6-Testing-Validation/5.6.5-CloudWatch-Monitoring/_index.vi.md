---
title: "Giám sát Logs, Metrics, Alarms & Troubleshooting (Toàn hệ thống)"
date: 2026-12-10
weight: 5
chapter: false
pre: " <b> 5.6.5. </b> "
---

## 1. Theo dõi Logs Tập trung qua Amazon CloudWatch & SES

Sử dụng AWS CLI v2 để kiểm tra trực tiếp log thực thi theo thời gian thực của Backend ECS Fargate, 2 AWS Lambda và chỉ số gửi email của Amazon SES:

```powershell
# 1. Xem log container Backend ECS Fargate
aws logs tail /ecs/travelshare-backend-production --since 15m --region ap-southeast-1

# 2. Xem log Lambda xử lý ảnh (Sharp + Rekognition + Translate)
aws logs tail /aws/lambda/travelshare-image-processor-production --since 30m --region ap-southeast-1

# 3. Xem log Lambda xử lý thanh toán (SQS FIFO + SES)
aws logs tail /aws/lambda/travelshare-payment-worker-production --since 30m --region ap-southeast-1

# 4. Kiểm tra thống kê gửi email Amazon SES (Deliveries / Bounces / Rejects)
aws ses get-send-statistics --region ap-southeast-1
```

---

## 2. Giám sát SQS FIFO, CloudWatch Alarms & Kiểm thử Cảnh báo SNS

Ngoài CloudWatch Logs, bảng điều khiển **Amazon SQS Monitoring** theo dõi trực tiếp lưu lượng message đi qua hàng đợi chính `travelshare-vnpay-payments-production.fifo`:

![Biểu đồ CloudWatch metrics cho hàng đợi SQS FIFO thanh toán VNPay](images/cloudwatch-sqs-metrics.png)

CloudFormation đã khởi tạo sẵn **3 CloudWatch Alarms** giám sát tự động và gửi cảnh báo tới email quản trị viên qua **Amazon SNS (AdminAlertTopic)** khi vượt ngưỡng:

| Tên Alarm | Chỉ số giám sát (Metric) | Ngưỡng kích hoạt | Ý nghĩa vận hành |
| :--- | :--- | :--- | :--- |
| **`travelshare-vnpay-dlq-not-empty-production`** | `ApproximateNumberOfMessagesVisible` (SQS DLQ) | > 0 (1 phút) | Cảnh báo ngay lập tức khi có giao dịch VNPay xử lý lỗi sau 3 lần retry (maxReceiveCount = 3) để Admin đối soát kịp thời. |
| **`travelshare-moderation-flagged-high-production`** | Custom Metric (`ModerationFlaggedCount`) | > 5 (5 phút) | Phát hiện bất thường khi có nhiều ảnh vi phạm/nhạy cảm bị Amazon Rekognition gắn cờ liên tiếp. |
| **`travelshare-bedrock-high-latency-production`** | Custom Metric (`BedrockInvokeLatencyMs` - AI Latency) | > 5000 ms (5 phút) | Theo dõi độ trễ gọi dịch vụ AI AWS (giữ tên Alarm/Metric từ template CloudFormation gốc) để kịp thời điều chỉnh timeout hoặc fallback. |

![CloudWatch Alarms Console hiển thị cả 3 alarm ở trạng thái OK](images/cloudwatch-alarms-ok.png)

### Kiểm thử Kích hoạt Alarm DLQ & Cảnh báo Email SNS Thực tế

Để kiểm chứng cơ chế vận hành cảnh báo end-to-end, em gửi một message lỗi giả lập vào hàng đợi **Dead-Letter Queue (DLQ)**. Ngay khi chỉ số `ApproximateNumberOfMessagesVisible` vượt ngưỡng > 0:

![Biểu đồ metric ApproximateNumberOfMessagesVisible vượt ngưỡng kích hoạt trên CloudWatch Alarm](images/cloudwatch-alarm-metric-graph.png)

Alarm `travelshare-vnpay-dlq-not-empty-production` lập tức chuyển từ OK sang trạng thái cảnh báo (In alarm) và kích hoạt **AdminAlertTopic**:

![CloudWatch Alarm chuyển trạng thái In alarm khi DLQ có message lỗi](images/cloudwatch-dlq-alarm-triggered.png)

Hệ thống Amazon SNS gửi email thông báo sự cố tức thời tới hộp thư quản trị viên kèm chi tiết Alarm, lý do vượt ngưỡng và khung thời gian UTC:

![Email cảnh báo AWS Notification gửi từ Amazon SNS khi CloudWatch Alarm kích hoạt](images/sns-alarm-email-alert.png)

---

## 3. Bảng Xử lý Sự cố Thực tế (Troubleshooting Lessons Learned)

| Sự cố gặp phải | Nguyên nhân gốc rễ | Cách khắc phục đã áp dụng |
| :--- | :--- | :--- |
| Amazon Bedrock báo lỗi `429: Too many tokens per day` | Tài khoản AWS mới / sinh viên bị giới hạn quota token theo ngày trên Bedrock | Chuyển toàn bộ tính năng AI sang tổ hợp dịch vụ AWS thuần (**Amazon Comprehend + Amazon Rekognition + Amazon Translate + S3 Direct RAG**) với `AI_PROVIDER = aws-native`. |
| Giao dịch VNPay treo ở *"Đang xử lý giao dịch"* | paymentWorker đặt `REQUIRE_VNPAY_SIGNATURE=true` từ chối JSON nội bộ từ ECS | Đặt `REQUIRE_VNPAY_SIGNATURE = false` trên Lambda paymentWorker. |
| API `/api/ai/routes` báo lỗi 500 ở Singapore | Tham số `Languages` không được hỗ trợ bởi Location Routes v2 tại ap-southeast-1 | Loại bỏ tham số `Languages` trong `backend/src/aws/location.service.js`. |
| CloudFront SPA biến lỗi 404 API thành 200 HTML | `CustomErrorResponses` chuyển 404 -> 200 /index.html cho React Router | Chuẩn hóa lỗi nghiệp vụ dưới `/api/*` trả 400 Bad Request thay vì 404. |
| Mở Frontend qua CloudFront bị 403 Access Denied | Upload thủ công bọc nhầm thư mục dist/ vào S3 | Dùng `aws s3 sync ./frontend/dist s3://<Bucket> --delete` + CloudFront Invalidation `/*`. |
| Gmail chặn ngầm email từ đuôi .cloud-ip.cc | Chính sách chống spam của Gmail với tên miền động miễn phí | Cấu hình đủ DKIM/SPF/DMARC, xin SES Production Access và kiểm thử bằng mail trường (@student.hcmute.edu.vn) / Outlook. |
