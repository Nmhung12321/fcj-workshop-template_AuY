---
title: "Week 9 Worklog"
date: 2026-12-07
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Period:** 07/12/2026 – 11/12/2026

### Objective

The focus was the Computer Vision part of E1: SegFormer-B0 evaluation, probability calibration and uncertainty-based prioritization for human review.

### Work carried out

The SegFormer-B0 E1 model card was reviewed for 256×256 inputs. Team documentation reports validation mIoU **83.11%** and `test_min3` mIoU **76.97%**. Checkpoint selection used validation; test remained the final evaluation. E1 did not improve held-out generalization over E0 despite a slightly higher validation score, so a single mIoU figure was not treated as evidence of superiority in every setting.

The review covered temperature scaling and entropy scoring for difficult images. Development ECE decreased from 2.55% to 0.57%, while the review rule still uses raw, uncalibrated entropy. Confident errors and Big Rock limitations were also inspected. `terrain_concern` is an illustrative indicator, not a navigation-safety assessment.

### Which images enter review?

The team averages the highest 10% of normalised pixel entropy values in each image. A score of roughly 0.523 or higher triggers review. Focusing on this subset reduces the influence of large, confidently predicted background regions.

The development assessment flagged 145 of 690 images (21.01%). The queue captured 44.53% of high-error images. Reviewing the queue alone would therefore miss more than half of the high-error cases. Sampling unflagged frames would help evaluate that blind spot.

### Result

The CV components needed for E1 handoff were identified: model, per-class metrics, calibration, entropy and failure cases. These are team results; no independent test of the combined calibration and human-review workflow is reported. Sources: [Model card E1](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/services/research_v1/inference/bundle/MODEL_CARD.md), [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md), the [calibration notebook](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/notebooks/21_uncertainty_calibration.ipynb) and [failure-case notebook](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/notebooks/23_failure_case_analysis.ipynb).

### AWS learning materials

- [Introducing Fortuna: A library for uncertainty quantification](https://aws.amazon.com/blogs/machine-learning/introducing-fortuna-a-library-for-uncertainty-quantification/) — Explore why a confident prediction can still be wrong. Relate calibration to the E1 decision to keep using raw entropy for review prioritization.
