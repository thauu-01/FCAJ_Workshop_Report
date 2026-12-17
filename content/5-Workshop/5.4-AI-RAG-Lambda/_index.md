---
title: "S3 RAG, AWS AI Services & Lambda Packaging"
date: 2026-12-10
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

This module covers uploading 12 Vietnam travel guides to **Amazon S3 (`RAGKnowledgeBucket`)**, granting IAM permissions for the AWS-native AI stack (**Amazon Comprehend**, **Amazon Rekognition**, **Amazon Translate** - replacing Amazon Bedrock to avoid daily 429 quota limits), and packaging both Linux-compatible **AWS Lambda** functions (imageProcessor and paymentWorker).

#### Step-by-step Sub-sections:
1. [5.4.1. S3 Travel Guides RAG & AWS AI IAM Permissions](5.4.1-Bedrock-KnowledgeBase/)
2. [5.4.2. Docker Linux Packaging & Lambda Worker Configuration](5.4.2-Lambda-Packaging-Deploy/)
