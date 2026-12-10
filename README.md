
<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>La Fornace | Ristorante & Pizzeria</title>
<meta name="description" content="La Fornace, ristorante e pizzeria. Scopri il nostro menu e contattaci per prenotare.">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">

<style>
:root {
  --dark: #17251d;
  --green: #304b39;
  --cream: #f7f4ed;
  --gold: #c49a5a;
  --text: #343a34;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: 'DM Sans', sans-serif;
  background: var(--cream);
  color: var(--text);
}

header {
  position: absolute;
  top: 0;
  width: 100%;
  padding: 25px 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  z-index: 10;
  color: white;
}

.logo {
  font-family: 'Playfair Display', serif;
  font-size: 28px;
  letter-spacing: 2px;
}

nav {
  display: flex;
  gap: 30px;
}

nav a {
  color: white;
  text-decoration: none;
  font-size: 14px;
  transition: .3s;
}

nav a:hover {
  color: var(--gold);
}

.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding: 120px 10%;
  color: white;
  background:
  linear-gradient(90deg, rgba(10,20,14,.85), rgba(10,20,14,.35)),
  url('https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=2000&q=85') center/cover;
}

.hero-content {
  max-width: 700px;
}

.tag {
  color: var(--gold);
  letter-spacing: 4px;
  text-transform: uppercase;
  font-size: 12px;
  font-weight: 700;
}

h1 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(48px, 7vw, 88px);
  line-height: 1.08;
  margin: 22px 0;
}

.hero p {
  font-size: 17px;
  line-height: 1.8;
  color: #e6e6e6;
  max-width: 540px;
}

.btn {
  display: inline-block;
  margin-top: 32px;
  padding: 16px 30px;
  background: var(--gold);
  color: #171d17;
  text-decoration: none;
  font-weight: 700;
  letter-spacing: 1px;
  transition: .3s;
}

.btn:hover {
  background: white;
  transform: translateY(-3px);
}

section {
  padding: 100px 10%;
}

.section-title {
  text-align: center;
  margin-bottom: 55px;
}

.section-title span {
  color: var(--gold);
  text-transform: uppercase;
  letter-spacing: 3px;
  font-size: 12px;
  font-weight: 700;
}

.section-title h2 {
  font-family: 'Playfair Display', serif;
  font-size: 46px;
  color: var(--dark);
  margin-top: 12px;
}

.about {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 65px;
  align-items: center;
}

.about img {
  width: 100%;
  height: 480px;
  object-fit: cover;
}

.about h2 {
  font-family: 'Playfair Display', serif;
  font-size: 43px;
  color: var(--dark);
  margin: 15px 0 25px;
}

.about p {
  line-height: 1.9;
  color: #62685f;
  margin-bottom: 15px;
}

.menu-section {
  background: #eae6dc;
}

.menu-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 25px;
}

.menu-card {
  background: var(--cream);
  padding: 35px 28px;
  border-bottom: 3px solid var(--gold);
}

.menu-card h3 {
  font-family: 'Playfair Display', serif;
  font-size: 25px;
  color: var(--dark);
  margin-bottom: 22px;
}

.menu-item {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  padding: 15px 0;
  border-bottom: 1px solid #ddd8cc;
  font-size: 14px;
}

.menu-item strong {
  color: var(--green);
  white-space: nowrap;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
}

.gallery img {
  width: 100%;
  height: 260px;
  object-fit: cover;
  transition: .4s;
}

.gallery img:hover {
  transform: scale(1.02);
}

.booking {
  text-align: center;
  background: var(--dark);
  color: white;
}

.booking h2 {
  font-family: 'Playfair Display', serif;
  font-size: 48px;
  margin: 15px 0;
}

.booking p {
  color: #d1d6d0;
  line-height: 1.8;
}

.contact {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 50px;
}

.contact h2 {
  font-family: 'Playfair Display', serif;
  font-size: 40px;
  color: var(--dark);
  margin: 12px 0 25px;
}

.contact p {
  line-height: 2;
  color: #62685f;
}

.contact a {
  color: var(--green);
}

footer {
  background: #101a14;
  color: #c5ccc5;
  text-align: center;
  padding: 30px 15px;
  font-size: 13px;
}

footer strong {
  color: white;
  font-family: 'Playfair Display', serif;
  font-size: 20px;
}

@media(max-width: 800px) {
  header {
    padding: 20px 5%;
    flex-direction: column;
    gap: 18px;
  }

  nav {
    gap: 15px;
    flex-wrap: wrap;
    justify-content: center;
  }

  nav a {
    font-size: 12px;
  }

  .hero {
    padding: 150px 7% 80px;
    min-height: 85vh;
  }

  section {
    padding: 75px 7%;
  }

  .about, .contact {
    grid-template-columns: 1fr;
  }

  .menu-grid {
    grid-template-columns: 1fr;
  }

  .gallery {
    grid-template-columns: 1fr;
  }

  .about img {
    height: 330px;
  }

  .section-title h2 {
    font-size: 36px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">LA FORNACE.</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#chi-siamo">Chi siamo</a>
    <a href="#menu">Menu</a>
    <a href="#gallery">Galleria</a>
    <a href="#contatti">Contatti</a>
  </nav>
</header>

<main>
<section class="hero" id="home">
  <div class="hero-content">
    <span class="tag">Tradizione · Passione · Qualità</span>
    <h1>Il gusto della<br>vera tradizione.</h1>
    <p>Un luogo dove la passione per la cucina incontra ingredienti selezionati e sapori autentici. Vieni a vivere un'esperienza speciale.</p>
    <a href="#menu" class="btn">SCOPRI IL MENU</a>
  </div>
</section>

<section id="chi-siamo">
  <div class="about">
    <img src="https://images.unsplash.com/photo-1559339352-11d035aa65de?auto=format&fit=crop&w=1000&q=85" alt="Ambiente del ristorante">
    <div>
      <span class="tag">La nostra storia</span>
      <h2>La passione si sente in ogni piatto.</h2>
      <p>La Fornace nasce dall'amore per la buona cucina, dalla ricerca di ingredienti di qualità e dal desiderio di far sentire ogni ospite come a casa.</p>
      <p>Ogni giorno lavoriamo per offrire un'esperienza fatta di gusto, accoglienza e attenzione ai dettagli.</p>
      <a href="#contatti" class="btn">VIENI A TROVARCI</a>
    </div>
  </div>
</section>

<section class="menu-section" id="menu">
  <div class="section-title">
    <span>Le nostre proposte</span>
    <h2>Il Menu</h2>
  </div>

  <div class="menu-grid">
    <div class="menu-card">
      <h3>Antipasti</h3>
      <div class="menu-item"><span>Bruschette miste</span><strong>€ 8</strong></div>
      <div class="menu-item"><span>Tagliere della casa</span><strong>€ 14</strong></div>
      <div class="menu-item"><span>Caprese italiana</span><strong>€ 10</strong></div>
    </div>

    <div class="menu-card">
      <h3>Le Pizze</h3>
      <div class="menu-item"><span>Margherita</span><strong>€ 7</strong></div>
      <div class="menu-item"><span>Diavola</span><strong>€ 9</strong></div>
      <div class="menu-item"><span>Quattro formaggi</span><strong>€ 10</strong></div>
    </div>

    <div class="menu-card">
      <h3>Dolci</h3>
      <div class="menu-item"><span>Tiramisù</span><strong>€ 6</strong></div>
      <div class="menu-item"><span>Panna cotta</span><strong>€ 6</strong></div>
      <div class="menu-item"><span>Dolce del giorno</span><strong>€ 7</strong></div>
    </div>
  </div>
</section>

<section id="gallery">
  <div class="section-title">
    <span>La nostra cucina</span>
    <h2>Un'esperienza da gustare</h2>
  </div>

  <div class="gallery">
    <img src="https://images.unsplash.com/photo-1579751626657-72bc17010498?auto=format&fit=crop&w=800&q=85" alt="Pizza">
    <img src="https://images.unsplash.com/photo-1551183053-bf91a1d81141?auto=format&fit=crop&w=800&q=85" alt="Piatto italiano">
    <img src="https://images.unsplash.com/photo-1515003197210-e0cd7184f8b5?auto=format&fit=crop&w=800&q=85" alt="Pasta">
  </div>
</section>

<section class="booking">
  <span class="tag">Ti aspettiamo</span>
  <h2>La tua prossima serata<br>inizia qui.</h2>
  <p>Contattaci per informazioni e prenotazioni.</p>
  <a href="#contatti" class="btn">CONTATTACI</a>
</section>

<section id="contatti">
  <div class="contact">
    <div>
      <span class="tag">Dove siamo</span>
      <h2>Vieni a trovarci.</h2>
      <p><strong>La Fornace – Ristorante & Pizzeria</strong></p>
      <p>Indirizzo: da inserire</p>
      <p>Telefono: da inserire</p>
      <p>Email: da inserire</p>
    </div>

    <div>
      <span class="tag">Orari</span>
      <h2>Quando vuoi.</h2>
      <p>Da martedì a domenica</p>
      <p>Pranzo: 12:00 – 14:30</p>
      <p>Cena: 19:00 – 23:00</p>
      <p>Lunedì: chiuso</p>
    </div>
  </div>
</section>
</main>

<footer>
  <strong>LA FORNACE.</strong>
  <p>© 2026 La Fornace – Ristorante & Pizzeria</p>
  <p>Un progetto dimostrativo. Informazioni e prezzi da verificare.</p>
</footer>

</body>
</html>
