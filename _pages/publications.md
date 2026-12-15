---
layout: archive
title: "Publications"
subtitle: "Manuscripts in preparation, first-author papers, co-authored publications, and DESI collaboration-wide papers."
permalink: /publications/
author_profile: false
---

{% include base_path %}

<div class="profile-bar">
<a class="pub-pill" href="https://ui.adsabs.harvard.edu/search/q=orcid%3A0000-0002-5652-8870" target="_blank" rel="noopener"><i class="ai ai-ads" aria-hidden="true"></i> NASA ADS</a>
<a class="pub-pill" href="https://inspirehep.net/literature?q=a%20Tanveer.Karim.1" target="_blank" rel="noopener"><i class="ai ai-inspire" aria-hidden="true"></i> INSPIRE-HEP</a>
{% if site.author.googlescholar %}<a class="pub-pill" href="{{ site.author.googlescholar }}" target="_blank" rel="noopener"><i class="fas fa-graduation-cap" aria-hidden="true"></i> Google Scholar</a>{% endif %}
{% if site.author.orcid %}<a class="pub-pill" href="{{ site.author.orcid }}" target="_blank" rel="noopener"><i class="ai ai-orcid" aria-hidden="true"></i> ORCID</a>{% endif %}
<span class="profile-bar__sep" aria-hidden="true">&middot;</span>
<a class="pub-pill" href="#in-preparation">In Prep ({{ site.data.publications.in_prep | size }})</a>
<a class="pub-pill" href="#first-author">First-Author ({{ site.data.publications.first_author | size }})</a>
<a class="pub-pill" href="#coauthored-major">Co-Author: Major ({{ site.data.publications.coauthored_major | size }})</a>
<a class="pub-pill" href="#coauthored-builder">Co-Author: Builder ({{ site.data.publications.coauthored_builder | size }})</a>
<a class="pub-pill" href="#collaboration">Collaboration ({{ site.data.publications.collaboration | size }})</a>
</div>

<h2 id="in-preparation">In Preparation</h2>
{% include pub-list.html items=site.data.publications.in_prep %}

<h2 id="first-author">First-Author Publications</h2>
{% include pub-list.html items=site.data.publications.first_author %}

<h2 id="coauthored">Co-Authored Publications</h2>

<h3 id="coauthored-major">Major Contributions</h3>
{% include pub-list.html items=site.data.publications.coauthored_major %}

<h3 id="coauthored-builder">Builder &amp; Minor Contributions</h3>
{% include pub-list.html items=site.data.publications.coauthored_builder %}

<h2 id="collaboration">Collaboration-Wide Publications</h2>
{% include pub-list.html items=site.data.publications.collaboration %}
