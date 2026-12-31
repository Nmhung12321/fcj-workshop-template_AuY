---
title: "Week 12 Worklog"
date: 2026-12-28
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**Period:** 28/12/2026 – 31/12/2026

### Objective

Summarise terrain segmentation results and compare the model output contract with the team’s recorded AWS run.

### AWS results

On 30 December 2026, the E1.73 run in Sydney returned all 13 files, comprising four images, four NumPy arrays, four previews and one JSON file. All hashes matched. This verifies output completeness and integrity. Assessing boundary accuracy still requires comparison with a reference mask.

### Performance measurement scope

The team benchmarked synthetic inputs on macOS ARM64 using two CPU threads. With the model loaded, prediction averaged 246.54 ms across 60 runs. Peak process memory reached 267.25 MiB. These figures apply to that benchmark environment. AWS latency from image upload through result delivery requires a separate measurement.

### Computer Vision summary

The [Week 11 results](../1.11-week11/) highlight Big Rock as a class requiring careful review for E1. The backend and interface should keep the same job ID for the input, mask and uncertainty map so reviewers can inspect the corresponding terrain regions.

[Workshop 5.7](../../5-workshop/5.7-system-integration-and-testing/) · [GitHub · E1.73](https://github.com/TheGoldenD/fcj-workshop-template_AuY/blob/ae872ff/content/5-Workshop/_index.md) · [GitHub · CPU benchmark](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/README.md)

### AWS learning materials

- [Model Registry Models, Model Versions, and Model Groups](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry-models.html) — Explore how to track model versions and link each checkpoint to its training configuration, evaluation results and deployment notes.
