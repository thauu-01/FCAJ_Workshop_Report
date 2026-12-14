---
title: "Docker Linux Packaging & Lambda Worker Configuration"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

## Step 1 - Package Both ZIP Archives via Docker Amazon Linux

{{% notice warning %}}
**Windows Packaging Note:** **sharp** inside imageProcessor requires Amazon Linux native binaries. Always install dependencies inside **`public.ecr.aws/lambda/nodejs:20`** (overriding `--entrypoint npm`) and delete `node_modules\.bin` before running `Compress-Archive` to prevent Windows symlink errors.
{{% /notice %}}

Run from the project root (`d:\1`) in PowerShell:

```powershell
# 1. Package imageProcessor (Sharp + Rekognition + Translate + MongoDB)
Push-Location .\aws\lambda\imageProcessor
docker run --rm --entrypoint npm -v "${PWD}:/var/task" -w /var/task public.ecr.aws/lambda/nodejs:20 install --omit=dev
Pop-Location
Remove-Item -Recurse -Force .\aws\lambda\imageProcessor\node_modules\.bin -ErrorAction SilentlyContinue
Compress-Archive -Path .\aws\lambda\imageProcessor\* -DestinationPath .\aws\lambda\imageProcessor.zip -Force

# 2. Package paymentWorker (SQS FIFO + Idempotent Credit + Amazon SES)
Push-Location .\aws\lambda\paymentWorker
docker run --rm --entrypoint npm -v "${PWD}:/var/task" -w /var/task public.ecr.aws/lambda/nodejs:20 install --omit=dev
Pop-Location
Remove-Item -Recurse -Force .\aws\lambda\paymentWorker\node_modules\.bin -ErrorAction SilentlyContinue
Compress-Archive -Path .\aws\lambda\paymentWorker\* -DestinationPath .\aws\lambda\paymentWorker.zip -Force
```

---

## Step 2 - Upload Code & Configure ImageProcessorFunction

1. Open **AWS Lambda Console (ap-southeast-1) -> Functions -> `travelshare-image-processor-production`**.
2. Under **Code -> Update -> Update from a .zip file**, upload `imageProcessor.zip` -> **Save**:

![Uploading imageProcessor.zip in the Code tab of Lambda travelshare-image-processor-production](images/lambda-image-processor-upload.png)

3. Under **Runtime settings -> Edit**, change **Handler** from `index.handler` to **`handler.handler`** -> **Save**.
4. Under **Configuration -> Environment variables**, add `MONGODB_URI` -> **Save**:

![S3 trigger and MONGODB_URI environment variable configured on Lambda travelshare-image-processor-production](images/lambda-image-processor-env.png)

---

## Step 3 - Upload Code & Configure PaymentWorkerFunction

1. Open **`travelshare-payment-worker-production`** and verify the attached **SQS FIFO** event source trigger:

![Lambda travelshare-payment-worker-production overview with SQS FIFO trigger](images/lambda-payment-worker-sqs.png)

2. Under **Code -> Update from -> .zip file**, upload `paymentWorker.zip` and set **Handler** to **`handler.handler`**:

![Selecting Update from a .zip file in the AWS Lambda Console Code tab](images/lambda-upload-zip.png)
3. Under **Configuration -> Environment variables**, configure:
   * `MONGODB_URI` & `VNPAY_HASH_SECRET`
   * `SES_DOMAIN`: `travelshare-vn.cloud-ip.cc`
   * `SES_FROM_EMAIL`: `TravelShare <noreply@travelshare-vn.cloud-ip.cc>`
   * `REQUIRE_VNPAY_SIGNATURE`: **`false`** *(prevents transaction hangs when ECS validates VNPay signatures upfront and pushes internal JSON to SQS FIFO, while still checking HMAC signatures for direct API Gateway payloads)*.

![Environment variables configured on Lambda travelshare-payment-worker-production](images/lambda-env-vars.png)
