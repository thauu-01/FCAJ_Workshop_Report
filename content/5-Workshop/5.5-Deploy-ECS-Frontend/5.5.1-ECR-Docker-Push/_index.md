---
title: "Build Docker Image & Push to Amazon ECR"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.5.1. </b> "
---

## Step 1 - Retrieve Push Commands in Amazon ECR Console

1. Open **Amazon ECR Console (`ap-southeast-1`) -> Repositories -> Private -> `travelshare-backend`**.
2. Click **View push commands** to copy the exact authentication, build, tag, and push sequence:

![Amazon ECR View push commands modal for travelshare-backend](images/ecr-push-commands.png)

---

## Step 2 - Authenticate, Build & Push the Backend Container Image

In PowerShell at `d:\1` (with Docker Desktop running), execute the 4 commands (replace `<AccountId>` with your 12-digit AWS Account ID):

```powershell
# 1. Authenticate Docker with Amazon ECR
aws ecr get-login-password --region ap-southeast-1 | docker login --username AWS --password-stdin <AccountId>.dkr.ecr.ap-southeast-1.amazonaws.com

# 2. Build the backend image (Node.js 20 Alpine)
docker build -t travelshare-backend ./backend

# 3. Tag image with the ECR repository URI
docker tag travelshare-backend:latest <AccountId>.dkr.ecr.ap-southeast-1.amazonaws.com/travelshare-backend:latest

# 4. Push image to ECR
docker push <AccountId>.dkr.ecr.ap-southeast-1.amazonaws.com/travelshare-backend:latest
```

![Building the travelshare-backend Docker image in terminal](images/docker-build-backend.png)
