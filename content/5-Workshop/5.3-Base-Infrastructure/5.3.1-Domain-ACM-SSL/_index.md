---
title: "Domain DNS & ACM SSL Certificate"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
---

This step sets up custom DNS routing and provisions a free SSL/TLS certificate via **AWS Certificate Manager (ACM)** in **`us-east-1`** for CloudFront.

---

## Option A - Amazon Route 53 Hosted Zone

1. Open **Route 53 Console (Global) -> Hosted zones -> Create hosted zone**.
2. Enter your domain (e.g., `travelshare.vn`), select **Public hosted zone**, and click **Create hosted zone**.
3. Save the **`Hosted zone ID`** and point your domain registrar to the 4 generated **`NS`** records.

![Public Hosted Zone created in Amazon Route 53](images/route53-hosted-zone.png)

*(Note: Route 53 does not support registering `.vn` TLDs and domain registration fees cannot be paid with AWS Credits. To deploy at zero cost, follow Option B below.)*

---

## Option B - Zero-Cost ClouDNS Free Zone + ACM (`us-east-1`)

### Step 1 - Create a Free Zone in ClouDNS
1. Sign up for a free account on `cloudns.net` -> click **Create Zone -> Free zone**.
2. Enter `travelshare-vn`, select `.cloud-ip.cc`, **uncheck `Activate Dynamic DNS`**, and click **CREATE**.

![Creating free domain travelshare-vn.cloud-ip.cc in ClouDNS Free Zone](images/cloudns-create-zone.png)

### Step 2 - Request an ACM Public Certificate (`us-east-1`)
1. Switch the AWS Console region to **`US East (N. Virginia) us-east-1`** *(mandatory for CloudFront)*.
2. Open **Certificate Manager (ACM) -> Request -> Public certificate -> Next**.
3. Add **both domains**: `travelshare-vn.cloud-ip.cc` and `www.travelshare-vn.cloud-ip.cc`, select **DNS validation -> Request**.
4. Open the certificate details -> inspect the **Domain validation (2)** table for both `CNAME name` and `CNAME value` pairs:

![Domain validation CNAME records in AWS Certificate Manager](images/acm-validation-cname.png)

### Step 3 - Add Both Validation CNAME Records in ClouDNS
1. In **ClouDNS -> `+ Add new record` -> Type: `CNAME`**, paste only the prefix before `.travelshare-vn.cloud-ip.cc.` into **Host** *(ClouDNS appends the zone suffix automatically)* and paste the **CNAME value** into **Points to** -> **Save**:

![ClouDNS DNS zone management with CNAME validation records](images/cloudns-zone-records.png)

2. Wait 3 - 5 minutes and refresh ACM until the certificate status changes to **`Issued`**:

![ACM SSL Certificate in us-east-1 reaching Issued status](images/acm-certificate-issued.png)
