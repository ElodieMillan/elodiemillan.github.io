---
layout: page
permalink: /cv/
title: CV & Background
nav: true
nav_order: 2
description: 
---

<style>
.post-header { display: none !important; }

/* Ligne d'en-tête : gouttelette à gauche + titre dégradé à droite */
.sec-header-row {
display: flex;
align-items: flex-end;
gap: 1.5rem;
margin: 3rem 0 -2rem 1.2rem; /* Chevauche le coin supérieur gauche du bloc */
position: relative;
z-index: 2;
scroll-margin-top: 5.5rem;
}

.sec-header-row .sec-heading {
margin: 0 0 2.4rem 0 !important;
}

/* Grande gouttelette à gauche */
.sec-droplet-img {
width: 175px !important;
height: 205px !important;
max-width: none !important;
object-fit: cover !important;
border-radius: 46% 54% 58% 42% / 44% 40% 60% 56% !important;
border: 2px solid rgba(200, 162, 255, 0.45);
box-shadow: 0 10px 28px rgba(0, 0, 0, 0.45);
flex-shrink: 0;
transition: transform 0.25s ease;
}

.sec-droplet-img:hover {
transform: scale(1.05);
}

/* Ajoute un léger espace en haut des cartes pour ne pas masquer le texte sous la goutte */
.about-full-box {
width: 100% !important;
max-width: none !important;
background: rgba(255, 255, 255, 0.025);
border: 1px solid #424246;
border-left: 4px solid #c8a2ff;
border-radius: 10px;
padding: 2.6rem 2.4rem 2rem 2.4rem;
margin-bottom: 3.2rem;
box-sizing: border-box;
}

.about-full-box p {
width: 100% !important;
max-width: none !important;
text-align: justify !important;
font-size: 1.06rem;
line-height: 1.8;
margin-bottom: 1.1rem;
}

.about-full-box p:last-child {
margin-bottom: 0;
}
  
/* Structure globale avec sommaire latéral fixe */
.portfolio-layout {
  width: 97vw !important;
  max-width: none !important;
  position: relative;
  left: 50%;
  transform: translateX(-50%);
  display: grid;
  grid-template-columns: 215px 1fr;
  gap: 2.5rem;
  align-items: start;
  margin-top: 1rem;
  padding-right: 1.5rem;
}

/* Sommaire latéral cliquable */
.portfolio-sidebar {
  position: sticky;
  top: 5.5rem;
  margin-left: 0;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid #424246;
  border-radius: 10px;
  padding: 1.3rem;
}
.portfolio-sidebar-title {
  font-size: 0.85rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #9adbbf;
  font-weight: 700;
  margin-bottom: 1rem;
}
.portfolio-nav {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 0.55rem;
}
.portfolio-nav a {
  display: block;
  padding: 0.4rem 0.7rem;
  border-radius: 6px;
  color: #d0d0d8 !important;
  text-decoration: none !important;
  font-size: 0.92rem;
  transition: all 0.2s ease;
  border-left: 2px solid transparent;
}
.portfolio-nav a:hover {
  background: rgba(200, 162, 255, 0.1);
  color: #c8a2ff !important;
  border-left-color: #c8a2ff;
}

/* Titres de sections */
.sec-heading {
  font-size: 1.85rem;
  font-weight: 700;
  background: linear-gradient(90deg, #c8a2ff 0%, #9adbbf 100%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  display: inline-block;
  margin: 0 0 1.4rem 0;
  scroll-margin-top: 5.5rem;
}

/* Bloc About Me avec illustration à droite */
.about-hero-grid {
  display: grid;
  grid-template-columns: 1.35fr 0.85fr;
  gap: 2rem;
  background: rgba(255, 255, 255, 0.025);
  border: 1px solid #424246;
  border-radius: 12px;
  padding: 2rem;
  margin-bottom: 3rem;
  align-items: center;
}
.about-hero-grid p {
  text-align: justify !important;
  font-size: 1.02rem;
  line-height: 1.75;
  margin-bottom: 1rem;
}
.about-hero-grid p:last-child { margin-bottom: 0; }
.about-visual-box {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
.about-visual-box img {
  width: 100%;
  border-radius: 8px;
  border: 1px solid rgba(200, 162, 255, 0.25);
  box-shadow: 0 8px 20px rgba(0,0,0,0.3);
}
/* Style de la légende (Titre en gras + description détaillée) */
.about-visual-caption {
  margin-top: 0.4rem;
  margin-bottom: 1.5rem;
  text-align: center;
  line-height: 1.5;
}
.caption-title {
  display: block;
  font-weight: 700;
  font-size: 0.95rem;
  color: #e0e0e0; /* Blanc lumineux pour le titre */
  font-style: normal;
  margin-bottom: 0.25rem;
}
.caption-detail {
  display: block;
  font-size: 0.85rem;
  color: #a8a8b3; /* Gris doux pour la description */
  font-style: italic;
  text-align: justify; /* Justifie la description détaillée */
}
  
/* Grille 2 colonnes pour les cartes d'expérience et formation */
.cards-grid-2 {
display: grid;
grid-template-columns: 1fr !important;
gap: 1.1rem;
margin-bottom: 3rem;
}
.info-card {
  background: rgba(255, 255, 255, 0.025);
  border: 1px solid #424246;
  border-radius: 10px;
  padding: 1.4rem 1.5rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  transition: transform 0.2s ease, border-color 0.2s ease;
}
.info-card:hover {
  border-color: rgba(200, 162, 255, 0.5);
  transform: translateY(-2px);
}
.info-card-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 0.8rem;
  margin-bottom: 0.7rem;
}
.info-card h4 {
  font-size: 1.08rem;
  font-weight: 600;
  color: #ffffff;
  margin: 0;
  line-height: 1.35;
}
.pill-date {
  background: #76609A;
  color: #ffffff;
  font-size: 0.78rem;
  font-weight: 600;
  padding: 0.22rem 0.6rem;
  border-radius: 20px;
  white-space: nowrap;
  flex-shrink: 0;
}
.info-card-desc {
  font-size: 0.95rem;
  color: #dcdce2;
  line-height: 1.55;
  margin: 0 0 0.8rem 0;
}
.info-card-place {
  font-size: 0.85rem;
  color: #9adbbf;
  font-style: italic;
  margin: 0;
  padding-top: 0.6rem;
  border-top: 1px solid rgba(255, 255, 255, 0.06);
}

/* Liste compacte à puces pour Teaching */
.teaching-list {
  margin: 0.5rem 0 0.8rem 0;
  padding-left: 1.1rem;
  font-size: 0.92rem;
  color: #dcdce2;
  line-height: 1.5;
}
.teaching-list li { margin-bottom: 0.35rem; }

@media (max-width: 900px) {
  .portfolio-layout { grid-template-columns: 1fr; }
  .portfolio-sidebar { position: static; }
  .portfolio-nav { flex-direction: row; flex-wrap: wrap; }
  .about-hero-grid, .cards-grid-2 { grid-template-columns: 1fr; }
}

  /* Grand encadré uniforme pour chaque rubrique (identique à About Me) */
.section-box {
background: rgba(255, 255, 255, 0.025);
border: 1px solid #424246;
border-left: 4px solid #c8a2ff;
border-radius: 10px;
padding: 2.6rem 2.2rem 2rem 2.2rem;
margin-bottom: 3.2rem;
}

/* Retire la marge basse de la grille à l'intérieur de l'encadré */
.section-box .cards-grid-2 {
margin-bottom: 0;
padding-top: 0;
}

/* Liste verticale traditionnelle sous chaque titre */
.cv-list {
background: rgba(255, 255, 255, 0.025);
border: 1px solid #424246;
border-left: 4px solid #c8a2ff;
border-radius: 10px;
padding: 2.5rem 2.2rem 1.8rem 2.2rem;
margin-bottom: 3rem;
}

.cv-row {
display: grid;
grid-template-columns: 125px 1fr;
gap: 1.5rem;
align-items: start;
padding: 1.1rem 0;
border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.cv-row:last-child {
border-bottom: none;
padding-bottom: 0;
}

.cv-row h4 {
font-size: 1.08rem;
font-weight: 600;
color: #ffffff;
margin: 0 0 0.3rem 0;
}

.cv-row p {
margin: 0 0 0.3rem 0;
font-size: 0.96rem;
color: #dcdce2;
line-height: 1.55;
}

.cv-row .cv-place {
font-style: italic;
color: #9adbbf;
font-size: 0.88rem;
margin: 0;
}

@media (max-width: 768px) {
.cv-row { grid-template-columns: 1fr; gap: 0.4rem; }
}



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
</ul>
</aside>

<!-- CONTENU PRINCIPAL EN COLONNES -->
<div>

<!-- 1. ABOUT ME + ILLUSTRATION -->
<!-- Exemple pour About Me -->
<div id="about-me" class="sec-header-row">
<img src="{{ '/assets/img/prof_pic.jpg' | relative_url }}" alt="About Me" class="sec-droplet-img" data-zoomable>
<h2 class="sec-heading">About Me</h2>
</div>

<div class="about-hero-grid">
<div>
<p>
I hold a PhD in soft matter physics and statistical physics. I am interested in the field of soft matter physics and statistical physics, from microscopic to macroscopic scales. I combine experimental physics with numerical modeling to maintain a versatile approach to the fundamental questions in my research in physics.
</p>
<p>
Between 2020 and 2024, I carried out a doctoral thesis on the numerical simulation of confined Brownian motion {% cite millan2024thesis %}, a phenomenon describing the random motion of microparticles in a fluid, driven by thermal agitation. This study quantified the non-Gaussian nature of the displacement of such a particle when confined between two rigid walls (see Fig. 1), complementing an experimental study {% cite alexandre2022 %}. It also contributed to validating theoretical predictions through a substantial set of numerical simulations {% cite millan2023 %}. Code available on GitHub: <a href="https://github.com/ElodieMillan/Numerical_simulations_of_confined_brownian_motion" target="_blank">Numerical_simulations_of_confined_brownian_motion</a>. This allows for the study of rare events that are an integral part of our world—such as tornadoes, DNA mutations, or biological reproduction. Unlike more common occurrences, these rare events may be driven by enhanced diffusion within biological systems, which contributes to their emergence <a href="https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.132.117101" target="_blank">[V. Sposini et al., APS, 2024]</a> (see Fig. 2).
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


<!-- Colonne de droite : illustrations scientifiques -->
<div class="about-visual-box">

<!-- Illustration 1 : modifier le % dans style="width: ..." pour ajuster la taille -->
<img src="{{ '/assets/img/Plots/ThesisPlots.png' | relative_url }}" alt="Confined Brownian motion schematic" data-zoomable style="width: 85%; margin: 0 auto; display: block;">
<div class="about-visual-caption" style="margin-top: 0.5rem; margin-bottom: 1.5rem;">
<strong style="display: block; color: #e0e0e0; font-style: normal; margin-bottom: 0.25rem;">Fig. 1: Confined Brownian motion (PhD, 2020–2024)</strong>
<span style="display: block; text-align: justify; font-size: 0.85rem; line-height: 1.5;">
(a) Numerical trajectory of a confined microparticle and (b) its Gibbs-Boltzmann equilibrium height distribution. (c–d) Non-Gaussian displacement distributions at short and long times compared to theoretical predictions.
</span>
</div>

<!-- Illustration 2 : modifier le % dans style="width: ..." pour ajuster la taille -->
<img src="{{ '/assets/img/Plots/RareEvent.png' | relative_url }}" alt="Water microdroplets in PDMS" data-zoomable style="width: 80%; margin: 0 auto; display: block;">
<div class="about-visual-caption" style="margin-top: 0.5rem;">
<strong style="display: block; color: #e0e0e0; font-style: normal; margin-bottom: 0.25rem;">Fig. 2: Rare events</strong>
<span style="display: block; text-align: justify; font-size: 0.85rem; line-height: 1.5;">
Illustration of heavy-tailed probability distributions where rare events lead to faster diffusion at large displacements, relevant across soft matter, climate, and biological systems.
</span>
</div>

</div> <!-- ferme about-visual-box -->
</div> <!-- AJOUTER CETTE BALISE : ferme about-hero-grid -->






<!-- Exemple pour Academic Experiences -->
<div id="academic-experiences" class="sec-header-row">
<img src="{{ '/assets/img/Scientist.png' | relative_url }}" alt="Academic Experiences" class="sec-droplet-img" data-zoomable>
<h2 class="sec-heading">Academic Experiences</h2>
  </div>
  <div class="section-box">
  <div class="cards-grid-2">
  <!-- Vos cartes .info-card ici -->
  <div class="info-card">
<div>
<div class="info-card-top"><h4>Postdoctoral fellow</h4><span class="pill-date">2025 – Now</span></div>
<p class="info-card-desc">Coupled transport in nanoconfined electrolytes using a dynamic Surface Force Apparatus (dSFA), with Romain Lhermerout and Benjamin Cross.</p>
</div>
<p class="info-card-place">CNRS, Laboratoire Interdisciplinaire de Physique (<a href="https://liphy.univ-grenoble-alpes.fr/fr" target="_blank">LIPhy</a>), Univ. Grenoble-Alpes</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>Methodological &amp; disciplinary tutoring</h4><span class="pill-date">2025</span></div>
<p class="info-card-desc">Support for university students with specific needs and Python code tutoring.</p>
</div>
<p class="info-card-place">Cellule Phase, Univ. Bordeaux</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>Postdoctoral fellow</h4><span class="pill-date">2024</span></div>
<p class="info-card-desc">Microscopic and rheological study of water droplet inclusions in an elastomer (PDMS), with Thomas Salez and Yacine Amarouchene.</p>
</div>
<p class="info-card-place">CNRS, Laboratoire Ondes et Matière d'Aquitaine (<a href="https://www.loma.cnrs.fr/" target="_blank">LOMA</a>), Univ. Bordeaux</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>PhD Researcher</h4><span class="pill-date">2020 – 2024</span></div>
<p class="info-card-desc">Numerical simulations of confined Brownian motion between rigid walls, with Thomas Salez and Yacine Amarouchene.</p>
</div>
<p class="info-card-place">LOMA, Univ. Bordeaux</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>Teaching Assistant</h4><span class="pill-date">2020 – 2022</span></div>
<p class="info-card-desc">Tutorials and lab classes in physics and engineering (65h/year),</p>
<p class="info-card-desc">See <a href="#teaching">Teaching</a> for more details.</p>
</div>
<p class="info-card-place">UF de Physique et UF de Science de l'Ingénieur, Univ. Bordeaux</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>Research Internships </h4><span class="pill-date">2016 – 2020</span></div>
<p class="info-card-desc">Brownian particle near a wall (2020), Thomas Salez, <a href="https://www.loma.cnrs.fr/" target="_blank">LOMA</a>,</p>
<p class="info-card-desc">Active particles at interfaces (2018), Thomas Bickel , <a href="https://www.loma.cnrs.fr/" target="_blank">LOMA</a></p>
<p class="info-card-desc">Deuterated methanol in Orion Nebula (2017), Nathalie Brouillet, <a href="https://astrophy.u-bordeaux.fr/" target="_blank">Laboratoire d'Astrophysique de Bordeaux (LAB)</a>,</p>
<p class="info-card-desc">Laser simulations (2016), Jean-Christophe Delagnes, <a href="https://celia-bordeaux.cnrs.fr/" target="_blank">CEntre Lasers Intenses et Applications (CELIA)</a>.</p>
</div>
<p class="info-card-place">Univ. Bordeaux</p>
</div>

  </div>
</div>

<!-- Exemple pour Education -->
<div id="education" class="sec-header-row">
<img src="{{ '/assets/img/illustration_enseignement.jpg' | relative_url }}" alt="Education" class="sec-droplet-img" data-zoomable>
<h2 class="sec-heading">Education</h2>
</div>

<div class="section-box"> <!-- AJOUTER CETTE OUVERTURE -->
<div class="cards-grid-2">
  <div class="info-card">
  <div>
  <div class="info-card-top"><h4>Qualification de droit commun</h4><span class="pill-date">2025</span></div>
  <p class="info-card-desc">Eligible to apply to the bodies of French university professors and lecturers (Maître de Conférences).</p>
  </div>
  <p class="info-card-place">French National Council of Universities (CNU)</p>
  </div>
  
  <div class="info-card">
  <div>
  <div class="info-card-top"><h4>PhD in Physics: Lasers, Matter &amp; Nanosciences</h4><span class="pill-date">2020 – 2024</span></div>
  <p class="info-card-desc">Numerical simulations of confined Brownian motion.</p>
  </div>
  <p class="info-card-place">École Doctorale des Sciences de l'Ingénieur, Univ. Bordeaux</p>
  </div>
  
  <div class="info-card">
  <div>
  <div class="info-card-top"><h4>1st year of Master in Applied Mathematics</h4><span class="pill-date">2019 – 2020</span></div>
  <p class="info-card-desc">Numerical simulations, high-performance computation and partial differential equations.</p>
  </div>
  <p class="info-card-place">Univ.  Bordeaux</p>
  </div>
  
  <div class="info-card">
  <div>
  <div class="info-card-top"><h4>Master "Agrégation de Physique"</h4><span class="pill-date">2018 – 2019</span></div>
  <p class="info-card-desc">General physics and chemistry — Preparation for the French national competitive teaching exam.</p>
  </div>
  <p class="info-card-place">Univ. Bordeaux</p>
  </div>
  
  <div class="info-card">
  <div>
  <div class="info-card-top"><h4>Master's degree in Physics</h4><span class="pill-date">2017 – 2018</span></div>
  <p class="info-card-desc">Lasers, Matter and Nanosciences: Soft matter, Condensed Matter, Biophysics, Nanophysics &amp; Optics.</p>
  </div>
  <p class="info-card-place">Univ. Bordeaux</p>
  </div>

  <div class="info-card">
  <div>
  <div class="info-card-top"><h4>Third year of Bachelor's degree in Physics </h4><span class="pill-date">2015 – 2016</span></div>
  <p class="info-card-desc">Mechanic, Relativity, Quantum Physics, Mathematics for Physics, Nuclear Physics, Electronic, Electromagnetism, Fluids Physics, Numerical methods, Waves' optics and diffraction.</p>
  </div>
  <p class="info-card-place">Univ. Bordeaux</p>
  </div>
  
  <div class="info-card">
  <div>
  <div class="info-card-top"><h4>Two years of Bachelor's degree in Physics &amp; Chemistry</h4><span class="pill-date">2013 – 2014</span></div>
  <p class="info-card-desc">Thermodynamics, Atomic structure, Mechanics, Quantum Physics, Optic, Electronic, Organic Chemistry and Inorganic Chemistry.</p>
  </div>
  <p class="info-card-place">Univ. Bordeaux</p>
</div>
</div> <!-- AJOUTER CETTE FERMETURE -->

<!-- 4. FORMATIONS & TRAINING -->
<div id="training" class="sec-header-row">
<img src="{{ '/assets/img/font_fluide.png' | relative_url }}" alt="Formations & Training" class="sec-droplet-img" data-zoomable>
<h2 class="sec-heading">Formations &amp; Training</h2>
</div>
<div class="section-box">
<div class="cards-grid-2">

<div class="info-card">
<div>
<div class="info-card-top"><h4>WE Heraeus School</h4><span class="pill-date">2026</span></div>
<p class="info-card-desc">Nonequilibrium physics in nanoconfinement.</p>
</div>
<p class="info-card-place">Les Houches, France</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>Trainning University Pedagogy &amp; Group Dynamics</h4><span class="pill-date">2023</span></div>
<p class="info-card-desc">University pedagogy Course B (training through teaching, 2023,</p>
<p class="info-card-desc">Group dynamics in teaching situations, 2023.</p>
</div>
<p class="info-card-place">Univ. Bordeaux</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>Trainning Research Ethics &amp; Scientific Integrity</h4><span class="pill-date">2021 – 2023</span></div>
<p class="info-card-desc">Research ethic, Univ. Lyon, 2023,</p>
<p class="info-card-desc">Scientific integrity in research professions, 2021,</p>
<p class="info-card-desc">History &amp; epistemology of science seminars, 2021.</p>
</div>
<p class="info-card-place">Univ. Lyon &amp; Univ. Bordeaux</p>
</div>

</div>
</div>

<!-- 5. TEACHING -->
<div id="teaching" class="sec-header-row">
<img src="{{ '/assets/img/illustration_enseignement.jpg' | relative_url }}" alt="Teaching" class="sec-droplet-img" data-zoomable>
<h2 class="sec-heading">Teaching</h2>
</div>
<div class="section-box">
<div class="cards-grid-2">

<div class="info-card">
<div>
<div class="info-card-top"><h4>Teaching Assistant (65 hours)</h4><span class="pill-date">2021 – 2022</span></div>
<ul class="teaching-list">
<li><strong>Scientific complements for chemistry:</strong> Tutorials of mathematics methods (13 hours), 2nd year of Bachelor's Chemistry.</li>
<li><strong>Structures and vibrations:</strong> Tutorials and lab classes of vibrating mechanics (32 hours), 3rd year of Bachelor's IMSAT Engineering.</li>
<li><strong>Electromagnetism:</strong> Tutorials and lab classes of electrostatics and magnetostatics (16 hours), 3rd year of Bachelor's Physics.</li>
<li><strong>Mechanical system at equilibrium:</strong> Tutorials of calorimetry (16 hours), 1st year of Bachelor's IMSAT Engineering.</li>
</ul>
</div>
<p class="info-card-place">Univ. Bordeaux</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>Teaching Assistant (65 hours)</h4><span class="pill-date">2020 – 2021</span></div>
<ul class="teaching-list">
<li><strong>Scientific complements for chemistry:</strong> Tutorials of mathematics methods (13 hours), 2nd year of Bachelor's Chemistry.</li>
<li><strong>Structures and vibrations:</strong> Tutorials and lab classes of vibrating mechanics (32 hours), 3rd year of Bachelor's IMSAT Engineering.</li>
<li><strong>General Physics:</strong> Lab class in optics basics (12 hours), 1st year of Bachelor's Life and Earth Sciences.</li>
<li><strong>Thermodynamics and Relativity:</strong> Lab class of thermodynamics (8 hours), 2nd year of Bachelor's Physics.</li>
</ul>
</div>
<p class="info-card-place">Univ. Bordeaux</p>
</div>

</div>
</div>

<!-- 6. OTHER EXPERIENCES -->
<div id="other-experiences" class="sec-header-row">
<img src="{{ '/assets/img/art/CoverPNASLagoin.webp' | relative_url }}" alt="Other Experiences" class="sec-droplet-img" data-zoomable>
<h2 class="sec-heading">Other Experiences</h2>
</div>
<div class="section-box">
<div class="cards-grid-2">

<div class="info-card">
<div>
<div class="info-card-top"><h4>Scientific Illustration &amp; Graphic Design</h4><span class="pill-date">2021 – 2025</span></div>
<p class="info-card-desc">
  Creation of covers and logo design for scientific articles and research projects (see <a href="{{ '/art/' | relative_url }}">Artistic scientific works</a>).
</p>
</div>
<p class="info-card-place">LOMA, Univ. Bordeaux</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>Workshop Organization</h4><span class="pill-date">2020 – 2024</span></div>
<p class="info-card-desc">Organisation of poster sessions and laboratory events.</p>
</div>
<p class="info-card-place">LOMA, Univ. Bordeaux</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>Volunteering for the 80th anniversary of the CNRS</h4><span class="pill-date">2019</span></div>
<p class="info-card-desc">Scientific mediation and public outreach activities.</p>
</div>
<p class="info-card-place">CapSciences, Bordeaux</p>
</div>

<div class="info-card">
<div>
<div class="info-card-top"><h4>Volunteering to promote the physics sector</h4><span class="pill-date">2017 – 2022</span></div>
<p class="info-card-desc">"Forum des Masters", Interns conference, Doctoral school day.</p>
</div>
<p class="info-card-place">Univ. Bordeaux</p>
</div>

</div>
</div>


</div> <!-- ferme la colonne centrale -->
</div> <!-- ferme portfolio-layout -->
