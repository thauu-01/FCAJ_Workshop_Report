---
title: "Kiểm thử Module 4 & 6 - Location Routes v2 & Review AI"
date: 2026-12-10
weight: 3
chapter: false
pre: " <b> 5.6.3. </b> "
---

## 1. Kiểm thử Module 4 - Tối ưu Lộ trình Bản đồ (Amazon Location Service Routes v2)

Trên trang **Khám phá bản đồ (`/explore`)**, người dùng chọn nhiều điểm đến, tùy chọn chế độ phương tiện (*Ô tô*, *Xe máy*, *Đi bộ*), bật tùy chọn xuất phát từ vị trí GPS hiện tại và bấm **Tối ưu lộ trình** để gọi API `/api/ai/route-matrix` (`@aws-sdk/client-geo-routes`), đồng thời vẽ tuyến đường thực tế và hướng dẫn từng chặng (turn-by-turn):

![Tối ưu lộ trình điểm đến trên bản đồ Leaflet với AWS Location Routes v2](images/location-routes-map.png)

* **Kiểm chứng trên DevTools (F12 -> Network):** Request `routes` / `route-matrix` trả về `isMock: false` với tuyến đường bám theo mạng lưới giao thông thực tế tại Việt Nam:

![Kết quả Network DevTools xác nhận AWS Location Routes v2 trả về isMock: false](images/location-devtools-network.png)

---

## 2. Kiểm thử Module 6 - Phân tích Đánh giá AI (Bedrock) & Amazon Translate

Dưới mỗi bài viết chi tiết (ví dụ bài *Nha Trang* tại `/posts/21`), hệ thống hiển thị khối **Tổng hợp cảm xúc cộng đồng bằng AI** kèm nút bấm theo yêu cầu **✨ Phân tích Đánh giá bằng AI**:

![Nút Phân tích Đánh giá bằng AI hiển thị dưới bài viết TravelShare](images/review-ai-button.png)

* Khi bấm nút, Backend tổng hợp bình luận tiếng Việt qua **Amazon Bedrock** trả về JSON gồm tỷ lệ hài lòng (%), danh sách ưu điểm (Pros), nhược điểm (Cons), tóm tắt và cho phép chuyển ngữ sang tiếng Anh qua **Amazon Translate**.
