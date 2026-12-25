---
layout: default
title: 首页
---

# Hello, I'm lant34m

记录网络安全学习、系统运维和开发实践。

[首页](/) · [关于我](/about/) · [GitHub](https://github.com/oftsmile)

---

## 技术方向

- Cybersecurity
- Digital Forensics
- Security Operations
- Linux & Docker
- Python Development

---

## 最新文章

{% for post in site.posts %}
- {{ post.date | date: "%Y-%m-%d" }}
  [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}

---

## 项目作品

- 摄影工作室管理系统
- 个人技术博客

---

© lant34m
