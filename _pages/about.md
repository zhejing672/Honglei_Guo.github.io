---
layout: default
title: About
permalink: /
---

<link rel="stylesheet" href="{{ '/assets/styles/academic.css' | relative_url | bust_file_cache }}">
<article class="academic home">
  <section class="intro" aria-labelledby="name">
    <div class="identity">
      <h1 id="name">{{ site.first_name }} {{ site.last_name }}</h1>
      <p class="role">Ph.D. student in Artificial Intelligence</p>
      <p class="affiliations">
        <a href="{{ site.data.cv.cv.institutions.zju.url }}">Zhejiang University</a>
        <span aria-hidden="true">·</span>
        <a href="{{ site.data.cv.cv.institutions.bigai.url }}" title="Beijing Institute for General Artificial Intelligence">BIGAI</a>
      </p>
    </div>
    <img class="portrait" src="{{ '/assets/img/person.png' | relative_url | bust_file_cache }}" width="1448" height="1086" alt="Honglei Guo in Shanghai" fetchpriority="high">
    <div class="bio">
      <p>
        I am a first-year Ph.D. student jointly trained by the
        <a href="{{ site.data.cv.cv.institutions.zju.url }}">College of Artificial Intelligence, Zhejiang University</a>
        and the Beijing Institute for General Artificial Intelligence (<a href="{{ site.data.cv.cv.institutions.bigai.url }}">BIGAI</a>).
      </p>
      <p>
        Prof. <strong>Guochuan Zhang</strong> is my academic advisor, and <strong>Yuhan Zhao</strong> is my mentor in BIGAI’s Social Intelligence Department.
      </p>
      <p>
        I earned my bachelor’s degree from <a href="{{ site.data.cv.cv.institutions.cugb.url }}">China University of Geosciences, Beijing</a>,
        where <strong>Ling Bu</strong> was my advisor.
      </p>
      <p>I’m always happy to discuss research ideas and explore potential collaborations.</p>
    </div>
    <div class="profile-links">
      <a href="mailto:{{ site.data.socials.email }}">
        <svg viewBox="0 0 24 24" aria-hidden="true"><rect x="2.5" y="4.5" width="19" height="15" rx="2"/><path d="m3.5 6 8.5 6.5L20.5 6"/></svg>
        {{ site.data.socials.email }}
      </a>
      <a href="https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid | url_encode }}">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M1 9 12 3l11 6-11 6L1 9Zm5 3v5c3 3 9 3 12 0v-5m4-2v7"/></svg>
        Google Scholar
      </a>
      <a href="{{ '/cv/' | relative_url }}">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8Zm0 0v6h6M8 12h8m-8 4h6"/></svg>
        CV
      </a>
    </div>
  </section>
  <section class="interests" aria-labelledby="research-interests">
    <div class="section-heading">
      <h2 id="research-interests">Research Interests</h2>
    </div>
    <ul class="interest-list">
      <li>
        <h3>Deep Learning</h3>
        <p>Data mining and photovoltaic power forecasting.</p>
      </li>
      <li>
        <h3>Multi-Agent Reinforcement Learning</h3>
        <p>Social intelligence and multi-robot systems.</p>
      </li>
      <li>
        <h3>Game Theory and Algorithms</h3>
        <p>Mixed cooperative-competitive games.</p>
      </li>
    </ul>
  </section>
  <section class="featured" aria-labelledby="selected">
    <div class="section-heading">
      <h2 id="selected">Selected publications</h2>
      <a class="more-link" href="{{ '/publications/' | relative_url }}">All publications
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 12h16m-6-6 6 6-6 6"/></svg>
      </a>
    </div>
    <div class="publications">
      {% capture papers %}{% bibliography --query @*[selected=true] --group_by none --max 3 %}{% endcapture %}
      {{ papers
        | replace: '>Bib</a>', '>BibTeX</a>'
        | replace: '>Abs</a>', '>Abstract</a>'
        | replace: '>HTML</a>', '>Paper</a>'
        | replace: 'http://arxiv.org/', 'https://arxiv.org/'
        | replace: '<a class="bibtex btn', '<a href="#" class="bibtex btn'
        | replace: '<a class="abstract btn', '<a href="#" class="abstract btn'
      }}
    </div>
  </section>
  <section class="recent" aria-labelledby="latest">
    <div class="section-heading">
      <h2 id="latest">Recent news</h2>
      <a class="more-link" href="{{ '/news/' | relative_url }}">All news
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 12h16m-6-6 6 6-6 6"/></svg>
      </a>
    </div>
    <ol class="updates">
      {% assign updates = site.news | sort: 'date' | reverse %}
      {% for item in updates limit: 3 %}
        <li>
          <time datetime="{{ item.date | date: '%Y-%m-%d' }}">{{ item.date | date: '%b %Y' }}</time>
          <div>{{ item.content | markdownify }}</div>
        </li>
      {% endfor %}
    </ol>
  </section>
</article>
