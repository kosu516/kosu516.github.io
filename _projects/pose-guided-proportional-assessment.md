---
layout: page
title: Pose-Guided Proportion Assessment for 2D Characters
description: Fall 2025 · We tested how pose alignment affects a model’s ability to spot distorted body proportions.
img: assets/img/projects/pose-guided-proportional-assessment.jpg
period: "2025-09"
---

If an illustrated character looks different from a reference, did the artist change the pose or the proportions? We built a model that compares two characters’ skeletons and used controlled distortions to test what the model picked up.

{% include figure.liquid path=page.img class="project-hero" loading="eager" alt="Original and altered character skeletons compared with a Grad-CAM heat map" %}

## Comparing two ways to align skeletons

We trained a Siamese convolutional neural network to score the similarity of two skeletons. In one version, we aligned each torso to a fixed axis and length. In the other, a spatial transformer network learned how to align the skeletons during training.

## What the average score missed

We stretched or compressed different parts of each skeleton and checked whether the model could locate the change. The fixed alignment method had higher average accuracy, but Grad-CAM heat maps showed that the model often focused on the upper body, even when we changed the legs.

In [Table 1 of our paper]({{ '/assets/pdf/pose-guided-proportional-assessment-paper.pdf' | relative_url }}#page=6), the accuracy gap between lower- and upper-body distortions narrowed from **83 percentage points** with fixed alignment (89% vs. 6%) to **36 points** with learned alignment (59% vs. 23%). The learned model was more consistent across the two regions, though less accurate on average.

[GitHub repository](https://github.com/ML-1141/pose-guided-proportional-assessment) · [Poster]({{ '/assets/pdf/pose-guided-proportional-assessment-poster.pdf' | relative_url }}) · [Paper]({{ '/assets/pdf/pose-guided-proportional-assessment-paper.pdf' | relative_url }})
