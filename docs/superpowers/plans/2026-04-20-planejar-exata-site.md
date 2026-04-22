# Planejar Exata Contabilidade — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a complete single-page institutional website for Planejar Exata Contabilidade, a Brazilian accounting firm based in Juína-MT.

**Architecture:** Single `index.html` file with inline `<style>` CSS using custom properties and vanilla JavaScript. No build step, no framework. Supporting files: `sitemap.xml`, `robots.txt`.

**Tech Stack:** HTML5, CSS3 (custom properties, flexbox, grid), Vanilla JS, Google Fonts CDN (Playfair Display + Inter), Font Awesome 6 CDN, Google Maps embed.

---

## File Map

| File | Responsibility |
|------|---------------|
| `index.html` | Entire website: head, all sections, CSS, JS |
| `sitemap.xml` | SEO sitemap |
| `robots.txt` | SEO robots config |

Logos already present in project root:
- `1776690003108_logo.jpeg` — used for `og:image` and favicon reference
- `1776690003108_logo-removebg-preview.png` — used inline (transparent background)

---

## Task 1: HTML boilerplate, head meta tags and CSS variables

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create index.html with complete head section**

Create `/home/ramal614/Documentos/desenv-claude/planejar-exata-contabilidade/index.html` with this content:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Planejar Exata Contabilidade</title>
  <meta name="description" content="Escritório de contabilidade em Juína-MT especializado em assessoria contábil, compliance e software de gestão para pequenas e médias empresas. Desde 2012.">
  <meta name="robots" content="index, follow">
  <meta name="author" content="Planejar Exata Contabilidade">
  <meta name="geo.region" content="BR-MT">
  <meta name="geo.placename" content="Juína, Mato Grosso">

  <!-- Open Graph -->
  <meta property="og:type" content="website">
  <meta property="og:title" content="Planejar Exata Contabilidade">
  <meta property="og:description" content="Mais do que contabilidade, oferecemos direção para que sua empresa cresça com clareza, organização e resultados.">
  <meta property="og:image" content="1776690003108_logo.jpeg">
  <meta property="og:url" content="https://planejarexata.com.br">
  <meta property="og:locale" content="pt_BR">

  <!-- Favicon -->
  <link rel="icon" type="image/jpeg" href="1776690003108_logo.jpeg">
  <link rel="shortcut icon" href="1776690003108_logo.jpeg">

  <!-- Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">

  <!-- Font Awesome -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

  <style>
    /* ===== CSS VARIABLES ===== */
    :root {
      --primary: #8B1515;
      --primary-dark: #6B0F0F;
      --primary-light: #A81C1C;
      --accent: #C9A020;
      --accent-light: #E0B830;
      --accent-dark: #A88018;
      --white: #FFFFFF;
      --off-white: #F9F5F0;
      --gray-100: #F5F5F5;
      --gray-200: #E8E8E8;
      --gray-600: #666666;
      --gray-800: #333333;
      --black: #1A1A1A;
      --font-heading: 'Playfair Display', Georgia, serif;
      --font-body: 'Inter', system-ui, sans-serif;
      --shadow-sm: 0 2px 8px rgba(0,0,0,0.08);
      --shadow-md: 0 4px 20px rgba(0,0,0,0.12);
      --shadow-lg: 0 8px 40px rgba(0,0,0,0.16);
      --radius: 8px;
      --radius-lg: 16px;
      --transition: 0.3s ease;
      --header-h: 72px;
    }

    /* ===== RESET & BASE ===== */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; font-size: 16px; }
    body {
      font-family: var(--font-body);
      color: var(--black);
      background: var(--white);
      line-height: 1.6;
      overflow-x: hidden;
    }
    img { max-width: 100%; height: auto; display: block; }
    a { text-decoration: none; color: inherit; }
    ul { list-style: none; }
    h1, h2, h3, h4 { font-family: var(--font-heading); line-height: 1.25; }

    /* ===== UTILITIES ===== */
    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 24px;
    }
    .section-tag {
      display: inline-block;
      font-size: 0.75rem;
      font-weight: 600;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 12px;
    }
    .section-title {
      font-size: clamp(1.75rem, 3vw, 2.5rem);
      color: var(--primary);
      margin-bottom: 16px;
    }
    .section-subtitle {
      font-size: 1.05rem;
      color: var(--gray-600);
      max-width: 620px;
    }
    .btn-primary {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--accent);
      color: var(--primary-dark);
      font-family: var(--font-body);
      font-weight: 600;
      font-size: 0.95rem;
      padding: 14px 28px;
      border-radius: var(--radius);
      border: 2px solid var(--accent);
      cursor: pointer;
      transition: background var(--transition), color var(--transition), border-color var(--transition);
    }
    .btn-primary:hover, .btn-primary:focus {
      background: var(--accent-light);
      border-color: var(--accent-light);
      color: var(--primary-dark);
      outline: 2px solid var(--accent-dark);
      outline-offset: 2px;
    }
    .btn-outline {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: transparent;
      color: var(--white);
      font-family: var(--font-body);
      font-weight: 600;
      font-size: 0.95rem;
      padding: 13px 28px;
      border-radius: var(--radius);
      border: 2px solid rgba(255,255,255,0.7);
      cursor: pointer;
      transition: background var(--transition), color var(--transition), border-color var(--transition);
    }
    .btn-outline:hover, .btn-outline:focus {
      background: rgba(255,255,255,0.15);
      border-color: var(--white);
      color: var(--white);
      outline: 2px solid rgba(255,255,255,0.5);
      outline-offset: 2px;
    }
    .fade-in {
      opacity: 0;
      transform: translateY(24px);
      transition: opacity 0.6s ease, transform 0.6s ease;
    }
    .fade-in.visible {
      opacity: 1;
      transform: translateY(0);
    }
  </style>
</head>
<body>

  <!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->

  <div id="montesite-footer-badge"></div>
  <script src="https://vaabpicspdbolvutnscp.supabase.co/functions/v1/get-footer-iframe"></script>
</body>
</html>
```

- [ ] **Step 2: Verify file exists and opens in browser**

```bash
ls -lh /home/ramal614/Documentos/desenv-claude/planejar-exata-contabilidade/index.html
```
Expected: file exists, ~4-5KB

- [ ] **Step 3: Commit**

```bash
cd /home/ramal614/Documentos/desenv-claude/planejar-exata-contabilidade
git init
git add index.html
git commit -m "feat: add HTML boilerplate with head, meta tags and CSS variables"
```

---

## Task 2: Header — navegação fixa

**Files:**
- Modify: `index.html` — add header HTML inside `<body>` before the MonteSite footer div, and add header CSS inside `<style>`

- [ ] **Step 1: Add header CSS to the `<style>` block (before `</style>`)**

```css
    /* ===== HEADER ===== */
    #header {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      z-index: 1000;
      height: var(--header-h);
      background: var(--white);
      box-shadow: var(--shadow-sm);
      transition: box-shadow var(--transition);
    }
    #header.scrolled {
      box-shadow: var(--shadow-md);
    }
    .header-inner {
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .header-logo {
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .header-logo img {
      height: 52px;
      width: 52px;
      object-fit: contain;
      border-radius: 50%;
    }
    .header-logo-text {
      display: flex;
      flex-direction: column;
    }
    .header-logo-name {
      font-family: var(--font-heading);
      font-size: 1rem;
      font-weight: 700;
      color: var(--primary);
      line-height: 1.1;
    }
    .header-logo-sub {
      font-size: 0.7rem;
      font-weight: 500;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--accent-dark);
    }
    .nav-list {
      display: flex;
      align-items: center;
      gap: 32px;
    }
    .nav-list a {
      font-size: 0.9rem;
      font-weight: 500;
      color: var(--gray-800);
      position: relative;
      padding-bottom: 4px;
      transition: color var(--transition);
    }
    .nav-list a::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 0;
      width: 0;
      height: 2px;
      background: var(--accent);
      transition: width var(--transition);
    }
    .nav-list a:hover,
    .nav-list a:focus {
      color: var(--primary);
    }
    .nav-list a:hover::after,
    .nav-list a:focus::after {
      width: 100%;
    }
    .nav-cta {
      background: var(--primary) !important;
      color: var(--white) !important;
      padding: 9px 20px;
      border-radius: var(--radius);
      border: 2px solid var(--primary);
      font-weight: 600 !important;
      transition: background var(--transition), border-color var(--transition) !important;
    }
    .nav-cta::after { display: none !important; }
    .nav-cta:hover, .nav-cta:focus {
      background: var(--primary-dark) !important;
      border-color: var(--primary-dark) !important;
      color: var(--white) !important;
    }
    /* Hamburger */
    .nav-toggle {
      display: none;
      flex-direction: column;
      gap: 5px;
      background: none;
      border: none;
      cursor: pointer;
      padding: 4px;
    }
    .nav-toggle span {
      display: block;
      width: 24px;
      height: 2px;
      background: var(--primary);
      border-radius: 2px;
      transition: transform var(--transition), opacity var(--transition);
    }
    .nav-toggle[aria-expanded="true"] span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
    .nav-toggle[aria-expanded="true"] span:nth-child(2) { opacity: 0; }
    .nav-toggle[aria-expanded="true"] span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }
    @media (max-width: 768px) {
      .nav-toggle { display: flex; }
      .nav-list {
        display: none;
        position: absolute;
        top: var(--header-h);
        left: 0;
        right: 0;
        background: var(--white);
        flex-direction: column;
        gap: 0;
        box-shadow: var(--shadow-md);
        padding: 16px 0;
      }
      .nav-list.open { display: flex; }
      .nav-list a {
        padding: 12px 24px;
        width: 100%;
      }
      .nav-list a::after { display: none; }
      .nav-cta { margin: 8px 24px; width: calc(100% - 48px); text-align: center; justify-content: center; }
    }
```

- [ ] **Step 2: Add header HTML inside `<body>`, before the comment `<!-- CONTENT WILL BE ADDED -->`**

Replace the comment `<!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->` with:

```html
  <!-- HEADER -->
  <header id="header" role="banner">
    <div class="container header-inner">
      <a href="#inicio" class="header-logo" aria-label="Planejar Exata Contabilidade — ir ao início">
        <img src="1776690003108_logo-removebg-preview.png" alt="Logo Planejar Exata Contabilidade">
        <div class="header-logo-text">
          <span class="header-logo-name">Planejar Exata</span>
          <span class="header-logo-sub">Contabilidade</span>
        </div>
      </a>
      <button class="nav-toggle" aria-expanded="false" aria-controls="nav-list" aria-label="Abrir menu de navegação">
        <span></span><span></span><span></span>
      </button>
      <nav aria-label="Menu principal">
        <ul class="nav-list" id="nav-list" role="list">
          <li><a href="#sobre">Sobre</a></li>
          <li><a href="#servicos">Serviços</a></li>
          <li><a href="#diferenciais">Diferenciais</a></li>
          <li><a href="#contato">Contato</a></li>
          <li><a href="https://wa.me/556635663698" class="nav-cta" target="_blank" rel="noopener noreferrer">Fale conosco</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->
```

- [ ] **Step 3: Add header JS (scroll shadow + hamburger) before `</body>` closing tag, above the MonteSite script**

Add inside a `<script>` tag before the MonteSite footer script:

```html
  <script>
    // Header scroll shadow
    const header = document.getElementById('header');
    window.addEventListener('scroll', () => {
      header.classList.toggle('scrolled', window.scrollY > 10);
    });

    // Mobile hamburger
    const toggle = document.querySelector('.nav-toggle');
    const navList = document.getElementById('nav-list');
    toggle.addEventListener('click', () => {
      const open = navList.classList.toggle('open');
      toggle.setAttribute('aria-expanded', open);
    });
    // Close nav on link click
    navList.querySelectorAll('a').forEach(link => {
      link.addEventListener('click', () => {
        navList.classList.remove('open');
        toggle.setAttribute('aria-expanded', 'false');
      });
    });

    // Intersection observer for fade-in animations
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); } });
    }, { threshold: 0.1 });
    document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));
  </script>
```

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add fixed header with logo, navigation and mobile hamburger"
```

---

## Task 3: Seção Hero

**Files:**
- Modify: `index.html` — add Hero CSS and HTML

- [ ] **Step 1: Add Hero CSS inside `<style>` (before `</style>`)**

```css
    /* ===== HERO ===== */
    #inicio {
      min-height: 100vh;
      padding-top: var(--header-h);
      background: linear-gradient(135deg, var(--primary-dark) 0%, var(--primary) 50%, var(--primary-light) 100%);
      display: flex;
      align-items: center;
      position: relative;
      overflow: hidden;
    }
    #inicio::before {
      content: '';
      position: absolute;
      top: -40%;
      right: -20%;
      width: 600px;
      height: 600px;
      border-radius: 50%;
      border: 2px solid rgba(201,160,32,0.15);
      pointer-events: none;
    }
    #inicio::after {
      content: '';
      position: absolute;
      bottom: -30%;
      left: -15%;
      width: 500px;
      height: 500px;
      border-radius: 50%;
      border: 1px solid rgba(201,160,32,0.1);
      pointer-events: none;
    }
    .hero-inner {
      position: relative;
      z-index: 1;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 64px;
      align-items: center;
      padding: 80px 0;
    }
    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: rgba(201,160,32,0.15);
      border: 1px solid rgba(201,160,32,0.4);
      color: var(--accent-light);
      font-size: 0.78rem;
      font-weight: 600;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      padding: 6px 14px;
      border-radius: 50px;
      margin-bottom: 24px;
    }
    .hero-badge i { font-size: 0.7rem; }
    .hero-title {
      font-size: clamp(2.2rem, 4.5vw, 3.5rem);
      font-weight: 700;
      color: var(--white);
      margin-bottom: 8px;
      line-height: 1.1;
    }
    .hero-title span {
      color: var(--accent);
    }
    .hero-subtitle {
      font-family: var(--font-body);
      font-size: clamp(1rem, 1.8vw, 1.2rem);
      font-weight: 300;
      color: rgba(255,255,255,0.85);
      margin-bottom: 36px;
      line-height: 1.65;
    }
    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      margin-bottom: 48px;
    }
    .hero-stats {
      display: flex;
      gap: 40px;
    }
    .hero-stat {
      text-align: center;
    }
    .hero-stat-num {
      font-family: var(--font-heading);
      font-size: 2rem;
      font-weight: 700;
      color: var(--accent);
      line-height: 1;
    }
    .hero-stat-label {
      font-size: 0.78rem;
      color: rgba(255,255,255,0.7);
      margin-top: 4px;
    }
    .hero-divider {
      width: 1px;
      background: rgba(255,255,255,0.2);
      align-self: stretch;
    }
    .hero-visual {
      display: flex;
      justify-content: center;
      align-items: center;
    }
    .hero-logo-wrap {
      position: relative;
      width: 280px;
      height: 280px;
    }
    .hero-logo-wrap::before {
      content: '';
      position: absolute;
      inset: -20px;
      border-radius: 50%;
      border: 1px solid rgba(201,160,32,0.3);
      animation: none;
    }
    .hero-logo-wrap::after {
      content: '';
      position: absolute;
      inset: -40px;
      border-radius: 50%;
      border: 1px solid rgba(201,160,32,0.15);
    }
    .hero-logo-wrap img {
      width: 100%;
      height: 100%;
      object-fit: contain;
      filter: drop-shadow(0 8px 32px rgba(0,0,0,0.4));
    }
    @media (max-width: 900px) {
      .hero-inner {
        grid-template-columns: 1fr;
        text-align: center;
        gap: 40px;
        padding: 60px 0;
      }
      .hero-visual { display: none; }
      .hero-actions { justify-content: center; }
      .hero-stats { justify-content: center; }
    }
```

- [ ] **Step 2: Replace the comment `<!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->` with the Hero HTML**

```html
  <!-- HERO -->
  <section id="inicio" aria-labelledby="hero-title">
    <div class="container hero-inner">
      <div class="hero-content fade-in">
        <div class="hero-badge">
          <i class="fa-solid fa-star"></i>
          <span>Desde 2012 em Juína-MT</span>
        </div>
        <h1 class="hero-title" id="hero-title">
          Planejar Exata<br><span>Contabilidade</span>
        </h1>
        <h2 class="hero-subtitle">
          Mais do que contabilidade, oferecemos direção para que sua empresa cresça com clareza, organização e resultados.
        </h2>
        <div class="hero-actions">
          <a href="https://wa.me/556635663698" class="btn-primary" target="_blank" rel="noopener noreferrer">
            <i class="fa-brands fa-whatsapp"></i> Falar com especialista
          </a>
          <a href="#servicos" class="btn-outline">
            <i class="fa-solid fa-arrow-down"></i> Ver serviços
          </a>
        </div>
        <div class="hero-stats">
          <div class="hero-stat">
            <div class="hero-stat-num">+13</div>
            <div class="hero-stat-label">Anos de experiência</div>
          </div>
          <div class="hero-divider" aria-hidden="true"></div>
          <div class="hero-stat">
            <div class="hero-stat-num">PMEs</div>
            <div class="hero-stat-label">Nosso foco</div>
          </div>
          <div class="hero-divider" aria-hidden="true"></div>
          <div class="hero-stat">
            <div class="hero-stat-num">100%</div>
            <div class="hero-stat-label">Comprometidos</div>
          </div>
        </div>
      </div>
      <div class="hero-visual" aria-hidden="true">
        <div class="hero-logo-wrap">
          <img src="1776690003108_logo-removebg-preview.png" alt="Logo Planejar Exata Contabilidade">
        </div>
      </div>
    </div>
  </section>

  <!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add hero section with title, subtitle, stats and logo visual"
```

---

## Task 4: Seção Sobre

**Files:**
- Modify: `index.html` — add Sobre CSS and HTML

- [ ] **Step 1: Add Sobre CSS inside `<style>` (before `</style>`)**

```css
    /* ===== SOBRE ===== */
    #sobre {
      padding: 96px 0;
      background: var(--white);
    }
    .sobre-inner {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 80px;
      align-items: center;
    }
    .sobre-visual {
      position: relative;
    }
    .sobre-card {
      background: linear-gradient(135deg, var(--primary-dark), var(--primary));
      border-radius: var(--radius-lg);
      padding: 48px 40px;
      color: var(--white);
      position: relative;
      overflow: hidden;
    }
    .sobre-card::before {
      content: '';
      position: absolute;
      top: -30px;
      right: -30px;
      width: 180px;
      height: 180px;
      border-radius: 50%;
      background: rgba(201,160,32,0.12);
    }
    .sobre-card-year {
      font-family: var(--font-heading);
      font-size: 5rem;
      font-weight: 700;
      color: var(--accent);
      opacity: 0.3;
      line-height: 1;
      position: absolute;
      bottom: 24px;
      right: 32px;
    }
    .sobre-card-icon {
      width: 56px;
      height: 56px;
      border-radius: 50%;
      background: rgba(201,160,32,0.2);
      border: 2px solid var(--accent);
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 20px;
      font-size: 1.4rem;
      color: var(--accent);
    }
    .sobre-card h3 {
      font-size: 1.5rem;
      color: var(--white);
      margin-bottom: 12px;
    }
    .sobre-card p {
      font-size: 0.95rem;
      color: rgba(255,255,255,0.8);
      line-height: 1.7;
    }
    .sobre-content .section-subtitle {
      max-width: 100%;
      margin-bottom: 24px;
    }
    .sobre-text {
      font-size: 1rem;
      color: var(--gray-600);
      line-height: 1.8;
      margin-bottom: 16px;
    }
    .sobre-highlight {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      background: var(--off-white);
      border-left: 4px solid var(--accent);
      border-radius: 0 var(--radius) var(--radius) 0;
      padding: 16px 20px;
      margin-top: 24px;
    }
    .sobre-highlight i {
      color: var(--accent);
      font-size: 1.1rem;
      margin-top: 2px;
      flex-shrink: 0;
    }
    .sobre-highlight p {
      font-size: 0.95rem;
      color: var(--gray-800);
      font-style: italic;
      line-height: 1.6;
    }
    @media (max-width: 768px) {
      .sobre-inner {
        grid-template-columns: 1fr;
        gap: 40px;
      }
    }
```

- [ ] **Step 2: Replace the comment `<!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->` with Sobre HTML**

```html
  <!-- SOBRE -->
  <section id="sobre" aria-labelledby="sobre-title">
    <div class="container">
      <div class="sobre-inner">
        <div class="sobre-visual fade-in">
          <div class="sobre-card">
            <div class="sobre-card-icon">
              <i class="fa-solid fa-chart-line" aria-hidden="true"></i>
            </div>
            <h3>Nossa história</h3>
            <p>Fundada em 2012 com o propósito de ser mais do que um escritório contábil — um parceiro estratégico que guia o empreendedor rumo ao sucesso.</p>
            <div class="sobre-card-year" aria-hidden="true">2012</div>
          </div>
        </div>
        <div class="sobre-content fade-in">
          <span class="section-tag">Quem somos</span>
          <h2 class="section-title" id="sobre-title">Uma contabilidade que pensa junto com você</h2>
          <p class="sobre-text">
            Desde 2012, a Planejar Exata Contabilidade nasceu com um propósito claro: auxiliar o empreendedor nas suas decisões de forma estratégica e analítica, focando em soluções financeiras com um diferencial marcante.
          </p>
          <p class="sobre-text">
            Não nos limitamos a cuidar de impostos ou burocracias. Nossa abordagem é pegar na mão do empreendedor e guiá-lo ao sucesso, atuando nos mínimos detalhes para que cada decisão seja embasada em dados reais.
          </p>
          <p class="sobre-text">
            Hoje, somos referência para pequenas e médias empresas da região de Juína-MT, unindo tecnologia, humanização e rigor técnico em cada atendimento.
          </p>
          <div class="sobre-highlight">
            <i class="fa-solid fa-quote-left" aria-hidden="true"></i>
            <p>"Transformamos números em inteligência estratégica, para que nossos clientes possam focar no que realmente importa: o crescimento do seu negócio."</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add sobre section with company history and brand card"
```

---

## Task 5: Seção Missão, Visão e Valores

**Files:**
- Modify: `index.html` — add MVV CSS and HTML

- [ ] **Step 1: Add MVV CSS inside `<style>` (before `</style>`)**

```css
    /* ===== MISSÃO VISÃO VALORES ===== */
    #mvv {
      padding: 96px 0;
      background: var(--off-white);
    }
    .mvv-header {
      text-align: center;
      margin-bottom: 64px;
    }
    .mvv-header .section-subtitle {
      margin: 0 auto;
    }
    .mvv-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 32px;
    }
    .mvv-card {
      background: var(--white);
      border-radius: var(--radius-lg);
      padding: 40px 32px;
      text-align: center;
      box-shadow: var(--shadow-sm);
      border-top: 4px solid transparent;
      transition: transform var(--transition), box-shadow var(--transition), border-color var(--transition);
    }
    .mvv-card:hover {
      transform: translateY(-6px);
      box-shadow: var(--shadow-lg);
      border-color: var(--accent);
    }
    .mvv-icon {
      width: 72px;
      height: 72px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--primary), var(--primary-light));
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto 24px;
      font-size: 1.8rem;
      color: var(--accent);
    }
    .mvv-card h3 {
      font-size: 1.3rem;
      color: var(--primary);
      margin-bottom: 12px;
    }
    .mvv-card p {
      font-size: 0.92rem;
      color: var(--gray-600);
      line-height: 1.75;
    }
    .valores-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
      margin-top: 48px;
    }
    .valor-item {
      display: flex;
      align-items: center;
      gap: 12px;
      background: var(--white);
      border-radius: var(--radius);
      padding: 16px 20px;
      box-shadow: var(--shadow-sm);
    }
    .valor-item i {
      color: var(--accent);
      font-size: 1.1rem;
      flex-shrink: 0;
    }
    .valor-item span {
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--gray-800);
    }
    @media (max-width: 768px) {
      .mvv-grid {
        grid-template-columns: 1fr;
        gap: 24px;
      }
    }
```

- [ ] **Step 2: Replace `<!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->` with MVV HTML**

```html
  <!-- MISSÃO VISÃO VALORES -->
  <section id="mvv" aria-labelledby="mvv-title">
    <div class="container">
      <div class="mvv-header fade-in">
        <span class="section-tag">Nossa essência</span>
        <h2 class="section-title" id="mvv-title">Missão, visão e valores</h2>
        <p class="section-subtitle">Os princípios que guiam cada decisão e cada atendimento da Planejar Exata Contabilidade.</p>
      </div>
      <div class="mvv-grid">
        <div class="mvv-card fade-in">
          <div class="mvv-icon">
            <i class="fa-solid fa-bullseye" aria-hidden="true"></i>
          </div>
          <h3>Missão</h3>
          <p>Transformar números em inteligência estratégica, garantindo a conformidade legal e a saúde financeira dos nossos clientes para que eles possam focar no crescimento de seus negócios.</p>
        </div>
        <div class="mvv-card fade-in">
          <div class="mvv-icon">
            <i class="fa-solid fa-eye" aria-hidden="true"></i>
          </div>
          <h3>Visão</h3>
          <p>Ser o parceiro estratégico de referência para pequenas e médias empresas na região, reconhecido pela inovação tecnológica e pela humanização dos processos contábeis até 2028.</p>
        </div>
        <div class="mvv-card fade-in">
          <div class="mvv-icon">
            <i class="fa-solid fa-gem" aria-hidden="true"></i>
          </div>
          <h3>Valores</h3>
          <p>Ética e transparência, precisão no erro zero, proatividade na antecipação de cenários, inovação tecnológica e parceria genuína com cada cliente.</p>
        </div>
      </div>
      <div class="valores-grid fade-in">
        <div class="valor-item">
          <i class="fa-solid fa-shield-halved" aria-hidden="true"></i>
          <span>Ética e transparência</span>
        </div>
        <div class="valor-item">
          <i class="fa-solid fa-circle-check" aria-hidden="true"></i>
          <span>Precisão</span>
        </div>
        <div class="valor-item">
          <i class="fa-solid fa-bolt" aria-hidden="true"></i>
          <span>Proatividade</span>
        </div>
        <div class="valor-item">
          <i class="fa-solid fa-lightbulb" aria-hidden="true"></i>
          <span>Inovação</span>
        </div>
        <div class="valor-item">
          <i class="fa-solid fa-handshake" aria-hidden="true"></i>
          <span>Parceria</span>
        </div>
      </div>
    </div>
  </section>

  <!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add missão visão e valores section with cards and values grid"
```

---

## Task 6: Seção Serviços

**Files:**
- Modify: `index.html` — add Serviços CSS and HTML

- [ ] **Step 1: Add Serviços CSS inside `<style>` (before `</style>`)**

```css
    /* ===== SERVIÇOS ===== */
    #servicos {
      padding: 96px 0;
      background: var(--white);
    }
    .servicos-header {
      margin-bottom: 64px;
    }
    .servicos-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 32px;
    }
    .servico-card {
      display: flex;
      gap: 24px;
      background: var(--white);
      border: 1px solid var(--gray-200);
      border-radius: var(--radius-lg);
      padding: 36px 32px;
      transition: border-color var(--transition), box-shadow var(--transition), transform var(--transition);
    }
    .servico-card:hover {
      border-color: var(--accent);
      box-shadow: var(--shadow-md);
      transform: translateY(-4px);
    }
    .servico-icon {
      width: 60px;
      height: 60px;
      border-radius: var(--radius);
      background: linear-gradient(135deg, var(--primary), var(--primary-light));
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.5rem;
      color: var(--accent);
      flex-shrink: 0;
    }
    .servico-body h3 {
      font-size: 1.15rem;
      color: var(--primary);
      margin-bottom: 10px;
    }
    .servico-body p {
      font-size: 0.92rem;
      color: var(--gray-600);
      line-height: 1.7;
    }
    .servico-body ul {
      margin-top: 12px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }
    .servico-body ul li {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.85rem;
      color: var(--gray-600);
    }
    .servico-body ul li i {
      color: var(--accent);
      font-size: 0.7rem;
      flex-shrink: 0;
    }
    @media (max-width: 768px) {
      .servicos-grid {
        grid-template-columns: 1fr;
        gap: 24px;
      }
      .servico-card {
        flex-direction: column;
        gap: 16px;
      }
    }
```

- [ ] **Step 2: Replace `<!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->` with Serviços HTML**

```html
  <!-- SERVIÇOS -->
  <section id="servicos" aria-labelledby="servicos-title">
    <div class="container">
      <div class="servicos-header fade-in">
        <span class="section-tag">O que oferecemos</span>
        <h2 class="section-title" id="servicos-title">Soluções completas para o seu negócio</h2>
        <p class="section-subtitle">Da conformidade fiscal ao crescimento estratégico — estamos com você em cada etapa.</p>
      </div>
      <div class="servicos-grid">
        <div class="servico-card fade-in">
          <div class="servico-icon">
            <i class="fa-solid fa-calculator" aria-hidden="true"></i>
          </div>
          <div class="servico-body">
            <h3>Serviços de contabilidade</h3>
            <p>Escrituração contábil completa, apuração de impostos e elaboração de demonstrativos financeiros com precisão e conformidade legal.</p>
            <ul>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Escrituração fiscal e contábil</li>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Apuração de tributos</li>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Demonstrativos financeiros</li>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Folha de pagamento</li>
            </ul>
          </div>
        </div>
        <div class="servico-card fade-in">
          <div class="servico-icon">
            <i class="fa-solid fa-briefcase" aria-hidden="true"></i>
          </div>
          <div class="servico-body">
            <h3>Assessoria contábil</h3>
            <p>Orientação estratégica para tomada de decisões financeiras, planejamento tributário e estruturação empresarial focada em resultados.</p>
            <ul>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Planejamento tributário</li>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Abertura e encerramento de empresas</li>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Análise de viabilidade econômica</li>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Consultoria financeira</li>
            </ul>
          </div>
        </div>
        <div class="servico-card fade-in">
          <div class="servico-icon">
            <i class="fa-solid fa-shield-halved" aria-hidden="true"></i>
          </div>
          <div class="servico-body">
            <h3>Compliance</h3>
            <p>Garantia de conformidade com a legislação vigente, reduzindo riscos fiscais e trabalhistas para a sua empresa operar com segurança.</p>
            <ul>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Auditoria preventiva</li>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Adequação à LGPD</li>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Gestão de riscos fiscais</li>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Regularização de pendências</li>
            </ul>
          </div>
        </div>
        <div class="servico-card fade-in">
          <div class="servico-icon">
            <i class="fa-solid fa-desktop" aria-hidden="true"></i>
          </div>
          <div class="servico-body">
            <h3>Software de gestão</h3>
            <p>Tecnologia para desburocratizar o dia a dia da sua empresa, com sistemas de gestão integrados que facilitam o controle financeiro e operacional.</p>
            <ul>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Implementação de sistemas ERP</li>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Emissão de notas fiscais</li>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Controle de estoque e vendas</li>
              <li><i class="fa-solid fa-circle-dot" aria-hidden="true"></i> Relatórios gerenciais</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add serviços section with 4 service cards"
```

---

## Task 7: Seção Diferenciais

**Files:**
- Modify: `index.html` — add Diferenciais CSS and HTML

- [ ] **Step 1: Add Diferenciais CSS inside `<style>` (before `</style>`)**

```css
    /* ===== DIFERENCIAIS ===== */
    #diferenciais {
      padding: 96px 0;
      background: linear-gradient(135deg, var(--primary-dark) 0%, var(--primary) 100%);
      position: relative;
      overflow: hidden;
    }
    #diferenciais::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0; bottom: 0;
      background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23C9A020' fill-opacity='0.04'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
      pointer-events: none;
    }
    .diferenciais-inner {
      position: relative;
      z-index: 1;
    }
    .diferenciais-header {
      text-align: center;
      margin-bottom: 64px;
    }
    .diferenciais-header .section-title { color: var(--white); }
    .diferenciais-header .section-subtitle { color: rgba(255,255,255,0.75); margin: 0 auto; }
    .diferenciais-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 28px;
    }
    .diferencial-card {
      background: rgba(255,255,255,0.07);
      border: 1px solid rgba(201,160,32,0.25);
      border-radius: var(--radius-lg);
      padding: 36px 28px;
      text-align: center;
      transition: background var(--transition), border-color var(--transition), transform var(--transition);
    }
    .diferencial-card:hover {
      background: rgba(255,255,255,0.12);
      border-color: rgba(201,160,32,0.6);
      transform: translateY(-4px);
    }
    .diferencial-icon {
      width: 64px;
      height: 64px;
      border-radius: 50%;
      background: rgba(201,160,32,0.15);
      border: 2px solid var(--accent);
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto 20px;
      font-size: 1.5rem;
      color: var(--accent);
    }
    .diferencial-card h3 {
      font-size: 1.1rem;
      color: var(--white);
      margin-bottom: 12px;
    }
    .diferencial-card p {
      font-size: 0.88rem;
      color: rgba(255,255,255,0.7);
      line-height: 1.7;
    }
    .diferenciais-cta {
      text-align: center;
      margin-top: 56px;
    }
    @media (max-width: 900px) {
      .diferenciais-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }
    @media (max-width: 560px) {
      .diferenciais-grid {
        grid-template-columns: 1fr;
      }
    }
```

- [ ] **Step 2: Replace `<!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->` with Diferenciais HTML**

```html
  <!-- DIFERENCIAIS -->
  <section id="diferenciais" aria-labelledby="diferenciais-title">
    <div class="container diferenciais-inner">
      <div class="diferenciais-header fade-in">
        <span class="section-tag">Por que nos escolher</span>
        <h2 class="section-title" id="diferenciais-title">O que nos torna diferentes</h2>
        <p class="section-subtitle">Não somos apenas prestadores de serviço — somos aliados no crescimento do seu negócio.</p>
      </div>
      <div class="diferenciais-grid">
        <div class="diferencial-card fade-in">
          <div class="diferencial-icon">
            <i class="fa-solid fa-brain" aria-hidden="true"></i>
          </div>
          <h3>Inteligência estratégica</h3>
          <p>Transformamos dados contábeis em informação estratégica para você tomar decisões com mais segurança e clareza.</p>
        </div>
        <div class="diferencial-card fade-in">
          <div class="diferencial-icon">
            <i class="fa-solid fa-clock" aria-hidden="true"></i>
          </div>
          <h3>Pontualidade e precisão</h3>
          <p>Compromisso com prazos e zero tolerância a erros. Sua empresa em dia com todas as obrigações fiscais e trabalhistas.</p>
        </div>
        <div class="diferencial-card fade-in">
          <div class="diferencial-icon">
            <i class="fa-solid fa-magnifying-glass-chart" aria-hidden="true"></i>
          </div>
          <h3>Atenção aos detalhes</h3>
          <p>Cuidamos dos mínimos detalhes do seu negócio, não apenas dos impostos — porque cada detalhe pode impactar o resultado.</p>
        </div>
        <div class="diferencial-card fade-in">
          <div class="diferencial-icon">
            <i class="fa-solid fa-microchip" aria-hidden="true"></i>
          </div>
          <h3>Tecnologia aplicada</h3>
          <p>Utilizamos ferramentas modernas para desburocratizar processos, aumentar a eficiência e oferecer mais transparência no atendimento.</p>
        </div>
        <div class="diferencial-card fade-in">
          <div class="diferencial-icon">
            <i class="fa-solid fa-user-tie" aria-hidden="true"></i>
          </div>
          <h3>Atendimento humanizado</h3>
          <p>Cada cliente recebe atenção personalizada. Aqui você não é um número — é um parceiro com quem construímos resultados juntos.</p>
        </div>
        <div class="diferencial-card fade-in">
          <div class="diferencial-icon">
            <i class="fa-solid fa-map-location-dot" aria-hidden="true"></i>
          </div>
          <h3>Presença regional</h3>
          <p>Conhecemos profundamente o mercado de Juína-MT e região, oferecendo consultoria com contexto local e expertise nacional.</p>
        </div>
      </div>
      <div class="diferenciais-cta fade-in">
        <a href="https://wa.me/556635663698" class="btn-primary" target="_blank" rel="noopener noreferrer">
          <i class="fa-brands fa-whatsapp" aria-hidden="true"></i> Quero ser parceiro da Planejar Exata
        </a>
      </div>
    </div>
  </section>

  <!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add diferenciais section with 6 feature cards on dark background"
```

---

## Task 8: Seção Contato com mapa

**Files:**
- Modify: `index.html` — add Contato CSS and HTML

- [ ] **Step 1: Add Contato CSS inside `<style>` (before `</style>`)**

```css
    /* ===== CONTATO ===== */
    #contato {
      padding: 96px 0;
      background: var(--off-white);
    }
    .contato-inner {
      display: grid;
      grid-template-columns: 1fr 1.2fr;
      gap: 64px;
      align-items: start;
    }
    .contato-info .section-subtitle {
      margin-bottom: 40px;
      max-width: 100%;
    }
    .contato-list {
      display: flex;
      flex-direction: column;
      gap: 20px;
      margin-bottom: 36px;
    }
    .contato-item {
      display: flex;
      align-items: flex-start;
      gap: 16px;
    }
    .contato-item-icon {
      width: 44px;
      height: 44px;
      border-radius: var(--radius);
      background: var(--primary);
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--accent);
      font-size: 1rem;
      flex-shrink: 0;
    }
    .contato-item-body strong {
      display: block;
      font-size: 0.78rem;
      font-weight: 600;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--gray-600);
      margin-bottom: 2px;
    }
    .contato-item-body span,
    .contato-item-body a {
      font-size: 0.95rem;
      color: var(--gray-800);
      line-height: 1.5;
    }
    .contato-item-body a:hover { color: var(--primary); text-decoration: underline; }
    .contato-social {
      display: flex;
      gap: 12px;
    }
    .social-link {
      width: 42px;
      height: 42px;
      border-radius: var(--radius);
      background: var(--primary);
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--accent);
      font-size: 1.1rem;
      transition: background var(--transition), color var(--transition);
    }
    .social-link:hover, .social-link:focus {
      background: var(--accent);
      color: var(--primary-dark);
      outline: 2px solid var(--primary);
      outline-offset: 2px;
    }
    .mapa-wrap {
      border-radius: var(--radius-lg);
      overflow: hidden;
      box-shadow: var(--shadow-md);
    }
    .mapa-wrap iframe {
      display: block;
      width: 100%;
      height: 420px;
      border: none;
    }
    .mapa-link {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      margin-top: 12px;
      font-size: 0.88rem;
      font-weight: 500;
      color: var(--primary);
      transition: color var(--transition);
    }
    .mapa-link:hover { color: var(--accent-dark); text-decoration: underline; }
    .mapa-link i { font-size: 0.8rem; }
    @media (max-width: 900px) {
      .contato-inner {
        grid-template-columns: 1fr;
        gap: 40px;
      }
    }
```

- [ ] **Step 2: Replace `<!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->` with Contato HTML**

```html
  <!-- CONTATO -->
  <section id="contato" aria-labelledby="contato-title">
    <div class="container">
      <div class="fade-in" style="margin-bottom:48px;">
        <span class="section-tag">Fale conosco</span>
        <h2 class="section-title" id="contato-title">Estamos prontos para atender você</h2>
        <p class="section-subtitle">Entre em contato pelo WhatsApp, telefone ou visite nosso escritório em Juína-MT.</p>
      </div>
      <div class="contato-inner">
        <div class="contato-info fade-in">
          <div class="contato-list">
            <div class="contato-item">
              <div class="contato-item-icon">
                <i class="fa-solid fa-location-dot" aria-hidden="true"></i>
              </div>
              <div class="contato-item-body">
                <strong>Endereço</strong>
                <span>Av. Londrina, 677 N — Sala 05<br>Lote 17, Quadra 42, Módulo 05<br>Juína — MT</span>
              </div>
            </div>
            <div class="contato-item">
              <div class="contato-item-icon">
                <i class="fa-solid fa-phone" aria-hidden="true"></i>
              </div>
              <div class="contato-item-body">
                <strong>Telefone / WhatsApp</strong>
                <a href="https://wa.me/556635663698" target="_blank" rel="noopener noreferrer">(66) 3566-3698</a>
              </div>
            </div>
            <div class="contato-item">
              <div class="contato-item-icon">
                <i class="fa-solid fa-envelope" aria-hidden="true"></i>
              </div>
              <div class="contato-item-body">
                <strong>E-mail</strong>
                <a href="mailto:manhani.marcia@gmail.com">manhani.marcia@gmail.com</a>
              </div>
            </div>
            <div class="contato-item">
              <div class="contato-item-icon">
                <i class="fa-solid fa-clock" aria-hidden="true"></i>
              </div>
              <div class="contato-item-body">
                <strong>Horário de atendimento</strong>
                <span>Segunda a sexta-feira<br>7h30 – 11h30 | 13h15 – 18h00</span>
              </div>
            </div>
          </div>
          <div class="contato-social">
            <a href="https://www.instagram.com/reel/DLainiSx4Dx/?igsh=MXNxdTdtZHJidDVhdA==" class="social-link" target="_blank" rel="noopener noreferrer" aria-label="Instagram da Planejar Exata Contabilidade">
              <i class="fa-brands fa-instagram" aria-hidden="true"></i>
            </a>
            <a href="https://wa.me/556635663698" class="social-link" target="_blank" rel="noopener noreferrer" aria-label="WhatsApp da Planejar Exata Contabilidade">
              <i class="fa-brands fa-whatsapp" aria-hidden="true"></i>
            </a>
          </div>
        </div>
        <div class="fade-in">
          <div class="mapa-wrap">
            <iframe
              src="https://maps.google.com/maps?q=Av+Londrina+677+Ju%C3%ADna+MT&t=&z=16&ie=UTF8&iwloc=&output=embed"
              title="Localização da Planejar Exata Contabilidade em Juína-MT"
              loading="lazy"
              allowfullscreen
              referrerpolicy="no-referrer-when-downgrade">
            </iframe>
          </div>
          <a href="https://maps.app.goo.gl/HjCSRxh2UVYGuaEp7" class="mapa-link" target="_blank" rel="noopener noreferrer">
            <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i> Abrir no Google Maps
          </a>
        </div>
      </div>
    </div>
  </section>

  <!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add contato section with address, phone, email, hours and embedded map"
```

---

## Task 9: Footer interno, botão WhatsApp flutuante e rodapé MonteSite

**Files:**
- Modify: `index.html` — add Footer CSS, footer HTML, WhatsApp button

- [ ] **Step 1: Add Footer + WhatsApp CSS inside `<style>` (before `</style>`)**

```css
    /* ===== FOOTER INTERNO ===== */
    #footer-interno {
      background: var(--primary-dark);
      padding: 56px 0 32px;
      color: rgba(255,255,255,0.85);
    }
    .footer-inner {
      display: grid;
      grid-template-columns: 1.5fr 1fr 1fr;
      gap: 48px;
      margin-bottom: 40px;
    }
    .footer-brand {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }
    .footer-logo {
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .footer-logo img {
      height: 48px;
      width: 48px;
      object-fit: contain;
      border-radius: 50%;
    }
    .footer-logo-name {
      font-family: var(--font-heading);
      font-size: 1rem;
      font-weight: 700;
      color: var(--white);
    }
    .footer-logo-sub {
      font-size: 0.65rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--accent);
    }
    .footer-desc {
      font-size: 0.88rem;
      line-height: 1.7;
      color: rgba(255,255,255,0.65);
    }
    .footer-cnpj {
      font-size: 0.78rem;
      color: rgba(255,255,255,0.4);
    }
    .footer-col h4 {
      font-family: var(--font-heading);
      font-size: 0.95rem;
      color: var(--accent);
      margin-bottom: 16px;
      letter-spacing: 0.05em;
    }
    .footer-links {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .footer-links a {
      font-size: 0.88rem;
      color: rgba(255,255,255,0.65);
      transition: color var(--transition);
    }
    .footer-links a:hover { color: var(--accent); }
    .footer-bottom {
      border-top: 1px solid rgba(255,255,255,0.1);
      padding-top: 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
    }
    .footer-copyright {
      font-size: 0.82rem;
      color: rgba(255,255,255,0.45);
    }
    .footer-bottom-links {
      display: flex;
      gap: 20px;
    }
    .footer-bottom-links a {
      font-size: 0.82rem;
      color: rgba(255,255,255,0.45);
      transition: color var(--transition);
    }
    .footer-bottom-links a:hover { color: var(--accent); }
    @media (max-width: 768px) {
      .footer-inner {
        grid-template-columns: 1fr;
        gap: 32px;
      }
      .footer-bottom {
        flex-direction: column;
        text-align: center;
      }
    }

    /* ===== WHATSAPP FLUTUANTE ===== */
    .whatsapp-float {
      position: fixed;
      bottom: 28px;
      right: 28px;
      z-index: 999;
      width: 56px;
      height: 56px;
      border-radius: 50%;
      background: #25D366;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 16px rgba(37,211,102,0.4);
      color: var(--white);
      font-size: 1.6rem;
      transition: background var(--transition), box-shadow var(--transition), transform var(--transition);
    }
    .whatsapp-float:hover, .whatsapp-float:focus {
      background: #1ebe5d;
      box-shadow: 0 6px 24px rgba(37,211,102,0.55);
      transform: scale(1.05);
      outline: 2px solid rgba(37,211,102,0.5);
      outline-offset: 2px;
    }
```

- [ ] **Step 2: Replace `<!-- CONTENT WILL BE ADDED IN SUBSEQUENT TASKS -->` with footer HTML and WhatsApp button**

```html
  <!-- FOOTER INTERNO -->
  <footer id="footer-interno" role="contentinfo">
    <div class="container">
      <div class="footer-inner">
        <div class="footer-brand">
          <div class="footer-logo">
            <img src="1776690003108_logo-removebg-preview.png" alt="Logo Planejar Exata Contabilidade">
            <div>
              <div class="footer-logo-name">Planejar Exata</div>
              <div class="footer-logo-sub">Contabilidade</div>
            </div>
          </div>
          <p class="footer-desc">Mais do que contabilidade, oferecemos direção para que sua empresa cresça com clareza, organização e resultados.</p>
          <p class="footer-cnpj">CNPJ: 16.679.130/0001-32</p>
        </div>
        <div class="footer-col">
          <h4>Navegação</h4>
          <nav class="footer-links" aria-label="Links do rodapé">
            <a href="#inicio">Início</a>
            <a href="#sobre">Sobre nós</a>
            <a href="#mvv">Missão e valores</a>
            <a href="#servicos">Serviços</a>
            <a href="#diferenciais">Diferenciais</a>
            <a href="#contato">Contato</a>
          </nav>
        </div>
        <div class="footer-col">
          <h4>Contato</h4>
          <div class="footer-links">
            <a href="https://wa.me/556635663698" target="_blank" rel="noopener noreferrer">(66) 3566-3698</a>
            <a href="mailto:manhani.marcia@gmail.com">manhani.marcia@gmail.com</a>
            <span style="font-size:0.88rem;color:rgba(255,255,255,0.65);line-height:1.6;">Av. Londrina, 677 N — Sala 05<br>Juína — MT</span>
            <span style="font-size:0.88rem;color:rgba(255,255,255,0.65);">Seg–Sex: 7h30–11h30 | 13h15–18h00</span>
          </div>
        </div>
      </div>
      <div class="footer-bottom">
        <p class="footer-copyright">© <span id="footer-year">2024</span> Planejar Exata Contabilidade. Todos os direitos reservados.</p>
        <div class="footer-bottom-links">
          <a href="https://www.instagram.com/reel/DLainiSx4Dx/?igsh=MXNxdTdtZHJidDVhdA==" target="_blank" rel="noopener noreferrer">Instagram</a>
          <a href="https://wa.me/556635663698" target="_blank" rel="noopener noreferrer">WhatsApp</a>
        </div>
      </div>
    </div>
  </footer>

  <!-- WHATSAPP FLUTUANTE -->
  <a href="https://wa.me/556635663698"
     class="whatsapp-float"
     target="_blank"
     rel="noopener noreferrer"
     aria-label="Falar com a Planejar Exata Contabilidade pelo WhatsApp">
    <i class="fa-brands fa-whatsapp" aria-hidden="true"></i>
  </a>
```

- [ ] **Step 3: Add footer year script — inside the existing `<script>` tag, at the end before the closing `</script>`**

```js
    // Update footer year
    document.getElementById('footer-year').textContent = new Date().getFullYear();
```

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add footer with company info, navigation links and WhatsApp floating button"
```

---

## Task 10: sitemap.xml e robots.txt

**Files:**
- Create: `sitemap.xml`
- Create: `robots.txt`

- [ ] **Step 1: Create sitemap.xml**

Create `/home/ramal614/Documentos/desenv-claude/planejar-exata-contabilidade/sitemap.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://planejarexata.com.br/</loc>
    <lastmod>2026-04-20</lastmod>
    <changefreq>monthly</changefreq>
    <priority>1.0</priority>
  </url>
</urlset>
```

- [ ] **Step 2: Create robots.txt**

Create `/home/ramal614/Documentos/desenv-claude/planejar-exata-contabilidade/robots.txt`:

```
User-agent: *
Allow: /

Sitemap: https://planejarexata.com.br/sitemap.xml
```

- [ ] **Step 3: Commit**

```bash
git add sitemap.xml robots.txt
git commit -m "feat: add sitemap.xml and robots.txt for SEO"
```

---

## Task 11: Ajustes finais — scroll suave âncoras, animações e revisão de acessibilidade

**Files:**
- Modify: `index.html` — final JS tweaks and accessibility pass

- [ ] **Step 1: Verify all `alt` attributes are present on all `<img>` tags**

Search the file for `<img` tags and confirm each has a non-empty `alt` attribute. Every img tag in the plan already has `alt` values — confirm they are present in the final file.

- [ ] **Step 2: Verify `lang="pt-BR"` is on the `<html>` tag**

```bash
grep -n 'lang=' /home/ramal614/Documentos/desenv-claude/planejar-exata-contabilidade/index.html | head -3
```
Expected: `1: <html lang="pt-BR">`

- [ ] **Step 3: Verify WhatsApp hrefs use full wa.me domain**

```bash
grep -n 'wa.me\|whatsapp.com' /home/ramal614/Documentos/desenv-claude/planejar-exata-contabilidade/index.html
```
Expected: all WhatsApp links use `https://wa.me/556635663698`

- [ ] **Step 4: Verify MonteSite footer script is present**

```bash
grep -n 'montesite-footer-badge\|get-footer-iframe' /home/ramal614/Documentos/desenv-claude/planejar-exata-contabilidade/index.html
```
Expected: 2 lines found (the div and the script tag)

- [ ] **Step 5: Final commit**

```bash
git add index.html
git commit -m "chore: final accessibility and SEO verification pass"
```

---

## Self-Review

### Spec coverage check

| Requirement | Covered |
|---|---|
| `lang="pt-BR"` | ✅ Task 1 |
| H1 = "Planejar Exata Contabilidade" na Hero | ✅ Task 3 |
| H2 = slogan na Hero | ✅ Task 3 |
| Header fixo sem sobreposição | ✅ Task 2 (padding-top via `--header-h`) |
| Botão WhatsApp flutuante, fixo, sem animação | ✅ Task 9 (sem animation/pulse) |
| href WhatsApp = `https://wa.me/556635663698` | ✅ Tasks 3, 7, 8, 9 |
| Mapa interativo Google Maps | ✅ Task 8 |
| Link mapa = `https://maps.app.goo.gl/HjCSRxh2UVYGuaEp7` | ✅ Task 8 |
| Rodapé MonteSite div + script | ✅ Task 1 (na estrutura base) |
| Favicon = logo | ✅ Task 1 |
| og:image = logo | ✅ Task 1 |
| Seção Sobre | ✅ Task 4 |
| Seção Missão/Visão/Valores | ✅ Task 5 |
| Seção Serviços (4 serviços) | ✅ Task 6 |
| Seção Diferenciais | ✅ Task 7 |
| Seção Contato | ✅ Task 8 |
| CNPJ | ✅ Task 9 (rodapé) |
| Horário de funcionamento | ✅ Task 8 + Task 9 |
| Email | ✅ Task 8 + Task 9 |
| Instagram | ✅ Task 8 + Task 9 |
| Contraste WCAG AA botões | ✅ CSS base (Task 1) |
| Fade-in animations | ✅ JS Task 2 + classes fade-in |
| sitemap.xml + robots.txt | ✅ Task 10 |
| Site responsivo | ✅ @media queries em cada task |
| Sem botão/seta na parte inferior da Hero | ✅ Task 3 (não adicionado) |
