---
layout: default
title: Publications
permalink: /publications/
---

# Publications

## Peer-reviewed articles

<ul class="pub-list">
{% for p in site.data.publications.articles %}
  <li><span class="title">{{ p.title }}</span><span class="detail">{{ p.authors }} ({{ p.year }}). <span class="venue">{{ p.venue }}</span>{% if p.detail %}, {{ p.detail }}{% endif %}.{% if p.note %} {{ p.note }}.{% endif %}<span class="links">{% if p.doi %}<a href="https://doi.org/{{ p.doi }}">DOI</a>{% endif %}{% if p.url %}<a href="{{ p.url }}">PDF</a>{% endif %}</span></span></li>
{% endfor %}
</ul>

{% if site.data.publications.working_papers.size > 0 %}
## Working papers

<ul class="pub-list">
{% for p in site.data.publications.working_papers %}
  <li><span class="title">{{ p.title }}</span><span class="detail">{{ p.authors }}{% if p.year %} ({{ p.year }}){% endif %}.{% if p.status %} {{ p.status }} <span class="venue">{{ p.venue }}</span>.{% endif %}{% if p.note %} {{ p.note }}.{% endif %}<span class="links">{% if p.url %}<a href="{{ p.url }}">PDF</a>{% endif %}</span></span></li>
{% endfor %}
</ul>
{% endif %}

## Policy reports

<ul class="pub-list">
{% for p in site.data.publications.reports %}
  <li><span class="title">{{ p.title }}</span><span class="detail">{{ p.authors }} ({{ p.year }}). {{ p.venue }}.<span class="links">{% if p.url %}<a href="{{ p.url }}">PDF</a>{% endif %}</span></span></li>
{% endfor %}
</ul>

## Conference presentations

<ul class="pub-list">
{% for p in site.data.publications.presentations %}
  <li><span class="title">{{ p.title }}</span><span class="detail">{{ p.venue }}, {{ p.detail }}.{% if p.note %} With {{ p.note | remove: "with " }}.{% endif %}</span></li>
{% endfor %}
</ul>
