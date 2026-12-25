---
layout: site
title: 学习路线
permalink: /roadmap/
---

<h1>Learning Roadmap</h1>

{% for item in site.data.roadmap %}

<div style="margin-bottom:30px;">

  <h3>{{ item.name }}</h3>

  <p>
    {{ item.platform }}
    ·
    {{ item.progress }}%
  </p>

  <div class="progress-background">

    <div
      class="progress-value"
      style="width:{{ item.progress }}%;">
    </div>

  </div>

</div>

{% endfor %}

<style>

.progress-background {
  background: #333;
  border-radius: 4px;
  height: 12px;
  overflow: hidden;
}

.progress-value {
  height: 100%;
  background: #b5e853;
  transition: width 0.4s;
}

</style>
