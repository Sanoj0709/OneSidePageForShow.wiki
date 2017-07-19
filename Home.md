<!DOCTYPE html>
<html>
  <head>
    <title>Jonas | Website</title>
    <meta charset="utf-8">
    <link rel="stylesheet"  type="text/css" href="style.css">
    <link href="https://fonts.googleapis.com/css?family=Roboto:500" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css?family=Roboto+Slab" rel="stylesheet">

  </head>

  <body>

    <!--- HEADER ---------->

    <header>
      <div>
        <a href="#" id="logo">
          <img src="img/logo.png" alt="Jonas Logo">
        </a>
      </div>

      <nav id="main-nav">
        <ul>
          <li><a href="#home">Home</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#work">Work</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>
    </header>

    <!--- HOME ---------->

    <section id="home">
      <hr>
      <h1>Jonas</h1>
      <h2>Schüler &amp; Programmierer</h2>
      <a href="#about">
        <img src="img/pfeil.png" alt="Pfeil">
      </a>
    </section>

    <!--- ÜBER MICH ---------->

    <section id="about">
      <h3>About</h3>
      <hr>
      <img src="img/avatar.png" alt="Avatar">
      <h4>Jonas</h4>
      <p>Jonas ist zwölf Jahre alt und geht in die 7 Klasse eines Gymnasiums.</p>
      <p>Er hat programmieren mit ende 10 angefangen.</p>
      <p>Da er immer schon Websites programmieren lernen wollte,</p>
      <p>ging er ab der 6. Klasse in die Informatik-AG.</p>
    </section>

    <!--- WORK-Wie alles began ---------->

    <section id="work">
      <h3>So begann alles</h3>
      <hr>

      <div id="work-starting">
        <ul>
          <li>
            <a href="https://www.amazon.de/Programmieren-supereasy-Einfacher-Einstieg-SCRATCH/dp/3831027005/ref=sr_1_1?ie=UTF8&qid=1499706759&sr=8-1&keywords=programmieren+supereasy">
              <img src="img/Programmieren-supereasy.jpg" alt="Buch:Programmieren-supereasy">
            </a>
          </li>
        </ul>
      </div>

      <p>Mit diesem Buch begann alles und man lernte durch Scratch und Python sehr schnell das einfache Programmieren.</p>
      <p>Nach nicht alzu langer Zeit wurde es aber langweilig, da es ziehmlich einfach gehalten war.</p>

    </section>

    <!--- KONTAKT ---------->

    <section id="contact">
      <h3>Kontakt</h3>
      <hr>

      <form>
        <input class="input_text" type="email" tabindex="1" placeholder="E-Mail"><br>
        <input class="input_text" type="text" tabindex="2" placeholder="Betreff"><br>
        <textarea class="input_text" tabindex="3" placeholder="Nachricht"></textarea><br>
        <input class="button" type="submit">
      </form>
    </section>

    <!--- FOOTER ---------->

    <footer>
      <p>
        &copy; 2017 Jonas
      </p>
    </footer>

  </body>
</html>

