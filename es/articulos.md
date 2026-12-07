---
layout: seller
lang: es
title: Archivo de artículos
permalink: /es/articulos/
description: Artículos históricos y estudios de caso de David Molina en español.
---

{% assign spanish_posts = site.posts | where: 'lang', 'es' %}
{% include article-list.html posts=spanish_posts %}
