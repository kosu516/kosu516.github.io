---
layout: page
title: LightDance Firmware
description: Winter 2025 · I built an ESP32 playback module to synchronize wearable LEDs with choreography.
img: assets/img/projects/lightdance-firmware.jpg
period: "2025-12"
---

[Watch LightDance](https://youtu.be/XBgxhFKJCHk) · [Player documentation](https://github.com/YuHsuan0116/LightDance_Firmware/tree/main/legacy/LPS/components/Player/docs) · [GitHub](https://github.com/YuHsuan0116/LightDance_Firmware)

<div class="project-pair">
  {% include figure.liquid path=page.img class="project-hero" loading="eager" alt="A LightDance performer and stage props outlined in colored LEDs" %}
  <div>
    <h2>Pause in the middle of a fade</h2>
    <p>A dancer stops halfway through a rehearsal. When the operator presses play again, the LEDs need to pick up at the same shade, even if the break lasted ten minutes.</p>
    <p>As NTU EE LightDance migrated its eight-year-old Raspberry Pi system to the ESP32, I implemented the first version of the Player module.</p>
  </div>
</div>

## One pair of cues, two transitions

Start the preview and pause it between cues. Both strips follow the same clock. The top strip passes through blue on its way from cyan to magenta. The bottom strip holds its color until the next cue.

<figure class="cue-preview">
  <label>
    <input type="checkbox" aria-label="Run light preview">
    <span class="cue-start" aria-hidden="true">Play</span>
    <span class="cue-pause" aria-hidden="true">Pause</span>
  </label>
  <div class="cue-strips" aria-hidden="true">
    <span>Fade</span><div class="cue-fade"></div>
    <span>Cut</span><div class="cue-cut"></div>
  </div>
  <figcaption>Illustration of a six-second loop. The colors represent the cues before hardware corrections.</figcaption>
</figure>

## Keeping rehearsal time

The clock counts only the time spent playing. When the operator pauses, it adds the time since the last start to a running total. On resume, it starts a fresh interval and keeps that total. Stopping the show resets the clock.

The state machine renders frames only during playback or testing. While paused, the LEDs hold the last frame.

## From a timestamp to an LED color

On each tick, the frame buffer finds the keyframes on either side of the playback time. For a fade, it interpolates hue, saturation, and value according to the fraction of the interval elapsed. For a cut, it keeps the earlier color. Finally, the firmware applies gamma and brightness corrections before sending the frame to the LEDs.
