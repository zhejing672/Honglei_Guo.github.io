---
layout: default
permalink: /cv/
title: CV
nav: true
nav_order: 5
description: Honglei Guo’s education and research experience.
---

<link rel="stylesheet" href="{{ '/assets/styles/academic.css' | relative_url | bust_file_cache }}">
<article class="academic resume">
  {% assign cv = site.data.cv.cv %}
  {% assign socials = site.data.socials %}
  <header class="resume-header">
    <h1 class="page-title">Curriculum vitae</h1>
    <p class="resume-name">{{ cv.name | escape }}</p>
    <p class="resume-role">{{ cv.label | escape }} · {{ cv.location | escape }}</p>
    <p class="resume-contact">
      <a href="mailto:{{ socials.email | escape }}">{{ socials.email | escape }}</a>
      <span aria-hidden="true"> · </span>
      <a href="https://scholar.google.com/citations?user={{ socials.scholar_userid | url_encode }}">Google Scholar</a>
    </p>
    <p class="resume-summary">{{ cv.summary | escape }}</p>
  </header>
  {% for section in cv.sections %}
    <section class="resume-section" aria-labelledby="{{ section[0] | slugify }}">
      <h2 id="{{ section[0] | slugify }}">{{ section[0] | escape }}</h2>
      <ol class="resume-list">
        {% for entry in section[1] %}
          {% assign institution = cv.institutions[entry.institution] %}
          <li class="resume-entry">
            <img class="resume-logo" src="{{ institution.logo | prepend: '/assets/img/affiliations/' | relative_url }}" alt="" width="48" height="48">
            <div class="resume-body">
              <h3>
                {% if institution.url %}
                  <a href="{{ institution.url | escape }}">{{ institution.name | escape }}</a>
                {% else %}
                  {{ institution.name | escape }}
                {% endif %}
              </h3>
              <p class="resume-position">{{ entry.position | escape }}</p>
              <p class="resume-location">{{ institution.location | escape }}</p>
              {% for highlight in entry.highlights %}
                <p class="resume-detail">{{ highlight | escape }}</p>
              {% endfor %}
            </div>
            <span class="resume-date">{{ entry.date | escape }}</span>
          </li>
        {% endfor %}
      </ol>
    </section>
  {% endfor %}
  <p class="resume-publications"><a href="{{ '/publications/' | relative_url }}">View all publications</a></p>
</article>
