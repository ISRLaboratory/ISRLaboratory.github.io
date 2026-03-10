---
layout: default
title: Papers
permalink: /papers/
---

# Papers

A complete listing of ISR Laboratory paper and project pages.

{% assign all_papers = site.pages | where: "paper", true | sort: "year" | reverse %}

{% if all_papers.size > 0 %}
<div class="card-grid">
  {% for paper in all_papers %}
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
        <h2 class="card-title"><a href="{{ paper.url | relative_url }}">{{ paper.title }}</a></h2>
        {% if paper.subtitle %}<p class="card-subtitle">{{ paper.subtitle }}</p>{% endif %}
        {% if paper.summary %}<p class="card-summary">{{ paper.summary }}</p>{% endif %}
      </div>
    </article>
  {% endfor %}
</div>
{% else %}
No papers found. Add a page with `paper: true` in front matter.
{% endif %}
