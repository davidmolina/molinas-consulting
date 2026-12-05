---
layout: seller
lang: es
title: Recursos
permalink: /es/recursos/
description: Recursos sobre venta de empresas, valor empresarial, sucesión, contratación pública y bienes raíces comerciales.
lead: Información para propietarios que evalúan una venta, se preparan para la debida diligencia o planean un cambio de propiedad.
---

<div class="seller-grid seller-grid-four">
  <article><h2><a href="{{ '/es/vender/' | relative_url }}">Venta de empresas</a></h2><p>Objetivos del dueño, confidencialidad y etapas de la venta.</p></article>
  <article><h2><a href="{{ '/es/valoracion/' | relative_url }}">Valor empresarial</a></h2><p>Calidad de ingresos, capital de trabajo, activos y riesgos.</p></article>
  <article><h2><a href="{{ '/es/preparacion/' | relative_url }}">Preparación para la venta</a></h2><p>Registros, continuidad directiva y debida diligencia.</p></article>
  <article><h2><a href="{{ '/es/sucesion/' | relative_url }}">Sucesión</a></h2><p>Sucesión familiar, traspaso a directivos y venta a terceros.</p></article>
  <article><h2><a href="{{ '/es/sectores/contratacion-publica/' | relative_url }}">Contratación pública</a></h2><p>Cartera, elegibilidad, continuidad y transferencia de contratos.</p></article>
  <article><h2><a href="{{ '/es/transacciones-complejas/' | relative_url }}">Riesgos de la operación</a></h2><p>Factores que afectan condiciones, calendario y continuidad operativa.</p></article>
  <article><h2><a href="{{ '/es/bienes-raices/' | relative_url }}">Bienes raíces comerciales</a></h2><p>Evaluación de la empresa y el inmueble cuando cambia la propiedad.</p></article>
  <article><h2><a href="{{ '/es/capital/' | relative_url }}">Contactos con proveedores de financiamiento</a></h2><p>Cuándo puede ser útil conversar con un proveedor de financiamiento.</p></article>
</div>

{% assign insights = site.posts | where: 'editorial', 'insight' | where: 'lang', 'es' %}
{% if insights.size > 0 %}
  <h2>Artículos recientes</h2>
  {% include article-list.html posts=insights %}
{% endif %}

## Artículos históricos y experiencia operativa

Explore el [archivo en español]({{ '/es/articulos/' | relative_url }}), los [casos de estudio operativos]({{ '/es/estudios-de-caso/' | relative_url }}) y los [resultados documentados]({{ '/es/resultados/' | relative_url }}) sobre estimación, controles financieros, flujos de trabajo y estructura organizacional.

Consulte el [directorio de sectores]({{ '/es/sectores/' | relative_url }}) para ver las consideraciones de cada industria o siga el [proceso de venta]({{ '/es/proceso/' | relative_url }}) desde la primera conversación hasta el cierre.
