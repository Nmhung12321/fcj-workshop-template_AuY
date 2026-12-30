---
title: "Week 8 Worklog"
date: 2026-11-30
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Period:** 30/11/2026 – 04/12/2026

### Objective

The focus was aligning segmentation results with the E0 inference interface as the team integrated the model into the AWS and web workflow.

### Work carried out

The team comparison was reviewed: validation mIoU of 63.68% for TinyUNet, 80.56% for DeepLabV3+ and 83.04% for SegFormer-B0 E0. Per-class IoU was considered, particularly Big Rock, rather than relying on aggregate mIoU alone. These project figures come from a different research workflow than the local runs in Weeks 5 and 7.

For inference, the meanings of mask IDs, overlays, entropy and `result.json` were checked among the seven E0 outputs. Model version, image size and uncertainty data needed to be aligned with Long and Khoa so the backend and UI would interpret results correctly. Warm model execution time was separated from whole-job latency.

### Comparing the team’s models on the same split

| Model | Validation mIoU | test_min3 mIoU | test_min3 Big Rock IoU |
|---|---:|---:|---:|
| TinyUNet | 63.68% | 72.34% | 19.18% |
| DeepLabV3+ | 80.56% | 83.35% | 47.22% |
| SegFormer-B0 E0 | 83.04% | 81.61% | 40.27% |

E0 led these three models on validation. On `test_min3`, DeepLabV3+ exceeded E0 by 1.74 percentage points in mIoU and 6.95 points in Big Rock IoU. The ranking changed across splits. These test results describe generalisation after checkpoint selection.

### Result

The team committed the E0 integration on 30 November. The CV focus was model quality and output semantics; Long and Khoa owned AWS infrastructure and UI. Evidence: [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md), the [comparison notebook](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/notebooks/06_compare_models.ipynb) and the [E0 commit](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951).

### AWS learning materials

- [Custom Inference Code with Hosting Services](https://docs.aws.amazon.com/sagemaker/latest/dg/your-algorithms-inference-code.html) — Examine how an inference container handles a request and returns a prediction. Compare this with the E0 image input, output mask and version metadata.
