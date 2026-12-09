---
layout: page
permalink: /travel/
title: Travel
description: Field trips and travels
nav: true
nav_order: 5
---

<!-- To add a post: create _posts/YYYY-MM-DD-title.md with "categories: travel" in the header. -->

{% assign items = site.posts | where_exp: "post", "post.categories contains 'travel'" %}
{% if items.size == 0 %}
<p>No posts yet.</p>
{% else %}
<ul class="post-list">
{% for post in items %}
  <li>
    <h3><a class="post-title" href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
    {% if post.description %}<p>{{ post.description }}</p>{% endif %}
    <p class="post-meta">{{ post.date | date: "%B %-d, %Y" }}</p>
  </li>
{% endfor %}
</ul>
{% endif %}
