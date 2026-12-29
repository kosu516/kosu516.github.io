---
layout: default
permalink: /cv/
title: Curriculum Vitae
nav: true
nav_order: 5
cv_pdf: /assets/pdf/si-xian-hsu-cv.pdf
description: Si-Xian Hsu’s education, research experience, projects, and technical skills.
---

<link rel="stylesheet" href="{{ '/assets/css/al-folio-cv.css' | relative_url | bust_file_cache }}">

{% assign cv = site.data.cv.cv %}
{% assign empty_entries = '' | split: ',' %}

<div class="post">
  <header class="post-header">
    <h1 class="post-title">
      {{ page.title }}
      <a class="float-right" href="{{ page.cv_pdf | relative_url }}" target="_blank" rel="noopener noreferrer" aria-label="Open CV (PDF)">
        <i class="fa-solid fa-file-pdf" aria-hidden="true"></i>
      </a>
    </h1>
    <p class="post-description"><a href="{{ page.cv_pdf | relative_url }}" download>Download CV (PDF)</a></p>
  </header>

  <div class="cv-with-sidebar">
    <nav class="cv-section-nav" aria-label="CV sections">
      <ul>
        <li><a href="#cv-overview">Contact Information</a></li>
        {% for section in cv.sections %}
          {% assign title = section[0] %}
          <li><a href="#{{ title | slugify }}">{% if title == 'Experience' %}Research Experience{% else %}{{ title }}{% endif %}</a></li>
        {% endfor %}
      </ul>
    </nav>

    <article class="cv cv-section-content">
      <section id="cv-overview" class="card mt-3 p-3">
        <h2 class="card-title font-weight-medium">Contact Information</h2>
        <table class="table table-cv table-sm table-borderless mb-0">
          <tbody>
            <tr>
              <th scope="row" class="p-1 pr-2">Name</th>
              <td class="p-1 pl-2">{{ cv.name | escape }}</td>
            </tr>
            <tr>
              <th scope="row" class="p-1 pr-2">Website</th>
              <td class="p-1 pl-2"><a href="{{ '/' | relative_url }}">{{ site.url | remove: 'https://' }}</a></td>
            </tr>
            <tr>
              <th scope="row" class="p-1 pr-2">Email</th>
              <td class="p-1 pl-2"><a href="mailto:{{ cv.email }}">{{ cv.email }}</a></td>
            </tr>
            <tr>
              <th scope="row" class="p-1 pr-2">GitHub</th>
              <td class="p-1 pl-2"><a href="https://github.com/{{ site.data.socials.github_username }}">{{ site.data.socials.github_username }}</a></td>
            </tr>
          </tbody>
        </table>
      </section>

      {% for section in cv.sections %}
        {% assign title = section[0] %}
        {% assign entries = section[1] %}
        {% if title == 'Education' or title == 'Experience' %}
          {% assign entries = entries | al_cv_sort_by_date %}
        {% elsif title == 'Outreach and Leadership' %}
          {% assign entries = entries | group_by: 'company' %}
        {% endif %}
        <section id="{{ title | slugify }}" class="card mt-3 p-3">
          <h2 class="card-title font-weight-medium">{% if title == 'Experience' %}Research Experience{% else %}{{ title }}{% endif %}</h2>
          <ul class="card-text font-weight-light list-group list-group-flush">
            {% for entry_group in entries %}
              {% if title == 'Outreach and Leadership' %}
                {% assign group_entries = entry_group.items %}
                {% assign entry = group_entries.first %}
              {% else %}
                {% assign entry = entry_group %}
                {% assign group_entries = empty_entries | push: entry %}
              {% endif %}

              {% if entry.start_date or entry.date %}
                {% assign organization = entry.company | default: entry.institution %}
                <li class="list-group-item cv-dated-entry">
                  {% for dated_entry in group_entries %}
                    {% assign start = dated_entry.start_date | default: dated_entry.date %}
                    {% assign entry_title = dated_entry.position | default: dated_entry.degree | default: dated_entry.name %}
                    <span class="badge font-weight-bold text-uppercase cv-date">
                      <time datetime="{{ start }}">{{ start | append: '-01' | date: '%b %Y' }}</time>
                      {% if dated_entry.end_date == 'present' %}
                        – Present
                      {% elsif dated_entry.end_date %}
                        – <time datetime="{{ dated_entry.end_date }}">{{ dated_entry.end_date | append: '-01' | date: '%b %Y' }}</time>
                      {% endif %}
                    </span>
                    <h3 class="cv-entry-title">
                      {% if dated_entry.url %}<a href="{{ dated_entry.url }}">{{ entry_title | escape }}</a>{% else %}{{ entry_title | escape }}{% endif %}
                    </h3>
                  {% endfor %}
                  <div class="cv-entry-details">
                    {% if organization %}
                      <p>{{ organization | escape }}{% if entry.location %}, {{ entry.location | escape }}{% endif %}</p>
                    {% endif %}
                    {% if entry.area %}
                      <p><em>{{ entry.area | escape }}</em></p>
                    {% endif %}
                    {% if entry.summary %}
                      <p><em>{{ entry.summary | escape }}</em></p>
                    {% endif %}
                    {% assign highlights = group_entries | map: 'highlights' | compact %}
                    {% if highlights.size > 0 %}
                      <ul>
                        {% for entry_highlights in highlights %}
                          {% for item in entry_highlights %}
                            <li>{{ item | markdownify | remove_first: '<p>' | remove: '</p>' }}</li>
                          {% endfor %}
                        {% endfor %}
                      </ul>
                    {% endif %}
                  </div>
                </li>
              {% else %}
                <li class="list-group-item">
                  {% if title == 'Projects' %}
                    {% assign project = site.projects | where: 'title', entry.name | first %}
                    {% unless project %}
                      {% assign project_slug = entry.name | split: ' — ' | first | slugify %}
                      {% assign project = site.projects | where: 'slug', project_slug | first %}
                    {% endunless %}
                    <h3 class="cv-entry-title">
                      {% if project %}
                        <a href="{{ project.url | relative_url }}">{{ entry.name | escape }}</a>
                      {% else %}
                        {{ entry.name | escape }}
                      {% endif %}
                    </h3>
                    <em>{{ entry.area | escape }}</em> · {{ entry.links | markdownify | strip | remove: '<p>' | remove: '</p>' }}
                    <ul>
                      {% for item in entry.highlights %}
                        <li>{{ item | escape }}</li>
                      {% endfor %}
                    </ul>
                  {% elsif entry.bullet %}
                    {{ entry.bullet | markdownify | remove_first: '<p>' | remove: '</p>' }}
                  {% elsif entry.label %}
                    <strong>{{ entry.label | escape }}</strong> · {{ entry.details | escape }}
                  {% endif %}
                </li>
              {% endif %}
            {% endfor %}
          </ul>
        </section>
      {% endfor %}
    </article>

  </div>
</div>
