---
layout: page
permalink: /cv/
title: CV & Background
nav: true
nav_order: 2
---

<style>
.post-header { display: none !important; }
.wide-cv {
  width: 96vw; position: relative; left: 50%; transform: translateX(-50%);
  display: grid; grid-template-columns: 210px 1fr; gap: 3rem; align-items: start;
}
.cv-nav { position: sticky; top: 5.5rem; background: rgba(255,255,255,0.03); border: 1px solid #424246; border-radius: 10px; padding: 1.2rem; }
.cv-nav ul { list-style: none; padding: 0; margin: 0; display: flex; flex-direction: column; gap: 0.45rem; }
.cv-nav a { color: #d0d0d8 !important; text-decoration: none !important; font-size: 0.92rem; display: block; padding: 0.35rem 0.6rem; border-radius: 5px; }
.cv-nav a:hover { background: rgba(200,162,255,0.12); color: #c8a2ff !important; }
.sec-title { font-size: 1.85rem; font-weight: 700; background: linear-gradient(90deg, #c8a2ff, #9adbbf); -webkit-background-clip: text; -webkit-text-fill-color: transparent; display: inline-block; margin: 2.2rem 0 1.2rem 0; scroll-margin-top: 5.5rem; }
.about-box { background: rgba(255,255,255,0.025); border: 1px solid #424246; border-left: 4px solid #c8a2ff; border-radius: 8px; padding: 1.8rem 2.2rem; }
.about-box p { text-align: justify !important; font-size: 1.05rem; line-height: 1.75; margin-bottom: 1rem; }
.cv-list { background: rgba(255,255,255,0.02); border: 1px solid #424246; border-radius: 10px; padding: 1.5rem 2rem; }
.cv-row { display: grid; grid-template-columns: 120px 1fr 95px; gap: 1.5rem; align-items: center; padding: 1.1rem 0; border-bottom: 1px solid rgba(255,255,255,0.07); }
.cv-row:last-child { border-bottom: none; padding-bottom: 0; }
.cv-date { background: #76609A; color: #fff; font-size: 0.8rem; font-weight: 600; padding: 0.25rem 0.6rem; border-radius: 5px; text-align: center; }
.cv-row h4 { font-size: 1.08rem; font-weight: 600; color: #fff; margin: 0 0 0.3rem 0; }
.cv-row p, .cv-row ul { margin: 0 0 0.3rem 0; font-size: 0.96rem; color: #dcdce2; }
.cv-place { font-style: italic; color: #9adbbf !important; font-size: 0.88rem !important; margin: 0 !important; }
.cv-thumb { width: 95px; height: 95px; object-fit: cover; border-radius: 8px; border: 1px solid rgba(200,162,255,0.25); }
@media (max-width: 900px) { .wide-cv { width: 100%; position: static; transform: none; grid-template-columns: 1fr; } .cv-nav { position: static; } .cv-row { grid-template-columns: 1fr; } }
</style>

<div class="portfolio-layout">

<!-- SOMMAIRE CLIQUABLE À GAUCHE -->
<aside class="portfolio-sidebar">
<div class="portfolio-sidebar-title">Contents</div>
<ul class="portfolio-nav">
<li><a href="#about-me">About Me</a></li>
<li><a href="#academic-experiences">Academic Experiences</a></li>
<li><a href="#education">Education</a></li>
<li><a href="#training">Formations &amp; Training</a></li>
<li><a href="#teaching">Teaching</a></li>
<li><a href="#other-experiences">Other Experiences</a></li>
<li><a href="#references">References</a></li>
</ul>
</aside>

<!-- CONTENU PRINCIPAL EN COLONNES -->
<div>

<!-- 1. ABOUT ME + ILLUSTRATION -->
<h2 id="about-me" class="sec-heading">About Me</h2>
<div class="about-hero-grid">
<div>
<p>
I hold a PhD in soft matter physics and statistical physics. I am interested in the field of soft matter physics and statistical physics, from microscopic to macroscopic scales. I combine experimental physics with numerical modeling to maintain a versatile approach to the fundamental questions in my research in physics.
</p>
<p>
Between 2020 and 2024, I carried out a doctoral thesis on the numerical simulation of confined Brownian motion {% cite millan2024thesis %}, a phenomenon describing the random motion of microparticles in a fluid, driven by thermal agitation. This study quantified the non-Gaussian nature of the displacement of such a particle when confined between two rigid walls, complementing an experimental study {% cite alexandre2022 %}. It also contributed to validating theoretical predictions through a substantial set of numerical simulations {% cite millan2023 %}. Code available on GitHub: <a href="https://github.com/ElodieMillan/Numerical_simulations_of_confined_brownian_motion" target="_blank">Numerical_simulations_of_confined_brownian_motion</a>.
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

<!-- Colonne illustration : remplacez par vos schémas scientifiques -->
<div class="about-visual-box">
<img src="{{ '/assets/img/art/bullesPNAS.png' | relative_url }}" alt="Soft matter illustration" data-zoomable>
<div class="about-visual-caption">Microdroplets &amp; soft matter interfaces (Scientific illustration)</div>
<img src="{{ '/assets/img/art/CoverPNASLagoin.webp' | relative_url }}" alt="Confined transport illustration" data-zoomable>
<div class="about-visual-caption">Confined transport &amp; hydrodynamics</div>
</div>
</div>

<!-- 2. ACADEMIC EXPERIENCES (2 COLONNES) -->
<h2 id="academic-experiences" class="sec-heading">Academic Experiences</h2>
<div class="cards-grid-2">

<div class="info-card">
<div>
<div class="info-card-top"><h4>Postdoctoral fellow</h4><span class="pill-date">2025 – Now</span></div>
<p class="info-card-desc">Coupled transport in nanoconfined electrolytes using a dynamic Surface Force Apparatus (dSFA).</p>
</div>
<p class="info-card-place">CNRS, Laboratoire Interdisciplinaire de Physique (LIPHY), Univ. Grenoble-Alpes</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>Methodological &amp; disciplinary tutoring</h4><span class="pill-date">2025</span></div>
<p class="info-card-desc">Support for university students with specific needs and Python code tutoring.</p>
</div>
<p class="info-card-place">Cellule Phase, University of Bordeaux</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>Postdoctoral fellow</h4><span class="pill-date">2024</span></div>
<p class="info-card-desc">Microscopic and rheological study of water droplet inclusions in an elastomer (PDMS).</p>
</div>
<p class="info-card-place">CNRS, Laboratoire Ondes et Matière d'Aquitaine (LOMA), Univ. Bordeaux</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>PhD Researcher</h4><span class="pill-date">2020 – 2024</span></div>
<p class="info-card-desc">Numerical simulations of confined Brownian motion between rigid walls.</p>
</div>
<p class="info-card-place">LOMA, University of Bordeaux</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>Teaching Assistant</h4><span class="pill-date">2020 – 2022</span></div>
<p class="info-card-desc">Tutorials and lab classes in physics and engineering (65h/year).</p>
</div>
<p class="info-card-place">UF de Physique et UF de Science de l'Ingénieur, Univ. Bordeaux</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>Research Internships (M2, M1, L3, L2)</h4><span class="pill-date">2016 – 2020</span></div>
<p class="info-card-desc">Brownian particle near a wall (2020), Active particles at interfaces (2018), Deuterated methanol in Orion Nebula (2017), Laser simulations (2016).</p>
</div>
<p class="info-card-place">LOMA, LAB &amp; CELIA, University of Bordeaux</p>
</div>

</div>

<!-- 3. EDUCATION (2 COLONNES) -->
