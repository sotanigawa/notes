---
layout: page
title: ノート一覧
---

# ノート一覧

{% assign sorted = site.notes | sort: "title" %}
{% for note in sorted -%}
- [{{ note.title }}]({{ note.url | relative_url }}){% if note.last_modified %}（最終更新日：{{ note.last_modified | date: "%Y-%m-%d" }}）{% endif %}
{% endfor %}
