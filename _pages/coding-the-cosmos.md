---
layout: single
title: "Coding the Cosmos: Exploring Dark Matter with Simulations"
permalink: /teaching/coding-the-cosmos/
excerpt: "An interactive Python/Jupyter lab introducing students to dark matter, cosmological hydrodynamic simulations (EAGLE and IllustrisTNG), the cosmic web, and galaxy rotation curves."
author_profile: false
---

<div class="tutorial" markdown="1">

An interactive Python and Jupyter notebook developed for **Coding the Cosmos**, guiding students from the observational history of dark matter to hands-on analysis of cosmological hydrodynamic simulations ([EAGLE](https://eagle.strw.leidenuniv.nl/) and [IllustrisTNG](https://www.tng-project.org/)). Students inspect dark matter, gas, stars, and black holes in 2D and interactive 3D, map the cosmic web, align a simulated disk galaxy, and measure its rotation curve.

<div class="profile-bar" style="margin: 1.25rem 0 1.75rem;">
<a class="cta cta--primary" href="{{ site.baseurl }}/files/teaching/coding-the-cosmos/Dark_Matter_Notebook_CodingtheCosmos.ipynb" download>Download notebook (.ipynb) &rarr;</a>
</div>

## What students build

<div class="figure-grid">
<figure>
  <img src="{{ site.baseurl }}/images/teaching/coding-the-cosmos/eagle-galaxy.png" alt="Zoom-in EAGLE simulated galaxy showing dark matter, gas, stars, and black holes">
  <figcaption><strong>Zoom-in galaxy (EAGLE):</strong> Overlaying dark matter (grey), gas (green), stars (orange), and black holes (red) in 2D and interactive 3D.</figcaption>
</figure>
<figure>
  <img src="{{ site.baseurl }}/images/teaching/coding-the-cosmos/cosmic-web.png" alt="Zoom-out EAGLE simulation showing filaments and halos of the cosmic web">
  <figcaption><strong>The cosmic web:</strong> Zooming out to megaparsec scales to visualize filaments, halos, and large-scale structure.</figcaption>
</figure>
</div>

<figure style="max-width: 640px;">
  <img src="{{ site.baseurl }}/images/teaching/coding-the-cosmos/rotation-curve.png" alt="Rotation curves of gas, stars, and dark matter in the simulated zoom-in galaxy">
  <figcaption><strong>Galaxy rotation curves:</strong> Re-centering the galaxy, aligning its angular momentum along the $z$-axis, and computing circular velocity curves $v_\phi(R)$ across gas, stars, and dark matter.</figcaption>
</figure>

## Notebook outline

1. **History &amp; motivation for dark matter:** From galaxy-cluster kinematics and flat rotation curves to why numerical simulations are needed for nonlinear structure formation.
2. **Exploring a simulated galaxy (EAGLE):** Inspecting particle catalogs (`dm`, `gas`, `star`, `bh`) with Python dictionaries, building multi-component 2D scatter plots, and rotating 3D interactive `plotly` visualizations.
3. **Mapping the cosmic web:** Comparing single-galaxy scales to the surrounding filaments and halos in a zoom-out cosmological volume.
4. **Kinematics &amp; galaxy rotation curves:** Re-centering particle coordinates, transforming into the galaxy's rest frame, aligning the disk normal with the $z$-axis, and measuring circular velocities $v_\phi(R)$ across components.
5. **Extension (IllustrisTNG):** Open-ended extra-credit challenge applying the same analysis pipeline to a second cosmological simulation suite.

*Note: Cell outputs have been cleared in the downloadable `.ipynb` so the file stays lightweight; run the notebook locally or in Jupyter/Colab with the simulation data pickles to regenerate the interactive 3D and 2D plots.*

</div>
