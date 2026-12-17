---
title: "Workshop Overview"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

This workshop provides a step-by-step guide to deploying **TravelShare** (**Node.js/Express**, **React 19 SPA**, **MongoDB Atlas**) onto a production-grade AWS architecture aligned with the **AWS Well-Architected Framework**.

### 1. Local-First Engineering ("Code Once, Switch Anywhere")
* All AWS SDK calls in the backend are encapsulated under `backend/src/aws/` behind an environment guard (`USE_AWS_MOCK` / `isAWSEnabled`).
* Locally (`USE_AWS_MOCK=true`), each service returns schema-compliant mock data so the entire **automated test suite** runs at zero cloud cost.
* On AWS (`USE_AWS_MOCK=false`), the exact same codebase switches automatically to live AWS SDK calls authenticated via **IAM Task Role (STS)**.

### 2. Hybrid IaC + AWS Console Governance
To eliminate *CloudFormation Drift* throughout deployment:

| Resource Group | Management Approach | Technical Rationale |
| :--- | :--- | :--- |
| **Core Network & Compute** (VPC, Subnets, IGW, NAT, ALB, ECS, 3 S3 Buckets, CloudFront OAC, SQS FIFO/DLQ, API Gateway, SNS, Alarms) | **AWS CloudFormation (.yml)** | Provisioned declaratively for repeatability and clean teardown after demos. |
| **Secrets & Data** (Secrets Manager values, SNS email confirmation, 12 rag-data files) | **AWS Management Console** | Keeps credentials out of .yml templates and prevents accidental overwrites during stack updates. |
| **Interactive AI & Domain Setup** (S3 RAG guides upload, Comprehend/Rekognition/Translate IAM policy, SES DKIM & Production Access) | **AWS Console + CLI** | Requires interactive file uploads, IAM AI policy verification, and DNS/DKIM validation. |
| **Application Deployments** (Lambda ZIP upload, ECR Docker push, ECS Task Revision, S3 Frontend sync) | **AWS CLI + AWS Console** | Releases application code independently from base infrastructure. |

#### Sub-section:
* [5.1.1. Detailed Architecture & End-to-End Data Flows](5.1.1-Architecture-DataFlow/)
