---
layout: default
title: Now
permalink: /now/
updated: 2026-12-01
lead: "$ tail -f ~/life.log"
---
<p class="muted small">last updated: {{ page.updated | date: "%Y-%m-%d" }} · this is a <a href="https://nownownow.com/about" target="_blank" rel="noopener noreferrer">/now page</a></p>

## Working on
- **Supply-chain traceability.** I connect stock movement data into a graph to trace palm-oil products from the mill to the refinery to the buyer.
- **An offline AI agent.** It uses local LLMs to find out why a traceability chain is broken, so the data stays private.
- **Data quality checks,** including an AI scan for strange data and reports that compare two databases.
- **CI/CD migration.** Moving our pipelines from Azure DevOps to GitHub Enterprise.

## Learning
- **Rust.** Slowly.
- **Hadoop,** HDFS and YARN.
- **Recommender systems** and **credit scoring** models.
- **Graph tools** for very long traces (200+ levels), like GraphBLAS and Kùzu.

## Reading
{% assign current = site.data.books | where: "current", true %}
{% if current.size > 0 %}
{% for b in current %}- [{{ b.title }}]({{ b.url }}){:target="_blank" rel="noopener noreferrer"} by {{ b.author }}
{% endfor %}
{% else %}
- No book right now. You can check my [reading list]({{ '/books/' | relative_url }}).
{% endif %}

---

Want to know what tools I use? See [/uses]({{ '/uses/' | relative_url }}).
