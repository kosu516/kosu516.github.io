---
layout: page
title: Monopoly Game Website
description: Summer 2026 · I automated scoring and backups for a multiplayer game at NTU’s electrical engineering camp.
img: assets/img/projects/camp-monopoly-thumbnail.png
detail_image: assets/img/projects/camp-monopoly.jpg
period: "2026-07"
---

At the 2026 NTU EE camp, high school students traded resources and developed properties in a multiplayer Monopoly game. I updated the React interface and Express backend to support the new rules and give staff a way to check the final scores.

{% include figure.liquid path=page.detail_image class="project-hero" loading="eager" alt="Illustrated banner for the 2026 NTU Electrical Engineering camp" %}

## Calculating each team’s assets

A team’s cash balance tells only part of the story. I implemented the end-of-game calculation that combines cash, resources at their final prices, and property values including upgrades. Staff can review the breakdown for each team.

## Keeping a record of play

After an earlier camp lost game data, I added automated backups to Google Sheets. Each snapshot records team balances, property ownership, resources, and the active event.

In the demo, use the **Demo** menu to switch between a team member and an accountant. The demo uses sample data stored in your browser.

[Try the demo](https://kosu516.github.io/camp_monopoly/#/notifications) · [GitHub repository](https://github.com/kosu516/camp_monopoly)
