---
title: "Sharing and Feedback"
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

## Working on MarsTriage AI

One of the first questions in the Computer Vision role was whether the Mars images needed to be labelled again. Opening the AI4MARS image and mask pairs made the task clearer. The labels were already available, but each image still needed to match its mask. Pixels marked 255 represented unlabelled areas and had to be excluded from evaluation.

The most useful exercise was relating a metric to a prediction. TinyUNet missed every large rock pixel in the [four examples in Week 8](../1-worklog/1.8-week8/). Across the validation set, the confusion matrix showed that 76.2% of Big Rock pixels were classified as Bedrock. That finding gave the visual review a specific focus, such as the boundary between a rock and the surrounding bedrock.

## Practical challenges

On a MacBook Air M1 running VS Code, the tests ran in the terminal while the first notebook cell reported that PyTorch was missing. Checking which Python environment the terminal and notebook use is a small step that is easy to overlook when getting started.

Training progress was also difficult to interpret at first. The log kept printing loss and progress percentages, but there was no mIoU yet. The progress bar covered the entire run, while validation mIoU became available only after the validation stage of each epoch. Understanding when each metric appeared made it easier to read the training history and choose a checkpoint.

## Suggestions for First Cloud AI Journey

- **Start with a short exercise on a few image and mask pairs.** Check the environment, run one epoch, inspect the results file and reload the saved checkpoint. This would help participants catch setup issues before committing to a full training run.
- **Have the team review one prediction together.** For MarsTriage AI, the data, model and interface teams could compare the reference mask, predicted mask and high-uncertainty regions on the same image. This would help everyone agree on how to display unlabelled regions.
- **Include a practical session on moving a local model to AWS.** Use the same image and checkpoint in both environments, compare the outputs and measure CPU inference time and memory usage. This comparison remains an outstanding part of the individual Computer Vision work.
