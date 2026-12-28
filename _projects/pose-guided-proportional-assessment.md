---
layout: page
title: Pose-Guided Proportion Assessment for 2D Characters
description: Fall 2025 · We tested how pose alignment affects a model’s ability to spot distorted body proportions.
img: assets/img/projects/pose-guided-proportional-assessment.jpg
period: "2025-09"
---

When a character’s legs look shorter in one drawing than in another, how much of the difference comes from the pose? We trained a model to compare skeletons from pairs of illustrations and tested it on drawings with known changes in proportion.

{% include figure.liquid path=page.img class="project-hero" loading="eager" alt="Original and altered character skeletons compared with a Grad-CAM heat map" %}

## Building controlled comparisons

We retrieved illustrations in three pose groups and kept **417 skeletons** after filtering. For each skeleton, we made eight variants that preserved body proportions and nine that changed them. Including the originals, this gave us **7,506 samples**.

<figure>
  <a href="{{ '/assets/img/projects/pose-dataset.webp' | relative_url }}" target="_blank" rel="noopener">
    <img class="img-fluid mx-auto d-block rounded" src="{{ '/assets/img/projects/pose-dataset.webp' | relative_url }}" width="720" height="556" loading="lazy"
      alt="Pose retrieval, skeleton estimation and augmentation for two standing poses and one kneeling pose. Open the full-size diagram.">
  </a>
  <figcaption class="caption">Translating a skeleton preserves limb ratios. Shortening its lower half changes the leg-to-torso ratio.</figcaption>
</figure>

## Aligning the skeletons

We compared two ways to bring each pair into the same coordinate system. Our baseline aligned the torso to a fixed axis and length. In the learned version, a spatial transformer network (STN) predicted how to shift, rotate, and scale the input skeleton while keeping the reference fixed.

A Siamese convolutional neural network then encoded both skeletons using shared weights. We used the cosine similarity of the two feature vectors to measure how closely the skeletons matched.

<div class="row align-items-center">
  <div class="col-md-8">
    <figure>
      <a href="{{ '/assets/img/projects/pose-siamese.png' | relative_url }}" target="_blank" rel="noopener">
        <img class="img-fluid bg-white rounded" src="{{ '/assets/img/projects/pose-siamese.png' | relative_url }}" width="2117" height="2855" loading="lazy"
          alt="Siamese network with a fixed reference on the left and a spatial transformer on the right. Open the full-size architecture.">
      </a>
      <figcaption class="caption">Only the input branch passes through the STN. Both branches extract features at multiple scales.</figcaption>
    </figure>
  </div>
  <div class="col-md-4">
    {% include figure.liquid path="assets/img/projects/pose-localization.png" class="img-fluid bg-white rounded" avoid_scaling=true zoomable=true alt="Three convolution, normalization and pooling blocks followed by pooling and a fully connected layer" caption="The STN’s localization network predicts the alignment parameters." %}
    {% include figure.liquid path="assets/img/projects/pose-layer-key.png" class="img-fluid bg-white rounded" avoid_scaling=true zoomable=true alt="Layer colors for convolution, SELU, adaptive average pooling, sigmoid and fully connected layers" caption="Layer key for the two feature extractors." %}
  </div>
</div>

## What the average score missed

We distorted one region at a time and used Grad-CAM to see which regions contributed to the similarity score. We counted a match as correct when the unchanged region showed stronger or more extensive activation than the distorted region.

The fixed alignment model achieved higher average accuracy, but its heat maps often emphasized the upper body regardless of where we introduced the distortion. In [Table 1 of our paper]({{ '/assets/pdf/pose-guided-proportional-assessment-paper.pdf' | relative_url }}#page=6), the accuracy gap between lower- and upper-body distortions narrowed from **83 percentage points** with fixed alignment (89% vs. 6%) to **36 points** with learned alignment (59% vs. 23%).

[GitHub repository](https://github.com/ML-1141/pose-guided-proportional-assessment) · [Poster]({{ '/assets/pdf/pose-guided-proportional-assessment-poster.pdf' | relative_url }}) · [Paper]({{ '/assets/pdf/pose-guided-proportional-assessment-paper.pdf' | relative_url }})
