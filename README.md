body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: white;
  color: black;
}

header {
  background: black;
  color: white;
  text-align: center;
  padding: 30px 15px;
}

header h1 {
  color: red;
  margin: 0;
}

section {
  padding: 20px;
}

h2, h3 {
  color: red;
}

ul {
  padding-left: 20px;
}

li {
  margin-bottom: 6px;
}

footer {
  background: black;
  color: white;
  text-align: center;
  padding: 15px;
  font-size: 14px;
}

/* Mobile first */
@media (min-width: 768px) {
  section {
    max-width: 900px;
    margin: auto;
  }
}
<!DOCTYPE html>
<html lang="ro">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Taverna Lu' Sale</title>
  <link rel="stylesheet" href="style.css"/>
</head>
<body>

<header>
  <h1>Taverna Lu' Sale</h1>
  <p>Restaurant sârbesc tradițional</p>
</header>

<section class="about">
  <h2>Despre noi</h2>
  <p>
    Taverna Lu' Sale aduce gustul autentic al bucătăriei sârbești,
    preparate tradiționale la grătar și rețete transmise din generație în generație.
  </p>
</section>

<section class="menu">
  <h2>Meniu</h2>

  <h3>Ciorbe</h3>
  <ul>
    <li>Ciorbă de legume</li>
    <li>Ciorbă cremă de vită</li>
    <li>Ciorbă de pui</li>
    <li>Ciorbă de fasole cu carne afumată</li>
  </ul>

  <h3>Garnituri</h3>
  <ul>
    <li>Cartofi natur / prăjiți / țărănești</li>
    <li>Varză călită</li>
    <li>Piure de cartofi</li>
    <li>Orez, legume mixte</li>
    <li>Fasole gătită</li>
    <li>Lipie, toast</li>
  </ul>

  <h3>Gustări</h3>
  <ul>
    <li>Plăcintă cu brânză</li>
    <li>Ardei cu brânză</li>
    <li>Salată picantă de brânză</li>
    <li>Brânză de vaci proaspătă</li>
    <li>Piftie, tobă țărănească</li>
    <li>Mușchi și ceafă afumată</li>
    <li>Antrecoate afumate</li>
    <li>Gustare națională</li>
    <li>Jambon taverna</li>
  </ul>

  <h3>Salate</h3>
  <ul>
    <li>Salată de varză / verde</li>
    <li>Salată de castraveți</li>
    <li>Salată de roșii</li>
    <li>Salată sârbească</li>
    <li>Salată Shopska</li>
    <li>Zacuscă sârbească</li>
  </ul>

  <h3>Pește</h3>
  <ul>
    <li>Păstrăv pe plită</li>
  </ul>

  <h3>Grătar</h3>
  <ul>
    <li>Mititei</li>
    <li>Cârnați de casă / de oaie</li>
    <li>Ceafă la grătar</li>
    <li>Piept și pulpe de pui</li>
    <li>Mușchiuleț de porc umplut</li>
    <li>Mix grill</li>
  </ul>

  <h3>Specialități</h3>
  <ul>
    <li>Fasole cu cârnați afumați</li>
    <li>Șnițel vienez (porc / pui)</li>
    <li>Șnițel Karadjordje</li>
    <li>Biftek Tournedo</li>
    <li>Chateaubriand cu sos Madera</li>
    <li>Ficat de pui</li>
  </ul>
</section>

<footer>
  <p>© 2026 Taverna Lu' Sale</p>
</footer>

</body>
</html>
