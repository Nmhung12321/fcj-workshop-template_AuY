---
title: "Sharing and Feedback"
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

## Working on MarsTriage AI

Early in the project, I wondered whether each image of Mars needed to be labelled by hand. A look at a few AI4MARS image and mask pairs showed that annotations were already available. The next step was to check that each image matched its mask and exclude unlabelled pixels marked `255` from evaluation.

The most useful exercise was relating a metric to a prediction. TinyUNet missed every large rock pixel in the [four examples in Week 8](../1-worklog/1.8-week8/). Across the validation set, the confusion matrix showed that 76.2% of Big Rock pixels were classified as Bedrock. That finding gave the visual review a specific focus, such as the boundary between a rock and the surrounding bedrock.

## Practical challenges

On my MacBook Air M1, I could run the tests in the VS Code terminal, yet the first notebook cell reported that PyTorch was missing. That experience showed the value of checking which Python environment the terminal and notebook use before installing more packages.

Training progress was also difficult to interpret at first. The log kept printing loss and progress percentages, but there was no mIoU yet. The progress bar covered the entire run, while validation mIoU became available only after the validation stage of each epoch. Understanding when each metric appeared made it easier to read the training history and choose a checkpoint.

## Feedback and suggestions for First Cloud AI Journey

Based on my experience with MarsTriage AI, I suggest setting aside part of the first practical session for each team to run a model on a few image and mask pairs. One epoch is enough to inspect the results and reload the saved checkpoint. This short exercise would help participants catch setup issues before training on the full dataset.

**Review one prediction together.** The team could choose an image where the model confused a large rock with bedrock. The person preparing the data could explain which regions have labels, the model developer could point out the errors, and the interface developer could suggest how to display them. The team could then agree on how to distinguish unlabelled regions from incorrect predictions.

**Compare local and AWS results.** Using the same image and checkpoint in both environments would let participants check whether the predicted masks match. Recording model loading time, inference time and memory usage separately would make it easier to identify where improvements are needed.
