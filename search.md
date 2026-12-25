---
layout: site
title: 全站搜索
permalink: /search/
---

<h1>Search</h1>

<input
  id="search-input"
  type="search"
  placeholder="搜索文章、项目、实验记录..."
  aria-label="搜索网站内容"
>

<p id="search-status"></p>

<ul id="search-results"></ul>

<style>

#search-input {
  width: 100%;
  box-sizing: border-box;
  padding: 14px;
  background: #151515;
  color: #b5e853;
  border: 1px solid #b5e853;
  border-radius: 4px;
  font-size: 16px;
}

#search-results li {
  margin: 16px 0;
}

</style>

<script>

const input = document.getElementById("search-input");

const results = document.getElementById("search-results");

const status = document.getElementById("search-status");

let documents = [];

function search() {

  const keyword =
    input.value.trim().toLowerCase();

  results.replaceChildren();

  if (!keyword) {
    status.textContent =
      "已收录 " + documents.length + " 条内容";
    return;
  }

  const matches = documents.filter(item => {

    return (
      (item.title || "").toLowerCase().includes(keyword)
      ||
      (item.content || "").toLowerCase().includes(keyword)
    );

  });

  status.textContent =
    "找到 " + matches.length + " 条结果";

  matches.forEach(item => {

    const li = document.createElement("li");

    const link = document.createElement("a");

    link.href = item.url;

    link.textContent = item.title;

    li.appendChild(link);

    results.appendChild(li);

  });
}

input.disabled = true;

status.textContent = "正在加载搜索索引...";

fetch("{{ '/search.json' | relative_url }}")

  .then(response => {
    if (!response.ok) {
      throw new Error("索引加载失败");
    }
    return response.json();
  })

  .then(data => {

    documents = data;

    input.disabled = false;

    input.addEventListener("input", search);

    search();

  })

  .catch(() => {

    status.textContent = "搜索索引加载失败";

  });

</script>
