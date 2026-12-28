---
layout: page
title: Interactive Wind-Instrument Practice Device
description: Spring 2025 · Our gloves and breath sensor let musicians practice fingerings and breath control on a tabletop.
img: assets/img/projects/wind-instrument-practice.jpg
period: "2025-02"
---

We moved the keys of a wind instrument onto a pair of gloves. A musician can practice coordinating finger movements and breath on any flat surface, without carrying the instrument.

{% include figure.liquid path=page.img class="project-hero" loading="eager" alt="The practice device's wired gloves and head-mounted breath sensor" %}

## From a finger press to a note

Buttons on the fingertips register which fingers press against the table. A head-mounted pressure sensor measures the player’s breath, and an ADS1115 converts the analog signal into a digital reading. Our ESP-based controller uses the fingering to select a note and breath intensity to control its volume.

<figure>
  <a href="{{ '/assets/img/projects/wind-system.webp' | relative_url }}" target="_blank" rel="noopener">
    <img class="img-fluid rounded" src="{{ '/assets/img/projects/wind-system.webp' | relative_url }}" width="2320" height="1518" loading="lazy"
      alt="Hardware components and three software paths for free play, fingering checks, and timed song cues. Open the full-size diagram.">
  </a>
  <figcaption class="caption">The same buttons and breath sensor drive all three modes. The LEDs change roles as the player moves from learning fingerings to keeping time.</figcaption>
</figure>

## Practicing a passage

- **Free Play** lets the player choose a fingering and blow to hear the note. The device plays audio from an SD card through a MAX98357A amplifier and speaker.
- **Fingering Practice** lights the target fingers in red. The player repeats the note until both the fingering and duration are correct. A green light confirms the match before the next cue.
- **Song Performance** sets the pace. Green LEDs show the current note while blue LEDs preview the next fingering, giving the player time to prepare for the change.

Our team received an **Excellence Award** in NTU’s Cornerstone EECS Design and Implementation course competition.

[GitHub repository](https://github.com/kosu516/113-2-car-car-final) · [Watch the YouTube demo](https://youtu.be/SX3kKxktHw0)
