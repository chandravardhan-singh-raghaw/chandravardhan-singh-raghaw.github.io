---
layout: archive
title: "News"
permalink: /news/
author_profile: true
---

{% include base_path %}

{% assign news_sorted = site.data.news | sort: "date" | reverse %}
<ul class="news-list">
{%- for item in news_sorted %}
<li><time>{{ item.date | date: "%b %Y" }}</time><span>{{ item.text }}</span></li>
{%- endfor %}
</ul>
