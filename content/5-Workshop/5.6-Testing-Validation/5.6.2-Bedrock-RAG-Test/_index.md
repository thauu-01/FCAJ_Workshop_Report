---
title: "Module 3 Test - Bedrock & Knowledge Base RAG"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
---

## 1. Grounded Travel Guide Retrieval (S3 Vectors RAG)

Selecting a destination (e.g., *Phu Quoc*) queries **Amazon Bedrock Knowledge Base** (`RetrieveAndGenerate` over 12 curated guides in S3 Vectors), returning accurate opening hours, cable car / VinWonders ticket prices, and local specialties:

![Real travel data retrieved from Amazon Bedrock Knowledge Base RAG](images/bedrock-rag-ui.png)

---

## 2. AI Trip Generator & VIP Credit Deduction

Generating an itinerary (via text or landmark photo Vision) using **Amazon Bedrock (`global.anthropic.claude-haiku-4-5-20251001-v1:0`)** with automatic fallback to Gemini/Groq deducts -1 credit from VIP accounts, updates the live quota badge (VIP • 5 credits left), and offers instant + Top-up via VNPay:

![TravelShare AI Trip Planner powered by Bedrock Claude Haiku 4.5 + RAG](images/bedrock-trip-planner.png)

*(Model invocation logs can be verified inside CloudWatch Log Group `/ecs/travelshare-backend-production`.)*
