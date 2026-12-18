---
layout: default
title: Home
---

## Posts

{% for post in site.posts %}
- {{ post.date | date: "%Y-%m-%d" }} · [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}

[RSS feed]({{ "/feed.xml" | relative_url }})
