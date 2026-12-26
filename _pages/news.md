---
layout: archive
title: "News"
permalink: /news/
author_profile: true
---

{% include news-style.html %}
{% include news-highlights.html %}
{% assign years = site.data.news.items | group_by: "year" %}
{% for group in years %}
<h2>{{ group.name }}</h2>
{% include news-list.html items=group.items %}
{% endfor %}
