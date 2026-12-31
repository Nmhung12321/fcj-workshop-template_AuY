---
title: "Week 2 Worklog"
date: 2026-10-19
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Period:** 19/10/2026 – 23/10/2026

### Objective

This week focused on reviewing MarsTriage AI and defining the CV contribution to the team project: terrain segmentation from rover images, inference outputs and uncertainty evaluation.

### Work carried out

At this introductory stage, the work covered pixel-level segmentation and mask-based output. The initial questions to resolve before implementing a model included: image source, terrain classes, mask labels and evaluation methods.

### Following one image through the project

- **Data:** A shared image identifier lets Trí and the vision team retrieve the matching annotation and verify the split.
- **Inference:** Each pixel has a score for each class. The highest score determines its mask colour. Two close scores can look identical to a clear winner on a colour mask.
- **Interface:** Long and Khoa need to associate the image, mask and uncertainty output from the same run. The model version helps trace a prediction back to its checkpoint.

These coordination requirements follow from the team’s division of responsibilities.

### Result

The Computer Vision role covers terrain segmentation and uncertainty estimation. Coordination with Trí focuses on data splits and metrics. Long and Khoa need a consistent output format so reviewers can inspect the same prediction in the interface.

[Team responsibilities](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/docs/team.md)

### AWS learning materials

- [What is Computer Vision?](https://aws.amazon.com/what-is/computer-vision/) — Compare assigning one label to a rover image with predicting terrain at each pixel.
- [AWS video · Build, Train, and Deploy Machine Learning Models using Amazon SageMaker](https://www.youtube.com/watch?v=Z6Y9VIc6nkk)
