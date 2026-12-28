---
layout: page
title: Turkish Ice Cream Vendor Robot
description: Spring 2026 · Our hand-tracking robotic arm took first place among 44 teams at MakeNTU.
img: assets/img/projects/makentu-robotic-arm.jpg
period: "2026-05"
---

Reach for the cone and the robot pulls it away. Our team built a robotic arm to recreate a Turkish ice cream vendor’s sleight of hand. We won the **Best Maker Award**, placing first among 44 teams at MakeNTU 2026.

{% include figure.liquid path=page.img class="project-hero" loading="eager" alt="The orange robotic arm prototype with its wiring and motor controller" %}

## From a reaching hand to a moving cone

I designed the arm’s mechanism, implemented hand tracking, and integrated the 3D-printed parts with the motor controls. The challenge was to make the arm react to the person reaching for the cone, so the timing of each move depended on the player.

A camera feeds video to MediaPipe on a separate computer. My tracking code sends hand detections over a WebSocket to a Raspberry Pi, which controls the motors. We could test the interaction logic on a laptop using a simulated motor interface before running it on the arm.

[GitHub repository](https://github.com/work-tomorrow/turkish-ice-cream) · [Demo video](https://drive.google.com/file/d/1BFXB1GpudO0woDzYfWKCwXtomD88cyo4/view)
