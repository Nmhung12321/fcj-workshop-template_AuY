---
title: "Week 1 Worklog"
date: 2026-10-13
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

**Period:** 13/10/2026 – 16/10/2026

### Objective

Explore how computer vision can help interpret Martian terrain.

### Work carried out

A single rover image can contain soil, sand and rocks. Assigning one label to the entire image loses the location of each terrain type. The initial focus was on how a model assigns a class to each pixel and how to display the prediction over the original image.

### Reading a segmentation result

The first question is where the model places each patch of soil, sand or rock. Viewing the original frame beside a colour mask preserves the surface detail. An overlay then makes it easier to follow the boundary between adjacent regions.

Consider the edge of a rock against soil. If the soil colour extends over the edge, the next step is to check the annotated mask before counting an error. This example illustrates how to inspect a prediction during later experiments.

### Result

Identified why segmentation fits the task and outlined the next topics to study, from labelled images to training and running inference on AWS.

### AWS learning materials

- [What is Computer Vision?](https://aws.amazon.com/what-is/computer-vision/)
