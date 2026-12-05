---
layout: seller
title: Operational Case Studies
permalink: /case-studies/
description: Historical operational engagements in dispatch, estimating, reporting, documentation and management continuity.
lead: Historical engagements demonstrating the operational, financial and organizational considerations that influence business performance, enterprise value and eventual transaction readiness.
---

<h2>Featured Case Studies</h2>
{% include operational-cases.html %}

<h2>Historical Case Studies and Articles</h2>
{% assign featured = site.data.operational_cases | map: 'url' %}
{% assign archive = site.posts | where_exp: 'post', "post.lang != 'es' and post.editorial != 'insight'" %}
{% include article-list.html posts=archive exclude=featured %}

<p><a href="{{ '/results/' | relative_url }}">Explore documented outcomes</a> or browse the <a href="{{ '/articles/' | relative_url }}">complete article archive</a>.</p>

{% include field-experience.html %}
