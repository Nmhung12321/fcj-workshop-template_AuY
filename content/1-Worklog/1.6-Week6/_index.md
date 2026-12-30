---
title: "Week 6 Worklog"
date: 2026-11-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Period:** 16/11/2026 – 20/11/2026

### Objective

The focus was preparing experiments on labeled data and considering stronger candidates beyond the initial baseline.

### Work carried out

The review covered class mapping, ignore value 255, image dimensions and augmentation that must stay synchronized between images and masks. Before full training, the workflow required labeled samples (`has_labels=True`), a stable manifest and no test-variant images mixed into training or validation. The metric list included: train loss, validation loss, mIoU, per-class IoU, Dice, pixel accuracy and learning rate.

Building on the baseline, candidates included TinyUNet, DeepLabV3+ and SegFormer-B0. A useful comparison needs compatible splits, preprocessing and checkpoints selected on validation. Otherwise, a higher score may only reflect a different experiment setup.

### Checks before a full run

One local AI4MARS sample had a 1024 × 1024 image and mask, both in mode `L`. Its mask contained `0, 1, 3, 255`. The missing ID 2 means that no pixel in this sample was labelled Sand. Requiring every class in every frame would discard valid samples.

A horizontal flip must use the same decision for the image and its mask. Tracking a rock in the overlay before and after the flip provides a quick alignment check. Consistent validation preprocessing keeps comparisons across epochs meaningful.

### Result

A checklist was available for training and model comparison. The team’s results were documented later in [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md) and the [comparison notebook](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/notebooks/06_compare_models.ipynb); the repository does not establish a personal run date for each model this week.

### AWS learning materials

- [Tuning a Semantic Segmentation Model](https://docs.aws.amazon.com/sagemaker/latest/dg/semantic-segmentation-tuning.html) — Review how to use validation mIoU as the tuning objective while reserving the test set for final evaluation.
