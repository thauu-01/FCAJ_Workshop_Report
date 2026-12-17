---
title: "Cấu hình S3 RAG & Quyền AI AWS"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

> **Lý do chuyển đổi từ Amazon Bedrock sang tổ hợp AI thuần AWS:** Tài khoản AWS mới / gói sinh viên thường gặp giới hạn quota theo ngày trên Amazon Bedrock (`Error 429: Too many tokens per day`). Để hệ thống vận hành **100% dịch vụ AWS thật**, ổn định và tối ưu chi phí (tận dụng Free Tier và không tốn phí duy trì Vector Database), TravelShare sử dụng 3 tổ hợp dịch vụ:
> * **Tra cứu Cẩm nang (RAG):** Đọc trực tiếp 12 file Markdown từ **Amazon S3 (`RAGKnowledgeBucket/travel-guides/`)** qua **S3 Gateway Endpoint** (miễn phí truyền tải nội bộ) và cache trên ECS Backend.
> * **Visual Trip Planner (Nhận diện địa danh từ ảnh):** **Amazon Rekognition** (`DetectLabels` + `DetectText` kèm bộ chấm điểm có trọng số cho 12 điểm đến Việt Nam) + **S3 RAG** + **Amazon Location Service Routes v2**.
> * **Review Insights (Phân tích đánh giá):** **Amazon Translate** (`vi <-> en`) kết hợp **Amazon Comprehend** (`DetectSentiment` + `DetectKeyPhrases`).

---

## Bước 1 - Upload 12 file Cẩm nang Du lịch lên Amazon S3

1. Mở **Amazon S3 Console (ap-southeast-1)** -> truy cập bucket `<RAGKnowledgeBucketName>` (ví dụ `travelshare-rag-knowledge-452838988518-ap-southeast-1`).
2. Tạo thư mục `travel-guides/` và tải lên toàn bộ **12 file Markdown** trong `aws/rag-data/` (chứa giá vé, giờ mở cửa, địa điểm đặc sản tại Cần Thơ, Đà Lạt, Đà Nẵng, Hạ Long, Hà Nội, TP.HCM, Hội An, Huế, Nha Trang, Ninh Bình, Phú Quốc, Sapa):
   ```powershell
   aws s3 sync .\aws\rag-data s3://<RAGKnowledgeBucketName>/travel-guides/ --region ap-southeast-1
   ```
3. Kiểm tra lại trên S3 Console xác nhận đủ 12 tệp `.md` đã được lưu trữ thành công:

![Danh sách 12 tệp cẩm nang du lịch Việt Nam đã upload lên thư mục travel-guides của Amazon S3](images/s3-rag-guides-uploaded.png)

---

## Bước 2 - Cấp quyền IAM cho ECS Task Role (`TravelShareAwsAiAccess`)

Đảm bảo `travelshare-ecs-task-role-production` có đủ quyền Least Privilege gọi **Amazon Comprehend**, **Amazon Rekognition** (`DetectLabels`, `DetectModerationLabels`, `DetectText`) và **Amazon Translate** (quyền đọc `RAGKnowledgeBucket` đã được CloudFormation gắn sẵn):

```powershell
@'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "comprehend:DetectSentiment",
        "comprehend:DetectKeyPhrases",
        "rekognition:DetectLabels",
        "rekognition:DetectModerationLabels",
        "rekognition:DetectText",
        "translate:TranslateText"
      ],
      "Resource": "*"
    }
  ]
}
'@ | Out-File -FilePath "$env:TEMP\aws-ai-policy.json" -Encoding ascii

aws iam put-role-policy `
  --role-name travelshare-ecs-task-role-production `
  --policy-name TravelShareAwsAiAccess `
  --policy-document "file://$env:TEMP\aws-ai-policy.json"
```

---

## Bước 3 - Kiểm thử nhanh Amazon Comprehend tại ap-southeast-1

Chạy lệnh AWS CLI sau để xác nhận dịch vụ phản hồi JSON tức thời mà không bị giới hạn quota:

```powershell
aws comprehend detect-sentiment `
  --text "Nha Trang beach is crystal clear and the local seafood is delicious!" `
  --language-code en `
  --region ap-southeast-1
```

*(Kết quả trả về JSON có `"Sentiment": "POSITIVE"` cùng `SentimentScore` là hạ tầng AI đã sẵn sàng.)*
