---
title: Threadline
subtitle: Capture, decide, and plan your day as an engineering leader
description: >-
  Threadline is a free desktop app for engineering leaders — capture everything that lands on you, decide what it is, and plan your day around the time you actually have, all in one local database on your own machine. Download for macOS, Windows, and Linux.
needs_tools: true
permalink: /tools/threadline/
lang: en
alt_lang_url: /es/tools/threadline/
---

{% assign t = site.data.tools.en.threadline %}

<img class="tool-hero" src="{{ '/assets/images/threadline-hero.jpg' | relative_url }}" alt="{{ t.hero_alt }}" width="1376" height="768">

{{ t.intro }}

## {{ t.download_title }}

{{ t.download_intro }}

{% include components/download-buttons.html tool="threadline" %}

<div class="card">
  <h3>{{ t.unsigned_title }}</h3>
  <p>{{ t.unsigned }}</p>
</div>

<div class="card" style="margin: 1.8rem 0; border-left: 4px solid var(--cyan);">
  <h3>📖 User Guide &amp; CPU Protocol Documentation</h3>
  <p>Threadline is the CPU layer of The Engineering Protocol Stack made into software. Learn how to master Fast Capture, Process mode, Focus Blocks, the Eisenhower Matrix, and Review rituals with our complete guide.</p>
  <p><a class="btn btn--primary" href="{{ '/tools/threadline/docs/' | relative_url }}">Explore Threadline Documentation &rarr;</a></p>
</div>

## {{ t.plans_title }}

{{ t.plans_intro }}

{% include components/plan-comparison.html plans=t.plans %}

{% if t.screenshots.size > 0 %}
## {{ t.screenshots_title }}

<div class="shots">
  {% for shot in t.screenshots %}
  <figure class="shot">
    <img src="{{ shot.image | relative_url }}" alt="{{ shot.caption }}" loading="lazy">
    <figcaption>{{ shot.caption }}</figcaption>
  </figure>
  {% endfor %}
</div>
{% endif %}

## {{ t.features_title }}

<div class="services-grid">
  {% for feature in t.features %}
  <div class="service-card">
    <h3>{{ feature.title }}</h3>
    <p>{{ feature.text }}</p>
  </div>
  {% endfor %}
</div>

## {{ t.privacy_title }}

{{ t.privacy }}
