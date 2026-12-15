---
layout: default
title: News
permalink: /news/
nav: true
nav_order: 3
description: Recent papers and conference news from Honglei Guo.
---

<link rel="stylesheet" href="{{ '/assets/styles/academic.css' | relative_url | bust_file_cache }}">
<article class="academic archive">
  <h1 class="page-title">News</h1>
  <ol class="updates">
    {% assign updates = site.news | sort: 'date' | reverse %}
    {% for item in updates %}
      <li>
        <time datetime="{{ item.date | date: '%Y-%m-%d' }}">{{ item.date | date: '%b %Y' }}</time>
        <div>{{ item.content | markdownify }}</div>
      </li>
    {% endfor %}
  </ol>
</article>
