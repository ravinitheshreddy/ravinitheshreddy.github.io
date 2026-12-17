---
layout: page
permalink: /media/
title: writing & media
description: Public-facing writing, conversations, and coverage of my work.
nav: true
nav_order: 5
tabs: true
---

{% tabs media %}

{% tab media Writing & Conversations %}

Articles I have authored and public conversations I have contributed to, including podcasts and interviews.

<div class="projects">
  <div class="row row-cols-1 row-cols-md-2">
    {% assign entries = site.media | where: "category", "contributions" | where_exp: "item", "item.visible != false" | sort: "media_date", "first" | reverse %}
    {% for entry in entries %}
      {% include media_card.liquid entry=entry %}
    {% else %}
      <div class="col"><p>No entries yet.</p></div>
    {% endfor %}
  </div>
</div>

{% endtab %}

{% tab media Media Coverage %}

News, research spotlights, and other media features about my research and professional activities.

<div class="projects">
  <div class="row row-cols-1 row-cols-md-2">
    {% assign entries = site.media | where: "category", "coverage" | where_exp: "item", "item.visible != false" | sort: "media_date", "first" | reverse %}
    {% for entry in entries %}
      {% include media_card.liquid entry=entry %}
    {% else %}
      <div class="col"><p>No entries yet.</p></div>
    {% endfor %}
  </div>
</div>

{% endtab %}

{% endtabs %}
