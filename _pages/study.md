---
layout: page
permalink: /study/
title: Study
description: Observations, data analysis and study notes — astronomy, geology, data
nav: true
nav_order: 4
---

## Observations & Data Analysis

| Period            | Project                                                 | Data / Site                 |
| ----------------- | ------------------------------------------------------- | --------------------------- |
| 2025.9 – 2025.12  | Cepheid variable star SU Cassiopeiae — observing & photometry | PNUO 0.5 m, on-site, 21 nights |
| 2025.6 – 2025.10  | Open clusters — observing & photometry                  | PNUO 0.5 m, on-site, 1 night |
| 2025.4 – 2025.6   | Text mining — systematic review                         | Web of Science database     |
| 2025.3 – 2025.6   | Random-forest galaxy classification                     | SDSS DR7, GALEX, etc.       |
| 2024.9 – 2024.12  | SN Ia 2024sht — observing & photometry                  | PNUO 0.5 m, on-site, 30 nights |
| 2024.3 – 2024.6   | Galaxy classification                                   | SDSS DR7                    |

## Posts

<!-- To add a post: create _posts/YYYY-MM-DD-title.md with "categories: study" in the header. -->

{% assign items = site.posts | where_exp: "post", "post.categories contains 'study'" %}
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
