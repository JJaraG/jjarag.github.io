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
.group-role { margin: 0.8em 0 0.4em; font-size: 0.85em; font-weight: bold; }
.group-cards { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 10px; margin-bottom: 0.8em; }
.group-card { padding: 8px 8px 7px; border: 1px solid #ddd; border-radius: 8px; background: #fff; text-align: center; }
.group-card img { display: block; width: 60px; height: 60px; margin: 0 auto 4px; border: 1px solid #ddd; border-radius: 50%; object-fit: cover; }
.group-card span { display: block; line-height: 1.25; }
.group-card__name { font-size: 0.8em; font-weight: bold; }
.group-card__years { font-size: 0.68em; color: #666; }
.group-card__topic { margin-top: 3px; font-size: 0.72em; }
.group-card__place { margin-top: 3px; font-size: 0.66em; color: #666; }
.group-former summary { padding: 6px 12px; font-size: 0.85em; border: 1px solid #ddd; border-radius: 8px; font-weight: bold; cursor: pointer; }
.group-former summary:hover { border-color: #52adc8; }
@media (max-width: 600px) { .group-cards { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 8px; } .group-card span { font-size: 0.75em; } .group-card .group-card__name { font-size: 0.85em; } }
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
