---
layout: page
title: Projects
permalink: /projects/
description: Selected projects in robotics, machine learning, embedded systems, and web development.
nav: true
nav_order: 3
---

{% assign sorted_projects = site.projects | sort: "period" | reverse %}

<div class="projects">
  {% for project in sorted_projects %}
    {% assign project_details = project.description | split: " · " %}
    <a class="project-entry{% if project.featured %} project-featured{% endif %}" href="{{ project.url | relative_url }}">
      {% if project.featured %}
        {% include figure.liquid path=project.img class="project-cover" alt="" loading="eager" sizes="(max-width: 600px) 100vw, 320px" %}
      {% else %}
        {% include figure.liquid path=project.img class="project-cover" alt="" loading="lazy" sizes="(max-width: 600px) 100vw, 200px" %}
      {% endif %}
      <div>
        {% if project_details.size > 1 %}<span class="project-term">{{ project_details.first | escape }}</span>{% endif %}
        <h2>{{ project.title | escape }}</h2>
        <p>{{ project_details.last | escape }}</p>
        {% if project.featured %}<span class="project-link">View project <span aria-hidden="true">→</span></span>{% endif %}
      </div>
    </a>
  {% endfor %}
</div>
