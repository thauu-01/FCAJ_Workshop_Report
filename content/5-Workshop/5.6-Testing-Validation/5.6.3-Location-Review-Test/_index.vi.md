---
title: "Kiểm thử Module 4 & 6 - Location Routes v2 & Review AI"
date: 2026-12-10
weight: 3
chapter: false
pre: " <b> 5.6.3. </b> "
---

## 1. Kiểm thử Module 4 - Tối ưu Lộ trình Bản đồ (Amazon Location Service Routes v2)

Trên trang Khám phá bản đồ (/explore), người dùng chọn nhiều điểm đến, tùy chọn chế độ phương tiện (*Ô tô*, *Xe máy*, *Đi bộ*), bật tùy chọn xuất phát từ vị trí GPS hiện tại và bấm Tối ưu lộ trình để gọi API `/api/ai/route-matrix` (`@aws-sdk/client-geo-routes`), đồng thời vẽ tuyến đường thực tế và hướng dẫn từng chặng (turn-by-turn):

![Tối ưu lộ trình điểm đến trên bản đồ Leaflet với AWS Location Routes v2](images/location-routes-map.png)

* **Kiểm chứng trên DevTools (F12 -> Network):** Request routes / route-matrix trả về isMock: false với tuyến đường bám theo mạng lưới giao thông thực tế tại Việt Nam:

![Kết quả Network DevTools xác nhận AWS Location Routes v2 trả về isMock: false](images/location-devtools-network.png)

---

## 2. Kiểm thử Module 6 - Phân tích Đánh giá AI (Amazon Comprehend & Amazon Translate)

Dưới mỗi bài viết chi tiết (ví dụ bài *Nha Trang* tại /posts/21), hệ thống hiển thị khối Tổng hợp cảm xúc cộng đồng bằng AI kèm nút bấm theo yêu cầu ✨ Phân tích Đánh giá bằng AI:

![Nút Phân tích Đánh giá bằng AI hiển thị dưới bài viết TravelShare](images/review-ai-button.png)

* Khi bấm nút, Backend dịch các bình luận tiếng Việt sang tiếng Anh qua Amazon Translate, gọi Amazon Comprehend (DetectSentiment + DetectKeyPhrases tại ap-southeast-1, trả về isMock: false, provider: "amazon-comprehend") để bóc tách cảm xúc tổng thể, tỷ lệ hài lòng (%), ưu điểm (Pros), nhược điểm (Cons) và cụm từ khóa nổi bật, sau đó dịch kết quả về tiếng Việt qua Amazon Translate (đồng thời hỗ trợ nút chuyển đổi sang bản tiếng Anh trực tiếp):

![Kết quả Phân tích Đánh giá AI bằng Amazon Comprehend và DevTools endpoint analyze-reviews](images/review-ai-result.png)
