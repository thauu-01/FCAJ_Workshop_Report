---
title: "Modules 4 & 6 Test - Location Routes v2 & Review AI"
date: 2026-12-10
weight: 3
chapter: false
pre: " <b> 5.6.3. </b> "
---

## 1. Module 4 - Route Optimization on Leaflet (Amazon Location Service Routes v2)

On the **Explore Map (`/explore`)**, users select multiple stops, choose a travel mode (*Car*, *Motorcycle*, *Walk*), optionally start from their current GPS coordinates, and click **Optimize Route** to invoke `/api/ai/route-matrix` (`@aws-sdk/client-geo-routes`), rendering real road polylines and turn-by-turn navigation steps:

![Optimizing destination route on Leaflet map using AWS Location Routes v2](images/location-routes-map.png)

* **DevTools Verification (F12 -> Network):** The `routes` / `route-matrix` response returns `isMock: false` and real road geometry across Vietnam:

![DevTools Network response confirming AWS Location Routes v2 returns isMock: false](images/location-devtools-network.png)

---

## 2. Module 6 - On-Demand Review Insights (Bedrock) & Amazon Translate

Below every post detail view (e.g., *Nha Trang* at `/posts/21`), an on-demand **Phân tích Đánh giá bằng AI** (*Analyze Reviews with AI*) panel summarizes community comments:

![On-demand Analyze Reviews with AI button under a TravelShare post](images/review-ai-button.png)

* Triggering the action invokes **Amazon Bedrock** to output structured JSON (satisfaction percentage, Pros, Cons, summary) with one-click English translation via **Amazon Translate**.
