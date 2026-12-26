---
layout: archive
title: "Research group"
permalink: /research-group/
author_profile: true
---

<p align="justify">
I lead the <a href="/seisclim/">SEISCLIM</a> project at GFZ Potsdam, and I advise and mentor students and postdoctoral researchers at GFZ and at partner institutions in France, Chile, Türkiye, and Colombia. My objective is to help them develop solid quantitative skills and scientific independence in an open, collaborative, and supportive environment.
</p>

Open position
======

<p align="justify">
We are looking for a <b>Ph.D. student</b> to work on seismic hazard and climate change at GFZ Potsdam. <b>Application deadline: 31 January 2027.</b> More details on the <a href="/seisclim/">SEISCLIM page</a>.
</p>

<style>
.group-role { margin: 1em 0 0.5em; font-weight: bold; }
.group-cards { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px; margin-bottom: 1em; }
.group-card { padding: 10px 10px 9px; border: 1px solid #ddd; border-radius: 8px; background: #fff; text-align: center; }
.group-card img { display: block; width: 60px; height: 60px; margin: 0 auto 6px; border: 1px solid #ddd; border-radius: 50%; object-fit: cover; }
.group-card span { display: block; line-height: 1.35; }
.group-card__name { font-weight: bold; }
.group-card__years { font-size: 0.8em; color: #666; }
.group-card__topic { margin-top: 4px; font-size: 0.85em; }
.group-card__place { margin-top: 4px; font-size: 0.75em; color: #666; }
.group-former summary { padding: 10px 14px; border: 1px solid #ddd; border-radius: 8px; font-weight: bold; cursor: pointer; }
.group-former summary:hover { border-color: #52adc8; }
@media (max-width: 600px) { .group-cards { grid-template-columns: 1fr; gap: 10px; } }
</style>

Current members
======

{% include group-cards.html groups=site.data.group.current %}

Former members
======

<details class="group-former">
<summary>Show former members</summary>
{% include group-cards.html groups=site.data.group.former %}
</details>
