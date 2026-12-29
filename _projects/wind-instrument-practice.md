---
layout: page
title: Interactive Wind-Instrument Practice Device
description: Spring 2025 · Our gloves and breath sensor let musicians practice fingerings and breath control on a tabletop.
img: assets/img/projects/wind-instrument-practice.jpg
period: "2025-02"
---

[Watch the demo](https://youtu.be/SX3kKxktHw0) · [GitHub](https://github.com/kosu516/113-2-car-car-final)

<div class="project-pair">
  {% include figure.liquid path=page.img class="project-hero" loading="eager" alt="Wired gloves with fingertip switches and a head-mounted breath sensor" %}
  <div>
    <h2>A tabletop becomes the instrument</h2>
    <p>Tap a fingering on the table and blow into the sensor. Your fingers choose the note and your breath controls its volume. Keep the same fingering and blow more softly to play it more quietly.</p>
    <p>Our team received an <strong>Excellence Award</strong> in NTU’s Cornerstone EECS Design and Implementation course competition.</p>
  </div>
</div>

## From one fingering to a whole passage

The challenge changes as you learn a piece. At first you need to know which fingers to press. Once you know the notes, you need to prepare for the next one while still playing the current one.

<dl class="practice-modes">
  <dt>Free Play</dt>
  <dd>Choose any fingering and hear how the note responds to your breath.</dd>
  <dt>Fingering Practice</dt>
  <dd><span class="cue-red">Red</span> marks the target fingers. The device waits until both the fingering and duration are correct, then flashes <span class="cue-green">green</span> to confirm.</dd>
  <dt>Song Performance</dt>
  <dd>The song sets the pace. <span class="cue-green">Green</span> shows the current note while <span class="cue-blue">blue</span> previews the next fingering.</dd>
</dl>

## Inside the gloves and headset

Fingertip switches register each press. An MPXV7002DP pressure sensor measures breath, and an ADS1115 digitizes its signal. The ESP-based controller selects a sound from the SD card and drives a speaker through a MAX98357A amplifier.

<figure>
  <a href="{{ '/assets/img/projects/wind-system.webp' | relative_url }}" target="_blank" rel="noopener">
    <img class="img-fluid rounded" src="{{ '/assets/img/projects/wind-system.webp' | relative_url }}" width="2320" height="1518" loading="lazy"
      alt="Hardware components and three software paths for free play, fingering checks, and timed song cues. Open the full-size diagram.">
  </a>
  <figcaption class="caption">The same buttons and breath sensor drive all three modes. The LEDs change roles as the player moves from learning fingerings to keeping time.</figcaption>
</figure>
