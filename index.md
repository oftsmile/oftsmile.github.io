---
layout: site
title: 首页
---

# Hello, I'm oftsmile

> Stay curious. Keep learning.

你好，我是 oftsmile。

这里记录我的网络安全学习、系统运维、
数字取证以及个人开发实践。

---

## About Me

- Cybersecurity
- Security Operations
- Digital Forensics
- Linux & Docker
- Python Development
- AI Applications

[了解更多 →](/about/)

---

## Statistics

| 内容 | 数量 |
|---|---:|
| 技术文章 | {{ site.posts | size }} |
| 项目作品 | {{ site.projects | size }} |
| 实验记录 | {{ site.labs | size }} |
| 知识库 | {{ site.wiki | size }} |
| 文章分类 | {{ site.categories | size }} |
| 技术标签 | {{ site.tags | size }} |

---

## 最新文章

{% for post in site.posts limit:5 %}
- {{ post.date | date: "%Y-%m-%d" }} · [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}

[全部文章 →](/blog/)

---

## 项目作品

{% for project in site.projects limit:5 %}
- [{{ project.title }}]({{ project.url | relative_url }})
{% endfor %}

[全部项目 →](/projects/)

---

## 最近实验记录

{% assign labs = site.labs | sort: "date" | reverse %}
{% for lab in labs limit:5 %}
- [{{ lab.title }}]({{ lab.url | relative_url }})
{% endfor %}

[进入实验室 →](/labs/)

---

## Find Me

- [GitHub](https://github.com/oftsmile)
- [先知社区](https://xz.aliyun.com/u/57683)
