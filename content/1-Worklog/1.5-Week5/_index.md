---
title: "Week 5 Worklog"
date: 2026-11-09
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Period:** 09/11/2026 – 13/11/2026

### Objective

Track training on AI4MARS and select a checkpoint using validation mIoU.

The four classes were checked: Soil, Bedrock, Sand and Big Rock (IDs 0–3); value 255 marks unlabeled pixels to ignore in loss and metrics. Project documentation also records images decoded in grayscale `L`, so the loader needs to follow the actual data rather than assume RGB. Coordination with Trí covered preserving splits and checking image–mask pairs before training.

### TinyUNet · 10 epochs

![TinyUNet — full training log](../../images/worklog-cv/tinyunet-epochs.png)

Screenshot of the team’s ten `[FULL]` epoch summaries from [Notebook 03](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/notebooks/03_train_baseline.ipynb).

| Epoch | Train loss | Validation loss | Validation mIoU |
|---:|---:|---:|---:|
| 1 | 0.7580 | 0.6098 | 44.55% |
| 5 | 0.3052 | 0.3067 | 57.88% |
| 8 | 0.2545 | 0.2310 | 63.68% |
| 10 | 0.2263 | 0.2634 | 61.94% |

TinyUNet reached **63.68% validation mIoU at epoch 8**. By epoch 10, training loss had fallen to 0.2263 while validation mIoU dropped to 61.94%. Epoch 8 was retained.

### AWS learning materials

- [Resources for using PyTorch with Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/pytorch.html) — Compare data loading and checkpoint saving with TinyUNet in Notebook 03.
