---
permalink: /
title: ""
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.md
  - /about.html
---

About me
======

<p align="justify">Welcome to my research webpage!</p>

<p align="justify"> I am a geophysicist using <b>seismogeodesy</b> to understand the <b>Earth's deformation</b> and <b>earthquakes</b>. Currently, I am a researcher at the <a href="http://www.gfz-potsdam.de/en/">GFZ</a>  <a href="http://www.gfz-potsdam.de/en/section/seismic-hazard-and-risk-dynamics/overview">Seismic Hazard and Risk Dynamics team</a>, in Potsdam, Germany. </p>

Highlights
======

{% include news-style.html %}
{% include news-highlights.html %}

Research Interests
======

<p align="justify">My research focuses on understanding Earth's deformation at different spatio-temporal scales and its relationship to earthquakes. I am fascinated by how Space Geodesy (especially GNSS) and Seismology can be combined to understand better why and where earthquakes (will) occur. Additionally, I investigate the connections between hydro-meteorological processes and crustal deformation. I tackle such exciting problems along the Chilean subduction zone and the North Anatolian Fault.</p>

<div style="text-align:center; margin:20px 0;">
  <img src="/images/research/portrait_webpage.jpg" style="max-width:100%; height:auto;">
  <p style="font-size:0.7em; color:#666; margin-top:6px; text-align:justify;">
    (Left) GNSS station at the Chungará Lake, northern Chile, 2014.
    (Right) Me, with one foot on the North Anatolian Fault in Ismetpaşa, Türkiye, 2019.
  </p>
</div>

Latest news
======

{% assign home_news = site.data.news.items | where: "home", true %}
{% include news-list.html items=home_news %}

<p class="news-more"><a href="/news/">All news</a></p>
