---
title: "Week 11 Worklog"
date: 2026-12-21
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Period:** 21/12/2026 – 25/12/2026

### Objective

The week summarized Computer Vision work and the project’s research results for the worklog, while identifying checks still needed before handoff.

### Work carried out

The two local runs were reconciled with the repository comparison, keeping subset, full-dataset and `test_min3` results separate. The review also covered the E1 model card, validation-based checkpoint selection, calibration metrics and inference outputs so the report would not present team results as a new measurement. On 24 December, the initial worklog was rewritten in Vietnamese and English around the CV role.

Remaining coordination was recorded: Trí to confirm splits, labels and metrics; Long and Khoa to confirm schema, packaging and runtime; the team to verify data/model distribution rights and run actual AWS tests. Work planned for 25 December is not recorded as complete.

### A single validation image on 24 December

The local run used `deeplabv3-mobilenetv3-v1` on the 1024 × 1024 frame `NLB_444289841EDR_F0260000NCAM00252M1.JPG`. The model predicted Soil across 78.98% of the image. Only 218,203 pixels had valid reference labels, covering about 20.81% of the frame.

Pixel accuracy reached 99.37% on those pixels, yet mIoU was 49.69%. Soil IoU was 99.37%, Big Rock IoU was 0%, and Bedrock and Sand returned `null`. Averaging the two defined IoUs explains the gap. These figures come from the local log for this single frame and cannot describe the full validation set.

### Result

As of 24 December, a worklog is available covering data preparation, the baseline, local DeepLabV3, E0/E1 and uncertainty, with references for key figures. The E1 model still needs verification in the target deployment environment. Sources: [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md) and [Model card E1](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/services/research_v1/inference/bundle/MODEL_CARD.md).

### AWS learning materials

- [Inference Recommender – Recommendation results](https://docs.aws.amazon.com/sagemaker/latest/dg/inference-recommender-interpret-results.html) — Review latency and resource measurements when planning a benchmark. Separate model runtime from image transfer and result storage.
