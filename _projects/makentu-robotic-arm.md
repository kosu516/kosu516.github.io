---
layout: page
title: Turkish Ice Cream Vendor Robot
description: Spring 2026 · Our hand-tracking robotic arm took first place among 44 teams at MakeNTU.
img: assets/img/projects/makentu-robotic-arm.jpg
period: "2026-05"
---

[Watch the demo](https://drive.google.com/file/d/1BFXB1GpudO0woDzYfWKCwXtomD88cyo4/view) · [MakeNTU slides](https://github.com/work-tomorrow/turkish-ice-cream/blob/main/docs/MakeNTU26.pdf) · [GitHub](https://github.com/work-tomorrow/turkish-ice-cream)

<div class="project-pair">
  {% include figure.liquid path=page.img class="project-hero" loading="eager" alt="Orange 3D-printed arm with its servo, wiring and cone holder" %}
  <div>
    <h2>Just out of reach</h2>
    <p>Reach for the cone and the robot pulls it away. To recreate a Turkish ice cream vendor’s sleight of hand, we needed the arm to wait for the player to make the first move.</p>
    <p>I designed the mechanism, implemented hand tracking, and integrated the 3D-printed parts with the motor controls.</p>
    <p><strong>Best Maker Award</strong><br>1st of 44 teams at MakeNTU 2026</p>
  </div>
</div>

## From a sketch to a moving cone

A stepper motor turns the base. A servo near the end of the arm tilts the rod that carries the cone. Moving the base and the rod together lets the cone dodge a hand from different directions.

{% include figure.liquid path="assets/img/projects/makentu-mechanism.jpg" class="project-hero" sizes="(max-width: 720px) 100vw, 720px" alt="Our design sketch showing the stepper at the base, the servo on the arm and a coreless motor on the rod" caption="Our MakeNTU design sketch. The red arrows mark the two rotations that position the cone." %}

## How the arm decides where to go

1. **Find the hand.** A laptop runs MediaPipe on the camera feed. My tracking code sends the detections to a Raspberry Pi over a WebSocket.
2. **Compare positions.** The Pi maps the hand into the arm’s vertical plane. Forward kinematics gives the cone’s position from the joint angles, so the controller can compare both positions in centimeters.
3. **Dodge.** The controller picks a new target within reach of the arm. Inverse kinematics converts it back to joint angles for the motors.

A simulated motor interface let us test the same control loop on a laptop before connecting the physical arm.
