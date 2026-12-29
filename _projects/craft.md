---
layout: page
title: CRAFT for Robot Manipulation
description: Fall 2026 · CRAFT generates action chunks in the critic’s latent space. Across 16 OGBench datasets, it achieved 54.0% mean success compared with 33.9% for the published CRL + AC baseline.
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

Longer action chunks give a robot more clues about where a sequence of commands will lead. Yet in [Korniak et al.’s Cube Single Noisy experiment](https://arxiv.org/html/2608.30640v1#S5.F3), success fell from about **72% with 5 actions to nearly zero with 30**, even though the robot replanned after every action. The critic got better at identifying the goal, but the actor struggled to turn that knowledge into a move.

We trained a simulated robot on recorded trajectories using contrastive reinforcement learning (CRL). The **critic** learns to match action chunks to goals reached later in a recording. We asked whether the **actor** could use that same representation to generate a chunk.

The direct actor predicts the commands themselves. In CRAFT, the actor chooses a point in the critic’s latent space. A shared decoder turns that point into a sequence of commands. During training, we encode those commands again so the critic scores what the arm would actually do. A prior learned from the recordings keeps the actor close to familiar movements.

<figure>
  <a href="{{ '/assets/img/projects/craft-architecture.png' | relative_url }}" target="_blank" rel="noopener">
    <img class="img-fluid bg-white rounded" src="{{ '/assets/img/projects/craft-architecture.png' | relative_url }}" width="2400" height="1046" loading="lazy"
      alt="The critic and decoder share an encoder on the left. On the right, the actor sends a latent through the same decoder and encoder for scoring. Open the full-size architecture.">
  </a>
  <figcaption class="caption">The decoder learns to reconstruct recorded actions during training and generates new actions when the robot acts.</figcaption>
</figure>

## Where the policy improved

CRAFT outperformed both published baselines on **all 16 OGBench manipulation datasets**. Mean success reached **54.0%**, 20.1 percentage points above CRL with action chunking (CRL + AC). CRAFT also beat our tuned direct-action policy on **15 of 16 datasets**. The one exception was Puzzle 4×4 Play, where direct actions scored 80.0% and CRAFT scored 76.8%.

<table class="table craft-results">
  <caption>
    Mean success across eight environments (Play and Noisy). Best in bold, second best underlined.<br>
    <sup>1</sup> CRL and CRL + AC scores come from <a href="https://arxiv.org/html/2608.30640v1#S5.T1">Korniak et al., Table 1</a>, averaged over the same 16 datasets.
  </caption>
  <thead>
    <tr><th scope="col">Task family</th><th scope="col">CRL<sup>1</sup></th><th scope="col">CRL + AC<sup>1</sup></th><th scope="col">Direct actions</th><th scope="col">CRAFT</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">Cube</th><td>35.5%</td><td>35.5%</td><td><u>43.5%</u></td><td><strong>53.5%</strong></td></tr>
    <tr><th scope="row">Puzzle</th><td>20.5%</td><td>30.8%</td><td><u>45.0%</u></td><td><strong>54.0%</strong></td></tr>
    <tr><th scope="row">Scene</th><td>25.0%</td><td><u>42.0%</u></td><td>28.6%</td><td><strong>55.2%</strong></td></tr>
  </tbody>
  <tfoot>
    <tr><th scope="row">Overall</th><td>26.7%</td><td>33.9%</td><td><u>42.4%</u></td><td><strong>54.0%</strong></td></tr>
  </tfoot>
</table>

We evaluated CRAFT and the direct policy over 250 episodes per dataset using one training seed. The two policies also learned different action priors, so the comparison cannot isolate the effect of the actor’s output space alone.

## What happens with longer chunks?

On eight datasets, we varied how many actions the robot generated and how many it executed before replanning. With a new plan every five actions, CRAFT peaked at **75.8%** for 10-action chunks. It still reached **61.4%** when generating 25 actions at a time.

<table class="table project-results chunk-results">
  <caption>Mean success on eight datasets. For 10 and 25 actions, we report the scores used to select the models. Each bar spans a scale of 0–100%.</caption>
  <thead>
    <tr><th scope="col" rowspan="2">Chunk length</th><th scope="colgroup" colspan="2">Replan every 5 actions</th><th scope="colgroup" colspan="2">Execute the full chunk</th></tr>
    <tr><th scope="col">Direct</th><th scope="col">CRAFT</th><th scope="col">Direct</th><th scope="col">CRAFT</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">5</th><td style="--score: 54.6%">54.6%</td><td style="--score: 73.3%">73.3%</td><td style="--score: 54.6%">54.6%</td><td style="--score: 73.3%">73.3%</td></tr>
    <tr><th scope="row">10</th><td style="--score: 61.1%">61.1%</td><td style="--score: 75.8%">75.8%</td><td style="--score: 56.2%">56.2%</td><td style="--score: 69.5%">69.5%</td></tr>
    <tr><th scope="row">25</th><td style="--score: 48.4%">48.4%</td><td style="--score: 61.4%">61.4%</td><td style="--score: 15.7%">15.7%</td><td style="--score: 31.4%">31.4%</td></tr>
  </tbody>
</table>

Executing all 25 actions before checking the scene made both policies less reliable. CRAFT still solved **twice as many episodes** as the direct policy (31.4% vs. 15.7%).

## Choosing the right button

Was the robot better at pressing a button or at choosing which one to press? On Puzzle 3×3 Play, we gave each policy a subgoal from a puzzle solver: the next button on a shortest path to the solution. The critic still chose among eight candidate moves.

That hint raised the direct policy’s success from **41.6% to 72.8%**. CRAFT already reached **84.8%** on its own and scored **82.8%** with the hint. Without guidance, 82.9% of CRAFT’s presses followed a shortest solution, compared with 68.4% for the direct policy, excluding the first press.

Together, these results suggest that **the latent representation carries information about the next subgoal**. The actor can choose which button to press and leave the details of the arm movement to the decoder.

That local information has limits. In [one 4×6 episode]({{ page.project_page }}#failures), CRAFT matched 22 of 24 buttons, yet the shortest solution grew from 12 presses to 13. Matching more colors can move the robot further from a solution.

[Compare more rollouts]({{ page.project_page }}#compare) · [Full results]({{ page.project_page }}#data)
