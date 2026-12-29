---
layout: page
title: CRAFT for Robot Manipulation
description: Fall 2026 · Generating robot actions in the critic’s latent space raised mean success from 42.4% to 54.0% on 16 OGBench datasets.
img: assets/img/projects/craft-puzzle.png
period: "2026-12"
featured: true
project_page: https://gaga999.github.io/CRAFT/
poster: /assets/pdf/craft-poster.pdf
code: https://github.com/gaga999/CRAFT
---

[Project page]({{ page.project_page }}) · [Poster (PDF)]({{ page.poster | relative_url }}) · [GitHub]({{ page.code }})

Pressing a button in this puzzle flips its color and the colors of its neighbors. A robot can press each button perfectly and still struggle to solve the puzzle. We wanted to know whether the features a robot learns to evaluate a move could also help it choose one.

<figure class="craft-demo">
  <div aria-hidden="true"><span>Direct actions</span><span>CRAFT</span></div>
  <video controls playsinline preload="none" width="720" height="360" poster="{{ '/assets/img/projects/craft-comparison.jpg' | relative_url }}"
    src="{{ '/assets/video/craft-puzzle.mp4' | relative_url }}" aria-label="Two simulated arms solving the same puzzle" aria-describedby="craft-comparison">
    <a href="{{ '/assets/video/craft-puzzle.mp4' | relative_url }}">Watch the puzzle comparison</a>
  </video>
  <figcaption id="craft-comparison" class="caption">Puzzle 3×3 Play at 3× speed. Both arms start with all blue buttons and aim for a red center column. The direct policy on the left matches 5 of 9 buttons. CRAFT on the right matches all 9.</figcaption>
</figure>

## How CRAFT chooses a move

We used offline, goal-conditioned reinforcement learning to train a simulated robot on recorded trajectories. In contrastive reinforcement learning (CRL), a **critic** learns to score an action chunk, a short sequence of robot commands, by matching it to goals reached later in the recording. Longer chunks give the critic more clues about where the arm is going, but the **actor** that controls the robot must then predict more commands at once.

The direct actor predicts the commands themselves. In CRAFT, the actor instead chooses a point in the critic’s latent space. A shared decoder turns that point into a sequence of commands. During training, we encode those commands again so the critic scores what the arm would actually do. A prior learned from the recordings keeps the actor close to familiar movements.

<figure>
  <a href="{{ '/assets/img/projects/craft-architecture.png' | relative_url }}" target="_blank" rel="noopener">
    <img class="img-fluid bg-white rounded" src="{{ '/assets/img/projects/craft-architecture.png' | relative_url }}" width="2400" height="1046" loading="lazy"
      alt="The critic and decoder share an encoder on the left. On the right, the actor sends a latent through the same decoder and encoder for scoring. Open the full-size architecture.">
  </a>
  <figcaption class="caption">The decoder learns to reconstruct recorded actions during training and generates new actions when the robot acts.</figcaption>
</figure>

## Where the policy improved

We compared eight OGBench manipulation environments, each with a Play and a Noisy dataset. CRAFT had the highest success rate among the four methods on **15 of 16 datasets**. Its largest gain over direct action generation came on Puzzle 3×3 Play.

<table class="table craft-results">
  <caption>Mean success across 16 datasets, with 250 evaluation episodes per dataset.</caption>
  <thead>
    <tr><th scope="col">Task family</th><th scope="col">CRL</th><th scope="col">CRL + AC</th><th scope="col">Direct actions</th><th scope="col">CRAFT</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">Cube</th><td>35.5%</td><td>35.5%</td><td>43.5%</td><td>53.5%</td></tr>
    <tr><th scope="row">Puzzle</th><td>20.5%</td><td>30.8%</td><td>45.0%</td><td>54.0%</td></tr>
    <tr><th scope="row">Scene</th><td>25.0%</td><td>42.0%</td><td>28.6%</td><td>55.2%</td></tr>
  </tbody>
  <tfoot>
    <tr><th scope="row">Overall</th><td>26.7%</td><td>33.9%</td><td>42.4%</td><td>54.0%</td></tr>
  </tfoot>
</table>

We used the published scores for CRL and its action-chunking variant (CRL + AC) from [Korniak et al.](https://arxiv.org/abs/2608.30640).

In a separate test on eight datasets, executing all 25 commands before replanning reduced success for both policies. CRAFT still solved **31.4%** of episodes compared with **15.7%** for direct actions.

## Choosing the right button

On Puzzle 3×3 Play, telling the direct policy which button to press raised its success rate from **41.6% to 72.8%**. CRAFT reached **84.8%** choosing for itself. That suggests much of the improvement came from deciding which button to press.

Longer puzzles exposed a limit. In [one 4×6 episode]({{ page.project_page }}#failures), CRAFT matched 22 of 24 buttons, yet the shortest solution grew from 12 presses to 13. Matching more colors can move the robot further from a solution.

The main comparison used one training seed and simulated robots. We also changed how the prior was trained, so the experiment cannot isolate the effect of the actor’s output space alone.

_Leveraging Critic Representations for Action Chunk Generation in Contrastive Reinforcement Learning_<br>
Jie-Yuan Cheng, **Si-Xian Hsu**, Wen-Ai Ho, Yi-An Wang, and Yu-Hung Cheng, National Taiwan University.

[Compare more rollouts]({{ page.project_page }}#compare) · [Full results]({{ page.project_page }}#data)
