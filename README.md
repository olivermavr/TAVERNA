<!doctype html>
<html lang="sv">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Taverna Oliver - god mat, härlig stämning och minnesvärda stunder. Boka bord hos oss idag.">
  <meta name="theme-color" content="#84212d">
  <title>Taverna Oliver</title>
  <link rel="icon" type="image/png" href="TavernaOliver.png">

  <style>
    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      color: #111;
      background: #f5eee6;
      line-height: 1.6;
    }

    .hoppa {
      position: absolute;
      left: 16px;
      top: -60px;
      background: #84212d;
      color: white;
      padding: 10px 16px;
      border-radius: 0 0 8px 8px;
      z-index: 100;
      text-decoration: none;
      font-weight: bold;
    }

    .hoppa:focus {
      top: 0;
    }

    .sida {
      max-width: 800px;
      margin: auto;
      padding: 0 16px;
      position: relative;
      z-index: 1;
    }

    /* Pelarna på sidorna */
    .pelare {
      position: fixed;
      top: 0;
      width: 200px;
      height: 100vh;
      z-index: 0;
      pointer-events: none;
    }

    .vanster {
      left: 0;
    }

    .hoger {
      right: 0;
    }

    /* Menyn */
    .meny {
      background: #e0d3bd;
      border-bottom: 3px solid #84212d;
      position: sticky;
      top: 0;
      z-index: 10;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
    }

    .meny-inne {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 0;
    }

    .logo img {
      width: 84px;
      height: 42px;
      object-fit: contain;
      transition: transform 0.3s;
    }

    .logo:hover img {
      transform: scale(1.06);
    }

    nav ul {
      display: flex;
      gap: 10px;
      list-style: none;
      padding: 0;
      margin: 0;
    }

    nav a {
      display: block;
      padding: 8px 10px;
      text-decoration: none;
      color: #111;
      font-weight: bold;
      border-radius: 5px;
      transition: background 0.25s, color 0.25s;
    }

    nav a:hover,
    nav a.aktiv {
      background: #84212d;
      color: white;
    }

    a:focus-visible,
    button:focus-visible {
      outline: 3px solid #84212d;
      outline-offset: 2px;
    }

    .knapp {
      display: none;
      background: none;
      border: none;
      color: #84212d;
      font-size: 28px;
      cursor: pointer;
    }

    /* Rubriken */
    .rubrik {
      text-align: center;
      padding: 20px 0;
    }

    .rubrik h1 {
      color: #84212d;
      font-family: Arial, ;
      font-size: 2.4rem;
      text-shadow: 1px 1px 0 #f5eee6;
    }

    /* Innehållet */
    .innehall {
      background: #e0d3bd;
      padding: 25px;
      border: 1px solid #c7b69e;
      border-radius: 12px;
      box-shadow: 0 6px 18px rgba(81, 70, 60, 0.18);
      animation: tona 0.8s ease both;
    }

    h3 {
      color: #84212d;
      border-bottom: 2px solid #84212d;
      padding-bottom: 6px;
      margin-top: 25px;
    }

    p {
      font-size: 17px;
    }

    /* Bilder */
    .bild {
      display: block;
      width: 100%;
      max-width: 665px;
      height: auto;
      margin: 20px auto;
      border: 3px solid #f5eee6;
      border-radius: 10px;
      transition: transform 0.4s, box-shadow 0.4s;
    }

    .bild:hover {
      transform: scale(1.02);
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.25);
    }

    /* Maträtterna */
    .matratter {
      background: #84212d;
      color: white;
      padding: 20px;
      margin: 20px 0;
      border-radius: 10px;
      text-align: center;
      box-shadow: 0 4px 12px rgba(132, 33, 45, 0.35);
    }

    .matratter h3 {
      color: white;
      border: none;
      margin-top: 0;
    }

    .matratter p {
      margin: 10px 0;
      padding: 6px 10px;
      border-radius: 6px;
      transition: background 0.25s, transform 0.25s;
    }

    .matratter p:hover {
      background: rgba(255, 255, 255, 0.15);
      transform: translateX(4px);
    }

    /* Tillbaka till toppen */
    .upp {
      position: fixed;
      right: 20px;
      bottom: 20px;
      width: 46px;
      height: 46px;
      border: none;
      border-radius: 50%;
      background: #84212d;
      color: white;
      font-size: 22px;
      cursor: pointer;
      opacity: 0;
      visibility: hidden;
      transform: translateY(10px);
      transition: opacity 0.3s, transform 0.3s, visibility 0.3s;
      z-index: 20;
    }

    .upp.syns {
      opacity: 1;
      visibility: visible;
      transform: none;
    }

    /* Sidfoten */
    .fot {
      text-align: center;
      color: #51463c;
      border-top: 2px solid #c7b69e;
      margin-top: 25px;
      padding: 20px 0;
    }

    @keyframes tona {
      from {
        opacity: 0;
        transform: translateY(15px);
      }

      to {
        opacity: 1;
        transform: none;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      * {
        animation: none !important;
        transition: none !important;
        scroll-behavior: auto !important;
      }
    }

    @media print {
      .meny,
      .pelare,
      .upp {
        display: none;
      }

      body {
        background: white;
      }
    }

    /* Mobil */
    @media (max-width: 900px) {
      .pelare {
        display: none;
      }

      .knapp {
        display: block;
      }

      .meny-inne nav {
        position: absolute;
        top: 100%;
        left: 0;
        right: 0;
        background: #e0d3bd;
      }

      nav ul {
        display: none;
        flex-direction: column;
        gap: 0;
      }

      nav ul.visa {
        display: flex;
      }

      nav a {
        padding: 12px;
        border-top: 1px solid #c7b69e;
      }

      .rubrik h1 {
        font-size: 1.8rem;
      }

      .innehall {
        padding: 15px;
      }
    }

    @media (max-width: 500px) {
      .rubrik h1 {
        font-size: 1.5rem;
      }

      p {
        font-size: 16px;
      }

      .matratter {
        padding: 12px;
      }
    }

       
.sociala {
  text-align: center;
  padding: 20px;
  margin-top: 20px;
  border-top: 2px solid #c7b69e;
}

.sociala p {
  color: #51463c;
  font-weight: bold;
}

.sociala img {
  width: 35px;
  height: 35px;
  object-fit: contain;
  margin: 8px;
  transition: transform 0.3s;
}

.sociala img:hover {
  transform: scale(1.15);
}
  </style>
</head>

<body>

  <a class="hoppa" href="#innehall">Hoppa till innehållet</a>

  <img class="pelare vanster" src="pelare.png" alt="">
  <img class="pelare hoger" src="pelare.png" alt="">

  <div class="meny">
    <div class="sida meny-inne">

      <a class="logo" href="Hem.html">
        <img src="TavernaOliver.png" alt="Taverna Oliver">
      </a>

      <button class="knapp" aria-label="Öppna menyn"
        aria-expanded="false" aria-controls="huvudmeny">☰</button>

      <nav aria-label="Huvudmeny">
        <ul id="huvudmeny">
          <li><a href="Hem.html">Hem</a></li>
          <li><a href="Boka.html">Boka bord</a></li>
          <li><a href="Om.html">Om oss</a></li>
          <li><a href="Kontakt.html">Kontakt</a></li>
          <li><a href="Meny.html">Meny</a></li>
        </ul>
      </nav>

    </div>
  </div>

  <div class="sida">

    <header class="rubrik">
      <h1>Välkommen till Taverna Oliver</h1>
    </header>

    <main class="innehall" id="innehall">

      <img class="bild" src="Bord.png" width="665" height="443"
        alt="Borden på Taverna Oliver">

      <section>
        <h3>Vår restaurang</h3>
        <p>
          Välkommen till Taverna Oliver, en plats för god mat,
          härlig stämning och minnesvärda stunder! Hos oss kan du
          njuta av smakrika rätter tillsammans med familj och vänner
          i en varm och trivsam miljö. Oavsett om du vill äta en god
          middag, fira något speciellt eller bara koppla av med något
          riktigt gott, finns vi här för dig. Kom för maten, stanna
          för stämningen och lämna med ett leende!
        </p>
      </section>

      <section>
        <h3>Våra mest populära rätter</h3>

        <div class="matratter">
          <h3>Våra favoriter</h3>
          <p>Gyros med pommes och tzatziki - 159 kr</p>
          <p>Mix Grill - 219 kr</p>
          <p>Calamari med tzatziki - 179 kr</p>
        </div>

        <img class="bild" src="ratter.png" loading="lazy"
          alt="Mix Grill, gyros och calamari">
      </section>

    </main>

    <footer class="fot">
      <div class="sociala">
  <p>Följ oss på sociala medier</p>

  <img src="insta.png" alt="Instagram">
  <img src="tiktok.png" alt="TikTok">
  
</div>
      
      <small>
        &copy; <span id="year">2026</span>
        Taverna Oliver. Alla rättigheter förbehållna.
      </small>
    </footer>

  </div>

  <button class="upp" aria-label="Till toppen">↑</button>

  <script>
    document.getElementById("year").textContent =
      new Date().getFullYear();

    const knapp = document.querySelector(".knapp");
    const meny = document.getElementById("huvudmeny");
    const lankar = meny.querySelectorAll("a");
    const upp = document.querySelector(".upp");

    function stangMeny() {
      meny.classList.remove("visa");
      knapp.setAttribute("aria-expanded", "false");
      knapp.setAttribute("aria-label", "Öppna menyn");
      knapp.textContent = "☰";
    }

    knapp.addEventListener("click", function() {
      const oppen = meny.classList.toggle("visa");

      knapp.setAttribute("aria-expanded", oppen);
      knapp.setAttribute("aria-label",
        oppen ? "Stäng menyn" : "Öppna menyn");
      knapp.textContent = oppen ? "✕" : "☰";
    });

    document.addEventListener("keydown", function(e) {
      if (e.key === "Escape") {
        stangMeny();
      }
    });

    document.addEventListener("click", function(e) {
      if (!e.target.closest(".meny")) {
        stangMeny();
      }
    });

    window.addEventListener("resize", function() {
      if (window.innerWidth > 900) {
        stangMeny();
      }
    });

    const sida = location.pathname.split("/").pop() || "Hem.html";

    lankar.forEach(function(lank) {
      if (lank.getAttribute("href") === sida) {
        lank.classList.add("aktiv");
        lank.setAttribute("aria-current", "page");
      }
    });

    window.addEventListener("scroll", function() {
      upp.classList.toggle("syns", window.scrollY > 300);
    });

    upp.addEventListener("click", function() {
      window.scrollTo({ top: 0, behavior: "smooth" });
    });
  </script>

</body>
</html>
