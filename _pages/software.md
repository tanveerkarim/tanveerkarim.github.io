---
layout: archive
title: "Code and Software"
subtitle: "Open-source tools and statistical frameworks for large-scale structure cosmology, galaxy–halo modeling, and astronomical data analysis."
permalink: /software/
author_profile: false
---

{% include base_path %}

<div class="profile-bar">
{% if site.author.github %}<a class="pub-pill" href="https://github.com/{{ site.author.github }}" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> GitHub (@{{ site.author.github }})</a>{% endif %}
<span class="profile-bar__sep" aria-hidden="true">&middot;</span>
<a class="pub-pill" href="#packages">Packages ({{ site.data.software | size }})</a>
<a class="pub-pill" href="{{ base_path }}/teaching/elpd/">Interactive Explainers</a>
</div>

<h2 id="packages">Software &amp; Packages</h2>

{% include software-list.html items=site.data.software %}
