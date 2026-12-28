---
layout: page
title: LightDance Firmware
description: Winter 2025 · I built an ESP32 playback module to synchronize wearable LEDs with choreography.
img: assets/img/projects/lightdance-firmware.jpg
period: "2025-12"
---

In NTU EE LightDance, dancers wear LEDs that change color in time with the choreography. As our firmware team migrates an eight-year-old Raspberry Pi system to the ESP32, I implemented the first version of the Player module.

{% include figure.liquid path=page.img class="project-hero" loading="eager" alt="A LightDance performer and stage props outlined in colored LEDs" %}

## Keeping time through pauses

Pausing a rehearsal should freeze the lights at the right point in the show. I implemented a state machine that handles playback commands and a clock that tracks elapsed playback time. When the operator resumes, the animation continues from the same point in the sequence.

## Rendering the colors between cues

On each clock tick, the frame buffer looks up the current and next keyframes. For a fade, it interpolates hue, saturation, and value. For a hard cut, it holds the current color until the next cue. The firmware then applies gamma and brightness corrections before sending the colors to the LEDs.

[GitHub repository](https://github.com/YuHsuan0116/LightDance_Firmware) · [Player documentation](https://github.com/YuHsuan0116/LightDance_Firmware/tree/main/legacy/LPS/components/Player/docs) · [Watch a LightDance performance](https://youtu.be/XBgxhFKJCHk)
