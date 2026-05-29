# professional-portfolio- 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gregory Moss | UGC Creator & Cybersecurity Specialist</title>
<link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Bebas+Neue&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #050810;
    --bg2: #080d1a;
    --cyan: #00f5ff;
    --green: #00ff88;
    --orange: #ff6b00;
    --white: #e8eaf0;
    --muted: #4a5568;
    --card: rgba(255,255,255,0.03);
    --border: rgba(0,245,255,0.12);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--white);
    font-family: 'DM Sans', sans-serif;
    overflow-x: hidden;
    cursor: none;
  }

  /* Custom cursor */
  .cursor {
    position: fixed;
    width: 12px; height: 12px;
    background: var(--cyan);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9999;
    transform: translate(-50%, -50%);
    transition: transform 0.1s, background 0.2s;
    mix-blend-mode: screen;
  }
  .cursor-ring {
    position: fixed;
    width: 36px; height: 36px;
    border: 1px solid rgba(0,245,255,0.5);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9998;
    transform: translate(-50%, -50%);
    transition: all 0.15s ease;
  }

  /* Scanline overlay */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background: repeating-linear-gradient(
      0deg,
      transparent,
      transparent 2px,
      rgba(0,0,0,0.03) 2px,
      rgba(0,0,0,0.03) 4px
    );
    pointer-events: none;
    z-index: 100;
  }

  /* Grid background */
  body::after {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      linear-gradient(rgba(0,245,255,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,245,255,0.03) 1px, transparent 1px);
    background-size: 60px 60px;
    pointer-events: none;
    z-index: 0;
  }

  /* NAV */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 200;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1.2rem 4rem;
    background: rgba(5,8,16,0.85);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
  }
  .nav-logo {
    font-family: 'Share Tech Mono', monospace;
    color: var(--cyan);
    font-size: 1rem;
    letter-spacing: 0.2em;
  }
  .nav-logo span { color: var(--green); }
  .nav-links { display: flex; gap: 2.5rem; list-style: none; }
  .nav-links a {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.75rem;
    color: var(--muted);
    text-decoration: none;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--cyan); }
  .nav-cta {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.75rem;
    color: var(--bg);
    background: var(--cyan);
    border: none;
    padding: 0.6rem 1.4rem;
    letter-spacing: 0.1em;
    cursor: none;
    text-decoration: none;
    transition: background 0.2s, transform 0.1s;
  }
  .nav-cta:hover { background: var(--green); transform: translateY(-1px); }

  /* HERO */
  .hero {
    position: relative;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 0 4rem;
    z-index: 1;
    overflow: hidden;
  }

  .hero-eyebrow {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.75rem;
    color: var(--green);
    letter-spacing: 0.3em;
    text-transform: uppercase;
    margin-bottom: 1.5rem;
    opacity: 0;
    animation: fadeUp 0.6s 0.3s forwards;
  }
  .hero-eyebrow::before { content: '> '; color: var(--cyan); }

  .hero-name {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(5rem, 12vw, 11rem);
    line-height: 0.9;
    letter-spacing: 0.02em;
    color: var(--white);
    opacity: 0;
    animation: fadeUp 0.7s 0.5s forwards;
  }
  .hero-name .accent { color: var(--cyan); }

  .hero-tagline {
    margin-top: 2rem;
    font-size: 1.1rem;
    font-weight: 300;
    color: rgba(232,234,240,0.6);
    max-width: 520px;
    line-height: 1.7;
    opacity: 0;
    animation: fadeUp 0.7s 0.7s forwards;
  }

  .hero-tags {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
    margin-top: 2.5rem;
    opacity: 0;
    animation: fadeUp 0.7s 0.9s forwards;
  }
  .tag {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.15em;
    padding: 0.4rem 1rem;
    border: 1px solid;
    text-transform: uppercase;
  }
  .tag-cyan { border-color: var(--cyan); color: var(--cyan); }
  .tag-green { border-color: var(--green); color: var(--green); }
  .tag-orange { border-color: var(--orange); color: var(--orange); }

  .hero-btns {
    display: flex;
    gap: 1.2rem;
    margin-top: 3rem;
    opacity: 0;
    animation: fadeUp 0.7s 1.1s forwards;
  }
  .btn-primary {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.8rem;
    letter-spacing: 0.15em;
    padding: 1rem 2.2rem;
    background: var(--cyan);
    color: var(--bg);
    border: none;
    cursor: none;
    text-decoration: none;
    text-transform: uppercase;
    transition: all 0.2s;
    display: inline-block;
  }
  .btn-primary:hover { background: var(--green); transform: translateY(-2px); }
  .btn-secondary {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.8rem;
    letter-spacing: 0.15em;
    padding: 1rem 2.2rem;
    background: transparent;
    color: var(--white);
    border: 1px solid rgba(255,255,255,0.2);
    cursor: none;
    text-decoration: none;
    text-transform: uppercase;
    transition: all 0.2s;
    display: inline-block;
  }
  .btn-secondary:hover { border-color: var(--cyan); color: var(--cyan); }

  /* Glitch name effect */
  .glitch {
    position: relative;
  }
  .glitch::before, .glitch::after {
    content: attr(data-text);
    position: absolute;
    top: 0; left: 0;
    font-family: 'Bebas Neue', sans-serif;
    font-size: inherit;
    line-height: inherit;
    color: inherit;
  }
  .glitch::before {
    color: var(--cyan);
    clip-path: polygon(0 30%, 100% 30%, 100% 50%, 0 50%);
    animation: glitch1 4s infinite;
    opacity: 0.6;
  }
  .glitch::after {
    color: var(--orange);
    clip-path: polygon(0 60%, 100% 60%, 100% 80%, 0 80%);
    animation: glitch2 4s infinite;
    opacity: 0.4;
  }

  /* Hero deco */
  .hero-deco {
    position: absolute;
    right: 4rem;
    top: 50%;
    transform: translateY(-50%);
    width: 380px;
    height: 380px;
    opacity: 0;
    animation: fadeIn 1s 1.3s forwards;
  }
  .deco-ring {
    position: absolute;
    border-radius: 50%;
    border: 1px solid;
  }
  .deco-ring:nth-child(1) {
    inset: 0;
    border-color: rgba(0,245,255,0.15);
    animation: spin 20s linear infinite;
  }
  .deco-ring:nth-child(2) {
    inset: 30px;
    border-color: rgba(0,255,136,0.1);
    animation: spin 15s linear infinite reverse;
  }
  .deco-ring:nth-child(3) {
    inset: 70px;
    border-color: rgba(255,107,0,0.1);
    animation: spin 25s linear infinite;
  }
  .deco-center {
    position: absolute;
    inset: 120px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(0,245,255,0.08) 0%, transparent 70%);
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .deco-center span {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.65rem;
    color: var(--cyan);
    letter-spacing: 0.2em;
    text-align: center;
    line-height: 2;
  }
  .deco-dot {
    position: absolute;
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--cyan);
    top: 50%; left: 50%;
    transform-origin: 0 0;
  }

  /* SECTION SHARED */
  section {
    position: relative;
    z-index: 1;
    padding: 6rem 4rem;
  }
  .section-label {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.7rem;
    color: var(--cyan);
    letter-spacing: 0.3em;
    text-transform: uppercase;
    margin-bottom: 1rem;
  }
  .section-label::before { content: '// '; }
  .section-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(2.5rem, 6vw, 5rem);
    line-height: 1;
    margin-bottom: 3rem;
    color: var(--white);
  }

  /* ABOUT */
  .about {
    background: var(--bg2);
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
  }
  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 5rem;
    align-items: center;
  }
  .about-text p {
    font-size: 1rem;
    line-height: 1.8;
    color: rgba(232,234,240,0.7);
    margin-bottom: 1.2rem;
  }
  .about-text p strong { color: var(--cyan); font-weight: 500; }
  .about-stats {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem;
  }
  .stat-card {
    background: var(--card);
    border: 1px solid var(--border);
    padding: 1.8rem;
    position: relative;
    overflow: hidden;
    transition: border-color 0.2s;
  }
  .stat-card:hover { border-color: var(--cyan); }
  .stat-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, var(--cyan), var(--green));
    opacity: 0;
    transition: opacity 0.2s;
  }
  .stat-card:hover::before { opacity: 1; }
  .stat-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 3rem;
    color: var(--cyan);
    line-height: 1;
  }
  .stat-label {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.65rem;
    color: var(--muted);
    letter-spacing: 0.15em;
    text-transform: uppercase;
    margin-top: 0.4rem;
  }

  /* NICHES */
  .niches-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
    margin-top: 1rem;
  }
  .niche-card {
    background: var(--card);
    border: 1px solid var(--border);
    padding: 3rem;
    position: relative;
    overflow: hidden;
    transition: transform 0.3s, border-color 0.3s;
  }
  .niche-card:hover { transform: translateY(-4px); }
  .niche-card.food:hover { border-color: var(--orange); }
  .niche-card.cyber:hover { border-color: var(--cyan); }
  .niche-card .bg-letter {
    position: absolute;
    right: -1rem;
    bottom: -2rem;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 12rem;
    opacity: 0.03;
    line-height: 1;
    pointer-events: none;
    user-select: none;
  }
  .niche-icon {
    font-size: 2.5rem;
    margin-bottom: 1.5rem;
  }
  .niche-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2.2rem;
    margin-bottom: 1rem;
  }
  .niche-card.food .niche-title { color: var(--orange); }
  .niche-card.cyber .niche-title { color: var(--cyan); }
  .niche-desc {
    font-size: 0.9rem;
    line-height: 1.7;
    color: rgba(232,234,240,0.6);
    margin-bottom: 1.8rem;
  }
  .niche-services {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 0.6rem;
  }
  .niche-services li {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.72rem;
    letter-spacing: 0.1em;
    color: rgba(232,234,240,0.5);
    display: flex;
    align-items: center;
    gap: 0.8rem;
  }
  .niche-card.food .niche-services li::before { content: '▸'; color: var(--orange); }
  .niche-card.cyber .niche-services li::before { content: '▸'; color: var(--cyan); }

  /* CREDENTIALS */
  .credentials { background: var(--bg2); border-top: 1px solid var(--border); border-bottom: 1px solid var(--border); }
  .cred-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
  }
  .cred-card {
    background: var(--card);
    border: 1px solid var(--border);
    padding: 2rem;
    transition: border-color 0.2s;
    position: relative;
  }
  .cred-card:hover { border-color: var(--green); }
  .cred-type {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.65rem;
    color: var(--green);
    letter-spacing: 0.2em;
    text-transform: uppercase;
    margin-bottom: 0.8rem;
  }
  .cred-name {
    font-size: 0.95rem;
    font-weight: 500;
    color: var(--white);
    margin-bottom: 0.4rem;
    line-height: 1.4;
  }
  .cred-org {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.7rem;
    color: var(--muted);
    letter-spacing: 0.1em;
  }

  /* SKILLS */
  .skills-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 3rem;
  }
  .skill-group-title {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.75rem;
    color: var(--cyan);
    letter-spacing: 0.2em;
    text-transform: uppercase;
    margin-bottom: 1.5rem;
    padding-bottom: 0.8rem;
    border-bottom: 1px solid var(--border);
  }
  .skill-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.6rem;
  }
  .skill-tag {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.1em;
    padding: 0.35rem 0.8rem;
    background: rgba(0,245,255,0.05);
    border: 1px solid rgba(0,245,255,0.15);
    color: rgba(232,234,240,0.6);
    text-transform: uppercase;
    transition: all 0.2s;
  }
  .skill-tag:hover {
    background: rgba(0,245,255,0.1);
    border-color: var(--cyan);
    color: var(--cyan);
  }

  /* PLATFORMS */
  .platforms { background: var(--bg2); border-top: 1px solid var(--border); }
  .platforms-row {
    display: flex;
    gap: 1.5rem;
    justify-content: center;
    flex-wrap: wrap;
  }
  .platform-card {
    background: var(--card);
    border: 1px solid var(--border);
    padding: 2.5rem 3rem;
    text-align: center;
    flex: 1;
    min-width: 180px;
    max-width: 240px;
    transition: all 0.2s;
  }
  .platform-card:hover { border-color: var(--cyan); transform: translateY(-4px); }
  .platform-icon { font-size: 2.2rem; margin-bottom: 1rem; display: block; }
  .platform-name {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.4rem;
    letter-spacing: 0.1em;
    color: var(--white);
  }
  .platform-handle {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.65rem;
    color: var(--cyan);
    letter-spacing: 0.15em;
    margin-top: 0.4rem;
  }

  /* CTA */
  .cta-section {
    text-align: center;
    padding: 8rem 4rem;
    position: relative;
    overflow: hidden;
  }
  .cta-section::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse at center, rgba(0,245,255,0.05) 0%, transparent 70%);
    pointer-events: none;
  }
  .cta-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(3rem, 8vw, 7rem);
    line-height: 1;
    margin-bottom: 1.5rem;
  }
  .cta-title .line2 { color: var(--cyan); }
  .cta-sub {
    font-size: 1rem;
    color: rgba(232,234,240,0.5);
    margin-bottom: 3rem;
    font-family: 'Share Tech Mono', monospace;
    letter-spacing: 0.1em;
  }
  .cta-email {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.85rem;
    color: var(--green);
    letter-spacing: 0.15em;
    margin-top: 2rem;
    display: block;
  }

  /* FOOTER */
  footer {
    border-top: 1px solid var(--border);
    padding: 2rem 4rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    z-index: 1;
    position: relative;
  }
  .footer-copy {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.65rem;
    color: var(--muted);
    letter-spacing: 0.15em;
  }
  .footer-links {
    display: flex;
    gap: 2rem;
    list-style: none;
  }
  .footer-links a {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.65rem;
    color: var(--muted);
    text-decoration: none;
    letter-spacing: 0.1em;
    transition: color 0.2s;
  }
  .footer-links a:hover { color: var(--cyan); }

  /* Ticker */
  .ticker-wrap {
    overflow: hidden;
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
    padding: 0.8rem 0;
    background: rgba(0,245,255,0.02);
  }
  .ticker-track {
    display: flex;
    white-space: nowrap;
    animation: ticker 30s linear infinite;
  }
  .ticker-item {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--muted);
    padding: 0 3rem;
  }
  .ticker-item span { color: var(--cyan); }

  /* ANIMATIONS */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }
  @keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
  }
  @keyframes glitch1 {
    0%, 90%, 100% { transform: translate(0); }
    92% { transform: translate(-3px, 1px); }
    94% { transform: translate(3px, -1px); }
    96% { transform: translate(0); }
  }
  @keyframes glitch2 {
    0%, 88%, 100% { transform: translate(0); }
    90% { transform: translate(2px, 2px); }
    92% { transform: translate(-2px, -1px); }
    94% { transform: translate(0); }
  }
  @keyframes ticker {
    from { transform: translateX(0); }
    to { transform: translateX(-50%); }
  }
  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.4; }
  }
  .blink { animation: pulse 1.5s ease-in-out infinite; }

  /* Responsive */
  @media (max-width: 900px) {
    nav { padding: 1rem 1.5rem; }
    .nav-links { display: none; }
    section { padding: 4rem 1.5rem; }
    .hero { padding: 0 1.5rem; padding-top: 5rem; min-height: auto; padding-bottom: 4rem; }
    .hero-deco { display: none; }
    .about-grid, .niches-grid, .skills-grid { grid-template-columns: 1fr; gap: 2rem; }
    .cred-grid { grid-template-columns: 1fr 1fr; }
    footer { flex-direction: column; gap: 1rem; text-align: center; }
  }
</style>
</head>
<body>

<!-- Cursor -->
<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<!-- NAV -->
<nav>
  <div class="nav-logo">GM<span>_</span>PORTFOLIO</div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#niches">Services</a></li>
    <li><a href="#credentials">Credentials</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a href="mailto:gregmoss41@gmail.com" class="nav-cta">Work With Me</a>
</nav>

<!-- TICKER -->
<div style="margin-top:62px;">
<div class="ticker-wrap">
  <div class="ticker-track">
    <span class="ticker-item">UGC Creator <span>✦</span></span>
    <span class="ticker-item">Cybersecurity Specialist <span>✦</span></span>
    <span class="ticker-item">Food Reviewer <span>✦</span></span>
    <span class="ticker-item">CompTIA Security+ <span>✦</span></span>
    <span class="ticker-item">Product Reviews <span>✦</span></span>
    <span class="ticker-item">Restaurant Reviews <span>✦</span></span>
    <span class="ticker-item">Brand Partnerships <span>✦</span></span>
    <span class="ticker-item">Tech Content <span>✦</span></span>
    <span class="ticker-item">UGC Creator <span>✦</span></span>
    <span class="ticker-item">Cybersecurity Specialist <span>✦</span></span>
    <span class="ticker-item">Food Reviewer <span>✦</span></span>
    <span class="ticker-item">CompTIA Security+ <span>✦</span></span>
    <span class="ticker-item">Product Reviews <span>✦</span></span>
    <span class="ticker-item">Restaurant Reviews <span>✦</span></span>
    <span class="ticker-item">Brand Partnerships <span>✦</span></span>
    <span class="ticker-item">Tech Content <span>✦</span></span>
  </div>
</div>
</div>

<!-- HERO -->
<section class="hero">
  <div class="hero-eyebrow">Available for brand partnerships</div>
  <h1 class="hero-name">
    <span class="glitch" data-text="GREGORY">GREGORY</span><br>
    <span style="color: var(--cyan);">MOSS</span>
  </h1>
  <p class="hero-tagline">
    UGC creator at the intersection of <strong style="color:var(--orange);">food culture</strong> and <strong style="color:var(--cyan);">cybersecurity</strong>. 
    Authentic content that converts — for brands that want an edge.
  </p>
  <div class="hero-tags">
    <span class="tag tag-orange">🍽 Food & Beverage</span>
    <span class="tag tag-cyan">🔐 Cybersecurity & Tech</span>
    <span class="tag tag-green">📱 TikTok · Instagram · YouTube</span>
  </div>
  <div class="hero-btns">
    <a href="#contact" class="btn-primary">Let's Collaborate</a>
    <a href="#niches" class="btn-secondary">View Services</a>
  </div>

  <!-- Decorative ring -->
  <div class="hero-deco">
    <div class="deco-ring"></div>
    <div class="deco-ring"></div>
    <div class="deco-ring"></div>
    <div class="deco-center">
      <span>FOOD<br>&<br>CYBER</span>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section class="about" id="about">
  <div class="section-label">About</div>
  <div class="about-grid">
    <div class="about-text">
      <h2 class="section-title">Two Worlds.<br>One Creator.</h2>
      <p>I'm <strong>Gregory Moss</strong> — a UGC content creator based in Seguin, TX, with a rare dual identity: a genuine food enthusiast who also holds a <strong>CompTIA Security+</strong> certification and over a decade of cybersecurity and compliance experience.</p>
      <p>For <strong>food and beverage brands</strong>, I bring honest, engaging restaurant and product reviews that audiences trust — no fluff, just real takes that drive decisions.</p>
      <p>For <strong>cybersecurity and tech companies</strong>, I'm the creator who actually understands your product. I speak the language, hold the credentials, and can translate complex security concepts into content that resonates with real audiences.</p>
    </div>
    <div class="about-stats">
      <div class="stat-card">
        <div class="stat-num">10+</div>
        <div class="stat-label">Years Security Experience</div>
      </div>
      <div class="stat-card">
        <div class="stat-num">3</div>
        <div class="stat-label">Active Platforms</div>
      </div>
      <div class="stat-card">
        <div class="stat-num">2</div>
        <div class="stat-label">Content Niches</div>
      </div>
      <div class="stat-card">
        <div class="stat-num">TX</div>
        <div class="stat-label">Based in Texas</div>
      </div>
    </div>
  </div>
</section>

<!-- NICHES -->
<section id="niches">
  <div class="section-label">Services</div>
  <h2 class="section-title">What I Create</h2>
  <div class="niches-grid">

    <div class="niche-card food">
      <div class="bg-letter">F</div>
      <div class="niche-icon">🍽</div>
      <div class="niche-title">Food & Beverage</div>
      <p class="niche-desc">Authentic restaurant reviews and product taste tests delivered with personality. I help food and beverage brands connect with audiences through honest, craveable content that actually converts.</p>
      <ul class="niche-services">
        <li>Restaurant & dining experience reviews</li>
        <li>Product unboxing & taste tests</li>
        <li>Short-form video content (TikTok / Reels)</li>
        <li>Long-form YouTube reviews</li>
        <li>Sponsored posts & brand integrations</li>
      </ul>
    </div>

    <div class="niche-card cyber">
      <div class="bg-letter">C</div>
      <div class="niche-icon">🔐</div>
      <div class="niche-title">Cybersecurity & Tech</div>
      <p class="niche-desc">Real expertise, real credibility. With a CompTIA Security+ cert, hands-on SIEM and vulnerability management experience, I create tech content that brands can trust — and audiences believe.</p>
      <ul class="niche-services">
        <li>Security software & tool reviews</li>
        <li>Cybersecurity awareness content</li>
        <li>Tech product demonstrations</li>
        <li>Educational short-form content</li>
        <li>B2B & B2C brand partnerships</li>
      </ul>
    </div>

  </div>
</section>

<!-- CREDENTIALS -->
<section class="credentials" id="credentials">
  <div class="section-label">Credentials</div>
  <h2 class="section-title">Backed by Real Experience</h2>
  <div class="cred-grid">
    <div class="cred-card">
      <div class="cred-type">Certification</div>
      <div class="cred-name">CompTIA Security+</div>
      <div class="cred-org">CompTIA · 2025</div>
    </div>
    <div class="cred-card">
      <div class="cred-type">Education</div>
      <div class="cred-name">AAS Business Administration, Cybersecurity & Engineering</div>
      <div class="cred-org">St. Phillips College · 2024</div>
    </div>
    <div class="cred-card">
      <div class="cred-type">Bootcamp</div>
      <div class="cred-name">Cybersecurity Bootcamp Certification</div>
      <div class="cred-org">UT Austin · 2022</div>
    </div>
    <div class="cred-card">
      <div class="cred-type">Experience</div>
      <div class="cred-name">Technical Support & Security Operations</div>
      <div class="cred-org">Drake Software · 2024–Present</div>
    </div>
    <div class="cred-card">
      <div class="cred-type">Experience</div>
      <div class="cred-name">HIPAA Compliance & Data Protection</div>
      <div class="cred-org">United HealthCare / IBEX</div>
    </div>
    <div class="cred-card">
      <div class="cred-type">Experience</div>
      <div class="cred-name">Security Officer · Level 2 License</div>
      <div class="cred-org">Allied Universal · 2023</div>
    </div>
  </div>
</section>

<!-- SKILLS -->
<section>
  <div class="section-label">Technical Proficiencies</div>
  <h2 class="section-title">The Toolkit</h2>
  <div class="skills-grid">
    <div>
      <div class="skill-group-title">Security & Threat Tools</div>
      <div class="skill-tags">
        <span class="skill-tag">Splunk</span>
        <span class="skill-tag">Nessus</span>
        <span class="skill-tag">McAfee ESM</span>
        <span class="skill-tag">Symantec EP</span>
        <span class="skill-tag">SIEM</span>
        <span class="skill-tag">Intrusion Detection</span>
        <span class="skill-tag">Vulnerability Testing</span>
        <span class="skill-tag">Firewall Management</span>
        <span class="skill-tag">Penetration Testing</span>
        <span class="skill-tag">Digital Forensics</span>
      </div>
    </div>
    <div>
      <div class="skill-group-title">Platforms & Software</div>
      <div class="skill-tags">
        <span class="skill-tag">ServiceNow</span>
        <span class="skill-tag">JIRA</span>
        <span class="skill-tag">Zendesk</span>
        <span class="skill-tag">Tableau</span>
        <span class="skill-tag">Power BI</span>
        <span class="skill-tag">VMware</span>
        <span class="skill-tag">Genesys</span>
        <span class="skill-tag">MS Office Suite</span>
      </div>
    </div>
    <div>
      <div class="skill-group-title">Compliance & Frameworks</div>
      <div class="skill-tags">
        <span class="skill-tag">HIPAA</span>
        <span class="skill-tag">Regulatory Compliance</span>
        <span class="skill-tag">Risk Assessment</span>
        <span class="skill-tag">IAM</span>
        <span class="skill-tag">Incident Response</span>
        <span class="skill-tag">Data Encryption</span>
        <span class="skill-tag">Cloud Security</span>
      </div>
    </div>
    <div>
      <div class="skill-group-title">Content & Creator Skills</div>
      <div class="skill-tags">
        <span class="skill-tag">Short-Form Video</span>
        <span class="skill-tag">Food Reviews</span>
        <span class="skill-tag">Product Reviews</span>
        <span class="skill-tag">Brand Partnerships</span>
        <span class="skill-tag">TikTok</span>
        <span class="skill-tag">Instagram Reels</span>
        <span class="skill-tag">YouTube</span>
      </div>
    </div>
  </div>
</section>

<!-- PLATFORMS -->
<section class="platforms">
  <div class="section-label">Find Me On</div>
  <h2 class="section-title" style="text-align:center;">Active Platforms</h2>
  <div class="platforms-row">
    <div class="platform-card">
      <span class="platform-icon">🎵</span>
      <div class="platform-name">TikTok</div>
      <div class="platform-handle">@gregthealmighty</div>
    </div>
    <div class="platform-card">
      <span class="platform-icon">📸</span>
      <div class="platform-name">Instagram</div>
      <div class="platform-handle">@gregthealmighty</div>
    </div>
    <div class="platform-card">
      <span class="platform-icon">▶️</span>
      <div class="platform-name">YouTube</div>
      <div class="platform-handle">@gregthealmighty</div>
    </div>
    <div class="platform-card">
      <span class="platform-icon">💻</span>
      <div class="platform-name">GitHub</div>
      <div class="platform-handle">@gregthealmighty</div>
    </div>
  </div>
</section>

<!-- CTA / CONTACT -->
<section class="cta-section" id="contact">
  <div class="section-label">Contact</div>
  <h2 class="cta-title">
    Ready to<br>
    <span class="line2">Collaborate?</span>
  </h2>
  <p class="cta-sub">// Let's build something that converts</p>
  <a href="mailto:gregmoss41@gmail.com" class="btn-primary" style="font-size:0.9rem; padding: 1.2rem 3rem;">
    Send Me a Message
  </a>
  <span class="cta-email">gregmoss41@gmail.com · +1.830.556.3048</span>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-copy">© 2026 Gregory Moss · Seguin, TX <span class="blink">_</span></div>
  <ul class="footer-links">
    <li><a href="https://github.com/gregthealmighty" target="_blank">GitHub</a></li>
    <li><a href="mailto:gregmoss41@gmail.com">Email</a></li>
  </ul>
</footer>

<script>
  // Custom cursor
  const cursor = document.getElementById('cursor');
  const ring = document.getElementById('cursorRing');
  let mx = 0, my = 0, rx = 0, ry = 0;
  document.addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; });
  function animateCursor() {
    cursor.style.left = mx + 'px';
    cursor.style.top = my + 'px';
    rx += (mx - rx) * 0.15;
    ry += (my - ry) * 0.15;
    ring.style.left = rx + 'px';
    ring.style.top = ry + 'px';
    requestAnimationFrame(animateCursor);
  }
  animateCursor();
  document.querySelectorAll('a, button').forEach(el => {
    el.addEventListener('mouseenter', () => { cursor.style.transform = 'translate(-50%,-50%) scale(2)'; ring.style.transform = 'translate(-50%,-50%) scale(1.5)'; });
    el.addEventListener('mouseleave', () => { cursor.style.transform = 'translate(-50%,-50%) scale(1)'; ring.style.transform = 'translate(-50%,-50%) scale(1)'; });
  });

  // Scroll reveal
  const observer = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.style.opacity = '1';
        e.target.style.transform = 'translateY(0)';
      }
    });
  }, { threshold: 0.1 });
  document.querySelectorAll('.stat-card, .niche-card, .cred-card, .platform-card').forEach(el => {
    el.style.opacity = '0';
    el.style.transform = 'translateY(20px)';
    el.style.transition = 'opacity 0.5s ease, transform 0.5s ease, border-color 0.2s';
    observer.observe(el);
  });
</script>
</body>
</html>