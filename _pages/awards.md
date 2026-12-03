---
layout: page
title: Awards
permalink: /awards/
nav: true
nav_order: 6
---

<div class="cv">
{% assign entry = site.data.cv | where: 'title', 'Awards' | first %}
{% include cv/time_table.liquid %}
</div>
