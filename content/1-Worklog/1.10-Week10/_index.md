---
title: "Week 10 Worklog"
date: 2026-12-14
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Period:** 14/12/2026 – 18/12/2026

### Objective

E1 model packaging and output contracts were reviewed so the team could test them in the target runtime.

### Work carried out

The review covered version `segformer-b0-e1-20261201`, checkpoint SHA-256, input size and model-card content against the inference package metadata. E1 retains the seven E0 outputs and adds six confidence, calibrated-entropy and `terrain_concern` files. The legacy meaning of uncalibrated entropy was kept explicit to avoid silently changing downstream behavior.

The AWS execution checklist covered: correct private weights, valid input image, correct mask IDs, normalized probabilities, CPU time and memory, and parity between local results and Linux ARM64. Infrastructure, IAM, CI and Lambda changes this week were team work, not individual CV deployment deliverables.

### Integration checks

| File | Check |
|---|---|
| `input_resized.png`, `overlay.png` | Compare side by side for offsets or flipped masks. |
| `mask_ids.png`, `mask_color.png` | Read IDs for metrics and compare the colour rendering with the UI. |
| `entropy.npy`, `calibrated_entropy.npy` | Verify which array feeds the review score. Switching to calibrated entropy would change the meaning of the threshold. |
| `result.json` | Match inference metadata to the model version being handed over. |

If the colours match but review scores differ between environments, first compare the entropy arrays and the selection of the highest-scoring 10% of pixels.

### Result

A model handoff checklist was prepared for Long and Khoa. The repository specifies 13 outputs, but it does not establish a full AWS run with the private E1 weights or a real load benchmark. Sources: [Model card E1](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/services/research_v1/inference/bundle/MODEL_CARD.md), [Hợp đồng đầu ra E1](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/services/research_v1/inference/bundle/README.md) and the [17 December packaging commit](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/375e0fa7fc2147201a22c3ac693ea35934b98a05).

### AWS learning materials

- [Model Registry Models, Model Versions, and Model Groups](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry-models.html) — Study how model versions are grouped. Match the E1 version to its checkpoint, preprocessing settings and handoff notes.
