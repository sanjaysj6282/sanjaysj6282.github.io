---
layout: page
title: Teaching & Service
permalink: /teaching-service/
nav: true
nav_order: 5
---

<div class="cv">
{% assign entry = site.data.cv | where: 'title', 'Teaching & Service' | first %}
{% include cv/time_table.liquid %}
</div>
