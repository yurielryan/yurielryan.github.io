---
layout: archive
title: ""
permalink: /cv/
author_profile: true
toc: true
scripts: [/assets/js/cv.js]
redirect_from:
  - /resume
---

{% include base_path %}

{% if site.author.resume %}<p class="cv-pdf"><a href="{% if site.author.resume contains '://' %}{{ site.author.resume }}{% else %}{{ site.baseurl }}{{ site.author.resume }}{% endif %}" target="_blank" rel="noopener">Resume (PDF)<span class="sr-only"> (opens in a new tab)</span></a></p>{% endif %}

# Education

{% include education.html %}

{% include courses.html %}

# Work Experience

{% include experience.html %}

**Technical Skills:** Python, PyTorch, TensorFlow, Google Cloud Platform, SQL, Java

# Publications
{% if site.publication_category %}
{% for category in site.publication_category %}
{% assign posts_in_category = site.publications | where: "category", category[0] | reverse %}
{% if posts_in_category.size > 0 %}
### {{ category[1].title }}
{% for post in posts_in_category %}{% include archive-single-publication.html %}{% endfor %}
{% endif %}
{% endfor %}
{% else %}
{% for post in site.publications reversed %}{% include archive-single-publication.html %}{% endfor %}
{% endif %}

{% include copy-bibtex.html %}

# Teaching
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

# Community Service
  <ul>{% for post in site.service reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
