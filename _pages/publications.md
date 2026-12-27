---
layout: profile
title: "Publications"
permalink: /publications/
author_profile: true
---
{% if site.author.googlescholar %} You can find my articles on <u><a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</u> {% endif %}

{% include base_path %}

## Preprints

{% assign preprints = site.publications | where: "preprint", true | sort: "date" | reverse %}
{% for paper in preprints %}
{{ paper.authors | replace: "S. Coppola", "**S. Coppola**" }}, *{{ paper.title }}*, {{ paper.venue }} ({{ paper.date | date: "%Y" }}) [[read here]]({{ paper.paperurl }})

{% endfor %}

## Journal articles

**S. Coppola**\* and V. Kantsler, *Curved ratchets improve bacteria rectification in microfluidic devices*, Physical Review E **104**, 014602 (2021) [[read here]](https://journals.aps.org/pre/abstract/10.1103/PhysRevE.104.014602)

**S. Coppola**\* and V. Kantsler, *Green Algae Scatter off Sharp Viscosity Gradients*, Sci Rep **11** (2021) [[read here]](https://www.nature.com/articles/s41598-020-79887-7)

\* corresponding author.