---
layout: null
permalink: /search.json
---
{% assign documents = site.posts | concat: site.projects | concat: site.labs | concat: site.wiki %}
[
{% for document in documents %}
{
  "title": {{ document.title | jsonify }},
  "url": {{ document.url | relative_url | jsonify }},
  "content": {{ document.content | strip_html | strip_newlines | jsonify }}
}{% unless forloop.last %},{% endunless %}
{% endfor %}
]
