---
title: "Kiểm thử, Giám sát & Minh chứng Thực tế"
date: 2026-12-10
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## 1. Minh chứng Sản phẩm Chạy Thực tế (Live Demo)

* **Website chạy trực tiếp (HTTPS / CloudFront + ACM):** [https://www.travelshare-vn.cloud-ip.cc](https://www.travelshare-vn.cloud-ip.cc) *(lưu ý: hạ tầng ECS/NAT có thể được tạm dừng `DesiredCount = 0` ngoài giờ demo để tối ưu chi phí)*
* **Health Check API:** `https://www.travelshare-vn.cloud-ip.cc/api/health` -> trả về `HTTP 200 OK` qua `server: cloudfront`.
* **Video Demo:** Đã quay đầy đủ quá trình triển khai và kiểm thử end-to-end 6 module trên AWS thật (`2026-12-07` & `2026-12-08`).

---

## 2. Kiểm thử Từng Module trên AWS Thật (End-to-End Validation)

### 2.1. Module 1 - S3 Direct Upload, Lambda Sharp & Rekognition Auto-Tagging
1. **Tải ảnh trực tiếp từ trình duyệt lên S3 (Presigned PUT URL):** Khi tạo bài viết mới trên web, ảnh được đẩy thẳng từ trình duyệt lên S3 Private Bucket mà không đi qua server Backend:

![Tải ảnh trực tiếp lên Amazon S3 qua Presigned PUT URL](images/s3-presigned-upload.png)

2. **Tự động nén & sinh 3 kích thước WebP qua Lambda `imageProcessor`:** Kiểm tra trên **S3 Console (`<MediaBucketName>/processed/`)** xác nhận Lambda đã tự động tạo đủ 3 thư mục `150w/`, `600w/`, `1200w/`:

![Thư mục processed trên S3 Media Vault chứa 3 kích thước 150w, 600w, 1200w](images/s3-processed-folders.png)

3. **Tự động gắn tag tiếng Việt & kiểm duyệt nội dung (Rekognition + Translate):** Kiểm tra bản ghi bài viết trên **MongoDB Atlas (`travelshare.posts`)** xác nhận trường `is_moderated: true`, `moderation_labels: []` và mảng `tags` (4 nhãn tiếng Việt) đã được Lambda tự động ghi nhận:

![MongoDB Atlas ghi nhận is_moderated và mảng tags tự động từ Amazon Rekognition](images/atlas-rekognition-tags.png)

---

### 2.2. Module 2 - Amazon Bedrock (Claude Haiku 4.5) & Bedrock Knowledge Base (RAG)
1. **Tra cứu Cẩm nang Thực tế từ Bedrock Knowledge Base (S3 Vectors):** Khi chọn điểm đến (ví dụ *Phú Quốc*), giao diện truy xuất trực tiếp giờ mở cửa, giá vé Grand World / VinWonders và lưu ý thực tế từ dữ liệu RAG đã index trên S3 Vectors:

![Tra cứu dữ liệu thực tế từ Amazon Bedrock Knowledge Base (RAG)](images/bedrock-rag-ui.png)

2. **Trợ lý AI tạo lịch trình & Quản lý lượt VIP:** Tài khoản VIP hiển thị số lượt AI còn lại (`VIP • Còn 5 lượt sử dụng`), tự động trừ lượt sau mỗi lần tạo lịch trình và hỗ trợ nút `+ Nạp thêm lượt` trực tiếp qua VNPay:

![Giao diện Trợ lý AI tạo lịch trình TravelShare dùng Bedrock Claude Haiku + RAG](images/bedrock-trip-planner.png)

---

### 2.3. Module 3 & Module 5 - Amazon Location Service Routes v2 & Review AI + Translate
* **Location Routes v2:** Khi tính lộ trình trên bản đồ `/explore` hoặc `/trips` (kèm tùy chọn *"Xuất phát từ vị trí của tôi"*), tuyến đường bám sát đường phố thực tế ở Việt Nam. Kiểm tra **Chrome DevTools (`F12`) -> Network -> `route-matrix` / `routes`** xác nhận phản hồi trả về **`isMock: false`**.
* **Review AI + Amazon Translate:** Dưới mỗi bài viết, bấm nút *"Phân tích Đánh giá bằng AI"* để nhận thẻ tổng hợp cảm xúc (Pros/Cons, tỷ lệ hài lòng) từ Bedrock và bấm *"Dịch sang Tiếng Anh"* để dịch trực tiếp bằng **Amazon Translate**.

---

### 2.4. Module 4 - Thanh toán VNPay Bất đồng bộ (SQS FIFO + Lambda) & Amazon SES
1. **Thanh toán qua cổng VNPay Sandbox:** Chọn gói nâng cấp `5 lượt VIP - 50.000 VNĐ`, nhập thẻ test NCB và xác thực giao dịch:

![Thanh toán gói VIP 50.000 VNĐ qua cổng VNPay Sandbox](images/vnpay-checkout.png)

2. **Cộng lượt thành công không treo màn hình:** Sau khi xác nhận OTP VNPay, hệ thống chuyển về `/payment/vnpay-return` hiển thị **"Thanh Toán Thành Công"** và cộng ngay **`+5 lượt VIP`** qua luồng `SQS FIFO -> Lambda paymentWorker`:

![Màn hình xác nhận thanh toán thành công và cộng 5 lượt VIP](images/vnpay-success.png)

3. **Email OTP 6 số (Đăng ký & Quên mật khẩu) qua Amazon SES:** Người dùng nhận mã OTP 6 số gửi từ `noreply@travelshare-vn.cloud-ip.cc` và xác thực trực tiếp trên giao diện:

![Giao diện xác thực mã OTP 6 số gửi qua Amazon SES](images/ses-otp-verify-ui.png)

![Email mã OTP đặt lại mật khẩu gửi thành công từ Amazon SES](images/ses-otp-email.png)

4. **Email Hóa đơn điện tử tự động từ Lambda `paymentWorker` qua Amazon SES:** Hộp thư nhận đầy đủ mã giao dịch, gói dịch vụ, số lượt AI nhận được và tổng tiền:

![Email hóa đơn giao dịch VNPay gửi tự động qua Amazon SES](images/ses-einvoice-email.png)

---

## 3. Giám sát Logs, Metrics & Cảnh báo (Observability)

### 3.1. Theo dõi Logs tập trung qua Amazon CloudWatch
Kiểm tra trực tiếp log thực thi của ECS Backend và 2 AWS Lambda bằng AWS CLI:
```powershell
# Xem log container Backend ECS Fargate
aws logs tail /ecs/travelshare-backend-production --since 15m --region ap-southeast-1

# Xem log Lambda xử lý ảnh (Sharp + Rekognition + Translate)
aws logs tail /aws/lambda/travelshare-image-processor-production --since 30m --region ap-southeast-1

# Kiểm tra thống kê gửi email Amazon SES (delivery / bounce / reject)
aws ses get-send-statistics --region ap-southeast-1
```

### 3.2. Hệ thống Cảnh báo CloudWatch Alarms & Amazon SNS
CloudFormation đã tự động cấu hình **3 CloudWatch Alarms** giám sát liên tục và gửi email cảnh báo về quản trị viên qua **Amazon SNS (`AdminAlertTopic`)** khi vượt ngưỡng:

| Tên Alarm | Chỉ số giám sát (Metric) | Ngưỡng kích hoạt | Ý nghĩa vận hành |
| :--- | :--- | :--- | :--- |
| **`vnpay-dlq-not-empty`** | `ApproximateNumberOfMessagesVisible` (SQS DLQ) | `> 0` | Cảnh báo ngay lập tức khi có giao dịch VNPay xử lý thất bại sau 3 lần retry (`maxReceiveCount = 3`) để Admin đối soát kịp thời. |
| **`moderation-flagged-high`** | Custom Metric (`ModerationFlaggedCount`) | `> 5` | Phát hiện bất thường khi có nhiều ảnh vi phạm/nhạy cảm bị Rekognition gắn cờ liên tiếp. |
| **`bedrock-high-latency`** | Custom Metric (`BedrockLatencyMs`) | Vượt ngưỡng cấu hình | Theo dõi độ trễ gọi mô hình AI Cross-Region để kịp thời điều chỉnh hoặc kích hoạt fallback. |

---

## 4. Bảng Xử lý Sự cố Thực tế (Troubleshooting Lessons Learned)

| Sự cố gặp phải | Nguyên nhân | Cách khắc phục đã áp dụng |
| :--- | :--- | :--- |
| Giao dịch VNPay treo ở *"Đang xử lý giao dịch"* | `paymentWorker` đặt `REQUIRE_VNPAY_SIGNATURE=true` từ chối JSON nội bộ từ ECS | Đặt `REQUIRE_VNPAY_SIGNATURE = false` trên Lambda `paymentWorker`. |
| API `/api/ai/routes` báo lỗi 500 ở Singapore | Tham số `Languages` không được hỗ trợ bởi Location Routes v2 tại `ap-southeast-1` | Loại bỏ tham số `Languages` trong `backend/src/aws/location.service.js`. |
| CloudFront SPA biến lỗi `404` API thành `200 HTML` | `CustomErrorResponses` chuyển `404 -> 200 /index.html` cho React Router | Chuẩn hóa lỗi nghiệp vụ dưới `/api/*` trả `400 Bad Request` thay vì `404`. |
| Mở Frontend qua CloudFront bị `403 Access Denied` | Upload thủ công bọc nhầm thư mục `dist/` vào S3 | Dùng `aws s3 sync ./frontend/dist s3://<Bucket> --delete` + CloudFront Invalidation `/*`. |
| Gmail chặn ngầm email từ đuôi `.cloud-ip.cc` | Chính sách chống spam của Gmail với tên miền động miễn phí | Cấu hình đủ DKIM/SPF/DMARC, xin SES Production Access và kiểm thử bằng mail trường (`@student.hcmute.edu.vn`) / Outlook. |
