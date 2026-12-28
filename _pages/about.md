---
layout: about
title: About
permalink: /

profile:
  align: right
  image: si-xian-hsu.jpg

social: true
---

I’m a third-year undergraduate at [National Taiwan University (NTU)](https://www.ntu.edu.tw/english/), majoring in [Electrical Engineering](https://web.ee.ntu.edu.tw/ntuee/) and pursuing a second major in [Sociology](https://sociology.ntu.edu.tw/en/).

My research interests lie at the intersection of **robot learning, control, and physical interaction**. I’m particularly interested in how physical understanding can inform learning-based methods and help robots behave reliably in uncertain, real-world environments.

I’m currently an undergraduate researcher in Prof. [Cheng-Wei Chen](https://scholar.google.com/citations?user=spTwAGcAAAAJ&hl=zh-TW)’s [NASA Lab](https://cwchenee.wixsite.com/nasa-ntuee), where I’m developing an automated tooth-to-robot registration method for autonomous root canal treatment. My research explores how robotic contact measurements and known tooth geometry can improve registration accuracy near the treatment site.

Beyond engineering, I study sociology out of the curiosity about how people interact in everyday life, wondering how those interactions might change as robots become part of our daily routines.

⮕ Check more! [Research and experience]({{ '/cv/#experience' | relative_url }}) · [Projects]({{ '/projects/' | relative_url }}) · [Presentation & Awards]({{ '/publications/' | relative_url }})

## News

<ul class="home-news">
  {% for update in site.data.news %}
    <li>
      <time datetime="{{ update.date }}">{{ update.date | append: '-01' | date: '%b %Y' }}</time>
      <span>
        {{ update.text | markdownify | remove_first: '<p>' | remove: '</p>' | strip }}
        {% if update.url %}<a href="{{ update.url | relative_url }}">{{ update.link_text }}</a>{% endif %}
      </span>
    </li>
  {% endfor %}
</ul>
