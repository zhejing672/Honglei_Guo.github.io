---
layout: default
permalink: /publications/
title: Publications
description: Papers and preprints by Honglei Guo, with abstracts, full texts and BibTeX citations.
nav: true
nav_order: 2
---

<link rel="stylesheet" href="{{ '/assets/styles/academic.css' | relative_url | bust_file_cache }}">
<article class="academic catalog">
  <div class="section-heading">
    <h1 class="page-title">Publications</h1>
    {% if site.bib_search %}
      <div class="paper-search">
        <label for="bibsearch" class="sr-only">Filter papers by title, author, venue or year</label>
        <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="10" cy="10" r="7"/><path d="m15 15 6 6"/></svg>
        {% include bib_search.liquid %}
      </div>
    {% endif %}
  </div>
  <div class="publications">
    {% capture papers %}{% bibliography %}{% endcapture %}
    {{ papers
      | replace: '>Bib</a>', '>BibTeX</a>'
      | replace: '>Abs</a>', '>Abstract</a>'
      | replace: '>HTML</a>', '>Paper</a>'
      | replace: 'http://arxiv.org/', 'https://arxiv.org/'
      | replace: '<a class="bibtex btn', '<a href="#" class="bibtex btn'
      | replace: '<a class="abstract btn', '<a href="#" class="abstract btn'
    }}
  </div>
  <p class="empty-results" role="status">No matching papers. Try another title, author or year.</p>
</article>
