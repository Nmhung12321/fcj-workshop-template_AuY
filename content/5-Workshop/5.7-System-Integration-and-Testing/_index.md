---
title: "System Integration and Testing"
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

![Proposed image-processing workflow](../../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

[View full size](../../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

*The work queue is Amazon SQS. Amazon S3 stores the input image and results.*

### 1. Frontend and API Connectivity

![API Gateway routes for creating a job, checking its status and submitting a review.](../../images/5-Workshop/api-routes.png)

*API Gateway routes for creating a job, checking its status and submitting a review.*

![API Gateway triggers the Lambda function that handles reviews.](../../images/5-Workshop/review-api.png)

*API Gateway triggers the Lambda function that handles reviews.*

![The DynamoDB scan returned five records. The table lists job ID and attempt count as separate fields.](../../images/5-Workshop/job-records.png)

*The DynamoDB scan returned five records. The table lists job ID and attempt count as separate fields.*

<!-- Identify the mode, input, expected response and observed job ID. Keep signed links private. -->

### 2. Prediction and Human Review

![The dashboard shows a saved result with 13 verified files. The cloud runtime is on hold. This is not a new inference run.](../../images/5-Workshop/saved-result.png)

*The dashboard shows a saved result with 13 verified files. The cloud runtime is on hold. This is not a new inference run.*

![This S3 listing shows the mask, overlay, uncertainty preview and JSON files. It does not identify the job shown above.](../../images/5-Workshop/output-files.png)

*This S3 listing shows the mask, overlay, uncertainty preview and JSON files. It does not identify the job shown above.*

<!-- Compare expected and observed mask, overlay and uncertainty map. Add correction and export evidence for the same input. -->

### 3. CloudWatch Log Verification

<!-- Correlate one job across DynamoDB, S3 and logs. Use consistent aliases. Record pass or fail only after an authorized trial. -->
