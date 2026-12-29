---
layout: page
title: Pose-Guided Proportion Assessment for 2D Characters
description: Fall 2025 · We tested how pose alignment affects a model’s ability to spot distorted body proportions.
img: assets/img/projects/pose-guided-proportional-assessment.jpg
period: "2025-09"
---

[Paper]({{ '/assets/pdf/pose-guided-proportional-assessment-paper.pdf' | relative_url }}) · [Poster]({{ '/assets/pdf/pose-guided-proportional-assessment-poster.pdf' | relative_url }}) · [GitHub](https://github.com/ML-1141/pose-guided-proportional-assessment)

When a character’s legs look shorter in one drawing than in another, how much of the difference comes from the pose? We trained a model to compare skeletons from pairs of illustrations and tested it on drawings with known changes in proportion.

{% include figure.liquid path=page.img class="project-hero" loading="eager" alt="Original and altered character skeletons compared with a Grad-CAM heat map" caption="We shortened the left side of a skeleton to 70% of its original size. Warmer colors show which regions contributed more to the model’s similarity score." %}

## A higher average hid a blind spot

With fixed alignment, the model passed our test on **89%** of lower-body distortions and just **6%** of upper-body distortions. Its heat maps often highlighted the upper body even when that was the part we changed.

We used Grad-CAM to check which region drove the score. A test passed when the unchanged region showed stronger or more extensive activation than the distorted one.

<table class="table project-results pose-results">
  <caption>Accuracy by distorted region, rounded to whole percentages. Longer bars mean higher accuracy.</caption>
  <thead>
    <tr><th scope="col">Region</th><th scope="col">Fixed</th><th scope="col">Learned</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">Lower body</th><td style="--score: 89%">89%</td><td style="--score: 59%">59%</td></tr>
    <tr><th scope="row">Upper body</th><td style="--score: 6%">6%</td><td style="--score: 23%">23%</td></tr>
    <tr><th scope="row">Left side</th><td style="--score: 50%">50%</td><td style="--score: 29%">29%</td></tr>
    <tr><th scope="row">Right side</th><td style="--score: 42%">42%</td><td style="--score: 22%">22%</td></tr>
  </tbody>
</table>

Learned alignment narrowed the gap between upper and lower body from **83 to 36 percentage points**. It improved detection on the upper body but lost accuracy on the other three regions. Fixed alignment still had the higher average across distortion types in [Table 1 of our paper]({{ '/assets/pdf/pose-guided-proportional-assessment-paper.pdf' | relative_url }}#page=6).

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

<details class="project-details">
  <summary>Explore the Siamese network and spatial transformer</summary>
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
</details>
