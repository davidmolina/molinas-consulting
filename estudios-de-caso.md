---
layout: seller
title: Casos de estudio operativos
permalink: /es/estudios-de-caso/
lang: es
description: Proyectos operativos históricos de despacho, estimación, informes, documentación y continuidad directiva.
lead: Proyectos históricos que ilustran cómo las finanzas, las operaciones y la organización influyen en el desempeño, el valor empresarial y la preparación para una venta.
---

<h2>Casos destacados</h2>
{% include operational-cases.html %}

<h2>Casos de estudio y artículos históricos</h2>
{% assign featured = '/casos-de-estudio/automatizacion-despacho-hvac/|/casos-de-estudio/sistema-estimacion/|/casos-de-estudio/sistema-nube-inmobiliaria/' | split: '|' %}
{% assign archive = site.posts | where: 'lang', 'es' | where_exp: 'post', "post.editorial != 'insight'" %}
{% include article-list.html posts=archive exclude=featured %}

<p>Explore los <a href="{{ '/es/resultados/' | relative_url }}">resultados documentados</a> o el <a href="{{ '/es/articulos/' | relative_url }}">archivo de artículos en español</a>.</p>

{% include field-experience.html %}
