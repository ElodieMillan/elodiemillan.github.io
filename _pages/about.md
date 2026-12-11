---
layout: about
title: home
permalink: /
subtitle: 

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false

news: false
selected_papers: false
social: true
---

<style>
  /* Masque l'en-tête et la photo par défaut d'al-folio sur la page d'accueil */
  .about .post-header,
  .about .profile {
    display: none !important;
  }

  /* 1. Bannière pleine largeur (sort du conteneur central de 930px) */
  .home-hero-banner {
    position: relative;
    width: 100vw;
    left: 50%;
    right: 50%;
    margin-left: -50vw;
    margin-right: -50vw;
    margin-top: -2.5rem;
    height: 410px;
    background-image: linear-gradient(rgba(15, 23, 35, 0.25), rgba(15, 23, 35, 0.35)),
                      url('{{ "/assets/img/Nico_PNAS_horizontale.png" | relative_url }}');
    background-size: cover;
    background-position: center;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
  }

  /* Contenu centré à l'intérieur de la bannière */
  .home-hero-content {
    width: 100%;
    max-width: 930px;
    padding: 0 2rem;
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: 2.2rem;
  }

  /* Votre nom en blanc aligné à droite face à la photo */
  .home-hero-title {
    color: #ffffff !important;
    font-size: 2.8rem;
    font-weight: 300;
    line-height: 1.2;
    text-align: right;
    text-shadow: 0 2px 12px rgba(0, 0, 0, 0.45);
    margin: 0;
  }

  /* Photo de profil avec forme organique (galet) comme sur votre capture */
  .home-hero-avatar {
    width: 175px;
    height: 205px;
    object-fit: cover;
    border-radius: 42% 58% 60% 40% / 45% 42% 58% 55%;
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.35);
    border: 2px solid rgba(255, 255, 255, 0.25);
    flex-shrink: 0;
  }

  /* 2. Grand titre centré sous la bannière */
  .home-subtitle-section {
    text-align: center;
    margin: 3rem auto 2.5rem auto;
    max-width: 720px;
  }

  .home-subtitle-section h2 {
    font-size: 2.6rem;
    font-weight: 700;
    letter-spacing: -0.02em;
    color: #9adbbf !important; /* Votre vert clair */
    margin-bottom: 1.5rem;
  }

  .home-subtitle-section p {
    text-align: left;
    font-size: 1.05rem;
    line-height: 1.75;
    margin-bottom: 1.2rem;
  }

  /* Adaptation mobile */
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
    .home-subtitle-section h2 {
      font-size: 2rem;
    }
  }
</style>

<!-- Bannière pleine largeur avec gouttes, titre et photo -->
<div class="home-hero-banner">
  <div class="home-hero-content">
    <h1 class="home-hero-title">Élodie MILLAN,<br>PhD.</h1>
    <img src="{{ '/assets/img/prof_pic.jpg' | relative_url }}" alt="Élodie Millan" class="home-hero-avatar">
  </div>
</div>

<!-- Section de présentation centrée -->
<div class="home-subtitle-section">
  <h2>Soft matter physics</h2>

  <p>
    Hello, I am <strong>Élodie</strong>, Doctor in soft matter physics and statistical physics. Welcome to my personal website, dedicated to my professional activities.
  </p>

  <p>
    This is a space dedicated to sharing my research, publications, and activities related to physics. You can also contact me via the form below.
  </p>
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

