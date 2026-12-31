---
title: "Self-evaluation"
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

From 13 October to 31 December 2026, I worked on computer vision for **MarsTriage AI**. My work involved preparing AI4MARS data, training and evaluating terrain segmentation models, and examining how to use predictions to estimate uncertainty. This required coordination with Trí on data and evaluation methods and with Long and Khoa on output formats and deployment.

## Results achieved

Soil, Bedrock, Sand and Big Rock have class IDs 0 through 3, respectively. Pixels labelled `255` are excluded from loss and evaluation metrics. Data preparation focused on matching images to masks, preserving the training, validation and test splits, and applying the same spatial transformations to each image and its mask.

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

I rate my overall performance as **Good**. The key lesson was to identify what each check establishes. mIoU measures agreement with annotations, while a hash check verifies that delivered files match the manifest.

**References** — [Worklog](../1-worklog/), [GitHub · MarsTriage AI](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/README.md), [Workshop 5.7](../5-workshop/5.7-system-integration-and-testing/).
