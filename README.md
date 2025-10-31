js:

// header.js
(function () {
  const hamburger = document.querySelector('.hamburger');
  const nav = document.getElementById('main-nav');
  const dropdownParents = document.querySelectorAll('.has-dropdown > .menu-link');

  // Mobile menu toggle
  if (hamburger && nav) {
    hamburger.addEventListener('click', () => {
      const isOpen = nav.classList.toggle('open');
      hamburger.setAttribute('aria-expanded', String(isOpen));
    });
  }

  // Dropdown toggles (click on mobile, keyboard-friendly on desktop)
  dropdownParents.forEach((btn) => {
    const parent = btn.parentElement;
    const dropdown = parent?.querySelector('.dropdown');

    btn.addEventListener('click', (e) => {
      // On desktop, hover handles it; on mobile, click toggles
      if (window.matchMedia('(max-width: 800px)').matches) {
        e.preventDefault();
        const isOpen = parent.classList.toggle('open');
        btn.setAttribute('aria-expanded', String(isOpen));
      }
    });

    // Escape to close dropdown (accessibility)
    btn.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        parent.classList.remove('open');
        btn.setAttribute('aria-expanded', 'false');
        btn.blur();
      }
      if (e.key === 'ArrowDown' && dropdown) {
        e.preventDefault();
        const firstLink = dropdown.querySelector('a');
        firstLink?.focus();
      }
    });
  });

  // Click outside to close on mobile
  document.addEventListener('click', (e) => {
    const target = e.target;
    const insideMenu = target.closest('.nav') || target.closest('.hamburger');
    if (!insideMenu && window.matchMedia('(max-width: 800px)').matches) {
      document.querySelectorAll('.has-dropdown.open').forEach((li) => li.classList.remove('open'));
      nav?.classList.remove('open');
      hamburger?.setAttribute('aria-expanded', 'false');
    }
  });
})();





html:

<!-- header.html -->
<header class="site-header">
  <div class="header-top">
    <a href="/" class="logo">UZMOVi <span>onlayn kinoteatri</span></a>

    <form class="search" role="search">
      <input type="search" placeholder="Qidirish..." aria-label="Qidirish" />
      <button type="submit" aria-label="Qidirish">🔍</button>
    </form>

    <div class="auth">
      <a href="#" class="btn link">Kirish</a>
      <a href="#" class="btn primary">Ro‘yxatdan o‘tish</a>
    </div>

    <button class="hamburger" aria-label="Menyuni ochish" aria-expanded="false" aria-controls="main-nav">
      <span></span><span></span><span></span>
    </button>
  </div>

  <nav id="main-nav" class="nav">
    <ul class="menu">
      <li><a href="#">Bosh sahifa</a></li>

      <li class="has-dropdown">
        <button class="menu-link" aria-haspopup="true" aria-expanded="false">Kinolar</button>
        <ul class="dropdown">
          <li><a href="#">Tarjima kinolar</a></li>
          <li><a href="#">Premyeralar</a></li>
          <li><a href="#">Hind kinolari</a></li>
          <li><a href="#">Multfilm</a></li>
          <li><a href="#">Kino yangiliklar</a></li>
        </ul>
      </li>

      <li><a href="#">Seriallar</a></li>

      <li class="has-dropdown">
        <button class="menu-link" aria-haspopup="true" aria-expanded="false">Janr</button>
        <ul class="dropdown dropdown-grid">
          <li><a href="#">Jangari</a></li>
          <li><a href="#">Drama</a></li>
          <li><a href="#">Komediya</a></li>
          <li><a href="#">Melodrama</a></li>
          <li><a href="#">Sarguzasht</a></li>
          <li><a href="#">Qo‘rqinchli</a></li>
          <li><a href="#">Tarixiy</a></li>
          <li><a href="#">Klassika</a></li>
          <li><a href="#">Fantastika</a></li>
          <li><a href="#">Hayotiy</a></li>
          <li><a href="#">Triller</a></li>
          <li><a href="#">Detektiv</a></li>
          <li><a href="#">Hujjatli film</a></li>
          <li><a href="#">Anime</a></li>
          <li><a href="#">Kriminal</a></li>
          <li><a href="#">Fentezi</a></li>
          <li><a href="#">Afsona</a></li>
          <li><a href="#">Vester</a></li>
          <li><a href="#">Musiqiy</a></li>
        </ul>
      </li>

      <li class="has-dropdown">
        <button class="menu-link" aria-haspopup="true" aria-expanded="false">Yil</button>
        <ul class="dropdown dropdown-grid years">
          <li><a href="#">2025</a></li><li><a href="#">2024</a></li><li><a href="#">2023</a></li>
          <li><a href="#">2022</a></li><li><a href="#">2021</a></li><li><a href="#">2020</a></li>
          <li><a href="#">2019</a></li><li><a href="#">2018</a></li><li><a href="#">2017</a></li>
          <li><a href="#">2016</a></li><li><a href="#">2015</a></li><li><a href="#">2014</a></li>
          <li><a href="#">2013</a></li><li><a href="#">2012</a></li><li><a href="#">2011</a></li>
          <li><a href="#">2010</a></li>
        </ul>
      </li>

      <li class="has-dropdown">
        <button class="menu-link" aria-haspopup="true" aria-expanded="false">Mamlakat</button>
        <ul class="dropdown dropdown-grid">
          <li><a href="#">Rossiya</a></li>
          <li><a href="#">AQSH</a></li>
          <li><a href="#">Turkiya</a></li>
          <li><a href="#">Xitoy</a></li>
          <li><a href="#">Hindiston</a></li>
          <li><a href="#">Avstraliya</a></li>
          <li><a href="#">Buyuk britaniya</a></li>
          <li><a href="#">Janubiy koreya</a></li>
          <li><a href="#">Ukraina</a></li>
          <li><a href="#">Qozog‘iston</a></li>
          <li><a href="#">Fransiya</a></li>
          <li><a href="#">Eron</a></li>
          <li><a href="#">Yaponiya</a></li>
        </ul>
      </li>

      <li><a href="#">Kino yangiliklari</a></li>
    </ul>
  </nav>
</header>








css:

/* header.css */
:root{
  --bg:#0f0f12;
  --bg-2:#15151a;
  --text:#e6e6eb;
  --muted:#b3b3bd;
  --brand:#ff1f4c;
  --stroke:#242430;
  --hover:#1d1d25;
}

*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:500 15px/1.4 system-ui,-apple-system,Segoe UI,Roboto,Arial}

.site-header{
  position:sticky;top:0;z-index:1000;background:var(--bg-2);
  border-bottom:1px solid var(--stroke);
}

/* Top row */
.header-top{
  display:flex;align-items:center;gap:16px;
  padding:10px 16px;
}

.logo{
  display:flex;align-items:baseline;gap:6px;
  color:var(--text);text-decoration:none;font-weight:800;letter-spacing:.5px
}
.logo span{color:var(--muted);font-weight:600;font-size:.9rem}

/* Search */
.search{margin-left:auto;display:flex;align-items:center;gap:8px;background:var(--bg);padding:6px 8px;border:1px solid var(--stroke);border-radius:10px}
.search input{
  background:transparent;border:none;outline:none;color:var(--text);min-width:220px
}
.search button{
  border:none;background:var(--brand);color:#fff;border-radius:8px;padding:6px 10px;cursor:pointer
}

/* Auth */
.auth{display:flex;gap:8px}
.btn{display:inline-flex;align-items:center;gap:6px;padding:8px 12px;border-radius:10px;text-decoration:none;font-weight:700}
.btn.link{color:var(--text);background:transparent;border:1px solid var(--stroke)}
.btn.primary{background:var(--brand);color:#fff;border:1px solid transparent}

/* Hamburger */
.hamburger{display:none;margin-left:8px;background:none;border:none;cursor:pointer}
.hamburger span{display:block;width:22px;height:2px;background:var(--text);margin:5px 0;border-radius:2px}

/* Nav */
.nav{background:var(--bg);border-top:1px solid var(--stroke);display:block}
.menu{margin:0;list-style:none;display:flex;gap:2px;padding:0 8px}
.menu>li{position:relative}
.menu a,.menu .menu-link{
  display:inline-flex;align-items:center;gap:6px;padding:12px 14px;border-radius:8px;color:var(--text);text-decoration:none;font-weight:700
}
.menu a:hover,.menu .menu-link:hover{background:var(--hover)}
.menu .has-dropdown>.menu-link::after{content:"▾";font-size:.8em;color:var(--muted)}

/* Dropdown */
.dropdown{
  position:absolute;left:0;top:100%;min-width:220px;
  background:var(--bg-2);border:1px solid var(--stroke);border-radius:10px;
  padding:8px;margin-top:6px;display:none;box-shadow:0 10px 30px rgba(0,0,0,.35)
}
.dropdown a{display:block;padding:10px 12px;border-radius:8px;color:var(--text)}
.dropdown a:hover{background:var(--hover)}
.dropdown-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:4px}
.dropdown.years{grid-template-columns:repeat(4,minmax(0,1fr))}

/* Hover (desktop) */
@media (hover:hover){
  .has-dropdown:hover>.dropdown{display:block}
}

/* Mobile */
@media (max-width: 992px){
  .search input{min-width:140px}
}
@media (max-width: 800px){
  .search{display:none}
  .auth{display:none}
  .hamburger{display:block}
  .nav{display:none}
  .nav.open{display:block}
  .menu{flex-direction:column;padding:8px}
  .menu>li{width:100%}
  .menu a,.menu .menu-link{width:100%;justify-content:space-between}
  .dropdown{
    position:static;display:none;box-shadow:none;border:1px solid var(--stroke);margin-top:6px
  }
  .has-dropdown.open>.dropdown{display:block}
}







