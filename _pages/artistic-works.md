---
layout: page
permalink: /artistic-works/
title: Scientific artistic works
nav: true
nav_order: 4
---

<style>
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
  <img src="{{ '/assets/img/art/banniere.jpg' | relative_url }}" 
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
  <!-- Œuvre 1 -->
  <div class="col-sm-6 mt-3 mb-4">
    <img src="{{ '/assets/img/art/CoverPNASLagoin.webp' | relative_url }}" class="img-fluid rounded z-depth-1" data-zoomable alt="Cover Lagoin">
    <div class="caption mt-2" style="text-align: justify;">
      <strong>Illustration:</strong> Dispersion of swimming microalgae under flow conditions, <a href="https://cnrs.fr" target="_blank">CNRS Physique, January 2026</a>.
    </div>
  </div>

  <!-- Œuvre 2 -->
  <div class="col-sm-6 mt-3 mb-4">
    <img src="{{ '/assets/img/art/bullesPNAS.png' | relative_url }}" class="img-fluid rounded z-depth-1" data-zoomable alt="Cover Farés">
    <div class="caption mt-2" style="text-align: justify;">
      <strong>Illustration:</strong> "Gouttes, plis et plancton : la matière condensée dans tous ses états", <a href="https://pourlascience.fr" target="_blank">Pour la Science, November 2026</a>.
    </div>
  </div>
</div>
