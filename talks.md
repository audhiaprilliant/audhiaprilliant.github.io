---
layout: default
title: Talks & Teaching
permalink: /talks/
lead: "$ history | grep -E 'talk|workshop|teach'"
---
I like explaining data and code to people who are just starting. Here are the workshops, talks and sessions I gave or helped with, plus the slides and modules I made. Feel free to use them for your own learning.

{% assign sections = "mentor:Mentoring,workshop:Workshops,talk:Talks,facilitator:Facilitating & moderating,moderator:,doc:Handouts & write-ups" | split: "," %}
{% for s in sections %}
{% assign parts = s | split: ":" %}
{% assign kind = parts[0] %}
{% assign heading = parts[1] %}
{% if kind == "facilitator" %}
  {% assign moderators = site.data.talks | where: "kind", "moderator" %}
  {% assign items = site.data.talks | where: "kind", "facilitator" | concat: moderators %}
{% elsif kind == "moderator" %}
  {% continue %}
{% else %}
  {% assign items = site.data.talks | where: "kind", kind %}
{% endif %}
{% if items.size > 0 %}
<h2>{{ heading }}</h2>
{% for t in items %}
<div class="talk">
  <div class="talk-head"><span class="kind-badge">{{ t.kind }}</span>{{ t.title }}</div>
  <div class="talk-meta">{% if t.when %}{{ t.when }}{% else %}{{ t.date | date: "%Y-%m-%d" }}{% endif %} · {{ t.event }}{% if t.audience %} · {{ t.audience }}{% endif %}</div>
  <div class="talk-links">
    {%- if t.slides %}<a href="{{ t.slides | relative_url }}" target="_blank" rel="noopener noreferrer">[slides.pdf]</a>{% endif -%}
    {%- if t.video %}<a href="{{ t.video }}" target="_blank" rel="noopener noreferrer">[video]</a>{% endif -%}
    {%- if t.post %}{% assign p = site.posts | where_exp: "x", "x.path contains t.post" | first %}{% if p %}<a href="{{ p.url | relative_url }}">[write-up]</a>{% endif %}{% endif -%}
  </div>
</div>
{% endfor %}
{% endif %}
{% endfor %}

---

Want me to give a session for your team, class or community? Send me a message on [LinkedIn](https://id.linkedin.com/in/audhiaprilliant){:target="_blank" rel="noopener noreferrer"}.
