<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <meta name="description" content="AnalyzeIT Solution – India's leading career-oriented Data Analytics training institute. Master Power BI, Tableau, SQL & Azure. 100% placement support."/>
  <meta name="keywords" content="AnalyzeIT Solution, Data Analytics, Power BI, Tableau, SQL, Azure, Data Training, Pune, Maharashtra"/>
  <meta property="og:title" content="AnalyzeIT Solution – We Visualize The World Of Data"/>
  <title>AnalyzeIT Solution – We Visualize The World Of Data</title>
  <link rel="preconnect" href="https://fonts.googleapis.com"/>
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;0,600;1,400&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet"/>

  <style>
  /* ══════════════════════════════════════════
     ROOT & RESET
  ══════════════════════════════════════════ */
  :root {
    --gold:        #f5a623;
    --gold-bright: #ffd166;
    --gold-dim:    rgba(245,166,35,0.18);
    --gold-glow:   rgba(245,166,35,0.08);
    --bg:          #0c0a14;
    --bg-2:        #120f1e;
    --bg-3:        #1a1530;
    --bg-4:        #201b38;
    --surface:     #1e1a30;
    --surface-2:   #251f3e;
    --border:      rgba(245,166,35,0.14);
    --border-2:    rgba(255,255,255,0.07);
    --text:        #f0eeff;
    --text-mid:    #a09cc4;
    --text-dim:    #6a6488;
    --accent:      #7c6dff;
    --accent-dim:  rgba(124,109,255,0.15);
    --teal:        #00d4c8;
    --teal-dim:    rgba(0,212,200,0.1);
    --radius-sm:   8px;
    --radius-md:   14px;
    --radius-lg:   22px;
    --radius-xl:   32px;
    --shadow:      0 8px 40px rgba(0,0,0,0.35);
    --shadow-gold: 0 4px 30px rgba(245,166,35,0.2);
    --transition:  all 0.35s cubic-bezier(0.25,0.46,0.45,0.94);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; font-size: 16px; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--bg);
    color: var(--text);
    overflow-x: hidden;
    cursor: none;
  }

  /* ── Custom Cursor ── */
  .cursor {
    width: 10px; height: 10px;
    background: var(--gold);
    border-radius: 50%;
    position: fixed; z-index: 99999;
    top: 0; left: 0;
    pointer-events: none;
    transform: translate(-50%,-50%);
    transition: width 0.2s, height 0.2s;
    mix-blend-mode: screen;
  }
  .cursor-ring {
    width: 32px; height: 32px;
    border: 1.5px solid rgba(245,166,35,0.5);
    border-radius: 50%;
    position: fixed; z-index: 99998;
    top: 0; left: 0;
    pointer-events: none;
    transform: translate(-50%,-50%);
    transition: all 0.1s linear;
  }
  a:hover ~ .cursor, button:hover ~ .cursor { width: 20px; height: 20px; }

  /* ── Scrollbar ── */
  ::-webkit-scrollbar { width: 5px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--gold); border-radius: 3px; }

  /* ══════════════════════════════════════════
     LOADER
  ══════════════════════════════════════════ */
  #loader {
    position: fixed; inset: 0; z-index: 99990;
    background: var(--bg);
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    gap: 1.5rem;
    transition: opacity 0.7s ease, visibility 0.7s ease;
  }
  #loader.out { opacity: 0; visibility: hidden; }
  .loader-logo {
    font-family: 'Syne', sans-serif;
    font-size: 1.8rem; font-weight: 800;
    color: var(--text); letter-spacing: 0.06em;
  }
  .loader-logo span { color: var(--gold); }
  .loader-bar {
    width: 180px; height: 2px;
    background: var(--surface);
    border-radius: 2px; overflow: hidden;
  }
  .loader-fill {
    height: 100%;
    background: linear-gradient(90deg, var(--gold), var(--gold-bright));
    animation: lFill 2s ease forwards;
  }
  .loader-code {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.72rem; color: var(--text-dim);
    letter-spacing: 0.08em;
    animation: loaderBlink 0.8s steps(1) infinite;
  }
  @keyframes lFill { from{width:0} to{width:100%} }
  @keyframes loaderBlink { 0%,100%{opacity:1} 50%{opacity:0} }

  /* ══════════════════════════════════════════
     NAVIGATION
  ══════════════════════════════════════════ */
  #nav {
    position: fixed; top: 0; left: 0; width: 100%;
    z-index: 8000;
    transition: var(--transition);
    padding: 0 5%;
  }
  #nav.scrolled {
    background: rgba(12,10,20,0.96);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid var(--border);
    box-shadow: 0 4px 30px rgba(0,0,0,0.4);
  }
  .nav-inner {
    max-width: 1280px; margin: 0 auto;
    display: flex; align-items: center;
    justify-content: space-between;
    height: 72px; gap: 2rem;
  }
  .nav-brand {
    display: flex; align-items: center; gap: 10px;
    text-decoration: none; flex-shrink: 0;
  }
  .nav-hex {
    width: 36px; height: 36px;
    background: linear-gradient(135deg, var(--gold), var(--gold-bright));
    clip-path: polygon(50% 0%,100% 25%,100% 75%,50% 100%,0% 75%,0% 25%);
    display: flex; align-items: center; justify-content: center;
    font-family: 'Syne', sans-serif;
    font-weight: 800; font-size: 1rem;
    color: var(--bg);
    flex-shrink: 0;
    box-shadow: 0 0 20px rgba(245,166,35,0.3);
  }
  .nav-wordmark {
    font-family: 'Syne', sans-serif;
    font-weight: 800; font-size: 1.15rem;
    color: var(--text); letter-spacing: 0.03em;
  }
  .nav-wordmark em { color: var(--gold); font-style: normal; }
  .nav-links {
    display: flex; align-items: center; gap: 0.2rem;
    list-style: none; flex: 1; justify-content: center;
  }
  .nav-links a {
    font-family: 'DM Sans', sans-serif;
    font-size: 0.82rem; font-weight: 500;
    color: var(--text-mid);
    text-decoration: none; letter-spacing: 0.04em;
    padding: 0.45rem 0.9rem; border-radius: 30px;
    transition: var(--transition);
  }
  .nav-links a:hover { color: var(--gold); background: var(--gold-glow); }
  .nav-enroll {
    background: linear-gradient(135deg, var(--gold), var(--gold-bright));
    color: var(--bg) !important;
    font-weight: 700 !important;
    padding: 0.55rem 1.5rem !important;
    box-shadow: var(--shadow-gold);
    flex-shrink: 0;
  }
  .nav-enroll:hover { transform: translateY(-2px); box-shadow: 0 8px 25px rgba(245,166,35,0.4); background: var(--gold-dim) !important; }
  .hamburger {
    display: none; flex-direction: column; gap: 5px;
    cursor: pointer; padding: 8px;
  }
  .hamburger span {
    display: block; width: 24px; height: 2px;
    background: var(--gold-bright); border-radius: 2px;
    transition: var(--transition);
  }
  .mobile-nav {
    display: none; position: fixed;
    top: 72px; left: 0; right: 0;
    background: rgba(12,10,20,0.98);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid var(--border);
    padding: 1.5rem 5% 2rem;
    flex-direction: column; gap: 0.4rem;
    z-index: 7999;
  }
  .mobile-nav.open { display: flex; }
  .mobile-nav a {
    font-family: 'DM Sans', sans-serif;
    font-size: 1rem; color: var(--text-mid);
    text-decoration: none; padding: 0.7rem 0;
    border-bottom: 1px solid rgba(255,255,255,0.05);
    transition: color 0.2s;
  }
  .mobile-nav a:hover { color: var(--gold); }

  /* ══════════════════════════════════════════
     FLOATING CTA
  ══════════════════════════════════════════ */
  .float-cta {
    position: fixed; bottom: 2rem; right: 2rem;
    z-index: 8000;
    display: flex; flex-direction: column; align-items: flex-end; gap: 0.7rem;
  }
  .float-btn {
    display: flex; align-items: center; gap: 0.6rem;
    background: linear-gradient(135deg, var(--gold), var(--gold-bright));
    color: var(--bg);
    font-family: 'Syne', sans-serif;
    font-size: 0.8rem; font-weight: 700;
    letter-spacing: 0.06em;
    padding: 0.75rem 1.4rem;
    border-radius: 50px;
    text-decoration: none;
    box-shadow: 0 6px 30px rgba(245,166,35,0.4);
    animation: floatPulse 3s ease-in-out infinite;
    transition: var(--transition);
  }
  .float-btn:hover { transform: translateY(-3px); box-shadow: 0 12px 40px rgba(245,166,35,0.55); }
  @keyframes floatPulse { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-5px)} }

  /* ══════════════════════════════════════════
     HERO
  ══════════════════════════════════════════ */
  #hero {
    min-height: 100vh;
    position: relative; overflow: hidden;
    display: flex; align-items: center;
    padding: 130px 5% 80px;
    background: var(--bg);
  }
  /* Grid background */
  .hero-grid-bg {
    position: absolute; inset: 0;
    background-image:
      linear-gradient(rgba(245,166,35,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(245,166,35,0.04) 1px, transparent 1px);
    background-size: 60px 60px;
    mask-image: radial-gradient(ellipse 70% 80% at 50% 50%, black 40%, transparent 100%);
  }
  /* Glow orbs */
  .hero-orb {
    position: absolute; border-radius: 50%;
    filter: blur(80px); pointer-events: none;
  }
  .orb-gold { width:600px; height:600px; background:rgba(245,166,35,0.07); top:-200px; right:-100px; }
  .orb-purple { width:500px; height:500px; background:rgba(124,109,255,0.06); bottom:-100px; left:-100px; }
  .orb-teal { width:300px; height:300px; background:rgba(0,212,200,0.05); top:40%; left:30%; }

  /* Data visualization decorative elements */
  .hero-data-ring {
    position: absolute; right: 5%; top: 50%;
    transform: translateY(-50%);
    width: 420px; height: 420px;
    pointer-events: none;
  }
  .data-ring-svg { width: 100%; height: 100%; }

  .hero-inner {
    max-width: 1280px; margin: 0 auto; width: 100%;
    display: grid; grid-template-columns: 1fr 420px;
    gap: 4rem; align-items: center;
    position: relative; z-index: 2;
  }
  .hero-eyebrow {
    display: inline-flex; align-items: center; gap: 0.6rem;
    background: var(--gold-dim);
    border: 1px solid rgba(245,166,35,0.3);
    border-radius: 50px;
    padding: 0.4rem 1.1rem;
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.7rem; color: var(--gold);
    letter-spacing: 0.1em; text-transform: uppercase;
    margin-bottom: 1.8rem;
    animation: fadeUp 0.8s 0.2s ease both;
  }
  .eyebrow-dot {
    width: 6px; height: 6px; border-radius: 50%;
    background: var(--gold);
    animation: dotPulse 2s ease-in-out infinite;
  }
  @keyframes dotPulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:0.4;transform:scale(0.7)} }
  .hero-h1 {
    font-family: 'Syne', sans-serif;
    font-size: clamp(2.8rem, 6vw, 5.2rem);
    font-weight: 800; line-height: 1.05;
    color: var(--text); letter-spacing: -0.02em;
    margin-bottom: 1.5rem;
    animation: fadeUp 0.9s 0.35s ease both;
  }
  .hero-h1 .gold { color: var(--gold); }
  .hero-h1 .stroke-text {
    -webkit-text-stroke: 2px var(--gold);
    color: transparent;
  }
  .hero-p {
    font-size: 1.05rem; line-height: 1.8;
    color: var(--text-mid); max-width: 520px;
    margin-bottom: 2.5rem;
    animation: fadeUp 0.9s 0.5s ease both;
  }
  .hero-btns {
    display: flex; gap: 1rem; flex-wrap: wrap;
    animation: fadeUp 0.9s 0.65s ease both;
  }
  .btn-primary {
    display: inline-flex; align-items: center; gap: 0.5rem;
    background: linear-gradient(135deg, var(--gold), var(--gold-bright));
    color: var(--bg);
    font-family: 'Syne', sans-serif;
    font-weight: 700; font-size: 0.88rem;
    letter-spacing: 0.05em;
    padding: 0.9rem 2rem; border-radius: 50px;
    text-decoration: none;
    box-shadow: var(--shadow-gold);
    transition: var(--transition);
    position: relative; overflow: hidden;
  }
  .btn-primary::before {
    content: '';
    position: absolute; inset: 0;
    background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
    transform: translateX(-100%);
    transition: transform 0.5s ease;
  }
  .btn-primary:hover { transform: translateY(-3px); box-shadow: 0 12px 35px rgba(245,166,35,0.45); }
  .btn-primary:hover::before { transform: translateX(100%); }
  .btn-outline {
    display: inline-flex; align-items: center; gap: 0.5rem;
    background: transparent; color: var(--text);
    font-family: 'Syne', sans-serif;
    font-weight: 600; font-size: 0.88rem;
    padding: 0.9rem 2rem; border-radius: 50px;
    text-decoration: none;
    border: 1.5px solid var(--border-2);
    transition: var(--transition);
  }
  .btn-outline:hover { border-color: var(--gold); color: var(--gold); transform: translateY(-3px); }

  /* Stats sidebar */
  .hero-stats-col {
    display: flex; flex-direction: column; gap: 1.2rem;
    animation: fadeUp 1s 0.8s ease both;
  }
  .stat-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    padding: 1.6rem 2rem;
    position: relative; overflow: hidden;
    transition: var(--transition);
  }
  .stat-card::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; height: 2px;
    background: linear-gradient(90deg, var(--gold), var(--gold-bright));
    transform: scaleX(0); transform-origin: left;
    transition: transform 0.4s ease;
  }
  .stat-card:hover { transform: translateY(-4px); border-color: rgba(245,166,35,0.3); }
  .stat-card:hover::before { transform: scaleX(1); }
  .stat-num {
    font-family: 'Syne', sans-serif;
    font-size: 2.4rem; font-weight: 800;
    color: var(--gold); line-height: 1;
    margin-bottom: 0.3rem;
  }
  .stat-label {
    font-size: 0.82rem; color: var(--text-dim);
    letter-spacing: 0.04em;
  }
  .stat-icon {
    position: absolute; right: 1.5rem; top: 50%;
    transform: translateY(-50%);
    font-size: 2rem; opacity: 0.12;
  }

  /* Ticker under hero */
  .hero-ticker {
    position: absolute; bottom: 0; left: 0; right: 0;
    background: linear-gradient(90deg, var(--bg-2), var(--surface), var(--bg-2));
    border-top: 1px solid var(--border);
    padding: 0.9rem 0;
    overflow: hidden; white-space: nowrap;
  }
  .ticker-inner {
    display: inline-flex;
    animation: ticker 30s linear infinite;
  }
  .ticker-item {
    display: inline-flex; align-items: center; gap: 0.7rem;
    padding: 0 2.5rem;
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.75rem; color: var(--text-dim);
    letter-spacing: 0.08em; text-transform: uppercase;
  }
  .ticker-dot { color: var(--gold); font-size: 0.4rem; }
  @keyframes ticker { from{transform:translateX(0)} to{transform:translateX(-50%)} }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(25px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  /* ══════════════════════════════════════════
     SECTION UTILITIES
  ══════════════════════════════════════════ */
  .section { padding: 7rem 5%; }
  .section-sm { padding: 4rem 5%; }
  .container { max-width: 1280px; margin: 0 auto; }

  .tag {
    display: inline-flex; align-items: center; gap: 0.5rem;
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.68rem; letter-spacing: 0.18em;
    text-transform: uppercase; color: var(--gold);
    margin-bottom: 0.9rem;
  }
  .tag-line { width: 24px; height: 1px; background: var(--gold); opacity: 0.7; }

  .sec-h2 {
    font-family: 'Syne', sans-serif;
    font-size: clamp(1.8rem, 4vw, 2.8rem);
    font-weight: 800; line-height: 1.1;
    color: var(--text); letter-spacing: -0.02em;
  }
  .sec-h2 .gold { color: var(--gold); }
  .sec-h2 .stroke { -webkit-text-stroke: 1.5px var(--gold); color: transparent; }
  .sec-lead {
    font-size: 1rem; line-height: 1.8;
    color: var(--text-mid); max-width: 560px;
    margin-top: 0.8rem;
  }
  .text-center { text-align: center; }
  .sec-lead.center { margin: 0.8rem auto 0; }

  .reveal {
    opacity: 0; transform: translateY(30px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }
  .reveal.up { opacity:1; transform:translateY(0); }
  .reveal-left {
    opacity: 0; transform: translateX(-30px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }
  .reveal-left.up { opacity:1; transform:translateX(0); }
  .reveal-right {
    opacity: 0; transform: translateX(30px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }
  .reveal-right.up { opacity:1; transform:translateX(0); }
  .d1{transition-delay:.08s!important}
  .d2{transition-delay:.16s!important}
  .d3{transition-delay:.24s!important}
  .d4{transition-delay:.32s!important}
  .d5{transition-delay:.4s!important}
  .d6{transition-delay:.48s!important}
  .d7{transition-delay:.56s!important}
  .d8{transition-delay:.64s!important}

  /* ══════════════════════════════════════════
     ABOUT
  ══════════════════════════════════════════ */
  #about { background: var(--bg-2); }
  .about-grid {
    display: grid; grid-template-columns: 1fr 1.1fr;
    gap: 5rem; align-items: center;
  }
  .about-body {
    font-size: 1rem; line-height: 1.85;
    color: var(--text-mid); margin-bottom: 1rem;
  }
  .about-highlights { margin-top: 2rem; display: flex; flex-direction: column; gap: 0.8rem; }
  .about-hl {
    display: flex; gap: 1rem; align-items: flex-start;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius-md);
    padding: 1rem 1.3rem;
    transition: var(--transition);
  }
  .about-hl:hover { border-color: rgba(245,166,35,0.35); transform: translateX(5px); }
  .hl-icon {
    width: 36px; height: 36px; flex-shrink: 0;
    background: var(--gold-dim);
    border-radius: var(--radius-sm);
    display: flex; align-items: center; justify-content: center;
    font-size: 1.1rem;
  }
  .hl-text {
    font-size: 0.92rem; color: var(--text);
    line-height: 1.5; font-weight: 500;
  }

  /* Quote card */
  .quote-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius-xl);
    padding: 2.5rem;
    position: relative; overflow: hidden;
  }
  .quote-card::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; height: 3px;
    background: linear-gradient(90deg, var(--gold), var(--gold-bright), var(--accent));
  }
  .quote-mark {
    font-family: 'Syne', sans-serif;
    font-size: 5rem; line-height: 0.6;
    color: rgba(245,166,35,0.12);
    display: block; margin-bottom: 1rem;
  }
  .quote-text {
    font-family: 'DM Sans', sans-serif;
    font-style: italic;
    font-size: 1.1rem; line-height: 1.75;
    color: var(--text);
    border-left: 3px solid var(--gold);
    padding-left: 1.2rem;
    margin-bottom: 1.2rem;
  }
  .quote-cite {
    font-family: 'Syne', sans-serif;
    font-size: 0.82rem; font-weight: 700;
    color: var(--gold); letter-spacing: 0.06em;
  }
  .pill-row { display: flex; flex-direction: column; gap: 0.7rem; margin-top: 2rem; }
  .pill {
    display: flex; align-items: center; gap: 0.7rem;
    background: var(--bg-3);
    border: 1px solid var(--border-2);
    border-radius: var(--radius-sm);
    padding: 0.75rem 1rem;
    font-size: 0.88rem; color: var(--text);
    transition: var(--transition);
  }
  .pill:hover { border-color: var(--border); background: var(--surface-2); }
  .pill-dot {
    width: 8px; height: 8px; border-radius: 50%;
    background: var(--gold); flex-shrink: 0;
  }

  /* ══════════════════════════════════════════
     WHY
  ══════════════════════════════════════════ */
  #why { background: var(--bg); }
  .why-grid {
    display: grid; grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
  }
  .why-card {
    background: var(--surface);
    border: 1px solid var(--border-2);
    border-radius: var(--radius-lg);
    padding: 2.2rem 2rem;
    position: relative; overflow: hidden;
    transition: var(--transition);
  }
  .why-card::after {
    content: '';
    position: absolute; bottom: 0; left: 0; right: 0; height: 3px;
    background: linear-gradient(90deg, var(--gold), var(--gold-bright));
    transform: scaleX(0); transform-origin: left;
    transition: transform 0.4s ease;
  }
  .why-card:hover { transform: translateY(-6px); border-color: var(--border); box-shadow: var(--shadow); }
  .why-card:hover::after { transform: scaleX(1); }
  .why-icon-wrap {
    width: 52px; height: 52px;
    background: var(--gold-dim);
    border-radius: var(--radius-md);
    display: flex; align-items: center; justify-content: center;
    font-size: 1.5rem; margin-bottom: 1.3rem;
    border: 1px solid rgba(245,166,35,0.2);
  }
  .why-card h3 {
    font-family: 'Syne', sans-serif;
    font-size: 1rem; font-weight: 700;
    color: var(--text); margin-bottom: 0.6rem;
    letter-spacing: 0.01em;
  }
  .why-card p { font-size: 0.88rem; line-height: 1.7; color: var(--text-mid); }
  .why-card-num {
    position: absolute; top: 1.5rem; right: 1.5rem;
    font-family: 'Syne', sans-serif;
    font-size: 4rem; font-weight: 800;
    color: rgba(245,166,35,0.04);
    line-height: 1;
  }

  /* ══════════════════════════════════════════
     COURSES
  ══════════════════════════════════════════ */
  #courses { background: var(--bg-2); }
  .courses-grid {
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 1.8rem;
  }
  .course-card {
    background: var(--bg);
    border: 1px solid var(--border-2);
    border-radius: var(--radius-xl);
    padding: 2.5rem;
    position: relative; overflow: hidden;
    transition: var(--transition);
    display: flex; flex-direction: column;
  }
  .course-card::before {
    content: '';
    position: absolute; inset: 0;
    background: radial-gradient(circle at 80% 20%, rgba(245,166,35,0.04), transparent 60%);
    opacity: 0; transition: opacity 0.4s;
  }
  .course-card:hover { border-color: rgba(245,166,35,0.35); transform: translateY(-5px); box-shadow: var(--shadow); }
  .course-card:hover::before { opacity: 1; }
  .course-ghost-num {
    position: absolute; bottom: 1rem; right: 1.5rem;
    font-family: 'Syne', sans-serif;
    font-size: 6rem; font-weight: 800;
    color: rgba(245,166,35,0.04);
    line-height: 1; user-select: none;
  }
  .course-chip {
    display: inline-flex; align-items: center; gap: 0.4rem;
    background: var(--gold-dim);
    border: 1px solid rgba(245,166,35,0.3);
    border-radius: 50px;
    padding: 0.3rem 0.9rem;
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.65rem; font-weight: 700;
    letter-spacing: 0.1em; text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1.2rem;
    width: fit-content;
  }
  .course-title {
    font-family: 'Syne', sans-serif;
    font-size: 1.5rem; font-weight: 800;
    color: var(--text); margin-bottom: 0.8rem;
    letter-spacing: -0.01em;
  }
  .course-desc {
    font-size: 0.9rem; line-height: 1.7;
    color: var(--text-mid); margin-bottom: 1.8rem;
    flex: 1;
  }
  .course-footer {
    display: flex; gap: 1.5rem;
    border-top: 1px solid var(--border-2);
    padding-top: 1.3rem; margin-top: auto;
  }
  .course-meta-item {
    display: flex; align-items: center; gap: 0.4rem;
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.75rem; color: var(--text-dim);
  }
  .course-meta-item strong { color: var(--text); font-weight: 500; }

  /* Skills taught list per card */
  .course-skills {
    display: flex; flex-wrap: wrap; gap: 0.5rem;
    margin-bottom: 1.5rem;
  }
  .skill-tag {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.65rem;
    background: var(--surface);
    border: 1px solid var(--border-2);
    border-radius: 4px;
    padding: 0.25rem 0.6rem;
    color: var(--text-mid);
  }

  /* Eligibility bar */
  .eligibility {
    margin-top: 2.5rem;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    padding: 1.8rem 2.2rem;
    display: flex; align-items: center;
    justify-content: space-between; gap: 2rem; flex-wrap: wrap;
  }
  .elig-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.65rem; letter-spacing: 0.12em;
    text-transform: uppercase; color: var(--text-dim);
    margin-bottom: 0.5rem;
  }
  .elig-text { font-size: 0.88rem; color: var(--text); line-height: 1.6; }

  /* ══════════════════════════════════════════
     OFFER BANNER
  ══════════════════════════════════════════ */
  .offer-section { padding: 0 5% 7rem; }
  .offer-banner {
    background: linear-gradient(135deg, var(--gold) 0%, var(--gold-bright) 100%);
    border-radius: var(--radius-xl);
    padding: 4rem 4rem;
    display: grid; grid-template-columns: 1fr auto;
    gap: 3rem; align-items: center;
    position: relative; overflow: hidden;
    box-shadow: 0 20px 60px rgba(245,166,35,0.25);
  }
  .offer-banner::before {
    content: '';
    position: absolute; top: -100px; right: 300px;
    width: 400px; height: 400px;
    border-radius: 50%;
    background: rgba(255,255,255,0.07);
  }
  .offer-banner::after {
    content: '';
    position: absolute; bottom: -80px; left: 40%;
    width: 300px; height: 300px;
    border-radius: 50%;
    background: rgba(0,0,0,0.06);
  }
  .offer-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.7rem; letter-spacing: 0.18em;
    text-transform: uppercase; color: rgba(12,10,20,0.6);
    margin-bottom: 0.7rem;
  }
  .offer-title {
    font-family: 'Syne', sans-serif;
    font-size: clamp(1.4rem, 3vw, 2rem);
    font-weight: 800; color: var(--bg);
    margin-bottom: 0.5rem; line-height: 1.2;
  }
  .offer-desc {
    font-size: 0.95rem; color: rgba(12,10,20,0.7);
    margin-bottom: 1.5rem;
  }
  .btn-dark {
    display: inline-flex; align-items: center; gap: 0.5rem;
    background: var(--bg);
    color: var(--gold);
    font-family: 'Syne', sans-serif;
    font-size: 0.85rem; font-weight: 700;
    letter-spacing: 0.06em;
    padding: 0.85rem 1.8rem; border-radius: 50px;
    text-decoration: none;
    transition: var(--transition);
    box-shadow: 0 4px 20px rgba(0,0,0,0.25);
  }
  .btn-dark:hover { transform: translateY(-2px); box-shadow: 0 8px 30px rgba(0,0,0,0.4); }
  .offer-price-block { text-align: right; position: relative; z-index: 1; }
  .offer-old {
    font-size: 1rem; color: rgba(12,10,20,0.45);
    text-decoration: line-through;
    margin-bottom: 0.2rem;
  }
  .offer-new {
    font-family: 'Syne', sans-serif;
    font-size: clamp(2.5rem, 5vw, 3.5rem);
    font-weight: 800; color: var(--bg);
    line-height: 1;
  }
  .offer-emi {
    font-size: 0.8rem; color: rgba(12,10,20,0.55);
    margin-top: 0.4rem;
  }
  .offer-savings {
    display: inline-block;
    background: rgba(12,10,20,0.12);
    border-radius: 50px;
    padding: 0.25rem 0.8rem;
    font-size: 0.75rem; font-weight: 700;
    color: var(--bg); margin-top: 0.5rem;
  }

  /* ══════════════════════════════════════════
     SERVICES
  ══════════════════════════════════════════ */
  #services { background: var(--bg); }
  .services-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1.2rem;
  }
  .service-card {
    background: var(--surface);
    border: 1px solid var(--border-2);
    border-radius: var(--radius-md);
    padding: 2rem 1.5rem;
    text-align: center;
    transition: var(--transition);
    cursor: default;
    position: relative; overflow: hidden;
  }
  .service-card::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; height: 2px;
    background: linear-gradient(90deg, var(--gold), var(--accent));
    opacity: 0; transition: opacity 0.3s;
  }
  .service-card:hover { border-color: var(--border); background: var(--bg-3); transform: translateY(-4px); }
  .service-card:hover::before { opacity: 1; }
  .svc-icon {
    font-size: 2rem; margin-bottom: 0.9rem;
    filter: drop-shadow(0 2px 8px rgba(245,166,35,0.2));
  }
  .svc-title {
    font-family: 'Syne', sans-serif;
    font-size: 0.85rem; font-weight: 700;
    color: var(--text); line-height: 1.4;
    letter-spacing: 0.01em;
  }

  /* ══════════════════════════════════════════
     COMPANIES / PLACEMENTS
  ══════════════════════════════════════════ */
  #companies { background: var(--bg-2); }
  .companies-track {
    overflow: hidden; margin-top: 2rem;
  }
  .companies-inner {
    display: inline-flex; gap: 1rem;
    animation: companyScroll 22s linear infinite;
  }
  .company-pill {
    display: inline-flex; align-items: center; gap: 0.5rem;
    background: var(--surface);
    border: 1px solid var(--border-2);
    border-radius: 50px;
    padding: 0.65rem 1.4rem;
    font-family: 'Syne', sans-serif;
    font-size: 0.82rem; font-weight: 600;
    color: var(--text-mid);
    white-space: nowrap;
    transition: var(--transition);
    flex-shrink: 0;
  }
  .company-pill:hover { border-color: rgba(245,166,35,0.4); color: var(--gold); }
  .company-pill-icon { font-size: 0.7rem; opacity: 0.5; }
  @keyframes companyScroll { from{transform:translateX(0)} to{transform:translateX(-50%)} }

  /* Placement stats */
  .placement-stats {
    display: grid; grid-template-columns: repeat(4, 1fr);
    gap: 1.5rem; margin-top: 3.5rem;
  }
  .placement-stat {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    padding: 1.8rem;
    text-align: center;
    position: relative; overflow: hidden;
  }
  .placement-stat::after {
    content: '';
    position: absolute; bottom: 0; left: 0; right: 0; height: 2px;
    background: linear-gradient(90deg, var(--gold), var(--accent));
  }
  .ps-num {
    font-family: 'Syne', sans-serif;
    font-size: 2.5rem; font-weight: 800;
    color: var(--gold); line-height: 1;
    margin-bottom: 0.4rem;
  }
  .ps-label {
    font-size: 0.8rem; color: var(--text-dim);
    letter-spacing: 0.05em;
  }

  /* ══════════════════════════════════════════
     TESTIMONIALS
  ══════════════════════════════════════════ */
  #testimonials { background: var(--bg); }
  .testi-grid {
    display: grid; grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
  }
  .testi-card {
    background: var(--surface);
    border: 1px solid var(--border-2);
    border-radius: var(--radius-lg);
    padding: 2rem;
    transition: var(--transition);
    position: relative; overflow: hidden;
  }
  .testi-card::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; height: 2px;
    background: linear-gradient(90deg, var(--gold), var(--gold-bright));
  }
  .testi-card:hover { transform: translateY(-5px); border-color: var(--border); }
  .testi-stars {
    color: var(--gold); font-size: 0.85rem;
    letter-spacing: 0.08em; margin-bottom: 1rem;
  }
  .testi-text {
    font-size: 0.92rem; line-height: 1.75;
    color: var(--text-mid); margin-bottom: 1.5rem;
    font-style: italic;
  }
  .testi-author {
    display: flex; align-items: center; gap: 0.8rem;
    border-top: 1px solid var(--border-2);
    padding-top: 1.2rem;
  }
  .testi-avatar {
    width: 40px; height: 40px;
    background: linear-gradient(135deg, var(--gold), var(--accent));
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-family: 'Syne', sans-serif;
    font-weight: 800; font-size: 1rem;
    color: var(--bg); flex-shrink: 0;
  }
  .testi-name {
    font-family: 'Syne', sans-serif;
    font-size: 0.88rem; font-weight: 700;
    color: var(--text);
  }
  .testi-role {
    font-size: 0.75rem; color: var(--text-dim);
    margin-top: 0.15rem;
  }
  .testi-company { color: var(--gold); font-weight: 600; }

  /* ══════════════════════════════════════════
     PROCESS / HOW IT WORKS
  ══════════════════════════════════════════ */
  #process { background: var(--bg-2); }
  .process-steps {
    display: grid; grid-template-columns: repeat(4, 1fr);
    gap: 0; position: relative;
  }
  .process-steps::before {
    content: '';
    position: absolute; top: 2.5rem; left: 12%; right: 12%;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
    opacity: 0.3;
  }
  .process-step {
    text-align: center; padding: 1rem 1.5rem;
    position: relative;
  }
  .step-circle {
    width: 50px; height: 50px;
    background: var(--surface);
    border: 2px solid var(--gold);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    margin: 0 auto 1.3rem;
    font-family: 'Syne', sans-serif;
    font-size: 1.1rem; font-weight: 800;
    color: var(--gold);
    position: relative; z-index: 1;
    box-shadow: 0 0 20px rgba(245,166,35,0.15);
    transition: var(--transition);
  }
  .process-step:hover .step-circle {
    background: var(--gold); color: var(--bg);
    box-shadow: 0 0 30px rgba(245,166,35,0.4);
  }
  .step-title {
    font-family: 'Syne', sans-serif;
    font-size: 0.95rem; font-weight: 700;
    color: var(--text); margin-bottom: 0.5rem;
  }
  .step-desc {
    font-size: 0.82rem; line-height: 1.65;
    color: var(--text-mid);
  }

  /* ══════════════════════════════════════════
     FAQ
  ══════════════════════════════════════════ */
  #faq { background: var(--bg); }
  .faq-layout {
    display: grid; grid-template-columns: 1fr 1.5fr;
    gap: 5rem; align-items: start;
  }
  .faq-sticky { position: sticky; top: 100px; }
  .faq-cta-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    padding: 2.5rem;
    margin-top: 2rem;
    position: relative; overflow: hidden;
  }
  .faq-cta-card::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; height: 2px;
    background: linear-gradient(90deg, var(--gold), var(--gold-bright));
  }
  .faq-cta-title {
    font-family: 'Syne', sans-serif;
    font-size: 1.15rem; font-weight: 700;
    color: var(--text); margin-bottom: 0.5rem;
  }
  .faq-cta-text {
    font-size: 0.88rem; color: var(--text-mid);
    margin-bottom: 1.3rem; line-height: 1.65;
  }
  .faq-list { display: flex; flex-direction: column; gap: 0.8rem; }
  .faq-item {
    background: var(--surface);
    border: 1px solid var(--border-2);
    border-radius: var(--radius-md);
    overflow: hidden;
    transition: var(--transition);
  }
  .faq-item:hover { border-color: var(--border); }
  .faq-item.open { border-color: rgba(245,166,35,0.3); }
  .faq-q {
    display: flex; justify-content: space-between;
    align-items: center; gap: 1rem;
    padding: 1.2rem 1.5rem;
    cursor: pointer; user-select: none;
    font-family: 'Syne', sans-serif;
    font-size: 0.9rem; font-weight: 600;
    color: var(--text);
  }
  .faq-chevron {
    width: 22px; height: 22px; flex-shrink: 0;
    background: var(--bg-3);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 0.65rem; color: var(--gold);
    transition: transform 0.3s;
  }
  .faq-item.open .faq-chevron { transform: rotate(180deg); background: var(--gold-dim); }
  .faq-a {
    max-height: 0; overflow: hidden;
    transition: max-height 0.4s ease;
  }
  .faq-item.open .faq-a { max-height: 300px; }
  .faq-a-inner {
    padding: 0 1.5rem 1.2rem;
    border-top: 1px solid var(--border-2);
    padding-top: 0.9rem;
    font-size: 0.9rem; line-height: 1.75;
    color: var(--text-mid);
  }

  /* ══════════════════════════════════════════
     CONTACT
  ══════════════════════════════════════════ */
  #contact { background: var(--bg-2); }
  .contact-grid {
    display: grid; grid-template-columns: 1fr 1.1fr;
    gap: 4rem; align-items: start;
  }
  .contact-items { display: flex; flex-direction: column; gap: 1.2rem; }
  .contact-card {
    background: var(--bg);
    border: 1px solid var(--border-2);
    border-radius: var(--radius-md);
    padding: 1.4rem 1.6rem;
    display: flex; gap: 1.2rem; align-items: flex-start;
    transition: var(--transition);
  }
  .contact-card:hover { border-color: var(--border); transform: translateX(5px); }
  .contact-icon {
    width: 44px; height: 44px; flex-shrink: 0;
    background: var(--gold-dim);
    border: 1px solid rgba(245,166,35,0.2);
    border-radius: var(--radius-sm);
    display: flex; align-items: center; justify-content: center;
    font-size: 1.2rem;
  }
  .contact-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.65rem; letter-spacing: 0.14em;
    text-transform: uppercase; color: var(--text-dim);
    margin-bottom: 0.35rem;
  }
  .contact-val {
    font-size: 0.92rem; color: var(--text); font-weight: 500;
  }
  .contact-val a { color: var(--gold); text-decoration: none; }
  .contact-val a:hover { text-decoration: underline; }

  /* Founder card */
  .founder-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius-xl);
    padding: 3rem 2.5rem;
    text-align: center;
    position: relative; overflow: hidden;
  }
  .founder-card::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; height: 3px;
    background: linear-gradient(90deg, var(--gold), var(--gold-bright), var(--accent));
  }
  .f-avatar {
    width: 90px; height: 90px;
    margin: 0 auto 1.2rem;
    background: linear-gradient(135deg, var(--gold), var(--gold-bright));
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-family: 'Syne', sans-serif;
    font-size: 2.2rem; font-weight: 800;
    color: var(--bg);
    box-shadow: 0 8px 30px rgba(245,166,35,0.3);
    border: 3px solid rgba(245,166,35,0.3);
  }
  .f-name {
    font-family: 'Syne', sans-serif;
    font-size: 1.5rem; font-weight: 800;
    color: var(--text); margin-bottom: 0.2rem;
  }
  .f-role {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.7rem; letter-spacing: 0.15em;
    text-transform: uppercase; color: var(--gold);
    margin-bottom: 1.8rem;
  }
  .f-contacts {
    display: flex; flex-direction: column; gap: 0.6rem;
    margin-bottom: 1.8rem;
  }
  .f-contact-item {
    font-size: 0.88rem; color: var(--text-mid);
  }
  .f-contact-item a { color: var(--gold); text-decoration: none; }
  .f-contact-item a:hover { text-decoration: underline; }
  .f-divider {
    border: none; border-top: 1px solid var(--border-2);
    margin: 1.5rem 0;
  }
  .f-office-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.65rem; letter-spacing: 0.14em;
    text-transform: uppercase; color: var(--text-dim);
    margin-bottom: 0.5rem;
  }
  .f-office-val {
    font-family: 'Syne', sans-serif;
    font-size: 1rem; font-weight: 700;
    color: var(--text);
  }

  /* ══════════════════════════════════════════
     FOOTER
  ══════════════════════════════════════════ */
  footer {
    background: var(--bg);
    border-top: 1px solid var(--border);
    padding: 4rem 5% 2rem;
  }
  .footer-grid {
    max-width: 1280px; margin: 0 auto;
    display: grid; grid-template-columns: 1.6fr 1fr 1fr 1fr;
    gap: 4rem; padding-bottom: 3rem;
    border-bottom: 1px solid var(--border-2);
    margin-bottom: 2rem;
  }
  .footer-brand-name {
    font-family: 'Syne', sans-serif;
    font-size: 1.3rem; font-weight: 800;
    color: var(--text); letter-spacing: 0.02em;
    margin-bottom: 0.3rem;
  }
  .footer-brand-name em { color: var(--gold); font-style: normal; }
  .footer-tagline {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.7rem; letter-spacing: 0.1em;
    color: var(--text-dim); margin-bottom: 1.2rem;
  }
  .footer-desc {
    font-size: 0.88rem; line-height: 1.75;
    color: var(--text-dim); max-width: 280px;
  }
  .footer-col-title {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.65rem; letter-spacing: 0.18em;
    text-transform: uppercase; color: var(--gold);
    margin-bottom: 1.2rem;
    padding-bottom: 0.6rem;
    border-bottom: 1px solid var(--border-2);
  }
  .footer-links { list-style: none; display: flex; flex-direction: column; gap: 0.6rem; }
  .footer-links li a {
    font-size: 0.88rem; color: var(--text-dim);
    text-decoration: none; transition: color 0.2s;
  }
  .footer-links li a:hover { color: var(--gold); }
  .footer-bottom {
    max-width: 1280px; margin: 0 auto;
    display: flex; justify-content: space-between; align-items: center;
    flex-wrap: wrap; gap: 1rem;
  }
  .footer-copy {
    font-size: 0.8rem; color: var(--text-dim);
    font-family: 'JetBrains Mono', monospace;
  }
  .footer-made {
    font-size: 0.8rem; color: var(--text-dim);
  }
  .footer-made span { color: var(--gold); }

  /* ══════════════════════════════════════════
     RESPONSIVE
  ══════════════════════════════════════════ */
  @media (max-width: 1100px) {
    .hero-inner { grid-template-columns: 1fr; }
    .hero-data-ring { display: none; }
    .about-grid { grid-template-columns: 1fr; gap: 3rem; }
    .faq-layout { grid-template-columns: 1fr; }
    .faq-sticky { position: static; }
    .contact-grid { grid-template-columns: 1fr; }
    .footer-grid { grid-template-columns: 1fr 1fr; }
    .placement-stats { grid-template-columns: 1fr 1fr; }
    .process-steps { grid-template-columns: 1fr 1fr; }
    .process-steps::before { display: none; }
  }
  @media (max-width: 900px) {
    .nav-links { display: none; }
    .hamburger { display: flex; }
    .courses-grid { grid-template-columns: 1fr; }
    .why-grid { grid-template-columns: 1fr 1fr; }
    .testi-grid { grid-template-columns: 1fr 1fr; }
    .services-grid { grid-template-columns: repeat(2, 1fr); }
    .offer-banner { grid-template-columns: 1fr; text-align: center; }
    .offer-price-block { text-align: center; }
  }
  @media (max-width: 620px) {
    .why-grid { grid-template-columns: 1fr; }
    .testi-grid { grid-template-columns: 1fr; }
    .placement-stats { grid-template-columns: 1fr 1fr; }
    .services-grid { grid-template-columns: repeat(2, 1fr); }
    .footer-grid { grid-template-columns: 1fr; gap: 2rem; }
    .process-steps { grid-template-columns: 1fr 1fr; }
    .section { padding: 5rem 5%; }
    .offer-banner { padding: 2.5rem 2rem; }
  }
  </style>
</head>
<body>

<!-- CURSOR -->
<div class="cursor" id="cur"></div>
<div class="cursor-ring" id="curR"></div>

<!-- LOADER -->
<div id="loader">
  <div class="loader-logo">Analyze<span>IT</span> Solution</div>
  <div class="loader-bar"><div class="loader-fill"></div></div>
  <div class="loader-code">initializing_data_systems...</div>
</div>

<!-- FLOAT CTA -->
<div class="float-cta">
  <a href="#contact" class="float-btn">🎓 Enroll Now</a>
</div>

<!-- NAVIGATION -->
<nav id="nav">
  <div class="nav-inner">
    <a href="#hero" class="nav-brand">
      <div class="nav-hex">A</div>
      <span class="nav-wordmark">Analyze<em>IT</em> Solution</span>
    </a>
    <ul class="nav-links">
      <li><a href="#about">About</a></li>
      <li><a href="#why">Why Us</a></li>
      <li><a href="#courses">Courses</a></li>
      <li><a href="#services">Services</a></li>
      <li><a href="#companies">Placements</a></li>
      <li><a href="#testimonials">Reviews</a></li>
      <li><a href="#faq">FAQ</a></li>
      <li><a href="#contact" class="nav-enroll">Enroll Now</a></li>
    </ul>
    <div class="hamburger" id="ham" onclick="toggleNav()">
      <span></span><span></span><span></span>
    </div>
  </div>
</nav>

<!-- MOBILE NAV -->
<div class="mobile-nav" id="mobileNav">
  <a href="#about" onclick="toggleNav()">About</a>
  <a href="#why" onclick="toggleNav()">Why Choose Us</a>
  <a href="#courses" onclick="toggleNav()">Courses</a>
  <a href="#services" onclick="toggleNav()">Services</a>
  <a href="#companies" onclick="toggleNav()">Placements</a>
  <a href="#testimonials" onclick="toggleNav()">Reviews</a>
  <a href="#faq" onclick="toggleNav()">FAQ</a>
  <a href="#contact" onclick="toggleNav()" style="color:var(--gold);font-weight:700;">🎓 Enroll Now</a>
</div>

<!-- ══════ HERO ══════ -->
<section id="hero">
  <div class="hero-grid-bg"></div>
  <div class="hero-orb orb-gold"></div>
  <div class="hero-orb orb-purple"></div>
  <div class="hero-orb orb-teal"></div>

  <div class="hero-inner">
    <!-- LEFT -->
    <div class="hero-text">
      <div class="hero-eyebrow">
        <span class="eyebrow-dot"></span>
        India's Leading Career-Oriented Training Institute
      </div>
      <h1 class="hero-h1">
        We <span class="gold">Visualize</span><br/>
        The World Of<br/>
        <span class="stroke-text">Data</span>
      </h1>
      <p class="hero-p">Master Data Analytics with industry-focused, expert-led training. Hands-on projects, real-world tools, and 100% lifetime career support — your gateway to the data-driven world.</p>
      <div class="hero-btns">
        <a href="#courses" class="btn-primary">🚀 Explore Courses</a>
        <a href="#contact" class="btn-outline">💬 Talk to Us</a>
      </div>
    </div>

    <!-- RIGHT: STATS -->
    <div class="hero-stats-col">
      <div class="stat-card">
        <div class="stat-num">3 Mo</div>
        <div class="stat-label">Intensive Course Duration</div>
        <div class="stat-icon">📅</div>
      </div>
      <div class="stat-card">
        <div class="stat-num">4+</div>
        <div class="stat-label">Industry Power Tools Taught</div>
        <div class="stat-icon">🔧</div>
      </div>
      <div class="stat-card">
        <div class="stat-num">100%</div>
        <div class="stat-label">Lifetime Career Support</div>
        <div class="stat-icon">♾️</div>
      </div>
      <div class="stat-card">
        <div class="stat-num">15+</div>
        <div class="stat-label">Top Companies Hiring</div>
        <div class="stat-icon">🏢</div>
      </div>
    </div>
  </div>

  <!-- TICKER -->
  <div class="hero-ticker">
    <div class="ticker-inner">
      <span class="ticker-item">📊 <span class="ticker-dot">●</span> Power BI</span>
      <span class="ticker-item">📈 <span class="ticker-dot">●</span> Tableau</span>
      <span class="ticker-item">🗄️ <span class="ticker-dot">●</span> SQL</span>
      <span class="ticker-item">☁️ <span class="ticker-dot">●</span> Azure Data Factory</span>
      <span class="ticker-item">💼 <span class="ticker-dot">●</span> Job-Oriented Training</span>
      <span class="ticker-item">🎓 <span class="ticker-dot">●</span> Certificate of Excellence</span>
      <span class="ticker-item">🌐 <span class="ticker-dot">●</span> 100% Online Live Sessions</span>
      <span class="ticker-item">🤝 <span class="ticker-dot">●</span> Placement Support</span>
      <!-- duplicate for loop -->
      <span class="ticker-item">📊 <span class="ticker-dot">●</span> Power BI</span>
      <span class="ticker-item">📈 <span class="ticker-dot">●</span> Tableau</span>
      <span class="ticker-item">🗄️ <span class="ticker-dot">●</span> SQL</span>
      <span class="ticker-item">☁️ <span class="ticker-dot">●</span> Azure Data Factory</span>
      <span class="ticker-item">💼 <span class="ticker-dot">●</span> Job-Oriented Training</span>
      <span class="ticker-item">🎓 <span class="ticker-dot">●</span> Certificate of Excellence</span>
      <span class="ticker-item">🌐 <span class="ticker-dot">●</span> 100% Online Live Sessions</span>
      <span class="ticker-item">🤝 <span class="ticker-dot">●</span> Placement Support</span>
    </div>
  </div>
</section>

<!-- ══════ ABOUT ══════ -->
<section id="about" class="section">
  <div class="container">
    <div class="about-grid">
      <!-- TEXT -->
      <div class="reveal-left">
        <div class="tag"><span class="tag-line"></span> About Us</div>
        <h2 class="sec-h2">Your Gateway to a<br/><span class="gold">Successful</span> Data Career</h2>
        <p class="about-body" style="margin-top:1.2rem;">AnalyzeIT Solution provides comprehensive &amp; industry-focused online training designed to equip students and professionals with the skills needed to thrive in the field of Data Analytics.</p>
        <p class="about-body">Our mission is to provide high-quality, accessible, and industry-aligned education through expert-led instruction, hands-on projects, and real-world applications — giving you everything you need to confidently step into the industry.</p>
        <div class="about-highlights">
          <div class="about-hl">
            <div class="hl-icon">🎯</div>
            <div class="hl-text">Industry-Focused Curriculum built in collaboration with data professionals</div>
          </div>
          <div class="about-hl">
            <div class="hl-icon">🏆</div>
            <div class="hl-text">Certificate of Excellence awarded on successful completion with A+ grade</div>
          </div>
          <div class="about-hl">
            <div class="hl-icon">🔴</div>
            <div class="hl-text">New Batches Starting regularly — limited seats available, Enroll Now!</div>
          </div>
          <div class="about-hl">
            <div class="hl-icon">🌐</div>
            <div class="hl-text">100% Online Live Sessions — learn from anywhere, anytime</div>
          </div>
        </div>
      </div>
      <!-- QUOTE CARD -->
      <div class="reveal-right">
        <div class="quote-card">
          <span class="quote-mark">"</span>
          <p class="quote-text">People Throw Stones At You, And You Convert Them Into The Milestones.</p>
          <div class="quote-cite">— Shri. Sachin Tendulkar</div>
          <div class="pill-row" style="margin-top:2rem;">
            <div class="pill"><span class="pill-dot"></span> Industry-Focused Curriculum</div>
            <div class="pill"><span class="pill-dot"></span> Certificate of Excellence on Completion</div>
            <div class="pill"><span class="pill-dot"></span> New Batches Starting — Enroll Now!</div>
            <div class="pill"><span class="pill-dot"></span> 100% Online Live Sessions</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ══════ WHY CHOOSE US ══════ -->
<section id="why" class="section">
  <div class="container">
    <div class="sec-header text-center reveal" style="margin-bottom:3.5rem;">
      <div class="tag" style="justify-content:center;"><span class="tag-line"></span>Why Choose Us<span class="tag-line"></span></div>
      <h2 class="sec-h2">Built for Your <span class="gold">Success</span></h2>
      <p class="sec-lead center">Everything you need to launch or accelerate your career in Data Analytics — in one place.</p>
    </div>
    <div class="why-grid">
      <div class="why-card reveal d1">
        <div class="why-card-num">01</div>
        <div class="why-icon-wrap">💼</div>
        <h3>Job-Oriented Training</h3>
        <p>Learn industry-relevant skills specifically designed to help you land your dream job. Every module is crafted with hiring managers in mind.</p>
      </div>
      <div class="why-card reveal d2">
        <div class="why-card-num">02</div>
        <div class="why-icon-wrap">👨‍🏫</div>
        <h3>Expert-Led Classes</h3>
        <p>Get trained by experienced data analytics professionals with real industry exposure and deep domain insights you won't find in textbooks.</p>
      </div>
      <div class="why-card reveal d3">
        <div class="why-card-num">03</div>
        <div class="why-icon-wrap">🔬</div>
        <h3>Hands-On Learning</h3>
        <p>Real-world projects, industry case studies, and interactive sessions that bridge the gap between theory and professional practice.</p>
      </div>
      <div class="why-card reveal d4">
        <div class="why-card-num">04</div>
        <div class="why-icon-wrap">🚀</div>
        <h3>Lifetime Career Support</h3>
        <p>Resume building, interview preparation, and job placement assistance — not just during the course but throughout your entire career journey.</p>
      </div>
      <div class="why-card reveal d5">
        <div class="why-card-num">05</div>
        <div class="why-icon-wrap">⏰</div>
        <h3>Flexible &amp; Affordable</h3>
        <p>Live training at flexible timings with EMI-friendly pricing. We believe quality education should never be a financial barrier.</p>
      </div>
      <div class="why-card reveal d6">
        <div class="why-card-num">06</div>
        <div class="why-icon-wrap">🎓</div>
        <h3>Industry Certification</h3>
        <p>Receive a Certificate of Excellence upon completing your course with an A+ grade — recognized by top hiring companies across India.</p>
      </div>
    </div>
  </div>
</section>

<!-- ══════ COURSES ══════ -->
<section id="courses" class="section">
  <div class="container">
    <div class="sec-header reveal" style="margin-bottom:3.5rem;">
      <div class="tag"><span class="tag-line"></span> Courses Available</div>
      <h2 class="sec-h2">Master the Most<br/>In-Demand <span class="gold">Data Tools</span></h2>
      <p class="sec-lead">A 3-month intensive program covering the full data analytics stack used by the world's top companies.</p>
    </div>
    <div class="courses-grid">

      <!-- POWER BI -->
      <div class="course-card reveal d1">
        <div class="course-ghost-num">01</div>
        <span class="course-chip">📊 Visualization</span>
        <div class="course-title">Microsoft Power BI</div>
        <p class="course-desc">Build powerful dashboards, interactive reports and sophisticated data models using Microsoft's leading business intelligence platform. Learn DAX, Power Query and enterprise deployment strategies.</p>
        <div class="course-skills">
          <span class="skill-tag">DAX</span>
          <span class="skill-tag">Power Query</span>
          <span class="skill-tag">Data Modeling</span>
          <span class="skill-tag">Dashboards</span>
          <span class="skill-tag">Reports</span>
          <span class="skill-tag">KPIs</span>
        </div>
        <div class="course-footer">
          <div class="course-meta-item">⏱️ <strong>3 Months</strong></div>
          <div class="course-meta-item">🌐 <strong>Online Live</strong></div>
          <div class="course-meta-item">🏆 <strong>Certificate</strong></div>
        </div>
      </div>

      <!-- TABLEAU -->
      <div class="course-card reveal d2">
        <div class="course-ghost-num">02</div>
        <span class="course-chip">📈 Visualization</span>
        <div class="course-title">Tableau</div>
        <p class="course-desc">Create stunning visual analytics and data storytelling dashboards with Tableau — the world's most popular analytics platform, trusted by Fortune 500 companies globally.</p>
        <div class="course-skills">
          <span class="skill-tag">LOD Expressions</span>
          <span class="skill-tag">Calculated Fields</span>
          <span class="skill-tag">Storytelling</span>
          <span class="skill-tag">Tableau Server</span>
          <span class="skill-tag">Data Blending</span>
        </div>
        <div class="course-footer">
          <div class="course-meta-item">⏱️ <strong>3 Months</strong></div>
          <div class="course-meta-item">🌐 <strong>Online Live</strong></div>
          <div class="course-meta-item">🏆 <strong>Certificate</strong></div>
        </div>
      </div>

      <!-- SQL -->
      <div class="course-card reveal d3">
        <div class="course-ghost-num">03</div>
        <span class="course-chip">🗄️ Database</span>
        <div class="course-title">SQL</div>
        <p class="course-desc">Master Structured Query Language — the universal foundation of data extraction, transformation and management. An essential skill for every data analyst, scientist and engineer role.</p>
        <div class="course-skills">
          <span class="skill-tag">SELECT & Joins</span>
          <span class="skill-tag">Subqueries</span>
          <span class="skill-tag">Window Functions</span>
          <span class="skill-tag">Stored Procedures</span>
          <span class="skill-tag">Optimization</span>
        </div>
        <div class="course-footer">
          <div class="course-meta-item">⏱️ <strong>3 Months</strong></div>
          <div class="course-meta-item">🌐 <strong>Online Live</strong></div>
          <div class="course-meta-item">🏆 <strong>Certificate</strong></div>
        </div>
      </div>

      <!-- AZURE -->
      <div class="course-card reveal d4">
        <div class="course-ghost-num">04</div>
        <span class="course-chip">☁️ Cloud & ETL</span>
        <div class="course-title">Azure Data Factory</div>
        <p class="course-desc">Learn cloud-based data integration and ETL pipelines with Microsoft Azure — a highly sought-after enterprise skill that opens doors to senior data engineering and architecture roles.</p>
        <div class="course-skills">
          <span class="skill-tag">Pipelines</span>
          <span class="skill-tag">Data Flows</span>
          <span class="skill-tag">Triggers</span>
          <span class="skill-tag">Linked Services</span>
          <span class="skill-tag">Monitoring</span>
        </div>
        <div class="course-footer">
          <div class="course-meta-item">⏱️ <strong>3 Months</strong></div>
          <div class="course-meta-item">🌐 <strong>Online Live</strong></div>
          <div class="course-meta-item">🏆 <strong>Certificate</strong></div>
        </div>
      </div>
    </div>

    <!-- ELIGIBILITY -->
    <div class="eligibility reveal">
      <div>
        <div class="elig-label">Who Can Apply · Eligibility</div>
        <div class="elig-text">BSC &nbsp;·&nbsp; MSC &nbsp;·&nbsp; BCA &nbsp;·&nbsp; MCA &nbsp;·&nbsp; BBA &nbsp;·&nbsp; MBA &nbsp;·&nbsp; BCS &nbsp;·&nbsp; MCS &nbsp;·&nbsp; B-Pharmacy &nbsp;·&nbsp; Bachelor of Engineering (All Branches)</div>
      </div>
      <a href="#contact" class="btn-primary">Apply Now →</a>
    </div>
  </div>
</section>

<!-- ══════ OFFER BANNER ══════ -->
<div class="offer-section">
  <div class="container">
    <div class="offer-banner reveal">
      <div>
        <div class="offer-label">🔥 Limited Time Offer</div>
        <div class="offer-title">Buy Power BI, Get 3 Courses Absolutely FREE!</div>
        <div class="offer-desc">Enroll in <strong>Microsoft Power BI</strong> and unlock <strong>Tableau, SQL &amp; Azure Data Factory</strong> at zero extra cost. The complete data analytics stack, one unbeatable price.</div>
        <a href="#contact" class="btn-dark">🎯 Grab the Offer Now</a>
      </div>
      <div class="offer-price-block">
        <div class="offer-old">Was Rs. 29,999/-</div>
        <div class="offer-new">₹14,999</div>
        <div class="offer-emi">Only · 2 Easy Installments Available</div>
        <div class="offer-savings">You Save ₹15,000!</div>
      </div>
    </div>
  </div>
</div>

<!-- ══════ SERVICES ══════ -->
<section id="services" class="section">
  <div class="container">
    <div class="sec-header text-center reveal" style="margin-bottom:3.5rem;">
      <div class="tag" style="justify-content:center;"><span class="tag-line"></span>Services Provided<span class="tag-line"></span></div>
      <h2 class="sec-h2">Everything You Need,<br/><span class="gold">Under One Roof</span></h2>
      <p class="sec-lead center">From live training to career portals — we've built an end-to-end support system for your success.</p>
    </div>
    <div class="services-grid">
      <div class="service-card reveal d1"><div class="svc-icon">📡</div><div class="svc-title">Live Training Sessions</div></div>
      <div class="service-card reveal d2"><div class="svc-icon">🏢</div><div class="svc-title">Corporate Level Training</div></div>
      <div class="service-card reveal d3"><div class="svc-icon">📁</div><div class="svc-title">Portfolio Building Programs</div></div>
      <div class="service-card reveal d4"><div class="svc-icon">🌐</div><div class="svc-title">Career Portals Guidance</div></div>
      <div class="service-card reveal d5"><div class="svc-icon">🧠</div><div class="svc-title">Personality Development</div></div>
      <div class="service-card reveal d6"><div class="svc-icon">🎙️</div><div class="svc-title">Mock Interviews</div></div>
      <div class="service-card reveal d7"><div class="svc-icon">💡</div><div class="svc-title">Doubt Solving Sessions</div></div>
      <div class="service-card reveal d8"><div class="svc-icon">💼</div><div class="svc-title">Internship Opportunities</div></div>
    </div>
  </div>
</section>

<!-- ══════ PROCESS ══════ -->
<section id="process" class="section">
  <div class="container">
    <div class="sec-header text-center reveal" style="margin-bottom:4rem;">
      <div class="tag" style="justify-content:center;"><span class="tag-line"></span>How It Works<span class="tag-line"></span></div>
      <h2 class="sec-h2">Your Journey to<br/>a <span class="gold">Data Career</span></h2>
    </div>
    <div class="process-steps">
      <div class="process-step reveal d1">
        <div class="step-circle">1</div>
        <div class="step-title">Enroll &amp; Onboard</div>
        <div class="step-desc">Choose your course, complete enrollment and get access to your learning dashboard and schedule within 24 hours.</div>
      </div>
      <div class="process-step reveal d2">
        <div class="step-circle">2</div>
        <div class="step-title">Live Learning</div>
        <div class="step-desc">Attend expert-led live sessions, work on real datasets, and build projects that go straight into your portfolio.</div>
      </div>
      <div class="process-step reveal d3">
        <div class="step-circle">3</div>
        <div class="step-title">Get Certified</div>
        <div class="step-desc">Complete your course, pass assessments and receive your Certificate of Excellence to showcase to employers.</div>
      </div>
      <div class="process-step reveal d4">
        <div class="step-circle">4</div>
        <div class="step-title">Land Your Job</div>
        <div class="step-desc">Our team supports your resume, interview prep, and job applications until you land your dream data role.</div>
      </div>
    </div>
  </div>
</section>

<!-- ══════ COMPANIES ══════ -->
<section id="companies" class="section">
  <div class="container">
    <div class="sec-header text-center reveal" style="margin-bottom:3rem;">
      <div class="tag" style="justify-content:center;"><span class="tag-line"></span>Our Students Work In<span class="tag-line"></span></div>
      <h2 class="sec-h2">Top Companies<br/><span class="gold">Hire Our Graduates</span></h2>
      <p class="sec-lead center">Our alumni hold positions at prestigious organizations across India and globally.</p>
    </div>

    <!-- SCROLLING COMPANIES -->
    <div class="companies-track reveal">
      <div class="companies-inner">
        <div class="company-pill"><span class="company-pill-icon">◆</span> Adobe</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Bosch</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Wipro</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> PayPal</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Google</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Sony</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Genpact</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Microsoft</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> TCS</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Tech Mahindra</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Ericsson</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> HCL</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Amazon</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Saint-Gobain</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> DHL</div>
        <!-- dup -->
        <div class="company-pill"><span class="company-pill-icon">◆</span> Adobe</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Bosch</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Wipro</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> PayPal</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Google</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Sony</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Genpact</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Microsoft</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> TCS</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Tech Mahindra</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Ericsson</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> HCL</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Amazon</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> Saint-Gobain</div>
        <div class="company-pill"><span class="company-pill-icon">◆</span> DHL</div>
      </div>
    </div>

    <div class="placement-stats">
      <div class="placement-stat reveal d1">
        <div class="ps-num">15+</div>
        <div class="ps-label">Hiring Partners</div>
      </div>
      <div class="placement-stat reveal d2">
        <div class="ps-num">100%</div>
        <div class="ps-label">Placement Support</div>
      </div>
      <div class="placement-stat reveal d3">
        <div class="ps-num">3 Mo</div>
        <div class="ps-label">Avg. Time to Hire</div>
      </div>
      <div class="placement-stat reveal d4">
        <div class="ps-num">∞</div>
        <div class="ps-label">Lifetime Career Help</div>
      </div>
    </div>
  </div>
</section>

<!-- ══════ TESTIMONIALS ══════ -->
<section id="testimonials" class="section">
  <div class="container">
    <div class="sec-header text-center reveal" style="margin-bottom:3.5rem;">
      <div class="tag" style="justify-content:center;"><span class="tag-line"></span>Student Reviews<span class="tag-line"></span></div>
      <h2 class="sec-h2">What Our <span class="gold">Students</span> Say</h2>
      <p class="sec-lead center">Real words from real people who transformed their careers with AnalyzeIT Solution.</p>
    </div>
    <div class="testi-grid">
      <div class="testi-card reveal d1">
        <div class="testi-stars">★★★★★</div>
        <p class="testi-text">"The Power BI training was absolutely world-class. Within 2 months of completing the course, I got placed at TCS as a Data Analyst. The instructor's real-world examples made complex concepts so easy to grasp."</p>
        <div class="testi-author">
          <div class="testi-avatar">R</div>
          <div>
            <div class="testi-name">Rahul Patil</div>
            <div class="testi-role">Data Analyst @ <span class="testi-company">TCS</span></div>
          </div>
        </div>
      </div>
      <div class="testi-card reveal d2">
        <div class="testi-stars">★★★★★</div>
        <p class="testi-text">"I was a pharmacy graduate with zero data knowledge. AnalyzeIT's SQL + Tableau bundle gave me the skills to completely switch careers. Now I work at Wipro doing what I love every single day."</p>
        <div class="testi-author">
          <div class="testi-avatar">P</div>
          <div>
            <div class="testi-name">Priya Deshmukh</div>
            <div class="testi-role">BI Developer @ <span class="testi-company">Wipro</span></div>
          </div>
        </div>
      </div>
      <div class="testi-card reveal d3">
        <div class="testi-stars">★★★★★</div>
        <p class="testi-text">"The Azure Data Factory module was a game-changer for my career. The hands-on pipeline projects we built during class are now running in production at my company. Sairaj sir's mentorship is unmatched."</p>
        <div class="testi-author">
          <div class="testi-avatar">A</div>
          <div>
            <div class="testi-name">Akash Shinde</div>
            <div class="testi-role">Data Engineer @ <span class="testi-company">HCL</span></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ══════ FAQ ══════ -->
<section id="faq" class="section">
  <div class="container">
    <div class="faq-layout">
      <!-- LEFT -->
      <div class="faq-sticky reveal-left">
        <div class="tag"><span class="tag-line"></span> FAQs</div>
        <h2 class="sec-h2">Got <span class="gold">Questions?</span></h2>
        <p class="sec-lead">We've answered the most common questions about our courses, pricing and enrollment process.</p>
        <div class="faq-cta-card">
          <div class="faq-cta-title">Still have questions?</div>
          <p class="faq-cta-text">Our team is available Mon–Sat, 9 AM – 7 PM. Reach out directly and we'll get back to you within the hour.</p>
          <a href="mailto:analyzeitsolution@gmail.com" class="btn-primary" style="font-size:0.8rem; padding:0.8rem 1.6rem;">📧 Email Us Now</a>
        </div>
      </div>
      <!-- RIGHT -->
      <div class="faq-list reveal-right">
        <div class="faq-item" onclick="faqToggle(this)">
          <div class="faq-q">What is the total duration of the course? <span class="faq-chevron">▾</span></div>
          <div class="faq-a"><div class="faq-a-inner">Each course is 3 months (approximately 12 weeks) of intensive training. Live sessions are held multiple times per week, and all recordings are available for revision. You get lifetime access to recorded content.</div></div>
        </div>
        <div class="faq-item" onclick="faqToggle(this)">
          <div class="faq-q">Is this training completely online? <span class="faq-chevron">▾</span></div>
          <div class="faq-a"><div class="faq-a-inner">Yes, all training is conducted 100% online via live video sessions. You can attend from anywhere in India or abroad. Sessions are interactive — you can ask questions, share screens, and participate in real-time exercises.</div></div>
        </div>
        <div class="faq-item" onclick="faqToggle(this)">
          <div class="faq-q">What is the fee and are there EMI options? <span class="faq-chevron">▾</span></div>
          <div class="faq-a"><div class="faq-a-inner">The Power BI course (which includes 3 additional free courses) is priced at ₹14,999 — down from ₹29,999. We offer 2 convenient installments to make it budget-friendly. Contact us for EMI details and current offers.</div></div>
        </div>
        <div class="faq-item" onclick="faqToggle(this)">
          <div class="faq-q">What is the offer — Power BI + 3 free courses? <span class="faq-chevron">▾</span></div>
          <div class="faq-a"><div class="faq-a-inner">Enroll in Microsoft Power BI and get Tableau, SQL, and Azure Data Factory absolutely free. This is the complete Data Analytics stack that covers visualization, database management and cloud ETL — all for ₹14,999 in 2 installments.</div></div>
        </div>
        <div class="faq-item" onclick="faqToggle(this)">
          <div class="faq-q">Will I get a certificate after completing the course? <span class="faq-chevron">▾</span></div>
          <div class="faq-a"><div class="faq-a-inner">Yes! Upon successfully completing the course with an A+ grade, you will receive a Certificate of Excellence from AnalyzeIT Solution. This certificate is recognized by our hiring partner companies and can be added to your LinkedIn profile and resume.</div></div>
        </div>
        <div class="faq-item" onclick="faqToggle(this)">
          <div class="faq-q">I am not from an IT background — can I join? <span class="faq-chevron">▾</span></div>
          <div class="faq-a"><div class="faq-a-inner">Absolutely! We welcome students from all educational backgrounds — BSC, MSC, BCA, MCA, BBA, MBA, B-Pharmacy, Engineering (all branches), and more. Our courses start from the basics and build up to advanced levels. No prior tech experience is required.</div></div>
        </div>
        <div class="faq-item" onclick="faqToggle(this)">
          <div class="faq-q">How does placement support work? <span class="faq-chevron">▾</span></div>
          <div class="faq-a"><div class="faq-a-inner">Our career support team provides resume building, LinkedIn profile optimization, mock interview practice, and job referrals to our hiring partner network. This support is lifetime — meaning even years after you complete the course, we'll continue to assist you in your career progression.</div></div>
        </div>
        <div class="faq-item" onclick="faqToggle(this)">
          <div class="faq-q">When are the next batch dates? <span class="faq-chevron">▾</span></div>
          <div class="faq-a"><div class="faq-a-inner">New batches start frequently with limited seats to maintain quality. Contact us via email or phone to get the current batch schedule and reserve your seat before it fills up. Early enrollment often comes with additional benefits.</div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ══════ CONTACT ══════ -->
<section id="contact" class="section">
  <div class="container">
    <div class="sec-header reveal" style="margin-bottom:3.5rem;">
      <div class="tag"><span class="tag-line"></span> Contact Us</div>
      <h2 class="sec-h2">Ready to Start Your<br/><span class="gold">Data Journey?</span></h2>
      <p class="sec-lead">Reach out today and take your first step towards a rewarding career in Data Analytics!</p>
    </div>

    <div class="contact-grid">
      <!-- CONTACT ITEMS -->
      <div class="contact-items">
        <div class="contact-card reveal d1">
          <div class="contact-icon">📞</div>
          <div>
            <div class="contact-label">Phone</div>
            <div class="contact-val">
              <a href="tel:+919309761016">+91 9309761016</a><br/>
              <a href="tel:+919145166836">+91 9145166836</a>
            </div>
          </div>
        </div>
        <div class="contact-card reveal d2">
          <div class="contact-icon">✉️</div>
          <div>
            <div class="contact-label">Email</div>
            <div class="contact-val"><a href="mailto:analyzeitsolution@gmail.com">analyzeitsolution@gmail.com</a></div>
          </div>
        </div>
        <div class="contact-card reveal d3">
          <div class="contact-icon">📷</div>
          <div>
            <div class="contact-label">Instagram</div>
            <div class="contact-val"><a href="#">@analyzeit_solution</a></div>
          </div>
        </div>
        <div class="contact-card reveal d4">
          <div class="contact-icon">📍</div>
          <div>
            <div class="contact-label">Location</div>
            <div class="contact-val">Jamner | Pune, Maharashtra, India</div>
          </div>
        </div>
        <div class="contact-card reveal d5">
          <div class="contact-icon">🕐</div>
          <div>
            <div class="contact-label">Office Hours</div>
            <div class="contact-val">Monday – Saturday · 9:00 AM – 7:00 PM</div>
          </div>
        </div>
      </div>

      <!-- FOUNDER CARD -->
      <div class="founder-card reveal-right">
        <div class="f-avatar">S</div>
        <div class="f-name">Sairaj DK Shinde</div>
        <div class="f-role">Founder &amp; CEO · AnalyzeIT Solution</div>
        <div class="f-contacts">
          <div class="f-contact-item">📞 <a href="tel:+919309761016">+91 9309761016</a> &nbsp;|&nbsp; <a href="tel:+919145166836">+91 9145166836</a></div>
          <div class="f-contact-item">✉️ <a href="mailto:analyzeitsolution@gmail.com">analyzeitsolution@gmail.com</a></div>
          <div class="f-contact-item">📷 <a href="#">@analyzeit_solution</a></div>
        </div>
        <hr class="f-divider"/>
        <div class="f-office-label">Corporate Office</div>
        <div class="f-office-val">Jamner | Pune, Maharashtra</div>
        <a href="mailto:analyzeitsolution@gmail.com" class="btn-primary" style="display:inline-flex; margin-top:2rem; font-size:0.85rem;">📧 Send a Message</a>
      </div>
    </div>
  </div>
</section>

<!-- ══════ FOOTER ══════ -->
<footer>
  <div class="footer-grid">
    <div>
      <div class="footer-brand-name">Analyze<em>IT</em> Solution</div>
      <div class="footer-tagline">// We Visualize The World Of Data</div>
      <p class="footer-desc">India's leading career-oriented Data Analytics training institute. Expert-led, job-focused, and built for your success.</p>
    </div>
    <div>
      <div class="footer-col-title">Quick Links</div>
      <ul class="footer-links">
        <li><a href="#about">About Us</a></li>
        <li><a href="#why">Why Choose Us</a></li>
        <li><a href="#courses">Courses</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#companies">Placements</a></li>
        <li><a href="#testimonials">Reviews</a></li>
        <li><a href="#faq">FAQ</a></li>
      </ul>
    </div>
    <div>
      <div class="footer-col-title">Courses</div>
      <ul class="footer-links">
        <li><a href="#courses">Microsoft Power BI</a></li>
        <li><a href="#courses">Tableau</a></li>
        <li><a href="#courses">SQL</a></li>
        <li><a href="#courses">Azure Data Factory</a></li>
      </ul>
    </div>
    <div>
      <div class="footer-col-title">Contact</div>
      <ul class="footer-links">
        <li><a href="tel:+919309761016">+91 9309761016</a></li>
        <li><a href="tel:+919145166836">+91 9145166836</a></li>
        <li><a href="mailto:analyzeitsolution@gmail.com">analyzeitsolution@gmail.com</a></li>
        <li><a href="#">@analyzeit_solution</a></li>
        <li><a href="#">Jamner | Pune, Maharashtra</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <div class="footer-copy">© 2024 AnalyzeIT Solution. All rights reserved. · Pune, Maharashtra, India</div>
    <div class="footer-made">Built with <span>♥</span> for data professionals</div>
  </div>
</footer>

<!-- ══════ JS ══════ -->
<script>
// LOADER
window.addEventListener('load', () => {
  setTimeout(() => document.getElementById('loader').classList.add('out'), 2100);
});

// CURSOR
const cur = document.getElementById('cur');
const curR = document.getElementById('curR');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove', e => { mx=e.clientX; my=e.clientY; cur.style.left=mx+'px'; cur.style.top=my+'px'; });
(function animCur(){
  rx+=(mx-rx)*.1; ry+=(my-ry)*.1;
  curR.style.left=rx+'px'; curR.style.top=ry+'px';
  requestAnimationFrame(animCur);
})();
document.querySelectorAll('a,button').forEach(el => {
  el.addEventListener('mouseenter', () => { cur.style.width='18px'; cur.style.height='18px'; curR.style.width='46px'; curR.style.height='46px'; });
  el.addEventListener('mouseleave', () => { cur.style.width='10px'; cur.style.height='10px'; curR.style.width='32px'; curR.style.height='32px'; });
});

// NAV
const nav = document.getElementById('nav');
window.addEventListener('scroll', () => nav.classList.toggle('scrolled', scrollY > 30));

// HAMBURGER
function toggleNav() {
  document.getElementById('mobileNav').classList.toggle('open');
}
window.addEventListener('scroll', () => document.getElementById('mobileNav').classList.remove('open'));

// SCROLL REVEAL
const revEls = document.querySelectorAll('.reveal,.reveal-left,.reveal-right');
const ro = new IntersectionObserver(entries => {
  entries.forEach(e => { if(e.isIntersecting){ e.target.classList.add('up'); ro.unobserve(e.target); } });
}, { threshold: 0.1, rootMargin: '0px 0px -40px 0px' });
revEls.forEach(el => ro.observe(el));

// FAQ
function faqToggle(item) {
  const open = item.classList.contains('open');
  document.querySelectorAll('.faq-item.open').forEach(i => i.classList.remove('open'));
  if (!open) item.classList.add('open');
}

// ACTIVE NAV
const secs = document.querySelectorAll('section[id]');
const navAs = document.querySelectorAll('.nav-links a');
const sObs = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if(e.isIntersecting) {
      const id = e.target.id;
      navAs.forEach(a => {
        a.style.color = '';
        if(a.getAttribute('href') === '#'+id) a.style.color = 'var(--gold)';
      });
    }
  });
}, { threshold: 0.4 });
secs.forEach(s => sObs.observe(s));
</script>
</body>
</html>
