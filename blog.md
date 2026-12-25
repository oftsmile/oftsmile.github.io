---
layout: site
title: 技术博客
permalink: /blog/
---

# 技术博客

目前共有 **{{ site.posts | size }}** 篇文章。

[文章归档](/archives/) ·
[文章分类](/categories/) ·
[文章标签](/tags/)

---

{% for post in site.posts %}

## [{{ post.title }}]({{ post.url | relative_url }})

发布日期：{{ post.date | date: "%Y-%m-%d" }}

分类：{{ post.categories | join: " / " }}

标签：{{ post.tags | join: " / " }}

{{ post.excerpt | strip_html | truncate: 120 }}

[阅读全文 →]({{ post.url | relative_url }})

---

{% endfor %}
