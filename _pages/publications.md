---
layout: page
permalink: /publications/
title: Publications
description: In reverse chronological order. Original Korean titles are shown below each entry.
nav: true
nav_order: 2
---

<!-- _pages/publications.md : edit _bibliography/papers.bib, not this page -->

{% include bib_search.liquid %}

<div class="publications">

<h2 class="bibliography">Journal Articles</h2>
{% bibliography --query @article %}

<h2 class="bibliography">Conference Presentations</h2>
{% bibliography --query @inproceedings %}

<h2 class="bibliography">Books &amp; Educational Materials</h2>
{% bibliography --query @book %}

</div>
