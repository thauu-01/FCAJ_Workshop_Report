---
title: "Tạm dừng nhanh ngoài giờ Demo"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.7.1. </b> "
---

Nếu vẫn cần giữ hạ tầng để demo tiếp trong những ngày kế tiếp và muốn tạm ngừng chi phí tính toán của **ECS Fargate**:

1. Mở **Amazon ECS Console (`ap-southeast-1`) -> Clusters -> `travelshare-cluster-production` -> Services -> `travelshare-backend-service-production`**.
2. Bấm **Update service** -> đặt **Desired tasks = `0`** -> bấm **Update**.

*(Hoặc chạy nhanh 1 lệnh qua AWS CLI:)*
```powershell
aws ecs update-service --cluster travelshare-cluster-production --service travelshare-backend-service-production --desired-count 0 --region ap-southeast-1
```

{{% notice note %}}
**Lưu ý về chi phí theo giờ:** Việc chỉnh `DesiredCount = 0` sẽ dừng ngay chi phí ECS Fargate, nhưng **NAT Gateway** và **Application Load Balancer (ALB)** vẫn tính phí theo giờ chừng nào CloudFormation Stack còn tồn tại. Khi hoàn tất nghiệm thu, hãy chuyển sang mục **5.7.2** để xóa sạch toàn bộ stack.
{{% /notice %}}
