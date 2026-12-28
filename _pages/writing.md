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

<article class="callout" id="newsletter">
<small>LinkedIn newsletter · Weekly</small>
<h2>Build. Learn. Automate.</h2>
<p>Practical AI. Technology. Digital products.</p>
<p>One useful idea, a workflow, or a lesson from technical leadership and the developer community every Wednesday.</p>
<div class="actions"><a class="primary" href="https://www.linkedin.com/newsletters/build-learn-automate-7543016381605343233/">Visit the newsletter on LinkedIn</a></div>
<h3>January 2027 · Scheduled editions</h3>
<dl class="editions">
<dt><time datetime="2027-01-06">6 Jan</time></dt><dd>You don't need to know everything about AI to start using it</dd>
<dt><time datetime="2027-01-13">13 Jan</time></dt><dd>A simple way to turn an idea into a small digital product</dd>
<dt><time datetime="2027-01-20">20 Jan</time></dt><dd>Learning with AI vs depending on AI: where is the line?</dd>
<dt><time datetime="2027-01-27">27 Jan</time></dt><dd>What 10 years in IT taught me about solving problems</dd>
</dl>
<p class="photo-credit">Launch schedule confirmed on 28 December 2026. Read the editions on LinkedIn when they are published.</p>
</article>
<h2>Technical articles</h2>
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
