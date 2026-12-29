---
layout: page
title: Monopoly Game Website
description: Summer 2026 · I built card previews, rewrote event rules, and made final scoring repeatable for NTU EE Camp’s multiplayer game.
img: assets/img/projects/camp-monopoly-thumbnail.png
detail_image: assets/img/projects/camp-monopoly.jpg
period: "2026-07"
---

[Try the demo](https://kosu516.github.io/camp_monopoly/#/notifications) · [Camp code](https://github.com/liftleaf1105/camp_monopoly) · [Demo code](https://github.com/kosu516/camp_monopoly/tree/main/frontend/src/demo)

What happens when a team plays a card that makes someone else pay for their next move? The answer depends on who owns the property, which team has the most assets, and how ties are handled.

For NTU’s 2026 Electrical Engineering Camp, I extended a multiplayer game built by earlier camp teams. I worked on the React screens staff used to run the game and the Express and MongoDB code that applied the rules.

{% include figure.liquid path=page.detail_image class="project-hero" loading="eager" alt="Illustrated banquet scene from the 2026 NTU Electrical Engineering camp website" %}

## Previewing a card before playing it

I built the staff interface and backend for **six cards**. Staff can preview the balances or property levels that would change before confirming a play. The server runs the same rules again on confirmation, then sends notices to the affected teams.

One card, _阿姨我不想努力了_, makes the richest eligible team cover a property expense. I wrote [three payment rules](https://github.com/liftleaf1105/camp_monopoly/blob/d99da829746be57aa94d975b0a1818c08556f3af/backend/src/api.js#L294-L330) for it.

| Who owns the property?    | What the card covers                                          |
| ------------------------- | ------------------------------------------------------------- |
| No one                    | The purchase price                                            |
| The team playing the card | The next upgrade, unless the building is already at its limit |
| Another team              | Rent paid to the owner                                        |

For this card, the server ranks the other teams by cash plus the current value of their resources. If several teams tie for first, they split the bill.

## Running a live game

I adapted the event controls for **eight camp events**. Each event sets new resource prices. Some also change every team’s holdings. A pirate raid, for example, takes 30% of each team’s cash.

I fixed how the server reads transfer amounts and added rent receipts for property owners. I also changed the [notification queue](https://github.com/liftleaf1105/camp_monopoly/commit/7c3fa4f3ee542da2f535ce87ed9b8a135a660a91) so a full-screen announcement interrupts an ordinary notice and puts it back in the queue. Players still see their rent payment after the event announcement closes.

<details class="project-details">
  <summary>Staff controls and mobile layout</summary>
  <ul>
    <li>I added controls for staff to grant or deduct resources and a separate admin screen for the game bonus multiplier.</li>
    <li>I added ownership checks so staff could catch attempts to buy an already-owned property, upgrade another team’s building, or sell it.</li>
    <li>I made the bottom navigation scroll horizontally on phones and adjusted the team and accounting tables for small screens.</li>
  </ul>
</details>

## Counting each change once

**Bankruptcy.** I [added a counter](https://github.com/liftleaf1105/camp_monopoly/commit/7007632f477958eeb8f93410126cb1e860185cc1) that records each time a team crosses from a nonnegative balance into debt. If a team goes from 100 to −50 and then to −200, the results show one bankruptcy.

**Final scoring.** I replaced the old bank and deposit workflow with an itemized results screen. The score combines cash, resources at closing prices, and half the cost of properties and upgrades. I [removed a cash update](https://github.com/liftleaf1105/camp_monopoly/commit/d99da829746be57aa94d975b0a1818c08556f3af) that would have credited property value again on every run. Staff can reopen the latest results or recalculate without changing anyone’s holdings.

## Try the scoring example

I later adapted the camp interface into a browser-only demo with sample teams. Team 1 starts with 450 more cash than Team 2, but Team 2 owns Tokyo Tower. Is that enough to put Team 2 ahead?

<details class="project-details">
  <summary>Reveal the scores for both teams</summary>
  <table class="table project-results">
    <caption>Starting balances from the portfolio demo. These are sample teams.</caption>
    <thead>
      <tr><th scope="col">Assets</th><th scope="col">Team 1</th><th scope="col">Team 2</th></tr>
    </thead>
    <tbody>
      <tr><th scope="row">Cash</th><td>18,000</td><td>17,550</td></tr>
      <tr><th scope="row">Resources</th><td>3,400</td><td>2,600</td></tr>
      <tr><th scope="row">Property</th><td>0</td><td>1,600</td></tr>
    </tbody>
    <tfoot>
      <tr><th scope="row">Total</th><td>21,400</td><td>21,750</td></tr>
    </tfoot>
  </table>
  <p>Team 2 pulls ahead by <strong>350</strong>. Without the property, it would trail by 1,250.</p>
</details>

In the [demo](https://kosu516.github.io/camp_monopoly/#/notifications), choose **Demo → Accountant → Final Accounting** and confirm to see all ten teams. The demo also lets you switch roles and inspect recent transactions. The card and event controls are only in the camp version.

## Google Sheets backup prototype

On a [separate branch](https://github.com/liftleaf1105/camp_monopoly/tree/backup/backend/src/backup), I built an optional sync that groups rapid updates into a single Google Sheets snapshot of balances, resources, property ownership, and the active event. This prototype remained outside the camp’s main branch.
