---
layout: page
permalink: /artistic-works/
title: Scientific artistic works
nav: true
nav_order: 4
---

<style>
  /* Couleur lilas clair pour les liens des légendes */
  .caption a {
    color: #c8a2ff; /* Lilas lumineux très lisible sur fond sombre */
    text-decoration: none;
    font-weight: 500;
    transition: color 0.2s ease;
  }

  /* Couleur au survol de la souris */
  .caption a:hover {
    color: #e4ccff; /* Lilas encore plus clair */
    text-decoration: underline;
  }
  
  /* Masquer l'en-tête standard d'al-folio pour utiliser notre bannière personnalisée */
  .post-header {
    display: none;
  }

  /* Conteneur principal de l'en-tête artistique */
  .art-hero {
    position: relative;
    margin-bottom: 4rem;
    padding-top: 2rem;
  }

  /* Image de bannière en arrière-plan à droite */
  .art-hero-banner {
    width: 72%;
    margin-left: auto;
    height: 310px;
    object-fit: cover;
    display: block;
    border-radius: 4px;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
  }

  /* Carte dégradée violet-vert qui chevauche l'image à gauche */
  .art-hero-card {
    position: relative;
    width: 56%;
    margin-top: -230px; /* Crée le chevauchement vertical */
    background: linear-gradient(160deg, #dcd2eb 0%, #d4d3e3 50%, #c8d5cf 100%);
    padding: 2.8rem 3rem;
    border-radius: 4px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.07);
    z-index: 2;
    color: #222222;
  }

  .art-hero-card h1 {
    font-size: 2.4rem;
    font-weight: 300;
    line-height: 1.2;
    margin-bottom: 1.2rem;
    color: #1f1f1f;
  }

  .art-hero-card p {
    text-align: justify;
    font-size: 0.92rem;
    line-height: 1.65;
    margin-bottom: 0;
    color: #2c2c2c;
  }

  /* Adaptation automatique pour les écrans de téléphone */
  @media (max-width: 768px) {
    .art-hero-banner {
      width: 100%;
      height: 200px;
    }
    .art-hero-card {
      width: 92%;
      margin: -50px auto 0 auto;
      padding: 1.8rem;
    }
    .art-hero-card h1 {
      font-size: 1.8rem;
    }
  }
</style>

<!-- En-tête avec bannière et encart dégradé violet/vert -->
<div class="art-hero">
  <img src="{{ '/assets/img/font_fluide.png' | relative_url }}" 
       alt="Scientific artistic works banner" 
       class="art-hero-banner">
  
  <div class="art-hero-card">
    <h1>Scientific artistic works</h1>
    <p>
      One of my other passions is design and drawing. Mixing art and science is very important to me because a message is better shared when accompanied by an illustration, whether for the peers or the general public. I have gathered on this page, all of my designs and article covers that I have made. Click to see the full images.
    </p>
  </div>
</div>

<!-- Galerie des œuvres -->
<div class="row">
  <!-- Œuvre -->
  <div class="col-sm-6 mt-3 mb-4">
    <img src="{{ '/assets/img/art/CoverPNASLagoin.webp' | relative_url }}" class="img-fluid rounded z-depth-1" data-zoomable alt="Cover Lagoin">
    <div class="caption mt-2" style="text-align: justify;">
      <strong>Illustration:</strong> Dispersion of swimming microalgae under flow conditions, <a href="https://cnrs.fr" target="_blank">CNRS Physique, January 2026</a>.<br>
      <a href="https://www.pnas.org/doi/10.1073/pnas.2519691122" target="_blank">M. Lagoin, J. Lacherez, G. de Tournemire, A. Badr, Y. Amarouchene, A. Allard, & T. Salez, Enhanced dispersion of active microswimmers in confined flows, Proc. Natl. Acad. Sci. U.S.A. 122 (50) e2519691122, (2025).</a>
    </div>
  </div>

  <!-- Œuvre -->
  <div class="col-sm-6 mt-3 mb-4">
    <img src="{{ '/assets/img/art/Nico_PNAS.webp' | relative_url }}" class="img-fluid rounded z-depth-1" data-zoomable alt="Cover Farés">
    <div class="caption mt-2" style="text-align: justify;">
      <strong>Illustration:</strong> "Gouttes, plis et plancton : la matière condensée dans tous ses états", <a href="https://pourlascience.fr" target="_blank">Pour la Science, November 2026</a>.<br>
      <a href="https://www.pnas.org/doi/10.1073/pnas.2411956121" target="_blank">N. Fares, M. Lavaud, Z. Zhang, A. Jha, Y. Amarouchene, & T. Salez, Observation of Brownian elastohydrodynamic forces acting on confined soft colloids, Proc. Natl. Acad. Sci. U.S.A. 121 (42).</a>
    </div>
  </div>

  <!-- Œuvre -->
  <div class="col-sm-6 mt-3 mb-4">
    <img src="{{ '/assets/img/art/EmetbrownLogo.webp' | relative_url }}" class="img-fluid rounded z-depth-1" data-zoomable alt="Logo EmetBrown">
    <div class="caption mt-2" style="text-align: justify;">
      <strong>Logo "EMetBrown"</strong> project: "Brownian Motion near Soft Interfaces", January 2021.<br> 
      <a href="https://www.inp.cnrs.fr/fr/personne/thomas-salez-0" target="_blank">Thomas Salez, ERC Consolidator, Laboratoire Ondes et Matière d'Aquitaine, Univ. Bordeaux, 2023 - 2027.</a>
    </div>
  </div>

  <!-- Œuvre -->
  <div class="col-sm-6 mt-3 mb-4">
    <img src="{{ '/assets/img/art/bifftannenLogo.webp' | relative_url }}" class="img-fluid rounded z-depth-1" data-zoomable alt="Logo Bifftannen">
    <div class="caption mt-2" style="text-align: justify;">
      <strong>Logo "Bifftannen"</strong> project: "Bio-physico-chemical Insights by Fluorescence-free Flow-induced Taylor Analysis using Neuronal Networks for Ensembles of Nanoparticles", December 2025.<br> 
      <a href="https://www.inp.cnrs.fr/fr/personne/thomas-salez-0" target="_blank">Thomas Salez, ERC Proof of Concept, Laboratoire Ondes et Matière d'Aquitaine, Univ. Bordeaux, 2026 - 2027.</a>
    </div>
  </div>

  <!-- Œuvre -->
  <div class="col-sm-6 mt-3 mb-4">
    <img src="{{ '/assets/img/art/Cover_Jha.webp' | relative_url }}" class="img-fluid rounded z-depth-1" data-zoomable alt="Cover Jha">
    <div class="caption mt-2" style="text-align: justify;">
      <strong>Illustration"</strong>: Inside front cover for Soft Matter journal, January 2025.<br> 
      <a href="https://pubs.rsc.org/sm/article/21/5/784/913071/Inside-front-cover" target="_blank">A. Jha, Y. Amarouchene, T. Salez, Taylor's swimming sheet near a soft boundary, Soft Matter, 2025,21, 826-834</a>
    </div>
  </div>
  
</div>
