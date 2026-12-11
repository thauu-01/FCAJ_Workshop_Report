---
title: "Build Docker Image & Push lên Amazon ECR"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.5.1. </b> "
---

## Bước 1 - Xem lệnh Push Commands trên Amazon ECR Console

1. Mở **Amazon ECR Console (`ap-southeast-1`) -> Repositories -> Private -> `travelshare-backend`**.
2. Bấm nút **View push commands** để lấy đúng chuỗi lệnh đăng nhập, build, tag và push Docker image vào repository của tài khoản:

![Hướng dẫn View push commands trên Amazon ECR cho repository travelshare-backend](images/ecr-push-commands.png)

---

## Bước 2 - Đăng nhập ECR, Build & Push Docker Image

Mở PowerShell tại `d:\1` (đảm bảo Docker Desktop đang chạy) và thực thi lần lượt 4 lệnh sau *(thay `<AccountId>` bằng AWS Account ID 12 chữ số; chú ý không bỏ sót bước `docker tag`)*:

```powershell
# 1. Đăng nhập Docker vào Amazon ECR
aws ecr get-login-password --region ap-southeast-1 | docker login --username AWS --password-stdin <AccountId>.dkr.ecr.ap-southeast-1.amazonaws.com

# 2. Build Docker image backend (Node.js 20 Alpine)
docker build -t travelshare-backend ./backend

# 3. Gắn tag trỏ tới URI repository ECR
docker tag travelshare-backend:latest <AccountId>.dkr.ecr.ap-southeast-1.amazonaws.com/travelshare-backend:latest

# 4. Push image lên ECR
docker push <AccountId>.dkr.ecr.ap-southeast-1.amazonaws.com/travelshare-backend:latest
```

![Build thành công Docker image travelshare-backend trong terminal](images/docker-build-backend.png)
