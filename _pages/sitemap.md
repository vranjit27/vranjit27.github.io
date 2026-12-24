---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

A list of the pages on this site. There is also an [XML version]({{ base_path }}/sitemap.xml) for search engines.

{% for post in site.pages %}
  {% if post.title and post.sitemap != false %}
    {% include archive-single.html %}
  {% endif %}
{% endfor %}
