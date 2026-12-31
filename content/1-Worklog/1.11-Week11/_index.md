---
title: "Week 11 Worklog"
date: 2026-12-21
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Period:** 21/12/2026 – 25/12/2026

### Objective

Review how the team selected its model and interpreted segmentation results before preparing the Computer Vision report.

### Team results

| Model | Validation mIoU | `test_min3` mIoU | `test_min3` Big Rock IoU |
|---|---:|---:|---:|
| TinyUNet | 63.68% | 72.34% | 19.18% |
| DeepLabV3+ | 80.56% | 83.35% | 47.22% |
| SegFormer-B0 E0 | 83.04% | 81.61% | 40.27% |
| SegFormer-B0 E1 | 83.11% | 76.97% | 22.88% |

E1 led on validation. DeepLabV3+ achieved the highest test mIoU and test Big Rock IoU. The team selected checkpoints using validation. The test results describe how the selected models generalised.

### Error analysis

In the [Week 8 examples](../1.8-week8/), TinyUNet missed every Big Rock pixel in four selected frames. These examples illustrate a failure mode. The confusion matrix across the full validation set shows how often it occurred.

### Result

The comparison identifies the split and metric for each column. The handover should distinguish Big Rock IoU from the recall shown in the Big Rock row of the confusion matrix.

[GitHub · MarsTriage AI](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/README.md) · [Model card E1](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/services/research_v1/inference/bundle/MODEL_CARD.md)

### AWS learning materials

- [Inference Recommender – Recommendation results](https://docs.aws.amazon.com/sagemaker/latest/dg/inference-recommender-interpret-results.html) — Review latency and resource measurements when planning a benchmark. Separate model runtime from image transfer and result storage.
