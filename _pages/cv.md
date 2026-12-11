---
layout: cv
permalink: /cv/
title: CV
nav: true
nav_order: 2
cv_pdf: 
description: 
toc:
  sidebar: left
---

<style>
.cv-about-me {
  margin-bottom: 2.8rem;
  padding: 1.8rem 2rem;
  background-color: rgba(255, 255, 255, 0.03);
  border-left: 4px solid #c8a2ff;
  border-radius: 6px;
}
.cv-about-me h2 {
  color: #9adbbf !important;
  font-size: 1.8rem;
  margin-bottom: 1.2rem;
}
.cv-about-me p {
  text-align: justify !important;
  font-size: 1.05rem;
  line-height: 1.75;
  margin-bottom: 1rem;
}
.cv-about-me p:last-child {
  margin-bottom: 0;
}
.cv h3.card-title {
  color: #9adbbf !important;
}
.cv .badge {
  background-color: #76609A !important;
  color: #ffffff !important;
}
</style>

<div class="cv-about-me">
<h2>About Me</h2>
<p>
I hold a PhD in soft matter physics and statistical physics. I am interested in the field of soft matter physics and statistical physics, from microscopic to macroscopic scales. I combine experimental physics with numerical modeling to maintain a versatile approach to the fundamental questions in my research in physics.
</p>
<p>
Between 2020 and 2024, I carried out a doctoral thesis on the numerical simulation of confined Brownian motion {% cite millan2024thesis %}, a phenomenon describing the random motion of microparticles in a fluid, driven by thermal agitation. This study quantified the non-Gaussian nature of the displacement of such a particle when confined between two rigid walls, complementing an experimental study {% cite alexandre2022 %}. It also contributed to validating theoretical predictions through a substantial set of numerical simulations {% cite millan2023 %}. You can find the corresponding code on my GitHub page: <a href="https://github.com" target="_blank">Numerical_simulations_of_confined_brownian_motion</a>.
</p>
<p>
In 2024, I conducted a six-month experimental postdoctoral project on the formation of water droplets in a hydrophobic polymer, polydimethylsiloxane (PDMS). I quantified and characterized the nucleation sites of microdroplets within the material, whose concentration can be controlled by adding sodium chloride or glycerol to the water [Pingulkar et al., Soft Matter, 2024]. These phenomena are mapped at the microscopic scale by interferometry and physicochemical analyses. At the macroscopic scale, I measured the evaporation of water through PDMS membranes of different thicknesses and studied the mechanical response of the material by rheology.
</p>
<p>
Since 2025, I have been in postdoctoral research, where, using a dynamic Surface Force Apparatus (dSFA), I study coupled transport in nanoconfined electrolytes under well-controlled conditions, combining mechanical and electrical measurements.
</p>
<p>
I have a strong interest in teaching physics and in scientific outreach. My academic background has allowed me to explore fundamental physics, acquire basic knowledge in chemistry, as well as in applied mathematics, particularly in high-performance computing and numerical simulation.
</p>
</div>


.cv .card-text li > div:nth-child(2),
.cv ul.card-text > li {
  display: flex;
  flex-direction: column;
}
.cv ul.card-text > li ul {
  order: 2;
  margin-top: 0.3rem;
  margin-bottom: 0.3rem;
}
.cv ul.card-text > li > div:nth-child(2),
.cv ul.card-text > li > p:nth-of-type(2) {
  order: 3;
  color: #a0a0a0;
  font-style: italic;
}


<div class="publications mt-5">
  <h3 style="color: #9adbbf; font-size: 1.4rem; margin-bottom: 1rem;">References</h3>
  {% bibliography --cited %}
</div>
