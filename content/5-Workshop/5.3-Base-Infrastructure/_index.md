---
title: "Base Infrastructure, HTTPS Domain & SES"
date: 2026-12-10
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

In this lab section, I configure custom HTTPS DNS (**Route 53 / ClouDNS + ACM `us-east-1`**), provision core infrastructure via **AWS CloudFormation (`ap-southeast-1`)**, populate **AWS Secrets Manager**, confirm **Amazon SNS**, and verify the transactional email domain in **Amazon SES**.

---

## Step 1 - Custom Domain & ACM SSL Certificate (`us-east-1`)

You can choose either **Amazon Route 53** (for owned domains) or the 100% free **ClouDNS Free Zone** option.

### Option A - Amazon Route 53 Hosted Zone
1. Open **Route 53 Console (Global) -> Hosted zones -> Create hosted zone**, enter your domain (e.g., `travelshare.vn`), and select **Public hosted zone**.
2. Update your domain registrar's nameservers with the 4 generated `NS` records.

![Public Hosted Zone created in Amazon Route 53](images/route53-hosted-zone.png)

### Option B - Zero-Cost ClouDNS Free Zone + ACM (`us-east-1`)
1. Register a free account on `cloudns.net` -> **Create Zone -> Free zone**, create `travelshare-vn.cloud-ip.cc` (uncheck `Activate Dynamic DNS`).
2. Switch the AWS Console region to **`us-east-1` (N. Virginia)** -> open **AWS Certificate Manager (ACM) -> Request -> Public certificate**:
   * Add both `travelshare-vn.cloud-ip.cc` and `www.travelshare-vn.cloud-ip.cc`.
   * Select **DNS validation -> Request**.
3. Copy both **CNAME validation records** into ClouDNS (*strip the trailing `.travelshare-vn.cloud-ip.cc.` suffix in the Host field since ClouDNS appends it automatically*).
4. Wait 3 - 5 minutes until ACM shows **`Issued`**:

![ACM SSL Certificate in us-east-1 reaching Issued status](images/acm-certificate-issued.png)

*(After CloudFront is provisioned in Step 2, edit the distribution's **Alternate domain name (CNAME)** to include both domains, attach the issued ACM certificate, and create a `CNAME www -> <CloudFrontDomainName>` record in ClouDNS so the app is served at `https://www.travelshare-vn.cloud-ip.cc`.)*

---

## Step 2 - Provision Core Infrastructure via CloudFormation (`ap-southeast-1`)

1. Switch the AWS Console region back to **`Asia Pacific (Singapore) ap-southeast-1`**.
2. Open **CloudFormation -> Create stack -> With new resources (standard) -> Upload a template file**, and select `aws/cloudformation/travelshare-phase1-base-infra.yml`.
3. Set **Stack name** to `travelshare-infra-production` and configure **Parameters**:
   * **`DesiredCount`**: set to **`0`** on initial creation *(prevents `ECSService` from hanging while ECR is empty and Secrets Manager still holds placeholders)*.
   * **`AlertEmail`**: enter the Admin email address for CloudWatch/SNS alerts.
4. Check **`I acknowledge that AWS CloudFormation might create IAM resources with custom names`** -> click **Submit** and wait 5 - 10 minutes until **`CREATE_COMPLETE`**.

![CloudFormation Stack creation events for travelshare-infra-production](images/cfn-stack-events.png)

5. Record key outputs from the **Outputs** tab: `CloudFrontDomainName`, `CloudFrontDistributionId`, `FrontendBucketName`, `MediaBucketName`, `RAGKnowledgeBucketName`, `ECRRepositoryUri`, `ECSClusterName`, `ECSServiceName`, and `VNPayIpnApiEndpoint`.

---

## Step 3 - Populate Secrets Manager & Confirm SNS Subscription

1. **AWS Secrets Manager (`ap-southeast-1`):**
   * Open `travelshare/production/credentials` -> **Retrieve secret value -> Edit**.
   * Replace all `PENDING_CONFIG` placeholders with live values (`MONGODB_URI`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, `ADMIN_SECRET_KEY`, `VNPAY_TMN_CODE`, `VNPAY_HASH_SECRET`) -> click **Save**.
2. **Amazon SNS:**
   * Open the confirmation email from **AWS Notifications** in your `AlertEmail` inbox and click **Confirm subscription**.

---

## Step 4 - Verify Amazon SES Domain & Request Production Access

1. Open **Amazon SES Console (`ap-southeast-1`) -> Identities -> Create identity**:
   * Select **Domain** and enter `travelshare-vn.cloud-ip.cc`.
   * Keep **Easy DKIM** and **RSA_2048_BIT**; uncheck `Publish DNS records to Route53` when using ClouDNS -> click **Create identity**.
2. Add the **3 DKIM `CNAME` records** in ClouDNS (removing the domain suffix from the Host field) plus 2 `TXT` records (**SPF**: `v=spf1 include:amazonses.com ~all`, **DMARC**: `_dmarc` -> `v=DMARC1; p=none;`).

![Easy DKIM configuration and 3 CNAME records in Amazon SES](images/ses-dkim-records.png)

3. Once verified (**`Verified`**), navigate to **SES -> Account dashboard -> Request production access**:
   * **Mail type:** `Transactional`
   * **Website URL:** `https://www.travelshare-vn.cloud-ip.cc`
   * Describe the transactional use case (6-digit registration/password-reset OTPs and VNPay e-invoices, `< 200` emails/day) -> check the acknowledgement -> click **Submit request**.

![Submitting Amazon SES Production Access Request](images/ses-production-access.png)
