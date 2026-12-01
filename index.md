---
layout: default
permalink: /
---
<img class="avatar" src="{{ site.profile-picture | relative_url }}" alt="Audhi Aprilliant">

<div class="whoami">
<p class="cmd">whoami</p>
</div>

```python
audhi = {
    "role":  "Data Scientist Consultant @ Dattabot",
    "focus": ["supply-chain traceability", "graph data",
              "ETL", "machine learning", "LLM agents"],
    "stack": ["python", "sql", "postgresql", "langgraph", "aws"],
    "based": "Tangerang, Indonesia",
}
```

<p class="stats"><span class="cmd">stats --career</span><br><strong>6+</strong> yrs in data · <strong>15+</strong> clients · <strong>50+</strong> articles · <strong>400k+</strong> reads</p>

Hi! I'm Audhi, and welcome to my blog. I work as a data scientist consultant at Dattabot. Most of my work is about supply-chain traceability, graph data and AI agents that run offline. You can see my [full CV]({{ '/cv/' | relative_url }}). On this blog, I write about topics like data simulation, machine learning, ETL, Bayesian modeling, and large language models. I share ideas on how to turn complex data into useful results and build models to understand real-world problems.

I am also interested in traceability in supply chains and how data can make processes more clear. Sometimes, I share experiments, talk about technical challenges, or write about interesting trends in technology and data.

You can find me on {% for l in site.links %}<a href="{{ l.url }}" target="_blank" rel="noopener noreferrer">{{ l.name }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}. You can also see what I'm doing [now]({{ '/now/' | relative_url }}).

## Published

{% for a in site.data.published limit: 6 %}
{% include entry.html date=a.date tag=a.tag title=a.title url=a.url external=true %}
{% endfor %}
<details>
<summary class="more-link">show {{ site.data.published.size | minus: 6 }} more</summary>
{% for a in site.data.published offset: 6 %}
{% include entry.html date=a.date tag=a.tag title=a.title url=a.url external=true %}
{% endfor %}
</details>

## Latest from the blog

{% for post in site.posts limit: 5 %}{% unless post.private %}
{% include entry.html date=post.date title=post.title url=post.url meta=post.subtitle %}
{% endunless %}{% endfor %}
<a class="more-link" href="{{ '/blog/' | relative_url }}">→ all posts</a>

## Talks & teaching

{% for t in site.data.talks limit: 3 %}
{% capture tmeta %}{% if t.when %}{{ t.when }}{% else %}{{ t.date | date: "%Y-%m-%d" }}{% endif %} · {{ t.event }}{% endcapture %}
{% include entry.html tag=t.kind title=t.title url="/talks/" meta=tmeta %}
{% endfor %}
<a class="more-link" href="{{ '/talks/' | relative_url }}">→ all talks</a>

## What I read recently

{% assign recent = site.data.books | where: "recent", true %}
{% for b in recent %}
{% capture by %}by {{ b.author }}, {{ b.year }}{% endcapture %}
{% include entry.html title=b.title url=b.url meta=by external=true %}
{% endfor %}
<a class="more-link" href="{{ '/books/' | relative_url }}">→ full reading list</a>
