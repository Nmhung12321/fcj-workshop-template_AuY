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

### Reviewing the team’s TinyUNet baseline

The following four figures come from the team’s AI4MARS validation notebooks. This TinyUNet run is separate from the local SmallUNet experiment in Week 5.

![TinyUNet loss and validation mIoU](../../images/worklog-cv/tinyunet-training.png)

Training loss kept falling in the last two epochs, while validation mIoU stayed below its level at epochs 7–8. [Notebook 03](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/notebooks/03_train_baseline.ipynb)

![TinyUNet validation confusion matrix](../../images/worklog-cv/tinyunet-matrix.png)

Of all pixels labelled Big Rock, **76.2% were classified as Bedrock** and only 7.8% were correctly identified. Percentages are calculated within each row.

#### Ground truth and prediction

From left to right, the columns show the rover image, ground truth, full prediction and error map. Black on the reference mask marks ignored regions. Green and red on the error map indicate correct and incorrect predictions respectively.

![Validation examples with close agreement between prediction and ground truth](../../images/worklog-cv/tinyunet-comparison.png)

#### Missed Big Rock regions

![Four validation images with zero Big Rock recall](../../images/worklog-cv/tinyunet-big-rock.png)

In the first row, image `NLB_490189395EDR_F0482200NCAM07752M1.JPG` (source 7751) has 26,612 orange-red Big Rock pixels in its reference mask. TinyUNet missed all of them. All four selected examples have zero Big Rock recall. The matrix above gives the rate across the validation set.

Source for the matrix and both sets of examples — [Notebook 04 · TinyUNet](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/notebooks/04_evaluate_baseline.ipynb).

### Result

The team committed the E0 integration on 30 November. The CV focus was model quality and output semantics; Long and Khoa owned AWS infrastructure and UI. Evidence: [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md), the [comparison notebook](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/notebooks/06_compare_models.ipynb) and the [E0 commit](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951).

### AWS learning materials

- [Custom Inference Code with Hosting Services](https://docs.aws.amazon.com/sagemaker/latest/dg/your-algorithms-inference-code.html) — Examine how an inference container handles a request and returns a prediction. Compare this with the E0 image input, output mask and version metadata.
