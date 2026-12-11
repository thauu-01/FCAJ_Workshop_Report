---
title: "CloudFormation Core Deployment & CloudFront Setup"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

## Step 1 - Upload CloudFormation Template (`ap-southeast-1`)

1. Switch the AWS Console region back to **`Asia Pacific (Singapore) ap-southeast-1`**.
2. Open **CloudFormation -> Create stack -> With new resources (standard)**.
3. Select **Choose an existing template -> Upload a template file** and upload `aws/cloudformation/travelshare-phase1-base-infra.yml` -> **Next**.

![CloudFormation Create stack template upload screen](images/cfn-create-stack.png)

4. Set **Stack name** to `travelshare-infra-production` and configure **Parameters**:
   * **`DesiredCount`**: change `1` to **`0`** on first launch *(mandatory to avoid `ECSService` failing health checks before an ECR image and live Secrets exist, which triggers a `ROLLBACK_IN_PROGRESS` deletion as shown below)*.
   * **`AlertEmail`**: enter the Admin alert email address.

![CloudFormation ROLLBACK_IN_PROGRESS when DesiredCount=1 is used prior to ECR image push](images/cfn-rollback-delete.png)

5. Check **`I acknowledge that AWS CloudFormation might create IAM resources with custom names`** -> click **Submit**.

![CloudFormation Stack events during travelshare-infra-production creation](images/cfn-stack-events.png)

6. Wait 5 - 10 minutes until **`CREATE_COMPLETE`**, then record all key outputs from the **Outputs** tab (`CloudFrontDomainName`, `CloudFrontDistributionId`, `FrontendBucketName`, `MediaBucketName`, `RAGKnowledgeBucketName`, `ECRRepositoryUri`, `ECSClusterName`, `ECSServiceName`, `VNPayIpnApiEndpoint`).

---

## Step 2 - Verify 3 S3 Buckets & CloudFront Distribution

1. Open **Amazon S3 Console (`ap-southeast-1`)** to confirm all 3 Private Buckets (Frontend, Media Vault, and RAG Knowledge) were provisioned:

![Three Amazon S3 Buckets provisioned by CloudFormation](images/s3-buckets-created.png)

2. Open **Amazon CloudFront Console (Global) -> Distributions** to inspect the newly provisioned distribution:

![CloudFront Distribution list for TravelShare](images/cloudfront-distribution.png)

---

## Step 3 - Attach Custom Domain CNAMEs & ACM SSL to CloudFront

1. Inside the Distribution -> **General -> Settings -> Edit**:
   * **Alternate domain name (CNAME):** add `travelshare-vn.cloud-ip.cc` and `www.travelshare-vn.cloud-ip.cc` *(omitting CNAMEs triggers `ERR_SSL_VERSION_OR_CIPHER_MISMATCH` in browsers)*.
   * **Custom SSL certificate:** select the `Issued` ACM certificate from Step 5.3.1 -> **Save changes**.

![Attaching Alternate domain names and ACM SSL certificate to CloudFront](images/cloudfront-edit-cname-ssl.png)

2. In **ClouDNS -> `+ Add new record` -> Type: `CNAME`**, map **`Host: www`** -> **`Points to: <CloudFrontDomainName>`** (e.g., `d22sk1cf6badnf.cloudfront.net`). *(ClouDNS Free lacks root `ALIAS` records, so the live site is accessed at **`https://www.travelshare-vn.cloud-ip.cc`**).*

![CloudFront Distribution details showing custom domain and SSL configuration](images/cloudfront-details.png)
