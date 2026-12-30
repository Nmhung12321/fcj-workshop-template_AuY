---
title: "Week 3 Worklog"
date: 2026-10-26
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Period:** 26/10/2026 – 30/10/2026

### Objective

The week focused on preparing the concepts needed to inspect image data and evaluate a four-class segmentation model.

### Work carried out

The work covered the distinction between input images and label masks. For each image–mask pair, the checks covered dimensions, mask values and the treatment of unlabeled pixels. The review also covered per-class IoU, mIoU and pixel accuracy so model progress would be assessed beyond loss alone.

For deployment, inference was expected to run on CPU and return both a mask and per-pixel scores. These outputs would support uncertainty scoring and human review of difficult images.

### Reading the confusion matrix

The project uses rows for ground truth and columns for predictions. The Big Rock row shows which classes absorb missed rock pixels. Reading down the Big Rock column reveals which surfaces the model incorrectly calls large rocks.

Big Rock IoU divides the number of pixels both masks identify as large rocks by the number identified by either mask. A frame dominated by soil can have high pixel accuracy even when the model misses rocks. Per-class IoU and labelled pixel counts help interpret the mean.

### Result

A data and metric checklist was formed for the first experiment. The specific AI4MARS conventions were checked against [Tài liệu AI4MARS](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/docs/data/README.md) later in the project; there is no experiment result to report for this week.

### AWS learning materials

- [Semantic Segmentation Algorithm](https://docs.aws.amazon.com/sagemaker/latest/dg/semantic-segmentation.html) — Compare the segmentation mask format with the four AI4MARS terrain classes.
