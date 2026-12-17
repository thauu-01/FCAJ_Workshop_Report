---
title: "S3 RAG & AWS AI Permissions"
date: 2026-12-10
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

> **Why TravelShare replaced Amazon Bedrock with AWS-native AI services:** Newly created and student AWS accounts frequently encounter daily Bedrock token throttling (`Error 429: Too many tokens per day`). To remain **100% AWS-native**, reliable, and cost-efficient (leveraging Free Tier and avoiding managed Vector DB costs), TravelShare uses three AWS service combinations:
> * **Travel Guide Retrieval (Direct S3 RAG):** Reads 12 curated Markdown guides directly from **Amazon S3 (`RAGKnowledgeBucket/travel-guides/`)** through the free **S3 Gateway Endpoint** and caches them in the ECS backend.
> * **Visual Trip Planner:** Uses **Amazon Rekognition** (`DetectLabels` + `DetectText` with weighted scoring across 12 major Vietnam destinations) + **S3 RAG** + **Amazon Location Service Routes v2**.
> * **Review Insights:** Combines **Amazon Translate** (`vi <-> en`) with **Amazon Comprehend** (`DetectSentiment` + `DetectKeyPhrases`).

---

## Step 1 - Upload 12 Vietnam Travel Guides to Amazon S3

1. Open **Amazon S3 Console (ap-southeast-1)** -> open `<RAGKnowledgeBucketName>` (e.g., `travelshare-rag-knowledge-452838988518-ap-southeast-1`).
2. Create folder `travel-guides/` and upload all **12 Markdown documents** from `aws/rag-data/` via Console or AWS CLI:
   ```powershell
   aws s3 sync .\aws\rag-data s3://<RAGKnowledgeBucketName>/travel-guides/ --region ap-southeast-1
   ```
3. Verify in S3 Console that all 12 `.md` travel guides are stored under `travel-guides/`:

![All 12 Vietnam travel guide Markdown files uploaded to Amazon S3 travel-guides folder](images/s3-rag-guides-uploaded.png)

---

## Step 2 - Grant Least-Privilege IAM Policy (`TravelShareAwsAiAccess`)

Attach an inline policy to `travelshare-ecs-task-role-production` allowing **Amazon Comprehend**, **Amazon Rekognition** (`DetectLabels`, `DetectModerationLabels`, `DetectText`), and **Amazon Translate** (`RAGKnowledgeBucket` S3 read access is already provisioned by CloudFormation):

```powershell
@'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "comprehend:DetectSentiment",
        "comprehend:DetectKeyPhrases",
        "rekognition:DetectLabels",
        "rekognition:DetectModerationLabels",
        "rekognition:DetectText",
        "translate:TranslateText"
      ],
      "Resource": "*"
    }
  ]
}
'@ | Out-File -FilePath "$env:TEMP\aws-ai-policy.json" -Encoding ascii

aws iam put-role-policy `
  --role-name travelshare-ecs-task-role-production `
  --policy-name TravelShareAwsAiAccess `
  --policy-document "file://$env:TEMP\aws-ai-policy.json"
```

---

## Step 3 - Quick Verification of Amazon Comprehend in ap-southeast-1

Run the following AWS CLI command to confirm immediate JSON output without quota throttling:

```powershell
aws comprehend detect-sentiment `
  --text "Nha Trang beach is crystal clear and the local seafood is delicious!" `
  --language-code en `
  --region ap-southeast-1
```

*(A JSON response containing `"Sentiment": "POSITIVE"` and `SentimentScore` confirms the service is ready.)*
