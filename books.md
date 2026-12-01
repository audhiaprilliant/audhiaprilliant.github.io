---
layout: default
title: Reading
permalink: /books/
lead: "$ cat ~/kindle/finished.txt"
---
Since I got my Kindle, which has been a very useful device for me, I have finished many books that I bought but did not read before. I read different types of books, from historical fiction to non-fiction about probability, data, product growth, and politics.

If I have more free time, I would like to write book reviews and summaries. For now, I am just enjoying this page for people who love books. Here are some book recommendations for you.

{% assign groups = "non-fiction,fiction" | split: "," %}
{% for g in groups %}
{% assign list = site.data.books | where: "category", g %}
<h2>{{ g | capitalize }} <span class="muted small">({{ list.size }})</span></h2>
{% for b in list %}
{% capture by %}by {{ b.author }}, {{ b.year }}{% if b.note %} · {{ b.note }}{% endif %}{% endcapture %}
{% include entry.html title=b.title url=b.url meta=by external=true %}
{% endfor %}
{% endfor %}
