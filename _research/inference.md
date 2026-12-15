---
title: "Bayesian Model Selection & ML Inference"
layout: single-portfolio
excerpt: "Predictive Bayesian model selection (ELPD) for DESI DR2 dark energy, simulation-based inference, modified-gravity tests, and robust machine-learning emulators for cosmology."
collection: research
category: current
order_number: 30
status_label: "03 · How do we interpret results?"
card_image: "research/methods.svg"
blurb: "Designing principled Bayesian model-selection diagnostics, simulation-based inference, and robust machine-learning frameworks to test what cosmological datasets genuinely tell us."
redirect_from:
  - /research/methods/
header:
  og_image: "research/methods.svg"
tags:
  - cosmology
  - bayesian-inference
  - machine-learning
---

## How do we know we have learned something new?

Even with clean measurements and physical models, **statistical interpretation** can make or break a claim of new physics. Global goodness-of-fit numbers and prior-sensitive evidences often obscure which observations drive a preference — and black-box machine-learning tools can silently fail under distribution shift. My inference program develops transparent, misspecification-aware statistical and ML methods for cosmology.

## Active work

- **Modified gravity &amp; simulation-based inference (SBI):** Applying simulation-based inference to marked-field × CMB-lensing cross-correlations to constrain screened modified-gravity models.
- **Robust emulator architectures for cosmological inference:** Designing and validating neural emulators that maintain reliable accuracy across cosmological parameter space.

## Key results

- **Model predictive scoring for evolving dark energy ([Karim, Speagle &amp; Hložek 2026](https://arxiv.org/abs/2609.04334), submitted to *ApJL*):** Applies the expected log pointwise predictive density (**ELPD**) and Pareto-smoothed leave-one-out cross-validation (PSIS-LOO) to the DESI DR2 $w_0w_a$CDM vs. $\Lambda$CDM debate — showing that specific BAO observations (rather than Type Ia supernovae) drive the preference. Explore the per-tracer decomposition directly in the **[interactive DESI DR2 ELPD explorer]({{ site.baseurl }}/teaching/elpd/)**.
- **Data-driven spectral modeling with [GSPICE](https://joshspeagle.com/GSPICE/) *(Finkbeiner, Speagle &amp; Karim 2025, submitted)*:** Developed the GausSian PIxelwise Conditional Estimator (GSPICE), a data-driven multivariate Gaussian framework that detects survey artifacts, infills masked pixels, and estimates calibrated per-pixel uncertainties without relying on theoretical templates — demonstrated on 3.9 million LAMOST stellar spectra.
