---
layout: site
title: 项目作品
permalink: /projects/
---

# Projects

这里记录我的个人开发项目与技术实践。

共 {{ site.projects | size }} 个项目。

---

{% for project in site.projects %}

## [{{ project.title }}]({{ project.url | relative_url }})

**项目状态：** {{ project.status }}

**技术栈：** {{ project.tech | join: " / " }}

{{ project.description }}

[查看项目详情 →]({{ project.url | relative_url }})

---

{% endfor %}
