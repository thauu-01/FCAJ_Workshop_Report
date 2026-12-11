---
title: "Quick Pause Outside Demo Hours"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.7.1. </b> "
---

If you plan to demo again soon and want to halt **ECS Fargate** compute charges immediately:

1. Open **Amazon ECS Console (`ap-southeast-1`) -> Clusters -> `travelshare-cluster-production` -> Services -> `travelshare-backend-service-production`**.
2. Click **Update service** -> set **Desired tasks = `0`** -> click **Update**.

*(Or via AWS CLI:)*
```powershell
aws ecs update-service --cluster travelshare-cluster-production --service travelshare-backend-service-production --desired-count 0 --region ap-southeast-1
```

{{% notice note %}}
**Hourly Billing Note:** Setting `DesiredCount = 0` halts ECS Fargate billing immediately, but **NAT Gateway** and **Application Load Balancer (ALB)** continue accruing hourly charges until the CloudFormation stack is deleted. Follow **5.7.2** after evaluation for complete teardown.
{{% /notice %}}
