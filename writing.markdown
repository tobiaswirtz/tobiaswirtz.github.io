---
layout: page
title: Writing
permalink: /writing/
---

Essays published in other places, plus thoughts on building products, startups, and whatever else is on my mind.

## Published elsewhere

<ul class="post-list">
  <li>
    <span class="post-meta">Feb 11, 2026 · ævum quarterly, Issue 2 · in German</span>
    <h3>
      <a class="post-link" href="https://www.aevumquarterly.de/artikel/die-zweischneidigkeit-des-prometheus/">Die Zweischneidigkeit des Prometheus</a>
    </h3>
    <p>On how Silicon Valley turned toward the Tech Right, and why Europe's tech sector may not follow.</p>
  </li>
</ul>

## Blog

<ul class="post-list">
  {% for post in site.posts %}
  <li>
    <span class="post-meta">{{ post.date | date: "%b %-d, %Y" }}</span>
    <h3>
      <a class="post-link" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
    </h3>
  </li>
  {% endfor %}
</ul>
