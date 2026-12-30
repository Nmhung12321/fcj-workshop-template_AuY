---
title: "Week 7 Worklog"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Period:** 23/11/2026 – 27/11/2026

### Objective

The focus was testing a stronger architecture than SmallUNet, monitoring validation throughout training and retaining the best checkpoint.

### Work carried out

DeepLabV3 MobileNetV3 was run on labeled AI4MARS data with 256×256 inputs, seed 42 and ten epochs. The local `runs/deeplabv3-mobilenetv3-20261125-093327-3119d7/history.json` records best validation mIoU **0.7069** at epoch 10. Monitoring covered train/validation loss, mIoU, Dice, pixel accuracy and per-class IoU, especially Big Rock because it occupies relatively few pixels.

The best checkpoint was kept by validation. Run provenance was also checked before comparing it with the local SmallUNet: the two models used different manifests, so the change from 0.4891 to 0.7069 cannot be attributed to architecture alone.

### Result

A local DeepLabV3 MobileNetV3 checkpoint and training history are available outside Git. The next step is inference on unseen images, checking mask/probability output and measuring CPU time for the team handoff. The project-level model table is in [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md).

### AWS learning materials

- [Amazon CloudWatch Metrics for Monitoring and Analyzing Training Jobs](https://docs.aws.amazon.com/sagemaker/latest/dg/training-metrics.html) — Learn how to extract metrics from training logs. Use the DeepLabV3 history to identify values to track per epoch, including loss and mIoU.
