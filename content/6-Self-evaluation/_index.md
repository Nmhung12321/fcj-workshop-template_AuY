---
title: "Self-evaluation"
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

# Self-evaluation for the Computer Vision role

During the period covered by the Worklog (23 October–25 December 2026), Hùng's work in **MARSTRIAGE-AI** focused on AI4MARS image data, terrain segmentation models, quality evaluation and inference outputs for uncertainty estimation. This work required coordination with Trí on data and evaluation methods, and with Long and Khoa on output contracts and the deployment environment.

## Results achieved

The four terrain classes—Soil, Bedrock, Sand and Big Rock—were mapped to IDs 0–3, with `255` treated as an ignore label for loss and metrics. Data preparation emphasized validating image–mask pairs, preserving the train/validation/test manifests and applying spatial transforms consistently to images and masks. This provides a basis for verifiable training results rather than conclusions drawn from one image or one aggregate metric.

Local SmallUNet and DeepLabV3 MobileNetV3 runs were completed, with loss, mIoU and per-class IoU monitored and the best checkpoints selected using validation. The Worklog records best validation mIoU values of **0.4891** for a SmallUNet subset run and **0.7069** for the DeepLabV3 run. The runs used different manifests, so the difference is not evidence of an architectural advantage on its own. Training data, run histories and weights remain outside Git.

The team's E0/E1 research outputs were reviewed, including masks, probabilities/entropy, calibration and model version metadata for backend and AWS handoff. The documented SegFormer-B0 E1 metrics are **team research results**, not an independent personal measurement.

## Assessment against the role

| Area | Assessment | Evidence |
| --- | --- | --- |
| Data understanding and label conventions | Very good | Established class mapping, ignore label and image–mask checks before training. |
| Training and model monitoring | Good | Two local runs with validation-based checkpoint selection; a controlled comparison on one manifest remains to be done. |
| Evaluation and interpretation | Good | Tracked mIoU and per-class IoU and kept individual versus team, validation versus test results distinct. |
| Inference contract and team coordination | Good | Reviewed E0/E1 outputs and handoff requirements; full verification on the target AWS runtime remains outstanding. |
| Overall completion | Good | Completed preparation and local experiments, with pre-deployment verification still required. |

## Limitations and improvement plan

The local results do not establish which model is better because the two runs used different manifests. A comparison on the same split, review of representative failures and special attention to the difficult Big Rock class are needed. The test set should remain reserved for final evaluation rather than hyperparameter selection.

Inference also needs further checks on images unseen during training, including mask dimensions, per-pixel scores and invalid input handling. CPU time and memory benchmarks, together with E1 package compatibility in the target environment, still require coordination with Long and Khoa. Earlier agreement with Trí on splits and metrics, plus clear records of version, seed, configuration and limitations for each run, would improve the handoff.

## Conclusion

This period established an evidence-based Computer Vision workflow: understand the data before training, choose checkpoints on validation and report the scope of each result accurately. The overall self-assessment is **Good**. The next step is to turn the local experiments and output contract into repeatable inference, benchmark and integration results in the target runtime.

**References:** [Worklog](../1-worklog/), [team responsibilities](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/docs/team.md) and [research overview](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md).
