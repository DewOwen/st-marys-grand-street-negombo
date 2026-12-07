
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>St. Mary's Church | Grand Street, Negombo, Sri Lanka</title>
<meta name="description" content="Welcome to St. Mary's Church, Grand Street, Negombo — a historic Catholic landmark known for its beautiful architecture, sacred artwork, parish community and rich heritage.">
<meta name="keywords" content="St Mary's Church, St Mary's Grand Street, St Mary's Negombo, Catholic Church Negombo, Negombo churches, Sri Lanka Catholic heritage">
<meta name="author" content="St. Mary's Church, Grand Street, Negombo">

<meta property="og:title" content="St. Mary's Church | Grand Street, Negombo">
<meta property="og:description" content="A historic house of faith in the heart of Negombo, Sri Lanka.">
<meta property="og:type" content="website">
<meta property="og:image" content="https://commons.wikimedia.org/wiki/Special:FilePath/Negombo,_St._Mary's_Church,_2025-07_CN-01.jpg">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
:root {
  --navy:#101c32;
  --navy2:#182944;
  --gold:#c9a66b;
  --cream:#f7f4ed;
  --white:#fff;
  --ink:#263247;
  --muted:#697386;
}
* {box-sizing:border-box;margin:0;padding:0}
html {scroll-behavior:smooth}
body {
  font-family:'DM Sans',sans-serif;
  color:var(--ink);
  background:var(--cream);
  line-height:1.7;
}
a {color:inherit}
img {display:block;max-width:100%}
button {font:inherit}
.topbar {
  background:#0b1425;
  color:#e8dfcf;
  text-align:center;
  padding:9px 16px;
  font-size:12px;
  letter-spacing:2px;
}
header {
  background:rgba(16,28,50,.97);
  color:white;
  position:sticky;
  top:0;
  z-index:1000;
  border-bottom:1px solid rgba(201,166,107,.35);
}
.nav {
  max-width:1250px;
  margin:auto;
  padding:15px 25px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:20px;
}
.brand {
  display:flex;
  align-items:center;
  gap:13px;
  text-decoration:none;
}
.brand-mark {
  width:45px;height:45px;
  border:1px solid var(--gold);
  border-radius:50%;
  display:grid;place-items:center;
  color:var(--gold);
  font-family:'Cormorant Garamond',serif;
  font-size:27px;
}
.brand-name {
  font-family:'Cormorant Garamond',serif;
  font-size:25px;
  line-height:1.05;
}
.brand-sub {
  color:#d4c3a5;
  font-size:9px;
  letter-spacing:2px;
  text-transform:uppercase;
  margin-top:4px;
}
.nav-links {
  display:flex;
  align-items:center;
  gap:21px;
}
.nav-links a {
  color:#f3eee5;
  text-decoration:none;
  font-size:12px;
  transition:.2s;
}
.nav-links a:hover {color:var(--gold)}
.menu-btn {
  display:none;
  background:none;
  color:white;
  border:1px solid #647087;
  padding:7px 11px;
  cursor:pointer;
}
.hero {
  min-height:690px;
  display:flex;
  align-items:center;
  position:relative;
  color:white;
  background:
    linear-gradient(90deg,rgba(8,17,31,.88),rgba(8,17,31,.48),rgba(8,17,31,.18)),
    url('https://commons.wikimedia.org/wiki/Special:FilePath/Negombo,_St._Mary%27s_Church,_2025-07_CN-01.jpg') center 42%/cover;
}
.hero-content {
  width:min(1150px,90%);
  margin:auto;
  padding:100px 0;
}
.eyebrow {
  color:var(--gold);
  letter-spacing:4px;
  text-transform:uppercase;
  font-size:11px;
  font-weight:700;
}
.hero h1 {
  font-family:'Cormorant Garamond',serif;
  font-size:clamp(58px,9vw,112px);
  font-weight:500;
  line-height:.92;
  max-width:850px;
  margin:25px 0;
}
.hero p {
  max-width:570px;
  font-size:16px;
  color:#eee9e0;
}
.hero-actions {
  display:flex;gap:13px;flex-wrap:wrap;margin-top:35px;
}
.btn {
  display:inline-block;
  text-decoration:none;
  padding:14px 23px;
  font-size:12px;
  font-weight:700;
  letter-spacing:1px;
  text-transform:uppercase;
  transition:.2s;
}
.btn-gold {background:var(--gold);color:#101c32}
.btn-outline {border:1px solid #fff;color:#fff}
.btn:hover {transform:translateY(-3px)}
.hero-caption {
  position:absolute;bottom:22px;right:5%;
  color:#eee;font-size:10px;
}
section {padding:95px 24px}
.container {max-width:1150px;margin:auto}
.section-head {margin-bottom:42px}
.section-kicker {
  color:#a47c43;
  text-transform:uppercase;
  letter-spacing:3px;
  font-size:11px;
  font-weight:700;
}
.section-title {
  font-family:'Cormorant Garamond',serif;
  color:var(--navy);
  font-size:clamp(40px,6vw,65px);
  line-height:1.05;
  margin-top:12px;
  font-weight:500;
}
.section-intro {
  color:var(--muted);
  max-width:690px;
  margin-top:15px;
}
.intro-grid {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:55px;
  align-items:center;
}
.intro-photo {
  height:500px;
  object-fit:cover;
  width:100%;
}
.intro-copy p {margin:15px 0;color:#586276}
.stats {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:12px;
  margin-top:28px;
}
.stat {
  border-top:2px solid var(--gold);
  padding-top:13px;
}
.stat strong {
  display:block;
  color:var(--navy);
  font-family:'Cormorant Garamond',serif;
  font-size:34px;
}
.stat span {font-size:11px;color:var(--muted)}
.dark-section {
  background:var(--navy);
  color:white;
}
.dark-section .section-title {color:white}
.dark-section .section-intro {color:#c3ccda}
.history-grid {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:55px;
}
.history-image {
  width:100%;height:520px;object-fit:cover;
}
.timeline {border-left:1px solid var(--gold);padding-left:28px}
.timeline-item {position:relative;padding:0 0 34px}
.timeline-item:before {
  content:'';
  position:absolute;left:-34px;top:9px;
  width:11px;height:11px;
  border-radius:50%;
  background:var(--gold);
}
.timeline-year {
  color:var(--gold);
  font-family:'Cormorant Garamond',serif;
  font-size:32px;
}
.timeline-item h3 {
  font-family:'Cormorant Garamond',serif;
  font-size:25px;font-weight:500;
}
.timeline-item p {color:#c5ccda;font-size:14px;margin-top:6px}
.feature-grid {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:20px;
}
.feature {
  background:white;
  padding:28px;
  border-bottom:3px solid var(--gold);
  box-shadow:0 8px 25px rgba(15,25,40,.05);
}
.feature-number {
  color:var(--gold);
  font-family:'Cormorant Garamond',serif;
  font-size:35px;
}
.feature h3 {
  font-family:'Cormorant Garamond',serif;
  font-size:26px;
  color:var(--navy);
  margin:5px 0 10px;
}
.feature p {font-size:13px;color:var(--muted)}
.mass-section {background:#eee9df}
.mass-grid {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:30px;
}
.mass-card {
  background:white;
  padding:30px;
  box-shadow:0 10px 30px rgba(20,30,45,.05);
}
.mass-card h3 {
  font-family:'Cormorant Garamond',serif;
  font-size:32px;color:var(--navy);
  margin-bottom:18px;
}
.mass-row {
  display:flex;justify-content:space-between;
  gap:12px;padding:12px 0;
  border-bottom:1px solid #e9e6df;
  font-size:13px;
}
.mass-row strong {color:var(--navy)}
.mass-note {font-size:12px;color:var(--muted);margin-top:17px}
.clergy-grid {
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:22px;
}
.clergy-card {
  background:white;
  padding:34px;
  border-top:3px solid var(--gold);
}
.clergy-symbol {
  width:58px;height:58px;
  display:grid;place-items:center;
  border-radius:50%;
  background:#f0e7d8;color:#927044;
  font-family:'Cormorant Garamond',serif;
  font-size:31px;
}
.clergy-card h3 {
  font-family:'Cormorant Garamond',serif;
  color:var(--navy);font-size:30px;margin-top:18px;
}
.clergy-card p {color:var(--muted);font-size:13px}
.gallery {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:13px;
}
.gallery figure {position:relative;overflow:hidden;background:#ddd}
.gallery img {
  width:100%;height:320px;object-fit:cover;
  transition:transform .5s;
}
.gallery figure:hover img {transform:scale(1.05)}
.gallery figcaption {
  background:var(--navy);
  color:white;padding:12px 14px;
  font-size:12px;
}
.gallery figcaption a {color:var(--gold)}
.attribution {
  font-size:10px;color:#777;margin-top:8px;
}
.video-panel {
  background:var(--navy);
  color:white;
  padding:55px 35px;
  text-align:center;
}
.video-panel h3 {
  font-family:'Cormorant Garamond',serif;
  font-size:40px;font-weight:500;
}
.video-panel p {color:#c8d0dc;max-width:650px;margin:12px auto 25px}
.ministry-grid {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:15px;
}
.ministry {
  padding:24px;
  background:white;
  border:1px solid #e8e1d5;
}
.ministry h3 {
  color:var(--navy);
  font-family:'Cormorant Garamond',serif;
  font-size:25px;
}
.ministry p {font-size:12px;color:var(--muted);margin-top:7px}
.feast-grid {
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:15px;
}
.feast {
  padding:24px;
  background:#fff;
  border-left:3px solid var(--gold);
}
.feast h3 {
  font-family:'Cormorant Garamond',serif;
  font-size:25px;color:var(--navy);
}
.feast p {font-size:13px;color:var(--muted)}
.contact-grid {
  display:grid;grid-template-columns:1fr 1fr;gap:35px;
}
.contact-info {
  background:var(--navy);color:white;padding:38px;
}
.contact-info h3 {
  font-family:'Cormorant Garamond',serif;
  font-size:38px;margin-bottom:18px;
}
.contact-info p {color:#d1d8e2;margin:12px 0;font-size:14px}
.contact-info a {color:var(--gold)}
.map-frame {width:100%;height:100%;min-height:390px;border:0}
footer {
  background:#0a1425;color:#d7dce4;
  padding:40px 24px;text-align:center;
}
.footer-title {
  font-family:'Cormorant Garamond',serif;
  color:white;font-size:34px;
}
.footer-small {font-size:11px;color:#aab3c2;margin-top:12px}
.footer-links {
  display:flex;justify-content:center;gap:20px;
  flex-wrap:wrap;margin-top:20px;
}
.footer-links a {color:#d7c29f;text-decoration:none;font-size:12px}
@media(max-width:900px) {
  .nav-links {
    display:none;position:absolute;top:75px;left:0;right:0;
    background:var(--navy);padding:25px;
    flex-direction:column;align-items:flex-start;
  }
  .nav-links.open {display:flex}
  .menu-btn {display:block}
  .intro-grid,.history-grid,.contact-grid {grid-template-columns:1fr}
  .feature-grid,.ministry-grid {grid-template-columns:repeat(2,1fr)}
  .gallery {grid-template-columns:repeat(2,1fr)}
}
@media(max-width:600px) {
  section {padding:65px 19px}
  .hero {min-height:620px}
  .hero h1 {font-size:65px}
  .brand-name {font-size:21px}
  .mass-grid,.clergy-grid,.feature-grid,.ministry-grid,.feast-grid {grid-template-columns:1fr}
  .gallery {grid-template-columns:1fr 1fr;gap:8px}
  .gallery img {height:210px}
  .stats {gap:8px}
  .stat strong {font-size:27px}
}
</style>

<script type="application/ld+json">
{
  "@context":"https://schema.org",
  "@type":"Church",
  "name":"St. Mary's Church, Grand Street",
  "address":{
    "@type":"PostalAddress",
    "streetAddress":"No. 100, Grand Street",
    "addressLocality":"Negombo",
    "postalCode":"11410",
    "addressCountry":"LK"
  },
  "telephone":"+94 31 222 2128",
  "geo":{
    "@type":"GeoCoordinates",
    "latitude":"7.210831",
    "longitude":"79.837203"
  }
}
</script>
</head>

<body>

<div class="topbar">
  A HOUSE OF PRAYER • FAITH • LOVE • COMMUNITY
</div>

<header>
  <nav class="nav">
    <a href="#home" class="brand">
      <div class="brand-mark">M</div>
      <div>
        <div class="brand-name">St. Mary's Church</div>
        <div class="brand-sub">Grand Street · Negombo</div>
      </div>
    </a>

    <button class="menu-btn" onclick="toggleMenu()">MENU ☰</button>

    <div class="nav-links" id="navLinks">
      <a href="#about">About</a>
      <a href="#history">History</a>
      <a href="#architecture">Architecture</a>
      <a href="#mass">Mass Times</a>
      <a href="#clergy">Parish Fathers</a>
      <a href="#ministries">Ministries</a>
      <a href="#gallery">Gallery</a>
      <a href="#contact">Contact</a>
    </div>
  </nav>
</header>

<main>

<section class="hero" id="home">
  <div class="hero-content">
    <div class="eyebrow">A landmark of faith in Little Rome</div>
    <h1>St. Mary's<br>Church</h1>
    <p>
      A historic house of worship in the heart of Negombo.
      A place where generations have gathered in faith,
      celebrated together and found strength in prayer.
    </p>
    <div class="hero-actions">
      <a href="#mass" class="btn btn-gold">Mass Schedule</a>
      <a href="#history" class="btn btn-outline">Discover Our History</a>
    </div>
  </div>
  <div class="hero-caption">St. Mary's Church · Grand Street, Negombo</div>
</section>

<section id="about">
  <div class="container intro-grid">
    <div>
      <div class="section-head">
        <div class="section-kicker">Welcome to our parish</div>
        <h2 class="section-title">A home of faith<br>through generations</h2>
      </div>
      <div class="intro-copy">
        <p>
          St. Mary's Church stands proudly on Grand Street in the
          centre of Negombo, Sri Lanka. It is one of the city's most
          recognisable Catholic landmarks and an important part of
          the religious and cultural identity of Negombo.
        </p>
        <p>
          Known for its monumental façade, elegant columns,
          beautiful religious sculptures and remarkable ceiling
          paintings, the church reflects a rich meeting of European
          architectural traditions and Sri Lankan artistic heritage.
        </p>
        <p>
          More than a historic building, St. Mary's is a living parish:
          a community gathered around the Eucharist, prayer,
          formation, service and devotion to the Blessed Virgin Mary.
        </p>
      </div>
      <div class="stats">
        <div class="stat"><strong>1874</strong><span>Construction began</span></div>
        <div class="stat"><strong>1922</strong><span>Present building completed</span></div>
        <div class="stat"><strong>Negombo</strong><span>Heart of Little Rome</span></div>
      </div>
    </div>
    <div>
      <img class="intro-photo"
        src="https://commons.wikimedia.org/wiki/Special:FilePath/SL_Negombo_asv2020-01_img14_StMary_Church.jpg"
        alt="St Mary's Church in Negombo">
      <div class="attribution">
        Photograph:
        <a href="https://commons.wikimedia.org/wiki/Category:St._Mary%27s_Church,_Negombo" target="_blank">Wikimedia Commons church photo collection</a>
      </div>
    </div>
  </div>
</section>

<section class="dark-section" id="history">
  <div class="container">
    <div class="section-head">
      <div class="section-kicker">Our heritage</div>
      <h2 class="section-title">A history built on faith</h2>
      <p class="section-intro">
        The story of St. Mary's is connected with the long history
        of Christianity in Negombo and the generations who helped
        establish and sustain its Catholic community.
      </p>
    </div>

    <div class="history-grid">
      <div>
        <img class="history-image"
          src="https://commons.wikimedia.org/wiki/Special:FilePath/St._Mary%27s_Church_Negombo_2017-10-14_-1.jpg"
          alt="Historic exterior of St Mary's Church">
      </div>

      <div class="timeline">
        <div class="timeline-item">
          <div class="timeline-year">16th Century</div>
          <h3>Christianity in Negombo</h3>
          <p>
            Catholic Christianity developed along Sri Lanka's western
            coast during the Portuguese period. Negombo gradually
            became known for its strong Catholic heritage and its
            many churches and devotional traditions.
          </p>
        </div>

        <div class="timeline-item">
          <div class="timeline-year">1874</div>
          <h3>The foundation of the present church</h3>
          <p>
            Construction of the monumental present church began in
            1874. The project became one of the major religious and
            architectural undertakings in the Grand Street area.
          </p>
        </div>

        <div class="timeline-item">
          <div class="timeline-year">Rev. Monsignor John Vistarini</div>
          <h3>A visionary connected with the project</h3>
          <p>
            Historical material from the St. Mary's College Old Boys'
            Association connects Rev. Monsignor John Vistarini with
            the ambitious development of the Grand Street mission
            and the vision behind the monumental church project.
          </p>
        </div>

        <div class="timeline-item">
          <div class="timeline-year">1922</div>
          <h3>Completion of the monumental building</h3>
          <p>
            After a long period of construction, the present church
            was completed in 1922. Its scale and artistic character
            made it one of Negombo's most distinctive landmarks.
          </p>
        </div>

        <div class="timeline-item">
          <div class="timeline-year">Today</div>
          <h3>A living centre of worship</h3>
          <p>
            St. Mary's continues to serve its parish community through
            Holy Mass, sacramental life, religious celebrations,
            catechesis, youth involvement and community service.
          </p>
        </div>
      </div>
    </div>

    <p class="attribution" style="color:#b9c2d0;margin-top:25px">
      Historical reference:
      <a style="color:#d7bd91" href="https://www.uda.gov.lk/attachments/devplan_detailed/Development%20Plans%202019-2030/Negombo/English.pdf" target="_blank">Urban Development Authority — Negombo Development Plan 2019–2030</a>
      and
      <a style="color:#d7bd91" href="https://www.smcobanegombo.com/assets/docs/OBA-History_E-Book.pdf" target="_blank">St. Mary's College Old Boys' Association history book</a>.
    </p>
  </div>
</section>

<section id="architecture">
  <div class="container">
    <div class="section-head">
      <div class="section-kicker">Art, architecture and sacred beauty</div>
      <h2 class="section-title">A masterpiece of faith</h2>
      <p class="section-intro">
        The church's architecture and artwork tell a story of
        devotion, craftsmanship and the meeting of cultures.
      </p>
    </div>

    <div class="feature-grid">
      <article class="feature">
        <div class="feature-number">01</div>
        <h3>Neoclassical design</h3>
        <p>
          The church is known for its Neoclassical architectural
          character, monumental columns and balanced façade.
          Its exterior gives the building a distinctive presence
          along Grand Street.
        </p>
      </article>

      <article class="feature">
        <div class="feature-number">02</div>
        <h3>The painted ceiling</h3>
        <p>
          The ceiling features religious paintings depicting
          biblical themes and the life of Christ. These works
          are among the church's most remarkable artistic features.
        </p>
      </article>

      <article class="feature">
        <div class="feature-number">03</div>
        <h3>N. S. Godamanne</h3>
        <p>
          The celebrated ceiling paintings were created by
          N. S. Godamanne, a local Buddhist artist. His work
          represents a remarkable example of Sri Lankan artistic
          contribution to Christian sacred art.
        </p>
      </article>

      <article class="feature">
        <div class="feature-number">04</div>
        <h3>Religious sculptures</h3>
        <p>
          Sculptures of saints and religious figures enrich
          the interior and contribute to the church's
          distinctive devotional atmosphere.
        </p>
      </article>

      <article class="feature">
        <div class="feature-number">05</div>
        <h3>The altar</h3>
        <p>
          Historical descriptions record an altar imported
          from Europe, funded through the generosity of a benefactor.
        </p>
      </article>

      <article class="feature">
        <div class="feature-number">06</div>
        <h3>A Sri Lankan heritage landmark</h3>
        <p>
          The church reflects the cultural meeting of European
          architectural traditions and Sri Lankan artistic
          expression during the late nineteenth and early
          twentieth centuries.
        </p>
      </article>
    </div>
  </div>
</section>

<section class="mass-section" id="mass">
  <div class="container">
    <div class="section-head">
      <div class="section-kicker">Worship and prayer</div>
      <h2 class="section-title">Holy Mass Schedule</h2>
      <p class="section-intro">
        Join the parish community for the celebration of the Eucharist.
      </p>
    </div>

    <div class="mass-grid">
      <div class="mass-card">
        <h3>Sunday Masses</h3>
        <div class="mass-row"><span>Sunday — Tamil</span><strong>5:00 AM</strong></div>
        <div class="mass-row"><span>Sunday — Sinhala</span><strong>6:00 AM</strong></div>
        <div class="mass-row"><span>Sunday — English</span><strong>7:30 AM</strong></div>
        <div class="mass-row"><span>Sunday — Sinhala</span><strong>9:00 AM</strong></div>
        <div class="mass-row"><span>Sunday — Sinhala</span><strong>7:00 PM</strong></div>
      </div>

      <div class="mass-card">
        <h3>Weekday Masses</h3>
        <div class="mass-row"><span>Monday</span><strong>6:15 AM</strong></div>
        <div class="mass-row"><span>Tuesday</span><strong>6:15 AM · 5:30 PM</strong></div>
        <div class="mass-row"><span>Wednesday</span><strong>6:15 AM · 6:30 PM</strong></div>
        <div class="mass-row"><span>Thursday</span><strong>6:15 AM</strong></div>
        <div class="mass-row"><span>Friday</span><strong>6:15 AM · 6:30 PM</strong></div>
        <div class="mass-row"><span>Saturday</span><strong>6:15 AM</strong></div>
      </div>
    </div>
    <p class="mass-note">
      The above schedule is the parish Mass timetable.
    </p>
  </div>
</section>

<section id="clergy">
  <div class="container">
    <div class="section-head">
      <div class="section-kicker">Pastoral leadership</div>
      <h2 class="section-title">Our Parish Fathers</h2>
      <p class="section-intro">
        Serving the parish through pastoral care, spiritual guidance
        and the celebration of the sacraments.
      </p>
    </div>

    <div class="clergy-grid">
      <article class="clergy-card">
        <div class="clergy-symbol">✝</div>
        <h3>Rev. Fr. Sagara Hettiarachchi</h3>
        <p>Parish clergy · St. Mary's Church, Grand Street</p>
      </article>

      <article class="clergy-card">
        <div class="clergy-symbol">✝</div>
        <h3>Rev. Fr. Charles Rajith</h3>
        <p>Parish clergy · St. Mary's Church, Grand Street</p>
      </article>
    </div>
  </div>
</section>

<section class="dark-section" id="ministries">
  <div class="container">
    <div class="section-head">
      <div class="section-kicker">Life in our parish</div>
      <h2 class="section-title">A community of many gifts</h2>
      <p class="section-intro">
        The parish community grows through prayer, learning,
        service, fellowship and the participation of people
        of every generation.
      </p>
    </div>

    <div class="ministry-grid">
      <article class="ministry">
        <h3>Altar Servers</h3>
        <p>
          Young members who assist the priest during Holy Mass
          and serve at the altar with reverence and dedication.
        </p>
      </article>

      <article class="ministry">
        <h3>Sunday School</h3>
        <p>
          Faith formation for children, helping them understand
          Scripture, Catholic teaching and Christian values.
        </p>
      </article>

      <article class="ministry">
        <h3>Church Prefects</h3>
        <p>
          Young leaders who contribute to order, responsibility
          and the smooth organisation of parish activities.
        </p>
      </article>

      <article class="ministry">
        <h3>Choir and Music</h3>
        <p>
          Serving the liturgy through sacred music, singing
          and the beauty of prayer expressed through song.
        </p>
      </article>

      <article class="ministry">
        <h3>Youth Community</h3>
        <p>
          Encouraging young people to grow in faith, friendship,
          leadership and service to others.
        </p>
      </article>

      <article class="ministry">
        <h3>Lectors</h3>
        <p>
          Proclaiming the Word of God during liturgical celebrations
          and helping the congregation engage with Scripture.
        </p>
      </article>

      <article class="ministry">
        <h3>Community Service</h3>
        <p>
          Living the Christian call to charity by supporting
          people and families in need.
        </p>
      </article>

      <article class="ministry">
        <h3>Prayer Groups</h3>
        <p>
          Building a stronger spiritual life through shared
          prayer, devotion and reflection.
        </p>
      </article>

      <article class="ministry">
        <h3>Parish Activities</h3>
        <p>
          Bringing parishioners together through religious
          celebrations, events and community gatherings.
        </p>
      </article>
    </div>
  </div>
</section>

<section id="celebrations">
  <div class="container">
    <div class="section-head">
      <div class="section-kicker">The liturgical year</div>
      <h2 class="section-title">Faith and celebrations</h2>
      <p class="section-intro">
        The Catholic calendar brings the parish together
        throughout the year in worship and celebration.
      </p>
    </div>

    <div class="feast-grid">
      <article class="feast">
        <h3>Christmas</h3>
        <p>
          Celebrating the birth of Jesus Christ through
          prayer, liturgy, carols and parish gatherings.
        </p>
      </article>

      <article class="feast">
        <h3>Holy Week and Easter</h3>
        <p>
          Remembering the Passion, Death and Resurrection
          of Jesus Christ through the central celebrations
          of the Christian faith.
        </p>
      </article>

      <article class="feast">
        <h3>Feast of the Assumption</h3>
        <p>
          Celebrating the Assumption of the Blessed Virgin Mary
          on 15 August.
        </p>
      </article>

      <article class="feast">
        <h3>Nativity of the Blessed Virgin Mary</h3>
        <p>
          Celebrating the birth of Mary on 8 September
          and her special place in Christian devotion.
        </p>
      </article>

      <article class="feast">
        <h3>Parish Feast</h3>
        <p>
          A special occasion for the parish community to gather
          in prayer and celebrate its devotion and identity.
        </p>
      </article>

      <article class="feast">
        <h3>Other Liturgical Celebrations</h3>
        <p>
          Throughout the year, the parish observes important
          solemnities, feast days and special religious occasions.
        </p>
      </article>
    </div>
  </div>
</section>

<section id="gallery">
  <div class="container">
    <div class="section-head">
      <div class="section-kicker">Through the lens</div>
      <h2 class="section-title">Church Gallery</h2>
      <p class="section-intro">
        Discover the beauty of St. Mary's Church through
        photographs of its historic exterior and architecture.
      </p>
    </div>

    <div class="gallery">
      <figure>
        <a href="https://commons.wikimedia.org/wiki/Special:FilePath/Negombo,_St._Mary%27s_Church,_2025-07_CN-01.jpg" target="_blank">
          <img loading="lazy" src="https://commons.wikimedia.org/wiki/Special:FilePath/Negombo,_St._Mary%27s_Church,_2025-07_CN-01.jpg" alt="St Mary's Church exterior, 2025">
        </a>
        <figcaption>St. Mary's Church · Exterior</figcaption>
      </figure>

      <figure>
        <a href="https://commons.wikimedia.org/wiki/Special:FilePath/Negombo,_St._Mary%27s_Church,_2025-07_CN-02.jpg" target="_blank">
          <img loading="lazy" src="https://commons.wikimedia.org/wiki/Special:FilePath/Negombo,_St._Mary%27s_Church,_2025-07_CN-02.jpg" alt="St Mary's Church architecture">
        </a>
        <figcaption>Historic architecture</figcaption>
      </figure>

      <figure>
        <a href="https://commons.wikimedia.org/wiki/Special:FilePath/Negombo,_St._Mary%27s_Church,_2025-07_CN-03.jpg" target="_blank">
          <img loading="lazy" src="https://commons.wikimedia.org/wiki/Special:FilePath/Negombo,_St._Mary%27s_Church,_2025-07_CN-03.jpg" alt="St Mary's Church details">
        </a>
        <figcaption>Church details</figcaption>
      </figure>

      <figure>
        <a href="https://commons.wikimedia.org/wiki/Special:FilePath/SL_Negombo_asv2020-01_img14_StMary_Church.jpg" target="_blank">
          <img loading="lazy" src="https://commons.wikimedia.org/wiki/Special:FilePath/SL_Negombo_asv2020-01_img14_StMary_Church.jpg" alt="St Mary's Church in Negombo">
        </a>
        <figcaption>St. Mary's · Negombo</figcaption>
      </figure>

      <figure>
        <a href="https://commons.wikimedia.org/wiki/Special:FilePath/SL_Negombo_asv2020-01_img15_StMary_Church.jpg" target="_blank">
          <img loading="lazy" src="https://commons.wikimedia.org/wiki/Special:FilePath/SL_Negombo_asv2020-01_img15_StMary_Church.jpg" alt="St Mary's Church photograph">
        </a>
        <figcaption>Church heritage</figcaption>
      </figure>

      <figure>
        <a href="https://commons.wikimedia.org/wiki/Special:FilePath/St.Mary%E2%80%99s_Church_Negombo-Grand_Street.jpg" target="_blank">
          <img loading="lazy" src="https://commons.wikimedia.org/wiki/Special:FilePath/St.Mary%E2%80%99s_Church_Negombo-Grand_Street.jpg" alt="St Mary's Church Grand Street">
        </a>
        <figcaption>Grand Street landmark</figcaption>
      </figure>

      <figure>
        <a href="https://commons.wikimedia.org/wiki/Special:FilePath/St._Mary%27s_Church_Negombo_2017-10-14_-1.jpg" target="_blank">
          <img loading="lazy" src="https://commons.wikimedia.org/wiki/Special:FilePath/St._Mary%27s_Church_Negombo_2017-10-14_-1.jpg" alt="St Mary's Church 2017">
        </a>
        <figcaption>Historic church view</figcaption>
      </figure>

      <figure>
        <a href="https://commons.wikimedia.org/wiki/Special:FilePath/St._Mary%27s_Church_Negombo_2017-10-14_-2.jpg" target="_blank">
          <img loading="lazy" src="https://commons.wikimedia.org/wiki/Special:FilePath/St._Mary%27s_Church_Negombo_2017-10-14_-2.jpg" alt="St Mary's Church photograph">
        </a>
        <figcaption>Church architecture</figcaption>
      </figure>

      <figure>
        <a href="https://commons.wikimedia.org/wiki/Special:FilePath/Negombo,_Sri_Lanka_-_panoramio_(2).jpg" target="_blank">
          <img loading="lazy" src="https://commons.wikimedia.org/wiki/Special:FilePath/Negombo,_Sri_Lanka_-_panoramio_(2).jpg" alt="St Mary's Church in Negombo">
        </a>
        <figcaption>Negombo heritage</figcaption>
      </figure>
    </div>

    <p class="attribution">
      Photographs are linked to their Wikimedia Commons file pages.
      Please retain the original photographer and licence credits
      when publishing or reusing each image.
      <a href="https://commons.wikimedia.org/wiki/Category:St._Mary%27s_Church,_Negombo" target="_blank">View the full photograph collection</a>.
    </p>
  </div>
</section>

<section>
  <div class="container">
    <div class="video-panel">
      <div class="section-kicker">Watch and discover</div>
      <h3>St. Mary's on Video</h3>
      <p>
        Explore videos and visual stories of St. Mary's Church,
        its architecture, religious celebrations and the heritage
        of Grand Street, Negombo.
      </p>
      <a class="btn btn-gold"
         href="https://www.youtube.com/results?search_query=St+Mary%27s+Church+Grand+Street+Negombo"
         target="_blank">
        Explore Church Videos
      </a>
    </div>
  </div>
</section>

<section id="contact">
  <div class="container">
    <div class="section-head">
      <div class="section-kicker">Find us</div>
      <h2 class="section-title">Visit St. Mary's</h2>
      <p class="section-intro">
        St. Mary's Church is located on Grand Street in central
        Negombo, in the heart of Sri Lanka's famous Catholic city.
      </p>
    </div>

    <div class="contact-grid">
      <div class="contact-info">
        <h3>St. Mary's Church</h3>
        <p><strong>Address</strong><br>
          No. 100, Grand Street,<br>
          Negombo 11410,<br>
          Sri Lanka.
        </p>
        <p><strong>Telephone</strong><br>
          <a href="tel:+94312222128">+94 31 222 2128</a>
        </p>
        <p><strong>Location</strong><br>
          Grand Street, Negombo, Sri Lanka.
        </p>
        <a class="btn btn-gold"
           href="https://www.google.com/maps/search/?api=1&query=St+Mary%27s+Church+Grand+Street+Negombo"
           target="_blank">
          Open in Google Maps
        </a>
      </div>

      <iframe class="map-frame"
        title="Location of St Mary's Church, Negombo"
        src="https://maps.google.com/maps?q=St%20Mary%27s%20Church%20Grand%20Street%20Negombo&t=&z=16&ie=UTF8&iwloc=&output=embed"
        loading="lazy"
        referrerpolicy="no-referrer-when-downgrade">
      </iframe>
    </div>
  </div>
</section>

</main>

<footer>
  <div class="footer-title">St. Mary's Church</div>
  <div>Grand Street · Negombo · Sri Lanka</div>
  <div class="footer-links">
    <a href="#about">About</a>
    <a href="#history">History</a>
    <a href="#mass">Mass Times</a>
    <a href="#ministries">Parish Life</a>
    <a href="#gallery">Gallery</a>
    <a href="#contact">Contact</a>
  </div>
  <div class="footer-small">
    A historic house of prayer and a living community of faith.
  </div>
  <div class="footer-small">
    © <span id="year"></span> St. Mary's Church, Grand Street, Negombo.
  </div>
</footer>

<script>
function toggleMenu() {
  document.getElementById('navLinks').classList.toggle('open');
}
document.querySelectorAll('.nav-links a').forEach(link => {
  link.addEventListener('click', () => {
    document.getElementById('navLinks').classList.remove('open');
  });
});
document.getElementById('year').textContent = new Date().getFullYear();
</script>

</body>
</html>
