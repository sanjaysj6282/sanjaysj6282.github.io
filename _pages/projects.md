---
layout: page
title: Projects
permalink: /projects/
description: Selected research and software projects.
nav: true
nav_order: 3
---

<div class="projects">
  <div class="row row-cols-1 row-cols-md-3">
    {% assign sorted = site.projects | sort: 'importance' %}
    {% for project in sorted %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
