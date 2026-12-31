---
title: "Week 5 Worklog"
date: 2026-11-09
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Period:** 09/11/2026 – 13/11/2026

### Objective

The work moved from preparation to inspecting AI4MARS data and running a basic segmentation model.

### Work carried out

The four classes were checked: Soil, Bedrock, Sand and Big Rock (IDs 0–3); value 255 marks unlabeled pixels to ignore in loss and metrics. Project documentation also records images decoded in grayscale `L`, so the loader needs to follow the actual data rather than assume RGB. Coordination with Trí covered preserving splits and checking image–mask pairs before training.

A local SmallUNet run used 256×256 inputs, seed 42 and ten epochs. `runs/baseline-unet/history.json` records a best validation mIoU of **0.4891** at epoch 9 on a subset. The best checkpoint was selected using validation; data and weights were kept outside Git.

### Ten epochs on the local machine

![SmallUNet — loss and mIoU over ten epochs](../../images/worklog-cv/smallunet-training.png)

The left panel compares training and validation loss. The orange point on the right marks the checkpoint with the highest validation mIoU.

*Local data source* — `runs/baseline-unet/history.json`.

### Why keep epoch 9?

| Epoch | Train loss | Validation loss | Validation mIoU | Sand IoU |
|---:|---:|---:|---:|---:|
| 5 | 0.7801 | 0.6724 | 39.84% | 42.48% |
| 9 | 0.5610 | 0.4433 | 48.91% | 46.60% |
| 10 | 0.5304 | 0.5138 | 42.03% | 29.09% |

The local SmallUNet history shows training loss falling from epoch 9 to 10 while validation loss rose. Sand IoU dropped by over 17 percentage points. Keeping the last weights would have cost nearly seven points of validation mIoU. Even at epoch 9, Big Rock IoU was only about 0.18%, making it a priority for the next run.

### Result

The result was a local baseline to exercise the training/validation loop. This figure belongs to a separate subset and is not the team’s 63.68% TinyUNet result. References: [Tài liệu AI4MARS](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/docs/data/README.md) and the [11 November loader commit](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/ba490880390752e7060b55bbfac5c921c3481aab).

### AWS learning materials

- [Resources for using PyTorch with Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/pytorch.html) — Compare the structure of a PyTorch training script with the local SmallUNet run, from loading data to saving a checkpoint.
