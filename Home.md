[text](url)Welcome to the lucahoneyflower.com wiki!
/site
 ├─ index.html
 ├─ /images
 │   ├─ hero.jpg
 │   ├─ print1.jpg
 │   ├─ print2.jpg
 │   ├─ foto1.jpg
 │   └─ foto2.jpg
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <title>Il Tuo Nome — Portfolio & Prints</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
<header>
  <nav>
    <div class="logo">IL TUO LOGO</div>
    <ul class="menu">
      <li><a href="#shop">Shop</a></li>
      <li><a href="#gallery">Gallery</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>
</header>

<section class="hero">
  <h1>Portfolio & Fine Art Prints</h1>
  <p>Esplora il mio mondo visivo</p>
  <a href="#shop" class="btn">Scopri Stampe</a>
</section>

<section id="shop">
  <h2>Shop Prints</h2>
  <div class="grid">
    <!-- inserisci le tue immagini -->
    <div class="item"><img src="stampa1.jpg" alt="Stampa 1"></div>
    <div class="item"><img src="stampa2.jpg" alt="Stampa 2"></div>
  </div>
</section>

<section id="gallery">
  <h2>Gallery</h2>
  <div class="grid">
    <div class="item"><img src="foto1.jpg" alt="Foto 1"></div>
    <div class="item"><img src="foto2.jpg" alt="Foto 2"></div>
  </div>
</section>

<section id="about">
  <h2>About Me</h2>
  <p>Biografia breve, stile personale, ispirazioni fotografiche...</p>
</section>

<section id="contact">
  <h2>Contact</h2>
  <p>Email: tuonome@email.com</p>
</section>

<footer>
  <p>&copy; 2026 Il tuo nome</p>
</footer>
</body>
</html>