---
layout: portfolio
title: Writing
description: "Practical guides on publishing, working with content editors and sharing your…"
permalink: /writing/
---
<div class="page">
<small>Writing</small>
<h1>Notes for <em>developers.</em>
</h1>
<p>Practical guides on publishing, working with content editors and sharing your work.</p>

{% for post in site.posts %}
{% assign year = post.date | date: "%Y" %}
{% if year != previous_year %}
<h2 id="{{ year }}">{{ year }}</h2>
{% endif %}
<article>
<h3>
<a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
</h3>
<p>{{ post.excerpt | strip_html | truncatewords: 26 | escape }}</p>
</article>
{% assign previous_year = year %}
{% endfor %}
</div>
