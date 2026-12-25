---
layout: site
title: 文章归档
permalink: /archives/
---

# Archives

共发布 {{ site.posts | size }} 篇文章。

{% assign grouped_posts = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}

{% for year in grouped_posts %}

## {{ year.name }} 年

{% for post in year.items %}
- {{ post.date | date: "%m-%d" }} · [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}

{% endfor %}
