---
layout: page
title: Experience
permalink: /experience/
nav: true
nav_order: 4
---

<div class="cv">
{% assign entry = site.data.cv | where: 'title', 'Experience' | first %}
{% include cv/time_table.liquid %}
</div>
