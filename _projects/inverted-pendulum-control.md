---
layout: page
title: Inverted Pendulum Control
description: Fall 2026 · I tested PID control and a reinforcement learning policy on a physical pendulum.
img: assets/img/projects/inverted-pendulum.jpg
period: "2026-09"
---

[Watch the YouTube playlist](https://www.youtube.com/playlist?list=PLUr_lWGUlEg0)

<div class="project-pair">
  {% include figure.liquid path=page.img class="project-hero" loading="eager" alt="Two rotary inverted pendulum setups used for hardware experiments" %}
  <div>
    <h2>Upright, but still drifting</h2>
    <p>The rod can look perfectly balanced while the motor arm drifts toward its mechanical limit. I built a LabVIEW controller that balances the rod, recenters the arm, and starts another swing-up after a fall.</p>
    <p>Across five trials, the rod settled in <strong>0.288 s</strong> on average. The arm took <strong>0.433 s</strong>.</p>
  </div>
</div>

## What the two encoders saw

In this trial, the controller switched to Balance about two seconds into the run. The rod had nearly settled while the arm was still returning from a swing of roughly 60°.

<div class="row">
  <div class="col-md-6">
    {% include figure.liquid path="assets/img/projects/pendulum-rod-angle.png" class="img-fluid bg-white" avoid_scaling=true zoomable=true alt="Rod angle over 12 seconds, settling near zero after the vertical dashed line at about two seconds" caption="Rod angle relative to upright. The dashed vertical line marks the start of Balance." %}
  </div>
  <div class="col-md-6">
    {% include figure.liquid path="assets/img/projects/pendulum-arm-angle.png" class="img-fluid bg-white" avoid_scaling=true zoomable=true alt="Arm angle in the same trial, dipping to about minus 60 degrees before returning toward zero" caption="Arm angle relative to center. Small corrections continue after the rod settles." %}
  </div>
</div>

## Switching between swing-up and balance

The controller tracks two angles. The **arm angle** measures how far the motor has turned from center. The **rod angle** measures how far the pendulum has tilted from upright.

During swing-up, the motor reverses direction as the arm crosses ±10°. When the rod comes within 30° of vertical, the controller switches to Balance. A separate 40° threshold for leaving Balance gives the controller room to correct a disturbance.

<figure>
  <a href="{{ '/assets/img/projects/pendulum-state-machine.svg' | relative_url }}" target="_blank" rel="noopener">
    <img class="img-fluid rounded" src="{{ '/assets/img/projects/pendulum-state-machine.svg' | relative_url }}" width="960" height="676"
      alt="LabVIEW state machine. Stop branches to Prepare or Swing Up. Swing Up leads to Balance, then Protection returns the arm to Stop. Open the full-size diagram.">
  </a>
  <figcaption class="caption">The controller uses the previous state to decide which action follows the three-second pause in Stop.</figcaption>
</figure>

## Recovering from a fall

When the rod tilts more than 40° from upright, **Protection** uses proportional–derivative (PD) control to bring the arm back toward center. I limited the motor duty cycle to ±30% to reduce the risk of overshooting toward the opposite stop.

Once the arm is within 30° of center, the motor pauses. **Prepare** then uses proportional control to bring the arm within 1.5° of center. A second pause lets the pendulum settle before the next swing-up.

<details class="project-details">
  <summary>LabVIEW block diagrams for Swing Up and Balance</summary>
  {% include figure.liquid path="assets/img/projects/pendulum-swing-up.png" class="img-fluid bg-white mt-3" avoid_scaling=true zoomable=true alt="LabVIEW logic for motor reversal at the arm angle limits and the handoff to Balance" caption="Swing Up uses the arm encoder to set motor direction and the rod encoder to trigger Balance." %}
  {% include figure.liquid path="assets/img/projects/pendulum-balance.png" class="img-fluid bg-white" avoid_scaling=true zoomable=true alt="LabVIEW Balance block with two encoder inputs, PID calculations and a 40-degree protection threshold" caption="Balance combines feedback from both encoders to adjust the motor command and checks the rod angle on each iteration." %}
</details>

## Transferring a learned policy to hardware

In a second course, I trained a deep Q-network (DQN) policy in MuJoCo and deployed it on a physical pendulum. The same policy performed differently across sessions. Its sensitivity to the communication setup and the tilt of the platform raised a question for me. Which variations should I introduce in simulation to make the policy more reliable on hardware?
