---
title: "Proposal"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# MarsTriage AI
## Uncertainty-Aware Mars Terrain Segmentation on AWS

![Mars terrain illustration](../images/2-Proposal/mars-triage-terrain.jpg)

*Image credit: NASA/JPL-Caltech — Martian Terrain as Viewed in AI4Mars.*

### 1. Executive Summary

A reviewer with time for only 20 of every 100 rover images needs to know **which images to inspect first**. MarsTriage AI proposes a dashboard that classifies terrain, highlights uncertain areas and puts likely errors near the front of the review queue. Reviewers can compare the prediction with the original image and save a correction without overwriting the model’s output.

The team has demonstrated CPU inference and review locally. On 690 development images, the review rule selected 145 and captured 44.53% of the high-error images. The next step is to measure what reviewers actually correct and what each completed job costs. **The E1 cloud runtime remains on hold.** The AWS design below is a proposal, not a record of an accepted deployment.

### 2. Problem Statement

#### What's the Problem?

A segmentation mask assigns a class to every pixel. In a rover image, a patch of bedrock can look like a large rock. A cleanly drawn boundary gives the reviewer little indication of where the model was unsure, and even a confident prediction can be wrong. Reviewing every image takes time, but accepting every unflagged image leaves errors unnoticed.

#### The Solution

The model predicts four classes from NASA’s AI4MARS dataset: soil, bedrock, sand and big rock. The dashboard shows the mask beside an overlay and an uncertainty map. A reviewer can inspect a flagged region, change its label and export the correction. Each correction keeps a reference to the source image, original prediction and model version.

**Research question:** at the same review workload, how many more errors do reviewers correct when they use uncertainty scores instead of selecting images at random?

#### Benefits and Return on Investment

The team will compare two equal-sized review queues on held-out images. Reviewers will record time spent and errors before and after correction. The project will report corrected pixels per reviewer-hour and AWS cost per completed job. A financial return would require measured time savings, a labor rate and an operating bill. The current evidence supports a review-prioritization experiment, not a claim of savings.

### 3. Solution Architecture

The browser uses a small API request to create a job. It transfers the image directly to S3, so a slow inference task does not keep an HTTP request open. A reviewer can leave the dashboard after uploading the image and retrieve the result later using the same job ID.

**Proposed AWS architecture**

![AWS architecture: API Gateway and Lambda track jobs in DynamoDB. An ECS worker consumes SQS messages and stores results in S3.](../images/2-Proposal/mars-triage-aws-architecture.webp)

[Open the full-size architecture diagram](../images/2-Proposal/mars-triage-aws-architecture.webp)

The upper path handles requests and status. The middle path moves images through storage, queueing and inference. The lower path shows how the team publishes the worker image and monitors it.

#### End-to-End Workflow

![The browser creates a job and uploads an image to S3. The ECS worker reads the image, updates DynamoDB and writes the results for download.](../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

[Open the full-size workflow diagram](../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

*Diagram key: the “Work queue” box is Amazon SQS, despite its S3 label. The input and results buckets use Amazon S3.*

1. **Create a job.** The user signs in through Amazon Cognito. API Gateway passes the request to Lambda, which records the owner and job ID in DynamoDB and returns a short-lived upload URL.
2. **Upload the image.** The browser sends the file directly to the assigned S3 input key. In this design, an S3 object-created event places a notice in SQS. The queue holds a reference to the image, not its contents.
3. **Process the image.** An ECS worker on AWS Fargate receives the notice, checks the job and input version, claims the job and reads the image from S3. It runs the model and calculates the review score.
4. **Save the outputs.** The worker writes the mask, overlay and uncertainty map to the results bucket. It records the file locations, model version, score and status in DynamoDB before acknowledging the message.
5. **Retrieve and review.** The dashboard asks the API for status. After checking ownership, Lambda issues temporary download links. The reviewer inspects the files and saves any correction separately.

**Which component starts inference?** The supplied workflow shows an S3 notification. The [repository design](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#system-architecture) uses a dispatcher that reads job state and sends a message to SQS. Before enabling the worker, the deployment team must select and test one producer for each upload. Enabling both without coordination could schedule a job twice.

The diagram separates input and results into two buckets. The supplied S3 screenshots show `inputs/` and `predictions/` in one bucket. If the deployment uses that layout, filter any upload notifications to `inputs/` so saving a prediction cannot start another job.

#### AWS Services Used

| Component | Responsibility |
|---|---|
| Cognito, API Gateway and Lambda | Authenticate reviewers, check job ownership and issue signed links. |
| DynamoDB | Store status, input version, result locations and review history by job ID. |
| Amazon S3 | Store private inputs and results separately. Keep corrections distinct from predictions. |
| Amazon SQS | Hold job notices until a worker is available and isolate repeated failures in a dead-letter queue. |
| Amazon ECS, Fargate and VPC | Run the inference container in a private subnet with outbound access to the required services. |
| GitHub Actions and Amazon ECR | Test the code, build the container and identify the approved image by digest. |
| CloudWatch | Correlate logs by job ID and track queue age, errors and processing time. |

#### Component Design and AWS Well-Architected Considerations

- **Access:** block public access to both buckets. Limit the worker role to the required objects, queue and job records. Verify that a second user cannot retrieve another user’s results.
- **Recovery:** claim a job with a conditional DynamoDB update. If a worker stops, allow a replacement to take over after the claim expires. A repeated notice must not overwrite a completed result.
- **Operations:** record the image digest and model version with each run. Alert on stalled jobs and investigate failed messages before retrying them. Keep the previous worker version available for rollback.

### 4. Technical Implementation

#### Implementation Phases

1. **Prepare the data.** Split images by rover site and drive. Check for duplicate images across splits and ignore unlabeled pixels when scoring predictions.
2. **Select the model.** Compare candidates on validation data. Report mean intersection over union (mIoU), which averages the overlap between predicted and reference regions across classes. Report the big-rock score separately.
3. **Set the review rule.** Average the highest 10% of normalized, uncalibrated pixel entropy values in each model output, including padded areas. Flag a score of at least `0.5229944672944172`. Keep this rule separate from temperature-scaled confidence and freeze it before evaluation.
4. **Verify locally.** Run the CPU model and compare the mask, overlay and uncertainty files with the saved reference. Save a correction and confirm that the original prediction remains unchanged.
5. **Verify on AWS after approval.** Follow one image from upload to download. Match the job ID across the dashboard, DynamoDB, S3 and CloudWatch. Repeat with an invalid file, a duplicate notice and an interrupted worker.

#### Technical Requirements

The candidate is **SegFormer-B0 E1** with a 256 × 256 input. For the cloud trial, package the model and dependencies in a versioned ARM64 container. Use Terraform to review infrastructure changes in Sydney (`ap-southeast-2`). Keep private model files and secrets out of Git. Confirm network access from the worker to the queue, storage, registry and logs before accepting a run.

**Evidence boundary:** the supplied dashboard shows a saved Sydney result. The AWS captures show configuration, including a Lambda concurrency setting of zero. Neither demonstrates a fresh E1 run. The [deployment readiness notes](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#deployment-readiness) identify outstanding checks for encryption permissions, delayed writes and recovery.

### 5. Timeline & Milestones

The original schedule assigns an evidence requirement to each milestone. These dates describe the plan, not verified completion.

| Planned dates, 2026 | Milestone | Evidence |
|---|---|---|
| 6–12 Nov | Data and design | Dataset split, scope and architecture |
| 13–22 Nov | Model and review policy | Validation comparison and frozen threshold |
| 23 Nov–2 Dec | AWS integration | Job trace from upload to stored outputs |
| 3–9 Dec | Dashboard and testing | Review export, retry tests and timing records |
| 10–15 Dec | Demo and handover | Reproducible demo, cost review and cleanup record |

The ML team owns the model and evaluation. The AWS deployer owns the runtime configuration and cloud evidence. The frontend team verifies the browser workflow. The project lead reviews the results before authorizing a cloud trial.

### 6. Budget Estimation

The project’s [cost simulation](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#local-performance-and-cost) assumes **1,000 jobs a day for 30 days**, 30 days of retention and one Fargate task per job with 2 vCPUs and 4 GiB of memory. It models Sydney using illustrative rates. The table shows how much the estimate changes when a task takes longer to start, run and stop.

| Task lifetime | Task-hours per month | Modeled monthly subtotal (USD) |
|---|---:|---:|
| 60 seconds | 500 | $54.10 |
| 120 seconds | 1,000 | $103.10 |
| 300 seconds | 2,500 | $250.10 |

At 120 seconds, 30,000 jobs consume 1,000 task-hours. The subtotal includes compute and selected storage, request, queue, API, database, function and log ingestion charges. It excludes network infrastructure, data transfer, registry storage, authentication, idle polling and long-term logs, among other costs. These are estimates, not a bill or a verified regional quote.

Before a cloud trial, confirm regional rates in the [AWS Pricing Calculator](https://calculator.aws/), verify budget alert recipients and limit the number of test jobs. Use actual task lifetimes and billing data to calculate cost per successful job, including retries.

### 7. Risk Assessment

| Risk | How the team will detect and address it |
|---|---|
| Confident errors escape review | Audit a random sample of unflagged images and report errors by terrain class. |
| Duplicate or missing outputs | Replay a notice and interrupt a test worker. Check for one complete result set per input version. |
| Results exposed to the wrong user | Test access from a second account. Reject unauthorized requests before issuing links. |
| Cloud results differ from the local baseline | Compare the same input, model digest and output files. Investigate differences before accepting the run. |
| Costs continue after testing | Check running tasks, retained versions, logs and network resources against the resource inventory. Verify charges after cleanup. |

If runtime approval remains on hold, the team can demonstrate the local workflow and label saved cloud results separately. A local demonstration does not satisfy the cloud acceptance test.

### 8. Expected Outcomes

#### Technical Improvements

**Model baseline.** E1 scored 83.11% validation mIoU, just above E0 at 83.04%. On the primary test split (`test_min3`), E1 achieved 76.97%, compared with 83.35% for DeepLabV3+. E1’s big-rock IoU was 22.88%. The proposal retains E1 for the review experiment because it won the validation comparison, while reporting the stronger test baseline.

**Review workload.** The development experiment flagged 145 of 690 images (21.01%). The queue captured 44.53% of images with at least 5% incorrect labeled pixels and 80.92% of pixels wrongly classified as big rock. More than half of the high-error images remained outside the queue. These measurements show which errors reviewers would see, not how many they corrected.

**Cloud acceptance.** A successful demonstration must connect one authorized upload to a matching job record, worker logs, downloadable results and a separately saved correction. The team must also document the failure tests, elapsed time, costs and remaining resources.

#### Long-term Value

The original mask, correction and reference labels allow the team to measure whether a review policy improves the result at a fixed time budget. Future experiments can compare thresholds or replace the model without losing the review history. This prototype supports research on rover imagery, not autonomous navigation.

**Sources:** [Project and evaluation results](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#research-results) · [S3 event destinations](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html) · [Model card](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/services/research_v1/inference/bundle/MODEL_CARD.md) · [NASA AI4MARS](https://data.nasa.gov/dataset/ai4mars-a-dataset-for-terrain-aware-autonomous-driving-on-mars).
