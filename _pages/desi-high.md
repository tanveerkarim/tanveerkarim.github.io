---
layout: single
title: "DESI High: Galaxy Clustering & Multilingual Cosmology Tutorials"
permalink: /teaching/desi-high/
excerpt: "Interactive Python/Jupyter notebooks developed for DESI High: measuring clustering with the two-point correlation function (Boston, London, Paris subway networks) and a Bengali tutorial on Hubble's Law and dark energy."
author_profile: false
---

<div class="tutorial" markdown="1">

Educational modules developed for **[DESI High](https://github.com/DESIHIGH/desihigh)** — the Dark Energy Spectroscopic Instrument's open-source program introducing high school students to cosmology and data science through real datasets and Python notebooks.

<div class="profile-bar" style="margin: 1.25rem 0 1.75rem;">
<a class="cta cta--primary" href="https://github.com/DESIHIGH/desihigh/blob/main/notebooks/English/exercises/CorrelationFunction.ipynb" target="_blank" rel="noopener">Correlation Function (GitHub) &rarr;</a>
<a class="cta" href="https://github.com/DESIHIGH/desihigh/blob/short_intro/Bengali/Intro.ipynb" target="_blank" rel="noopener">Bengali Hubble’s Law &amp; Dark Energy (GitHub)</a>
<a class="cta" href="{{ site.baseurl }}/files/teaching/desi-high/CorrelationFunction.ipynb" download>Download CorrelationFunction.ipynb</a>
</div>

## 1. Measuring Clustering with the Correlation Function

Cosmologists quantify how strongly galaxies cluster across the Universe by comparing the number of observed galaxy pairs at a given separation to the number expected in a uniform random distribution. Rather than starting with abstract galaxy catalogs, this exercise builds intuition for the **two-point correlation function (TPCF)** using real subway station maps of **Boston, London, and Paris** — where stations cluster along lines, intersect at dense hubs, and respect geographic boundaries.

1. **Little dots everywhere:** Loading station coordinate catalogs for Boston and London, plotting spatial distributions, and converting latitude/longitude into physical distances.
2. **Pairs, pairs everywhere:** Counting unique station pairs, building separation histograms, and seeing why compiled helper routines accelerate $O(N^2)$ pair counting.
3. **Random catalogs &amp; the two-point correlation function:** Generating random reference footprints, computing the TPCF for Boston and London, and exploring the tradeoff between bin width and statistical noise.
4. **A more complex network (Paris):** Applying the full TPCF pipeline to the denser Paris Métro across multiple separation scales and interpreting steep small-scale clustering features.

* [View `CorrelationFunction.ipynb` on GitHub](https://github.com/DESIHIGH/desihigh/blob/main/notebooks/English/exercises/CorrelationFunction.ipynb) &middot; [Download `.ipynb`]({{ site.baseurl }}/files/teaching/desi-high/CorrelationFunction.ipynb)

## 2. Introduction to Hubble’s Law &amp; Dark Energy (Bengali)

To broaden access to modern cosmology beyond English-language classrooms, I also developed a **Bengali-language interactive tutorial** for DESI High introducing students to cosmic expansion, **Hubble’s Law**, and the observational evidence for **dark energy** using hands-on Python visualizations.

* [View `Bengali/Intro.ipynb` on GitHub](https://github.com/DESIHIGH/desihigh/blob/short_intro/Bengali/Intro.ipynb)

*Both notebooks are part of the open-source [DESI High](https://github.com/DESIHIGH/desihigh) curriculum. Open the full repository to access accompanying datasets and run the modules in Jupyter or Binder.*

</div>
