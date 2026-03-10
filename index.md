---
layout: default
title: Home
permalink: /
---

<section class="hero">
  <h1>ISR Laboratory</h1>
  <p class="subtitle">Publications, project pages, and research demos from the ISR Laboratory.</p>
  <p>
    ISR Laboratory shares paper-focused project pages with concise summaries, visuals, resources, and video demonstrations for reproducible research communication.
  </p>
  <p>
    <a class="button button-primary" href="{{ '/papers/' | relative_url }}">Browse All Papers</a>
  </p>
</section>

{% assign featured_papers = site.pages | where: "paper", true | sort: "year" | reverse %}

<section>
  <h2 class="section-heading">Featured Papers</h2>
  {% if featured_papers.size > 0 %}
    <div class="card-grid">
      {% for paper in featured_papers limit: 3 %}
        {% assign teaser_prefix = paper.teaser | slice: 0, 1 %}
        {% if paper.teaser contains '://' %}
          {% assign teaser_url = paper.teaser %}
        {% elsif teaser_prefix == '/' %}
          {% assign teaser_url = paper.teaser | relative_url %}
        {% elsif paper.teaser %}
          {% assign teaser_url = paper.url | append: paper.teaser | relative_url %}
        {% else %}
          {% assign teaser_url = '' %}
        {% endif %}
        <article class="paper-card">
          {% if teaser_url != '' %}
            <a href="{{ paper.url | relative_url }}"><img src="{{ teaser_url }}" alt="Teaser for {{ paper.title }}"></a>
          {% endif %}
          <div class="card-body">
            <p class="card-meta">{% if paper.year %}{{ paper.year }}{% endif %}{% if paper.year and paper.venue %} | {% endif %}{% if paper.venue %}{{ paper.venue }}{% endif %}</p>
            <h3 class="card-title"><a href="{{ paper.url | relative_url }}">{{ paper.title }}</a></h3>
            {% if paper.subtitle %}<p class="card-subtitle">{{ paper.subtitle }}</p>{% endif %}
            {% if paper.summary %}<p class="card-summary">{{ paper.summary }}</p>{% endif %}
          </div>
        </article>
      {% endfor %}
    </div>
  {% else %}
    <p>No papers are listed yet. Add one using the template folder.</p>
  {% endif %}
</section>
