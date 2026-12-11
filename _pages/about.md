---
layout: about
title: home
permalink: /

news: false
selected_papers: false
social: true
---

<style>
  /* Masque l'en-tête par défaut d'al-folio */
  .post-header {
    display: none !important;
  }

  /* 1. Bannière pleine largeur */
  .home-hero-banner {
    position: relative;
    width: 100vw;
    left: 50%;
    right: 50%;
    margin-left: -50vw;
    margin-right: -50vw;
    margin-top: -2.5rem;
    height: 410px;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
  }

  /* Image de fond pleine largeur */
   .home-hero-bg {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    /* Ajuste le recadrage : 1ère valeur = gauche/droite, 2ème valeur = haut/bas */
    object-position: 50% 35%;
    filter: brightness(0.8);
    z-index: 1;
  }

  /* Contenu centré par-dessus l'image */
  .home-hero-content {
    position: relative;
    z-index: 2;
    width: 100%;
    max-width: 930px;
    padding: 0 2rem;
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: 2.2rem;
  }

  .home-hero-title {
    color: #ffffff !important;
    font-size: 2.8rem;
    font-weight: 300;
    line-height: 1.2;
    text-align: right;
    text-shadow: 0 2px 12px rgba(0, 0, 0, 0.55);
    margin: 0;
  }

  .home-hero-avatar {
    width: 175px;
    height: 205px;
    object-fit: cover;
    border-radius: 42% 58% 60% 40% / 45% 42% 58% 55%;
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.35);
    border: 2px solid rgba(255, 255, 255, 0.25);
    flex-shrink: 0;
  }

  /* Grand titre centré sous la bannière */
  .home-subtitle-section {
    text-align: center;
    margin: 3rem auto 2.5rem auto;
    max-width: 720px;
  }

  .home-subtitle-section h2 {
    font-size: 2.6rem;
    font-weight: 700;
    letter-spacing: -0.02em;
    color: #9adbbf !important;
    margin-bottom: 1.5rem;
  }

  .home-subtitle-section p {
    text-align: left;
    font-size: 1.05rem;
    line-height: 1.75;
    margin-bottom: 1.2rem;
  }

  @media (max-width: 768px) {
    .home-hero-banner {
      height: auto;
      padding: 3rem 1rem;
    }
    .home-hero-content {
      flex-direction: column-reverse;
      justify-content: center;
      text-align: center;
      gap: 1.2rem;
    }
    .home-hero-title {
      text-align: center;
      font-size: 2.1rem;
    }
    .home-hero-avatar {
      width: 145px;
      height: 170px;
    }
  }
</style>

<!-- Bannière pleine largeur -->
<div class="home-hero-banner">
  <!-- Vérifiez bien si le dossier est /assets/img/ ou /assets/img/art/ -->
  <img src="{{ '/assets/img/Nico_PNAS_horizontale.webp' | relative_url }}" alt="Bannière gouttes" class="home-hero-bg">
  
  <div class="home-hero-content">
    <h1 class="home-hero-title">Élodie MILLAN,<br>PhD.</h1>
    <img src="{{ '/assets/img/prof_pic.jpg' | relative_url }}" alt="Élodie Millan" class="home-hero-avatar">
  </div>
</div>




<hr class="my-5">
<h2>Contact me</h2>
<form action="https://formspree.io/f/mdezazly" method="POST" class="mt-4">
  <div class="form-row">
    <div class="form-group col-md-6">
      <label for="firstName">First Name</label>
      <input type="text" class="form-control" id="firstName" name="first_name" required>
    </div>
    <div class="form-group col-md-6">
      <label for="lastName">Last Name</label>
      <input type="text" class="form-control" id="lastName" name="last_name" required>
    </div>
  </div>
  <div class="form-group">
    <label for="email">Email</label>
    <input type="email" class="form-control" id="email" name="email" required>
  </div>
  <div class="form-group">
    <label for="subject">Subject</label>
    <input type="text" class="form-control" id="subject" name="_subject" required>
  </div>
  <div class="form-group">
    <label for="message">Leave a message</label>
    <textarea class="form-control" id="message" name="message" rows="5" required></textarea>
  </div>
  <button type="submit" class="btn btn-primary">Submit</button>
</form>

