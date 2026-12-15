---
layout: single
title: "Model Comparison in Astrophysics"
permalink: /teaching/ast384c-model-comparison/
excerpt: "Graduate guest lecture slides and hands-on Jupyter notebooks on likelihood ratio tests, Wilks' theorem, and Bayes factors for AST 384C (Computational Astrophysics) at UT Austin."
author_profile: false
---

<div class="tutorial" markdown="1">

Guest lecture and hands-on coding workshop delivered for **AST 384C: Computational Astrophysics** (graduate level) at the University of Texas at Austin. The module walks students from classical frequentist hypothesis testing through Bayesian evidence and its sensitivity to priors, pairing interactive slides with a self-contained Python/SciPy lab.

<div class="profile-bar" style="margin: 1.25rem 0 1.75rem;">
<a class="cta cta--primary" href="{{ site.baseurl }}/interactive/ast384c-model-comparison/" target="_blank" rel="noopener">Open full-screen slides &rarr;</a>
<a class="cta" href="{{ site.baseurl }}/files/teaching/ast384c/model_comparison_classwork_STUDENT.ipynb" download>Student notebook (.ipynb)</a>
<a class="cta" href="{{ site.baseurl }}/files/teaching/ast384c/model_comparison_classwork_SOLUTIONS.ipynb" download>Solutions notebook (.ipynb)</a>
</div>

## Lecture slides

<div class="slides-frame">
  <iframe src="{{ site.baseurl }}/interactive/ast384c-model-comparison/"
          title="Model Comparison — AST 384C Guest Lecture Slides"
          allowfullscreen
          loading="lazy"></iframe>
</div>

<p class="embed-note">
  Use the arrow keys or slide controls inside the frame to navigate, or
  <a href="{{ site.baseurl }}/interactive/ast384c-model-comparison/" target="_blank" rel="noopener">open the slide deck in its own tab</a> for full-screen viewing.
</p>

## Hands-on classwork notebooks

The companion Jupyter notebooks guide students through simulation-based experiments on a noisy 1-D Gaussian dataset using `numpy` and `scipy.stats`:

1. **Part 1 — Likelihood ratio test:** Implementing the analytical log-likelihood ratio $\Lambda$ and mapping test statistics to $p$-values and decision thresholds.
2. **Part 2 — Wilks' theorem (and how to break it):** Verifying the asymptotic $\chi^2$ null distribution by simulation, testing what happens at a **physical parameter boundary**, and exploring how $\Lambda$ and $p$-values scale with sample size $n$.
3. **Part 3 — Bayes factors &amp; prior sensitivity:** Computing marginal likelihoods under uniform and alternative priors, contrasting how prior width affects parameter inference versus model selection (Lindley's paradox), and checking sensitivity to prior shape.

* [Download Student Classwork Notebook (`model_comparison_classwork_STUDENT.ipynb`)]({{ site.baseurl }}/files/teaching/ast384c/model_comparison_classwork_STUDENT.ipynb)
* [Download Solutions Notebook (`model_comparison_classwork_SOLUTIONS.ipynb`)]({{ site.baseurl }}/files/teaching/ast384c/model_comparison_classwork_SOLUTIONS.ipynb)

For a follow-up applying out-of-sample predictive scoring (**ELPD**) to real DESI DR2 dark-energy data, see the [ELPD interactive tutorial]({{ site.baseurl }}/teaching/elpd/).

</div>
