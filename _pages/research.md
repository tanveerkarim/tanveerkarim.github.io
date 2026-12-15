---
layout: archive
title: "Research"
subtitle: "From unbiased survey measurements, to physical galaxy–halo modeling, to principled Bayesian and ML inference."
permalink: /research/
author_profile: false
---

{% include base_path %}

My research program spans the full inference chain of Stage-IV cosmology — combining wide-field galaxy surveys (DESI, Rubin LSST DESC) and CMB secondaries to constrain dark energy, gravity, massive neutrinos, and galaxy physics. If you are interested in collaborating, please [get in touch](/contact/).

<h2>Current Research</h2>

<div class="home-research home-research--3">
{% assign current_pages = site.research | where: "category", "current" | sort: "order_number" %}
{% for post in current_pages %}
{% assign img = post.card_image | default: post.header.og_image %}
<a class="rcard rcard__link" href="{{ base_path }}{{ post.url }}">
{% if img %}<div class="rcard__media{% if post.card_fit == 'contain' %} rcard__media--contain{% endif %}"><img src="{{ img | prepend: '/images/' | prepend: base_path }}" alt="{{ post.title }}"></div>{% endif %}
<div class="rcard__body">
{% if post.status_label %}<p class="rcard__eyebrow">{{ post.status_label }}</p>{% endif %}
<h3 class="rcard__title">{{ post.title }}</h3>
{% if post.blurb %}<p class="rcard__blurb">{{ post.blurb }}</p>{% endif %}
<span class="rcard__more">Read more &rarr;</span>
</div>
</a>
{% endfor %}
</div>

<h2>Past Research</h2>

<div class="research-past">
{% assign past_pages = site.research | where: "category", "past" | sort: "order_number" %}
{% for post in past_pages %}
{% assign img = post.card_image | default: post.header.og_image %}
<a class="rcard rcard--wide rcard__link" href="{{ base_path }}{{ post.url }}">
{% if img %}<div class="rcard__media"><img src="{{ img | prepend: '/images/' | prepend: base_path }}" alt="{{ post.title }}"></div>{% endif %}
<div class="rcard__body">
{% if post.status_label %}<p class="rcard__eyebrow">{{ post.status_label }}</p>{% endif %}
<h3 class="rcard__title">{{ post.title }}</h3>
{% if post.blurb %}<p class="rcard__blurb">{{ post.blurb }}</p>{% endif %}
<span class="rcard__more">Read more &rarr;</span>
</div>
</a>
{% endfor %}
</div>
