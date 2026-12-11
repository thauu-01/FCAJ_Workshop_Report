---
title: "Deploying Backend ECS Fargate & Frontend CloudFront"
date: 2026-12-10
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

This module covers building and pushing the backend Docker image to **Amazon ECR**, updating **ECS Task Definition** environment variables, launching the **AWS Fargate Service (`DesiredCount = 1`)**, and syncing the **React 19 Frontend** build to **Amazon S3 + CloudFront**.

#### Step-by-step Sub-sections:
1. [5.5.1. Build Backend Docker Image & Push to Amazon ECR](5.5.1-ECR-Docker-Push/)
2. [5.5.2. Update ECS Task Definition & Launch Fargate Service](5.5.2-ECS-Task-Service/)
3. [5.5.3. Build React SPA, Sync to S3 & Invalidate CloudFront](5.5.3-Frontend-S3-CloudFront/)
