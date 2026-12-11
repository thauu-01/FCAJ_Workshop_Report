---
title: "Workshop"
date: 2026-12-10
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Deploying the TravelShare Travel Social Platform on AWS

#### Workshop Overview

In this technical workshop, I demonstrate the end-to-end migration and deployment of **TravelShare** (a travel social networking platform with AI itinerary planning and VNPay online payments) onto **AWS Cloud** in **`ap-southeast-1` (Singapore)** combined with global edge services (**Amazon CloudFront**, **`us-east-1` ACM**, **Route 53 / ClouDNS**).

The guide uses a **Hybrid Infrastructure as Code (AWS CloudFormation + AWS Management Console)** workflow alongside a **Local-First ("Code Once, Switch Anywhere")** methodology, structured into **7 main modules and 17 detailed sub-sections**:

1. **[5.1. Workshop Overview](5.1-Workshop-overview/)**
   * [5.1.1. Detailed Architecture & End-to-End Data Flows](5.1-Workshop-overview/5.1.1-Architecture-DataFlow/)
2. **[5.2. Prerequisites & Setup](5.2-Prerequisite/)**
   * [5.2.1. Accounts, IAM Permissions & MongoDB Atlas](5.2-Prerequisite/5.2.1-Accounts-Permissions/)
   * [5.2.2. Local Tooling & Local-First Verification](5.2-Prerequisite/5.2.2-Local-Tools-Test/)
3. **[5.3. Base Infrastructure, HTTPS Domain & SES](5.3-Base-Infrastructure/)**
   * [5.3.1. Domain DNS (Route 53 / ClouDNS) & ACM SSL (`us-east-1`)](5.3-Base-Infrastructure/5.3.1-Domain-ACM-SSL/)
   * [5.3.2. CloudFormation Core Deployment & CloudFront Setup](5.3-Base-Infrastructure/5.3.2-CloudFormation-Core/)
   * [5.3.3. Secrets Manager, SNS Alerts & Amazon SES Verification](5.3-Base-Infrastructure/5.3.3-Secrets-SNS-SES/)
4. **[5.4. Bedrock RAG & AWS Lambda Packaging](5.4-AI-RAG-Lambda/)**
   * [5.4.1. Amazon Bedrock Access & Knowledge Base (S3 Vectors)](5.4-AI-RAG-Lambda/5.4.1-Bedrock-KnowledgeBase/)
   * [5.4.2. Docker Linux Packaging & Lambda Worker Configuration](5.4-AI-RAG-Lambda/5.4.2-Lambda-Packaging-Deploy/)
5. **[5.5. Deploying Backend ECS Fargate & Frontend CloudFront](5.5-Deploy-ECS-Frontend/)**
   * [5.5.1. Build Backend Docker Image & Push to Amazon ECR](5.5-Deploy-ECS-Frontend/5.5.1-ECR-Docker-Push/)
   * [5.5.2. Update ECS Task Definition & Launch Fargate Service](5.5-Deploy-ECS-Frontend/5.5.2-ECS-Task-Service/)
   * [5.5.3. Build React SPA, Sync to S3 & Invalidate CloudFront](5.5-Deploy-ECS-Frontend/5.5.3-Frontend-S3-CloudFront/)
6. **[5.6. Testing, Observability & Live Demo Evidence](5.6-Testing-Validation/)**
   * [5.6.1. Module 1 Test - S3 Direct Upload, Lambda Sharp & Rekognition](5.6-Testing-Validation/5.6.1-Media-Pipeline-Test/)
   * [5.6.2. Module 2 Test - Amazon Bedrock & Knowledge Base RAG](5.6-Testing-Validation/5.6.2-Bedrock-RAG-Test/)
   * [5.6.3. Modules 3 & 5 Test - Location Routes v2 & Review AI](5.6-Testing-Validation/5.6.3-Location-Review-Test/)
   * [5.6.4. Module 4 Test - VNPay SQS FIFO & Amazon SES](5.6-Testing-Validation/5.6.4-Payment-SES-Test/)
   * [5.6.5. CloudWatch Logs, Metrics, Alarms & Troubleshooting](5.6-Testing-Validation/5.6.5-CloudWatch-Monitoring/)
7. **[5.7. Resource Clean-up](5.7-Cleanup/)**
   * [5.7.1. Quick Pause Outside Demo Hours (ECS DesiredCount = 0)](5.7-Cleanup/5.7.1-Pause-ECS/)
   * [5.7.2. Full Resource Teardown After Evaluation](5.7-Cleanup/5.7.2-Full-Teardown/)
