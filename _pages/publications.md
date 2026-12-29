---
layout: page
permalink: /publications/
title: Presentation & Awards
nav: true
nav_order: 2
awards:
  - year: 2026
    name: Best Paper Award
    event: Robot Perception and Learning Final Project Poster Session
    field: 1st among 19 teams
    description: Presented [CRAFT](../projects/craft/), a method that uses a critic’s learned representations to generate sequences of robot actions.
  - year: 2026
    name: Best Maker Award
    event: MakeNTU Makerathon
    field: 1st among 44 teams
    description: Built a [Turkish ice cream vendor robot](../projects/makentu-robotic-arm/) that tracks a reaching hand and pulls the cone away.
  - year: 2025
    name: Gold Award
    event: RCAS Summer Internship Poster Competition
    field: 59 participants
    description: Presented research on enhancing light emission in 2D semiconductors through a poster and a one-minute flash talk.
---

## Conference presentations

<div class="publications conference-presentations">

{% capture presentations %}{% bibliography %}{% endcapture %}
{% assign pose_guided_author_line = '(id="lin2025poseguided"[^>]*>[\s\S]*?<div class="author">[\s\S]*?)(\s*</div>)' %}
{{ presentations | regex_replace: pose_guided_author_line, '\1 (equally contribution)\2' }}

</div>

## Awards

{% assign awards_by_year = page.awards | group_by: "year" | sort: "name" | reverse %}

<div class="publications">
  {% for year in awards_by_year %}
    <h2 class="bibliography">{{ year.name }}</h2>
    <ol class="bibliography">
      {% for award in year.items %}
        <li>
          <div class="title">{{ award.name | escape }}</div>
          <div>{{ award.event | escape }} · {{ award.field | escape }}</div>
          {{ award.description | markdownify }}
        </li>
      {% endfor %}
    </ol>
  {% endfor %}
</div>
