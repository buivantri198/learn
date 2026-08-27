# Learn by TRI

Notes and learnings. Every `.md` file added to this repo becomes a page below.

{% assign notes = site.html_pages | where_exp: "p", "p.name != 'index.html'" | sort: "name" %}
{% if notes.size > 0 %}
## Notes

<ul>
{% for p in notes %}
  <li><a href="{{ p.url | relative_url }}">{{ p.title | default: p.name }}</a></li>
{% endfor %}
</ul>
{% else %}
_No notes yet. Add a `.md` file to get started._
{% endif %}
