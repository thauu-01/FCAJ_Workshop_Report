---
title: "Full Resource Teardown After Evaluation"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.7.2. </b> "
---

Execute these **5 steps in exact order** so CloudFormation removes every resource cleanly without non-empty bucket/repository errors:

### Step 1 - Empty All 3 Amazon S3 Buckets
1. Open **Amazon S3 Console (`ap-southeast-1`)**.
2. Select `<FrontendBucketName>`, `<MediaBucketName>`, and `<RAGKnowledgeBucketName>` one by one.
3. Click **Empty**, type `permanently delete`, and confirm.

### Step 2 - Delete Docker Images in Amazon ECR
1. Open **Amazon ECR Console (`ap-southeast-1`) -> Repositories -> `travelshare-backend`**.
2. Select all stored images and click **Delete**.

### Step 3 - Delete Amazon Bedrock Knowledge Base & Vector Store
1. Open **Amazon Bedrock Console (`ap-southeast-1`) -> Build -> Knowledge bases**.
2. Select `travelshare-vn-guides-kb` and click **Delete** to remove the Knowledge Base and its associated S3 Vectors store.

### Step 4 - Delete the Core CloudFormation Stack (`ap-southeast-1`)
1. Open **AWS CloudFormation Console (`ap-southeast-1`)**.
2. Select **`travelshare-infra-production`** -> click **Delete -> Delete stack**.
3. Wait 5 - 10 minutes until **`DELETE_COMPLETE`** (cleans up the VPC, NAT Gateway, ALB, ECS Cluster, Lambdas, SQS FIFO/DLQ, API Gateway, CloudFront Distribution, Secrets Manager secret, CloudWatch Alarms, and SNS Topic).

### Step 5 - Clean Up SSL Certificates & DNS Records
1. Switch Region to **`us-east-1` (N. Virginia)** -> open **AWS Certificate Manager (ACM)** -> delete the SSL certificate.
2. If you created a **Route 53 Hosted Zone**, delete custom records and remove the Hosted Zone (avoids `$0.50/month` fee).
3. If using **ClouDNS Free Zone**, delete the DNS records or remove the zone from your ClouDNS dashboard.
