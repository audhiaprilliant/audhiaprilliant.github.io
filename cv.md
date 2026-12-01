---
layout: default
title: CV
permalink: /cv/
lead: "$ git log --author=audhi --date=short"
---
I am a data scientist and data engineer with more than 6 years of experience. I build data pipelines, models and reports from real business data. Lately, I work mostly on **supply-chain traceability**, **graph data** and **AI agents that run offline**. I live in Tangerang, Indonesia.

<p class="muted small">Need my CV as a PDF? Send me a message on <a href="https://id.linkedin.com/in/audhiaprilliant" target="_blank" rel="noopener noreferrer">LinkedIn</a>.</p>

## Experience

<div class="gitlog">
{% for job in site.data.experience %}
<div class="commit{% if job.current %} current{% endif %}">
  <div class="commit-head">
    <span class="graph">*</span>
    {% if job.current %}<span class="ref">(HEAD -&gt; now)</span> {% endif %}<strong>{{ job.role }}</strong> <span class="at">@ {{ job.company }}</span>
  </div>
  <div class="commit-meta">{{ job.start }} – {{ job.end }} · {{ job.type }} · {{ job.location }}</div>
  <ul>
  {% for p in job.points %}<li>{{ p }}</li>
  {% endfor %}</ul>
  {% if job.skills %}<div class="commit-skills">{% for s in job.skills %}<span class="chip">{{ s }}</span>{% endfor %}</div>{% endif %}
</div>
{% endfor %}
</div>

## Selected work

- **Traceability graph:** I wrote the logic to trace products backward and forward through tens of millions of stock movements. It handles FIFO balancing, leftover quantities, gain/loss and SAP reversals.
- **Loop detection:** I wrote it in SQL and again in Python (NetworkX), and used each version to check the other.
- **Query speed:** I fixed a slow query that made about 1 trillion comparisons. I used recursive CTEs, partial indexes and keyset pagination, and checked the result with `EXPLAIN (ANALYZE, BUFFERS)`.
- **Data checks:** a report that finds missing, extra, duplicate and orphan records between PostgreSQL and a graph database.
- **Offline AI:** an agent with four layers of memory, a search tool for old reports (dense + sparse vectors), and a Q&A tool for Indonesia's data protection law (UU 27/2022). It gives sources and works without internet.
- **Geodata:** a tool to load forestry GeoJSON into PostGIS, and a way to give each polygon a stable ID using SHA-256.
- **CI/CD migration:** moving 10 production pipelines from Azure DevOps to GitHub Enterprise.

## Skills

```yaml
languages:  [python, sql, pl/pgsql, r, bash, typescript (basic), rust (learning)]
data:       [pandas, polars, numpy, networkx, shapely, jupyter]
databases:  [postgresql, postgis, dgraph, qdrant, bigquery, mysql, sqlite, kuzu]
ml_ai:      [scikit-learn, lightgbm, tensorflow, langgraph, langchain,
             ollama, vllm, sentence-transformers, faiss]
backend:    [fastapi, streamlit, celery, redis, sqlalchemy, alembic, pydantic]
cloud_ops:  [aws (ecs fargate, ecr, s3, ec2, lambda), gcp, docker,
             airflow, github actions, azure devops, uv]
bi_geo:     [power bi, tableau, metabase, qgis]
quality:    [pytest, ruff, explain analyze]
```

## How I work

- I look for the real cause of a bug, not a quick fix.
- I pay attention to small things, like null values, time zones (UTC vs WIB) and queries that return no rows without any error.
- I do a dry run before I write anything to production.
- I report results honestly, even when a model is worse than a simple baseline.
- I write clear docs and handoff notes, and I like explaining technical ideas to non-technical people.

## Education

{% include entry.html title="B.Sc. Statistics, IPB University" url="https://ipb.ac.id" external=true meta="2016 – 2020 · Minor in Data Mining & Actuarial Mathematics · GPA 3.76 / 4.00" %}

## Certifications

{% capture cipm %}{% post_url 2022-07-01-cipm-iapp %}{% endcapture %}
{% include entry.html title="Certified Information Privacy Manager (CIPM), IAPP" url=cipm meta="Issued Jul 2022 · valid until Jul 2026" %}

## Awards

{% capture nds %}{% post_url 2019-12-17-national-data-summit %}{% endcapture %}
{% capture gem %}{% post_url 2019-10-31-ipb-university-in-gemastik-12 %}{% endcapture %}
{% capture its %}{% post_url 2019-04-14-data-analysis-competition-its %}{% endcapture %}
{% include entry.html title="1st place, Data Mining, National Data Summit" url=nds meta="Telkom University · Nov 2019" %}
{% include entry.html title="4th place, Data Mining, GEMASTIK XII" url=gem meta="Telkom University · Oct 2019" %}
{% include entry.html title="2nd place, Data Analysis Competition" url=its meta="ITS · Apr 2019" %}
<div class="entry"><span class="entry-title">2nd place, Hi-Great Essay Competition</span> <span class="entry-meta">Brawijaya University · Apr 2019</span></div>
<div class="entry"><span class="entry-title">2nd place, Business Plan, Gemnas UPKK</span> <span class="entry-meta">Padang National University · Oct 2018</span></div>

## Languages

Indonesian (native) · English (professional working proficiency)
