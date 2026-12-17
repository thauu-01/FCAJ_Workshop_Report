---
title: "Module 3 Test - S3 RAG & Rekognition Visual Trip Planner"
date: 2026-12-10
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
---

## 1. Grounded Travel Guide Retrieval (Amazon S3 Direct RAG)

Selecting a destination on `/trips/ai` (e.g., *Hoi An*) queries 12 curated Markdown travel guides directly from **Amazon S3 (`s3://<RAGKnowledgeBucketName>/travel-guides/*.md`)** via the free **S3 Gateway Endpoint** (returning `isMock: false`, `provider: "amazon-s3-rag"`), displaying real opening hours, Old Town ticket prices (`80,000 VND` / `120,000 VND`), Cao Lau specialties, and source citations:

![Real travel data retrieved from Amazon S3 Direct RAG on TravelShare](images/bedrock-rag-ui.png)

---

## 2. AI Trip Generator & Visual Landmark Recognition (Amazon Rekognition + Location)

The `/trips/ai` interface displays live VIP quota (`VIP • 13 credits left`), instant **+ Top-up** via VNPay, and two planning modes (**Select Destination** or **Visual Landmark Photo** powered by **Amazon Rekognition**):

![TravelShare AI Trip Planner powered by Amazon Rekognition, Location, and S3 RAG](images/bedrock-trip-planner.png)

Uploading a landmark photo (`.jpg` / `.png`, e.g., Da Nang) invokes **Amazon Rekognition** (`DetectLabels` + `DetectText`) with weighted scoring to identify **Da Nang**, then combines **Amazon S3 RAG** guides, **MongoDB Atlas** places, and **Amazon Location Service Routes v2** to generate a structured 3-day itinerary (deducting -1 VIP credit):

![Generated 3-day Da Nang itinerary created from photo using Amazon Rekognition and S3 RAG](images/vision-trip-rekognition-result.png)

*(Live AWS SDK invocation logs can be verified inside CloudWatch Log Group `/ecs/travelshare-backend-production`.)*
