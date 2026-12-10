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

The workshop adopts a **Hybrid Infrastructure as Code (AWS CloudFormation + AWS Management Console)** workflow alongside a **Local-First ("Code Once, Switch Anywhere")** architecture covering six production-grade AWS workloads:
1. **Secure Networking & Containers:** Multi-AZ VPC, Public/Private Subnets, Application Load Balancer (ALB), NAT Gateway, zero-cost S3 Gateway Endpoint, **Amazon ECS on AWS Fargate**, **Amazon ECR**, and **AWS Secrets Manager**.
2. **Event-Driven Media Pipeline:** **S3 Presigned PUT URL** -> **AWS Lambda (`imageProcessor` + Sharp)** -> **Amazon Rekognition** (Vietnamese auto-tagging, category classification, content moderation) -> **Amazon CloudFront (OAC)**.
3. **Multimodal AI & Grounded RAG:** **Amazon Bedrock (Claude Haiku 4.5)** paired with **Bedrock Knowledge Base + Amazon S3 Vectors** indexing 12 Vietnam travel guides.
4. **Map Route Optimization:** **Amazon Location Service Routes v2** computing real road route matrices rendered on Leaflet.
5. **Asynchronous Payments & Transactional Email:** **Amazon API Gateway (HTTP API)** -> **Amazon SQS FIFO + Dead-Letter Queue** -> **AWS Lambda (`paymentWorker`)** -> **Amazon SES** (6-digit OTP & e-invoices).
6. **Observability, Validation & Clean-up:** **Amazon CloudWatch (Logs, Metrics, 3 Alarms)** -> **Amazon SNS** and a full cost-safe teardown guide.

#### Table of Contents

1. [Overview & Detailed Architecture](5.1-Workshop-overview/)
2. [Prerequisites & Setup](5.2-Prerequisite/)
3. [Base Infrastructure, HTTPS Domain & SES](5.3-Base-Infrastructure/)
4. [Bedrock RAG & AWS Lambda Packaging](5.4-AI-RAG-Lambda/)
5. [Deploying Backend ECS Fargate & Frontend CloudFront](5.5-Deploy-ECS-Frontend/)
6. [Testing, Observability & Live Demo Evidence](5.6-Testing-Validation/)
7. [Resource Clean-up](5.7-Cleanup/)
