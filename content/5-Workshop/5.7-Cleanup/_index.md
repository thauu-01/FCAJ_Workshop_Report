---
title: "Resource Clean-up"
date: 2026-12-10
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

Congratulations on completing the end-to-end deployment and validation of **TravelShare on AWS**!

To prevent ongoing hourly charges from **NAT Gateway**, **Application Load Balancer (ALB)**, and **Amazon ECS Fargate** after your demo or defense, follow either the quick pause option or the full teardown sequence below.

---

## 1. Quick Pause Outside Demo Windows (Keep Infrastructure)

If you plan to demo again soon and want to halt **ECS Fargate** compute billing immediately:
1. Open **Amazon ECS Console (`ap-southeast-1`) -> Clusters -> `travelshare-cluster-production` -> Services -> `travelshare-backend-service-production`**.
2. Click **Update service** -> set **Desired tasks = `0`** -> click **Update**.

*(Note: `NAT Gateway` and `ALB` continue accruing hourly charges while the CloudFormation stack exists. To eliminate all hourly charges, complete Section 2.)*

---

## 2. Full Resource Teardown After Evaluation

Follow these **5 steps in exact order** so CloudFormation deletes every resource cleanly without dependency errors:

### Step 1 - Empty All 3 Amazon S3 Buckets
1. Open **Amazon S3 Console (`ap-southeast-1`)**.
2. Select each of the 3 project buckets:
   * `<FrontendBucketName>`
   * `<MediaBucketName>`
   * `<RAGKnowledgeBucketName>`
3. Click **Empty**, type `permanently delete`, and confirm.

### Step 2 - Delete Docker Images in Amazon ECR
1. Open **Amazon ECR Console (`ap-southeast-1`) -> Repositories -> `travelshare-backend`**.
2. Select all stored Docker images and click **Delete**.

### Step 3 - Delete Amazon Bedrock Knowledge Base & Vector Store
1. Open **Amazon Bedrock Console (`ap-southeast-1`) -> Build -> Knowledge bases**.
2. Select `travelshare-vn-guides-kb` and click **Delete** to remove the Knowledge Base and its associated Amazon S3 Vectors store.

### Step 4 - Delete the Core CloudFormation Stack (`ap-southeast-1`)
1. Open **AWS CloudFormation Console (`ap-southeast-1`)**.
2. Select **`travelshare-infra-production`** -> click **Delete** -> confirm **Delete stack**.
3. Wait 5 - 10 minutes until **`DELETE_COMPLETE`** (automatically removes the VPC, NAT Gateway, ALB, ECS Cluster, Lambdas, SQS FIFO/DLQ, API Gateway, CloudFront Distribution, Secrets Manager secret, CloudWatch Alarms, and SNS Topic).

### Step 5 - Clean Up SSL Certificates & DNS Records
1. Switch Region to **`us-east-1` (N. Virginia)** -> open **AWS Certificate Manager (ACM)** -> delete the issued SSL certificate.
2. If you created a **Route 53 Hosted Zone**, open **Route 53 -> Hosted zones** -> remove custom records and delete the Hosted Zone (avoids `$0.50/month` fee).
3. If using **ClouDNS Free Zone**, delete the CNAME/TXT records or remove the zone in your ClouDNS dashboard.
