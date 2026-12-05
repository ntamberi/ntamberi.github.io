{% assign full_sections = "published:Publications,working_paper:Working Papers" | split: "," %}
{% for s in full_sections %}
{% assign parts = s | split: ":" %}
{% assign items = site.data.publications[parts[0]] %}
<h2>{{ parts[1] }}</h2>

<div class="publications">
<ol class="bibliography">
{% for link in items %}
<li>
<div class="pub-row">
  <div class="col-sm-12">
    <div class="title">{% if link.link %}<a href="{{ link.link }}">{{ link.title }}</a>{% else %}{{ link.title }}{% endif %}</div>
    <div class="author">{{ link.authors }}</div>
    <div class="periodical">{% if link.venue != "" %}<em>{{ link.venue }}</em>, {% endif %}{{ link.year }}</div>
    <div class="links">
      {% if link.pdf %}<a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">PDF</a>{% endif %}
      {% if link.page %}<a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">Link</a>{% endif %}
    </div>
  </div>
</div>
</li>
{% endfor %}
</ol>
</div>
{% endfor %}

{% assign compact_sections = "briefing_paper:Policy Briefings,blog:Blogs and Commentary" | split: "," %}
{% for s in compact_sections %}
{% assign parts = s | split: ":" %}
{% assign items = site.data.publications[parts[0]] %}
<h2>{{ parts[1] }}</h2>

<ul class="compact-list">
{% for link in items %}
<li>{% if link.link %}<a href="{{ link.link }}">{{ link.title }}</a>{% else %}{{ link.title }}{% endif %}. {{ link.authors }}. {% if link.venue != "" %}<em>{{ link.venue }}</em>, {% endif %}{{ link.year }}.</li>
{% endfor %}
</ul>
{% endfor %}
