---
title: "Module 5 Test - VNPay SQS FIFO & Amazon SES"
date: 2026-12-10
weight: 4
chapter: false
pre: " <b> 5.6.4. </b> "
---

## 1. VNPay Sandbox Checkout & Asynchronous Fulfillment via SQS FIFO + Lambda

1. When out of credits (or clicking + Top-up), users purchase 5 VIP Credits - 50,000 VND via VNPay Sandbox (NCB test card):

![VNPay Sandbox checkout for 50,000 VND VIP package](images/vnpay-checkout.png)

2. Upon sandbox OTP confirmation, VNPay IPN hits **API Gateway (HTTP API)** (or ECS verifies `/payment/vnpay-return`) and enqueues into **Amazon SQS FIFO** (using `MessageDeduplicationId = txnRef` for idempotency) for **Lambda `travelshare-payment-worker-production`** to add **+5 VIP AI credits** and display **"Payment Successful"**:

![Payment confirmation screen crediting 5 VIP turns via SQS FIFO](images/vnpay-success.png)

3. Inspecting **Admin Panel -> Transaction History** confirms all orders and credits are persisted accurately (8 orders - 40 credits - 400,000 VND):

![Admin Panel transaction history confirming fulfilled VNPay orders](images/admin-transactions.png)

---

## 2. Verifying 6-Digit OTP & E-Invoice Delivery via Amazon SES

1. **6-Digit OTP Emails (Registration & Password Reset):** Users receive OTP codes from `noreply@travelshare-vn.cloud-ip.cc` directly in their Inbox (for example, `9 8 1 4 9 5`) and verify directly in the UI (10-minute TTL):

![6-digit Email OTP verification UI powered by Amazon SES](images/ses-otp-verify-ui.png)

![Password reset OTP email delivered to Inbox via Amazon SES](images/ses-otp-email.png)

2. **Automated VNPay E-Invoice Emails:** Immediately after Lambda paymentWorker adds credits, **Amazon SES** sends a formatted receipt to the Inbox with order reference (for example, `#TS17972359497276`), credits added, and amount paid:

![Automated VNPay e-invoice email delivered by Amazon SES](images/ses-einvoice-email.png)

3. **Amazon SES Delivery Metrics (Account Dashboard):** The metrics dashboard in ap-southeast-1 confirms successful email deliveries (Sends) with a 0% Rejects rate after Production Access and DKIM/SPF/DMARC configuration:

![Amazon SES Account Dashboard metrics showing Sends and 0% Rejects](images/ses-account-metrics.png)
