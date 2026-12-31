---
title: "Week 7 Worklog"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Period:** 23/11/2026 – 27/11/2026

### Objective

Track training on AI4MARS and select a checkpoint using validation mIoU.

### DeepLabV3+ · 10 epochs

![DeepLabV3+ — full training log](../../images/worklog-cv/deeplabplus-epochs.png)

Screenshot of the team’s ten `[FULL]` epoch summaries from [Notebook 10](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/notebooks/10_train_deeplabv3plus.ipynb).

| Epoch | Train loss | Validation loss | Validation mIoU |
|---:|---:|---:|---:|
| 1 | 0.4371 | 0.2264 | 0.6556 |
| 5 | 0.1133 | 0.1418 | 0.7867 |
| 9 | 0.0581 | 0.1301 | 0.8056 |
| 10 | 0.0500 | 0.1350 | 0.8034 |

DeepLabV3+ reached **80.56% validation mIoU at epoch 9**. Epoch 6 had a lower validation loss (0.1246 versus 0.1301), but its mIoU was 79.56%.

### Team confusion matrix

![DeepLabV3+ — confusion matrix](../../images/worklog-cv/deeplabplus-matrix.png)

The Big Rock row shows 63.4% recall, with 30.8% of actual Big Rock pixels classified as Bedrock. [Notebook 06](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/notebooks/06_compare_models.ipynb).

### AWS learning materials

- [Amazon CloudWatch Metrics for Monitoring and Analyzing Training Jobs](https://docs.aws.amazon.com/sagemaker/latest/dg/training-metrics.html) — Learn how to extract metrics from training logs. Use the DeepLabV3 history to identify values to track per epoch, including loss and mIoU.
