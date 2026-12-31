---
title: "Week 4 Worklog"
date: 2026-11-02
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Period:** 02/11/2026 – 06/11/2026

### Objective

The focus was an experiment structure that would make training results verifiable and ready for handoff to Trí.

### Work carried out

The data contract was outlined: class ID order, ignore label, image/mask format and train/validation/test manifests. Images may use interpolation when resized, but masks need nearest-neighbor resizing to avoid introducing new class IDs. The requirements also included a fixed seed, training configuration stored with the checkpoint and validation-only model selection.

The inference interface was designed to accept an unseen image and return a segmentation mask matching the original image dimensions, along with per-pixel logits or probabilities for uncertainty estimation.

### Checking a manifest entry

The AI4MARS manifest used later in the project illustrates three checks for the proposed data contract.

1. Compare `sample_id` with the JPG and PNG filenames in `image_path` and `mask_path`. Two unrelated files can have identical dimensions.
2. Check `split` and use `group_id` to inspect related frames. Confirm that two training runs use the same sample list before comparing them.
3. Retain `source_release`, `image_sha256` and `mask_sha256` to trace data differences across machines.

### Result

The proposed checks cover image and mask pairing, class ID preservation during resizing and exclusion of pixels labelled 255. These criteria provide a starting point for discussion with Trí before training.

[Team responsibilities](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/docs/team.md) · [Research overview](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md)

### AWS learning materials

- [Labeling job output data](https://docs.aws.amazon.com/sagemaker/latest/dg/sms-data-output.html) — Trace how a manifest record links an image to its labels. For AI4MARS, also check which pixels have the ignore value 255 before scoring.
- [AWS video · Get Started with Amazon SageMaker Ground Truth](https://www.youtube.com/watch?v=_FPI6KjDlCI)
