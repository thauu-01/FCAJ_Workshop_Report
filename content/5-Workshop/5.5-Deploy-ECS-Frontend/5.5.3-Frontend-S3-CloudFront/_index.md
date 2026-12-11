---
title: "Build React SPA, Sync to S3 & Invalidate CloudFront"
date: 2026-12-10
weight: 3
chapter: false
pre: " <b> 5.5.3. </b> "
---

## Step 1 - Configure `frontend/.env.production`

Ensure production builds issue API calls to the same CloudFront origin rather than `http://localhost:5000`:

```env
VITE_API_URL=/api
VITE_SOCKET_URL=
```

---

## Step 2 - Build, Sync S3 & Trigger CloudFront Invalidation

{{% notice warning %}}
**Preventing `403 Access Denied`:** Never drag-and-drop the `dist/` folder itself into S3 (which nests `dist/index.html`). Always use `aws s3 sync ./frontend/dist s3://<FrontendBucketName> --delete` so `index.html` sits at the bucket root, then invalidate CloudFront `/*`.
{{% /notice %}}

Run from `d:\1` in PowerShell:

```powershell
# 1. Build React 19 SPA production assets
npm --prefix frontend run build

# 2. Sync dist/ contents directly to S3 Frontend Bucket root
aws s3 sync ./frontend/dist s3://<FrontendBucketName> --delete

# 3. Invalidate CloudFront edge caches
aws cloudfront create-invalidation --distribution-id <CloudFrontDistributionId> --paths "/*"
```

![CloudFront cache invalidation created via AWS CLI](images/cloudfront-invalidation.png)

---

## Step 3 - Verify DNS Resolution & Backend Health Endpoint

```powershell
Resolve-DnsName www.travelshare-vn.cloud-ip.cc
curl.exe -I https://www.travelshare-vn.cloud-ip.cc/api/health
```

Expected response: **`HTTP/2 200`** routed via `server: cloudfront`.
