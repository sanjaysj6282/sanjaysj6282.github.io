---
layout: page
title: Awards
permalink: /awards/
nav: true
nav_order: 6
---

<div class="cv">
{% assign entry = site.data.cv | where: 'title', 'Awards' | first %}
<div class="card mt-3 p-3">
{% include cv/time_table.liquid %}
</div>
</div>
