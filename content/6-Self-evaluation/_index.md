---
title: "Self-evaluation"
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

# Self-evaluation for the Computer Vision role

During the period covered by the Worklog (13 October–31 December 2026), Hùng's work in **MarsTriage AI** focused on AI4MARS image data, terrain segmentation models, quality evaluation and inference outputs for uncertainty estimation. This work required coordination with Trí on data and evaluation methods, and with Long and Khoa on output contracts and the deployment environment.

## Results achieved

The four terrain classes—Soil, Bedrock, Sand and Big Rock—were mapped to IDs 0–3, with `255` treated as an ignore label for loss and metrics. Data preparation emphasized validating image–mask pairs, preserving the train/validation/test manifests and applying spatial transforms consistently to images and masks. This provides a basis for verifiable training results rather than conclusions drawn from one image or one aggregate metric.

Training analysis focused on selecting checkpoints by validation mIoU. In the team’s experiments, [TinyUNet](../1-worklog/1.5-week5/) reached 63.68% at epoch 8 and [DeepLabV3+](../1-worklog/1.7-week7/) reached 80.56% at epoch 9. Comparing training trends with the confusion matrix helped explain why individual classes, especially Big Rock, deserve separate attention.

The team's E0/E1 research outputs were reviewed, including masks, probabilities/entropy, calibration and model version metadata for backend and AWS handoff. The documented SegFormer-B0 E1 metrics are **team research results**, not an independent personal measurement.

## Assessment against the role

| Area | Assessment | Evidence |
| --- | --- | --- |
| Data understanding and label conventions | Very good | Established class mapping, ignore label and image–mask checks before training. |
| Training and monitoring | Good | Compared loss and mIoU across epochs and explained checkpoint selection. |
| Evaluation and interpretation | Good | Tracked mIoU and per-class IoU and kept individual versus team, validation versus test results distinct. |
| Inference outputs and coordination | Good | Reviewed masks, uncertainty maps and the team’s 13-file integrity check. |
| Overall completion | Good | Summarised segmentation results and remaining AWS checks. |

## Limitations and improvement plan

On `test_min3`, SegFormer-B0 E1 recorded 22.88% Big Rock IoU compared with 47.22% for DeepLabV3+. Further analysis should separate missed rocks from confusion with bedrock on validation images. The test set remains reserved for final evaluation.

The team’s E1.73 run verified the integrity of all 13 outputs. Further work with Long and Khoa should measure AWS processing time and check how the interface displays uncertain regions.

## Conclusion

The overall self-assessment is **Good**. The key lesson was to identify what each check establishes. mIoU measures agreement with annotations, while a hash check verifies that delivered files match the manifest.

**References** — [Worklog](../1-worklog/), [GitHub · MarsTriage AI](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/README.md), [Workshop 5.7](../5-workshop/5.7-system-integration-and-testing/).
