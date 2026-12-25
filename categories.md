---
layout: site
title: 文章分类
permalink: /categories/
---

# Categories

目前共有 {{ site.categories | size }} 个分类。

{% assign categories = site.categories | sort %}

{% for category in categories %}

## {{ category[0] }}（{{ category[1] | size }}）

{% for post in category[1] %}
- [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}

---

{% endfor %}
