---
title: "Week 12 Worklog"
date: 2026-12-28
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**Period:** 28/12/2026 – 31/12/2026

### Objective

Complete the internship report and review the model handoff requirements.

### Work carried out

Summarised the local SmallUNet and DeepLabV3 runs, identified the dataset behind each result and checked the team’s E0/E1 documentation. Added weekly AWS learning materials, completed the self-evaluation and checked the Vietnamese and English pages in Hugo.

### Details to preserve at handover

- **Reproducing a run:** Match each checkpoint to its training configuration, seed, dataset version and resize settings. Both local runs record provenance in their respective `history.json` files.
- **Checking quality:** Report the split alongside mIoU and retain per-class scores. Week 7 showed how pixel accuracy can conceal confusion between Big Rock and Bedrock.
- **Benchmarking on AWS:** Use the same image and checkpoint in both environments. Record model loading time, warm inference latency and peak memory separately, together with the instance type and number of repetitions.

The AWS benchmark remains a planned check. MacBook training duration cannot establish service inference latency.

### Result

The report covers all 12 weeks. The handoff checklist pairs each checkpoint version with its preprocessing configuration and mask format. Measuring inference latency and memory usage on the target AWS runtime remains a joint task with Long and Khoa.

### AWS learning materials

- [Model Registry Models, Model Versions, and Model Groups](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry-models.html)
