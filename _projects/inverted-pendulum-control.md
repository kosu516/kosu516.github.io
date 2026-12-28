---
layout: page
title: Inverted Pendulum Control
description: Fall 2026 · I tested PID control and a reinforcement learning policy on a physical pendulum.
img: assets/img/projects/inverted-pendulum.jpg
period: "2026-09"
---

What happens after the pendulum falls? In two NTU courses, I tackled the same control problem twice, first by designing a controller in LabVIEW and then by training a deep Q-network (DQN) in simulation.

{% include figure.liquid path=page.img class="project-hero" loading="eager" alt="Two physical inverted-pendulum setups" %}

## Bringing the arm back to center

My LabVIEW state machine switches from swing-up to PID control as the pendulum approaches vertical. During balancing, I noticed that the rotating arm could drift away from its starting position. That left the arm poorly positioned for the next attempt.

I refined the switching conditions and added a proportional–derivative (PD) controller to bring the arm back to center before restarting swing-up. The system could then recover from a disturbance without a manual reset.

## Transferring a learned policy to hardware

I trained the DQN policy in MuJoCo and deployed it on the physical pendulum. The same policy performed differently across sessions. It was sensitive to the communication setup and even the tilt of the platform. How could I account for those variations during training?

[Watch the YouTube playlist](https://www.youtube.com/playlist?list=PLUr_lWGUlEg0)
