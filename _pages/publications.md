---
layout: page
permalink: /publications/
title: Publications
description: Accepted and published papers, followed by manuscripts under review.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

<h2>Accepted and Published Papers</h2>

{% bibliography --query @*[accepted=true]* %}

<h2>Manuscripts Under Review</h2>

{% bibliography --group_by none --query @*[accepted=false]* %}

</div>
