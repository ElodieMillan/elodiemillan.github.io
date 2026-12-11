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
    object-position: 50% 20%;
    filter: brightness(0.8);
    z-index: 1;
  }

  /* Positionné tout à droite et à 1/3 du haut de la bannière */
  .home-hero-content {
    position: absolute;
    top: 28%; /* Place le bloc au tiers supérieur */
    right: 3.5rem; /* Colle le bloc à droite (ajustez la marge ici) */
    z-index: 2;
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: 2rem;
  }

  @media (max-width: 768px) {
  .home-hero-banner {
    height: auto;
    padding: 3rem 1rem;
    display: flex;
    justify-content: center;
  }
  .home-hero-content {
    position: absolute;
    top: 16%;
    right: 3.5rem;
    z-index: 2;
    display: flex;
    align-items: center;
    justify-content: flex-end;
  }
  .home-hero-title {
    text-align: center;
    font-size: 2.1rem;
  }
  .home-hero-avatar {
    width: 310px !important;
    height: 360px !important;
    max-width: none !important;
    max-height: none !important;
    object-fit: cover !important;
    border-radius: 42% 58% 60% 40% / 45% 42% 58% 55% !important;
    box-shadow: 0 12px 35px rgba(0, 0, 0, 0.5);
    border: 2px solid rgba(255, 255, 255, 0.35);
    flex-shrink: 0;
  }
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
    color: #c8a2ff !important;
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
    width: 245px;
    height: 285px;
    object-fit: cover;
    border-radius: 42% 58% 60% 40% / 45% 42% 58% 55%;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
    border: 2px solid rgba(255, 255, 255, 0.3);
    flex-shrink: 0;
    }
  }
</style>

<!-- Bannière pleine largeur -->
<div class="home-hero-banner">
  <!-- Vérifiez bien si le dossier est /assets/img/ ou /assets/img/art/ -->
  <img src="{{ '/assets/img/Nico_PNAS_horizontale.webp' | relative_url }}" alt="Bannière gouttes" class="home-hero-bg">
  
  <div class="home-hero-content">
    <img src="{{ '/assets/img/prof_pic.jpg' | relative_url }}" alt="Élodie Millan" class="home-hero-avatar" style="width: 310px !important; height: 360px !important; max-width: none !important;">
  </div>
</div>

<div class="home-subtitle-section">
<h2 style="background: linear-gradient(90deg, #c8a2ff 0%, #9adbbf 100%); -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent; display: inline-block;">Soft matter physics & Nanofluidics</h2>
<p style="text-align: justify; font-size: 1.18rem; line-height: 1.8; margin-bottom: 1.2rem;">
Hello, I am <strong>Élodie</strong>, Doctor in soft matter physics and statistical physics. Welcome to my personal website, dedicated to my professional activities.
</p>
<p style="text-align: justify; font-size: 1.18rem; line-height: 1.8; margin-bottom: 1.2rem;">
This is a space dedicated to sharing my research works, publications, and activities related to physics.
</p>
<p style="text-align: justify; font-size: 1.18rem; line-height: 1.8; margin-bottom: 0;">
You can also contact me via the contact form at the bottom of the page.
</p>
</div>



<hr class="my-5">
<div style="max-width: 620px; margin: 0 auto 4rem auto;">
<h2 style="text-align: center; color: #9adbbf; margin-bottom: 1.8rem;">Contact me</h2>
<form action="https://formspree.io" method="POST" style="display: flex; flex-direction: column; gap: 1.1rem;">
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 1rem;">
<div>
<label for="firstName" style="display: block; margin-bottom: 0.35rem; font-size: 0.95rem;">First Name</label>
<input type="text" id="firstName" name="first_name" required style="width: 100%; padding: 0.6rem 0.85rem; border-radius: 6px; border: 1px solid #424246; background-color: rgba(255,255,255,0.05); color: inherit;">
</div>
<div>
<label for="lastName" style="display: block; margin-bottom: 0.35rem; font-size: 0.95rem;">Last Name</label>
<input type="text" id="lastName" name="last_name" required style="width: 100%; padding: 0.6rem 0.85rem; border-radius: 6px; border: 1px solid #424246; background-color: rgba(255,255,255,0.05); color: inherit;">
</div>
</div>
<div>
<label for="email" style="display: block; margin-bottom: 0.35rem; font-size: 0.95rem;">Email</label>
<input type="email" id="email" name="email" required style="width: 100%; padding: 0.6rem 0.85rem; border-radius: 6px; border: 1px solid #424246; background-color: rgba(255,255,255,0.05); color: inherit;">
</div>
<div>
<label for="subject" style="display: block; margin-bottom: 0.35rem; font-size: 0.95rem;">Subject</label>
<input type="text" id="subject" name="_subject" required style="width: 100%; padding: 0.6rem 0.85rem; border-radius: 6px; border: 1px solid #424246; background-color: rgba(255,255,255,0.05); color: inherit;">
</div>
<div>
<label for="message" style="display: block; margin-bottom: 0.35rem; font-size: 0.95rem;">Leave a message</label>
<textarea id="message" name="message" rows="5" required style="width: 100%; padding: 0.6rem 0.85rem; border-radius: 6px; border: 1px solid #424246; background-color: rgba(255,255,255,0.05); color: inherit;"></textarea>
</div>
<div style="text-align: center; margin-top: 0.5rem;">
<button type="submit" style="background-color: #9adbbf; color: #1c1c1d; font-weight: 600; padding: 0.65rem 2.2rem; border: none; border-radius: 6px; cursor: pointer;">Submit</button>
</div>
</form>
</div>
