<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Jai Kapoor — Portfolio</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Mono:wght@300;400;500&family=Instrument+Sans:wght@300;400;500;600&display=swap" rel="stylesheet" />
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #0a0a0a;
    --fg: #f0ece3;
    --muted: #666;
    --border: rgba(240,236,227,0.08);
    --accent: #f0ece3;
    --tag-bg: rgba(240,236,227,0.06);
    --tag-border: rgba(240,236,227,0.14);
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--fg);
    font-family: 'Instrument Sans', sans-serif;
    font-weight: 300;
    line-height: 1.7;
    min-height: 100vh;
    -webkit-font-smoothing: antialiased;
  }

  /* ── NOISE OVERLAY ── */
  body::before {
    content: '';
    position: fixed; inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='1'/%3E%3C/svg%3E");
    opacity: 0.025;
    pointer-events: none;
    z-index: 0;
  }

  /* ── LAYOUT ── */
  .shell {
    max-width: 760px;
    margin: 0 auto;
    padding: 0 28px 120px;
    position: relative;
    z-index: 1;
  }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex; justify-content: center;
    padding: 20px 0;
    pointer-events: none;
  }
  .nav-inner {
    display: flex; gap: 4px; align-items: center;
    background: rgba(10,10,10,0.72);
    backdrop-filter: blur(16px);
    border: 1px solid var(--border);
    border-radius: 100px;
    padding: 6px 10px;
    pointer-events: all;
  }
  .nav-inner a {
    color: var(--muted);
    text-decoration: none;
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.04em;
    padding: 5px 14px;
    border-radius: 100px;
    transition: color 0.2s, background 0.2s;
  }
  .nav-inner a:hover { color: var(--fg); background: var(--tag-bg); }

  /* ── HERO ── */
  .hero {
    padding: 140px 0 60px;
    display: flex; align-items: flex-start; gap: 28px;
  }
  .avatar {
    width: 80px; height: 80px; flex-shrink: 0;
    border-radius: 50%;
    border: 1px solid var(--border);
    background: var(--tag-bg);
    display: flex; align-items: center; justify-content: center;
    font-family: 'DM Serif Display', serif;
    font-size: 26px;
    color: var(--fg);
    letter-spacing: -1px;
  }
  .hero-text h1 {
    font-family: 'DM Serif Display', serif;
    font-size: clamp(2rem, 5vw, 2.9rem);
    font-weight: 400;
    letter-spacing: -0.02em;
    line-height: 1.1;
    margin-bottom: 10px;
  }
  .hero-text p {
    color: var(--muted);
    font-size: 15px;
    max-width: 460px;
    line-height: 1.65;
  }
  .hero-links {
    display: flex; gap: 10px; flex-wrap: wrap;
    margin-top: 20px;
  }
  .pill-link {
    display: inline-flex; align-items: center; gap-7px;
    padding: 7px 16px;
    border: 1px solid var(--tag-border);
    border-radius: 100px;
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    color: var(--muted);
    text-decoration: none;
    letter-spacing: 0.04em;
    transition: border-color 0.2s, color 0.2s;
  }
  .pill-link:hover { border-color: rgba(240,236,227,0.35); color: var(--fg); }
  .pill-link svg { width: 13px; height: 13px; margin-right: 6px; }

  /* ── SECTION ── */
  section { margin-top: 72px; }
  .section-label {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--muted);
    margin-bottom: 28px;
  }
  .divider {
    height: 1px;
    background: var(--border);
    margin-bottom: 28px;
  }

  /* ── ABOUT ── */
  .about-text { font-size: 15px; color: rgba(240,236,227,0.72); line-height: 1.8; }
  .about-text strong { color: var(--fg); font-weight: 500; }

  /* ── WORK ── */
  .work-list { display: flex; flex-direction: column; gap: 0; }
  .work-item {
    display: grid;
    grid-template-columns: 44px 1fr auto;
    gap: 0 16px;
    align-items: start;
    padding: 18px 0;
    border-bottom: 1px solid var(--border);
    transition: background 0.2s;
  }
  .work-item:first-child { border-top: 1px solid var(--border); }
  .work-logo {
    width: 38px; height: 38px;
    border-radius: 8px;
    border: 1px solid var(--border);
    background: var(--tag-bg);
    display: flex; align-items: center; justify-content: center;
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    color: var(--muted);
    flex-shrink: 0;
    margin-top: 2px;
  }
  .work-role { font-size: 14px; font-weight: 500; color: var(--fg); }
  .work-company { font-size: 13px; color: var(--muted); margin-top: 1px; }
  .work-period {
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    color: var(--muted);
    white-space: nowrap;
    padding-top: 3px;
  }

  /* ── EDUCATION ── */
  .edu-grid { display: flex; flex-direction: column; gap: 0; }
  .edu-item {
    display: grid;
    grid-template-columns: 44px 1fr auto;
    gap: 0 16px;
    align-items: start;
    padding: 18px 0;
    border-bottom: 1px solid var(--border);
  }
  .edu-item:first-child { border-top: 1px solid var(--border); }
  .edu-logo {
    width: 38px; height: 38px;
    border-radius: 8px;
    border: 1px solid var(--border);
    background: var(--tag-bg);
    display: flex; align-items: center; justify-content: center;
    font-family: 'DM Mono', monospace;
    font-size: 9px;
    color: var(--muted);
    flex-shrink: 0;
    margin-top: 2px;
    text-align: center;
    line-height: 1.2;
  }
  .edu-degree { font-size: 14px; font-weight: 500; color: var(--fg); }
  .edu-school { font-size: 13px; color: var(--muted); margin-top: 1px; }
  .edu-period {
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    color: var(--muted);
    white-space: nowrap;
    padding-top: 3px;
  }

  /* ── SKILLS ── */
  .skills-wrap { display: flex; flex-wrap: wrap; gap: 8px; }
  .skill-tag {
    padding: 6px 14px;
    border: 1px solid var(--tag-border);
    border-radius: 100px;
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    color: rgba(240,236,227,0.7);
    letter-spacing: 0.04em;
    transition: border-color 0.2s, color 0.2s;
  }
  .skill-tag:hover { border-color: rgba(240,236,227,0.3); color: var(--fg); }

  /* ── PROJECTS ── */
  .projects-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  @media(max-width:580px){ .projects-grid { grid-template-columns: 1fr; } }
  .project-card {
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 22px;
    background: rgba(255,255,255,0.015);
    transition: border-color 0.25s, background 0.25s;
    cursor: default;
    position: relative;
    overflow: hidden;
  }
  .project-card::before {
    content: '';
    position: absolute; inset: 0;
    background: radial-gradient(circle at 50% 0%, rgba(240,236,227,0.04) 0%, transparent 70%);
    opacity: 0;
    transition: opacity 0.3s;
  }
  .project-card:hover { border-color: rgba(240,236,227,0.2); background: rgba(255,255,255,0.03); }
  .project-card:hover::before { opacity: 1; }
  .project-icon {
    width: 36px; height: 36px;
    border: 1px solid var(--border);
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    margin-bottom: 14px;
    background: var(--tag-bg);
    font-size: 15px;
  }
  .project-name { font-size: 14px; font-weight: 500; margin-bottom: 6px; color: var(--fg); }
  .project-period {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    color: var(--muted);
    margin-bottom: 10px;
    letter-spacing: 0.04em;
  }
  .project-desc { font-size: 13px; color: var(--muted); line-height: 1.65; margin-bottom: 14px; }
  .project-tags { display: flex; flex-wrap: wrap; gap: 6px; }
  .project-tag {
    padding: 3px 10px;
    border: 1px solid var(--tag-border);
    border-radius: 100px;
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    color: rgba(240,236,227,0.5);
  }

  /* ── CONTACT / FOOTER ── */
  .contact-section {
    margin-top: 100px;
    text-align: center;
  }
  .contact-section h2 {
    font-family: 'DM Serif Display', serif;
    font-size: clamp(1.8rem, 4vw, 2.6rem);
    font-weight: 400;
    letter-spacing: -0.02em;
    line-height: 1.15;
    margin-bottom: 12px;
  }
  .contact-section p {
    color: var(--muted);
    font-size: 14px;
    margin-bottom: 28px;
  }
  .cta-btn {
    display: inline-block;
    padding: 11px 28px;
    border: 1px solid rgba(240,236,227,0.3);
    border-radius: 100px;
    font-family: 'DM Mono', monospace;
    font-size: 12px;
    color: var(--fg);
    text-decoration: none;
    letter-spacing: 0.05em;
    transition: background 0.2s, border-color 0.2s;
  }
  .cta-btn:hover { background: rgba(240,236,227,0.06); border-color: rgba(240,236,227,0.5); }

  footer {
    margin-top: 80px;
    padding-top: 28px;
    border-top: 1px solid var(--border);
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    color: var(--muted);
  }
  footer .foot-links { display: flex; gap: 16px; }
  footer a { color: var(--muted); text-decoration: none; transition: color 0.2s; }
  footer a:hover { color: var(--fg); }

  /* ── ANIMATIONS ── */
  .fade-in {
    opacity: 0;
    transform: translateY(16px);
    animation: fadeUp 0.6s ease forwards;
  }
  @keyframes fadeUp {
    to { opacity: 1; transform: translateY(0); }
  }
  .delay-1 { animation-delay: 0.1s; }
  .delay-2 { animation-delay: 0.2s; }
  .delay-3 { animation-delay: 0.35s; }
  .delay-4 { animation-delay: 0.5s; }

  /* Scroll reveal */
  .reveal { opacity: 0; transform: translateY(20px); transition: opacity 0.55s ease, transform 0.55s ease; }
  .reveal.visible { opacity: 1; transform: translateY(0); }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-inner">
    <a href="#about">About</a>
    <a href="#work">Work</a>
    <a href="#education">Education</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<div class="shell">

  <!-- HERO -->
  <div class="hero">
    <div class="avatar fade-in">JK</div>
    <div class="hero-text">
      <h1 class="fade-in delay-1">Hi, I'm Jai Kapoor</h1>
      <p class="fade-in delay-2">Computer Science student & aspiring software engineer. I build clean, purposeful software and love turning ideas into real products.</p>
      <div class="hero-links fade-in delay-3">
        <a href="https://www.linkedin.com/in/jai-kapoor-10376627b" target="_blank" class="pill-link">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 0 1-2.063-2.065 2.064 2.064 0 1 1 2.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
          LinkedIn
        </a>
        <a href="mailto:jaikapoor@email.com" class="pill-link">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
          Email
        </a>
        <a href="#" class="pill-link">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0 1 12 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"/></svg>
          GitHub
        </a>
      </div>
    </div>
  </div>

  <!-- ABOUT -->
  <section id="about" class="reveal">
    <div class="section-label">About</div>
    <div class="divider"></div>
    <p class="about-text">
      I'm <strong>Jai Kapoor</strong>, a passionate Computer Science student with a keen interest in <strong>software development</strong>, <strong>web technologies</strong>, and <strong>machine learning</strong>. I thrive on building products that solve real-world problems with clean, efficient code.
      <br><br>
      Currently pursuing my degree while working on personal projects and open-source contributions. I enjoy collaborating with teams, learning quickly, and shipping things that matter.
    </p>
  </section>

  <!-- WORK EXPERIENCE -->
  <section id="work" class="reveal">
    <div class="section-label">Work Experience</div>
    <div class="divider"></div>
    <div class="work-list">
      <div class="work-item">
        <div class="work-logo">IN</div>
        <div>
          <div class="work-role">Software Development Intern</div>
          <div class="work-company">Internship / Industry Project</div>
        </div>
        <div class="work-period">2024 – Present</div>
      </div>
      <div class="work-item">
        <div class="work-logo">PJ</div>
        <div>
          <div class="work-role">Project Lead</div>
          <div class="work-company">Academic & Personal Projects</div>
        </div>
        <div class="work-period">2023 – Present</div>
      </div>
      <div class="work-item">
        <div class="work-logo">TA</div>
        <div>
          <div class="work-role">Teaching Assistant</div>
          <div class="work-company">University / College — CS Department</div>
        </div>
        <div class="work-period">2023</div>
      </div>
    </div>
    <p style="font-size:12px; color:var(--muted); margin-top:16px; font-family:'DM Mono',monospace;">
      * Connect on <a href="https://www.linkedin.com/in/jai-kapoor-10376627b" target="_blank" style="color:var(--fg); text-decoration:none; border-bottom:1px solid var(--border);">LinkedIn</a> for full experience details.
    </p>
  </section>

  <!-- EDUCATION -->
  <section id="education" class="reveal">
    <div class="section-label">Education</div>
    <div class="divider"></div>
    <div class="edu-grid">
      <div class="edu-item">
        <div class="edu-logo">CS</div>
        <div>
          <div class="edu-degree">B.Tech / B.E. — Computer Science</div>
          <div class="edu-school">Institute of Technology, India</div>
        </div>
        <div class="edu-period">2022 – 2026</div>
      </div>
      <div class="edu-item">
        <div class="edu-logo">XII</div>
        <div>
          <div class="edu-degree">Class XII — PCM</div>
          <div class="edu-school">Senior Secondary School, Jhansi</div>
        </div>
        <div class="edu-period">2020 – 2022</div>
      </div>
    </div>
  </section>

  <!-- SKILLS -->
  <section id="skills" class="reveal">
    <div class="section-label">Skills</div>
    <div class="divider"></div>
    <div class="skills-wrap">
      <span class="skill-tag">Python</span>
      <span class="skill-tag">JavaScript</span>
      <span class="skill-tag">TypeScript</span>
      <span class="skill-tag">React</span>
      <span class="skill-tag">Node.js</span>
      <span class="skill-tag">Next.js</span>
      <span class="skill-tag">C++</span>
      <span class="skill-tag">Java</span>
      <span class="skill-tag">SQL</span>
      <span class="skill-tag">MongoDB</span>
      <span class="skill-tag">Git</span>
      <span class="skill-tag">Docker</span>
      <span class="skill-tag">REST APIs</span>
      <span class="skill-tag">Machine Learning</span>
      <span class="skill-tag">TailwindCSS</span>
      <span class="skill-tag">Linux</span>
    </div>
  </section>

  <!-- PROJECTS -->
  <section id="projects" class="reveal">
    <div class="section-label">Projects</div>
    <div class="divider"></div>
    <div class="projects-grid">

      <div class="project-card">
        <div class="project-icon">⚙️</div>
        <div class="project-name">DevFlow</div>
        <div class="project-period">JAN 2025 — PRESENT</div>
        <div class="project-desc">A developer productivity tool that helps teams manage tasks, track bugs, and ship features faster with an intuitive Kanban-style dashboard.</div>
        <div class="project-tags">
          <span class="project-tag">React</span>
          <span class="project-tag">Node.js</span>
          <span class="project-tag">MongoDB</span>
          <span class="project-tag">TailwindCSS</span>
        </div>
      </div>

      <div class="project-card">
        <div class="project-icon">🤖</div>
        <div class="project-name">ML Sentiment Analyzer</div>
        <div class="project-period">AUG 2024 — NOV 2024</div>
        <div class="project-desc">Built a real-time sentiment analysis engine using NLP models. Processes social media posts and provides actionable emotion insights.</div>
        <div class="project-tags">
          <span class="project-tag">Python</span>
          <span class="project-tag">TensorFlow</span>
          <span class="project-tag">Flask</span>
          <span class="project-tag">NLP</span>
        </div>
      </div>

      <div class="project-card">
        <div class="project-icon">🛍️</div>
        <div class="project-name">ShopSmart</div>
        <div class="project-period">MAR 2024 — JUN 2024</div>
        <div class="project-desc">Full-stack e-commerce platform with product search, cart management, Stripe payments, and admin dashboard built from scratch.</div>
        <div class="project-tags">
          <span class="project-tag">Next.js</span>
          <span class="project-tag">PostgreSQL</span>
          <span class="project-tag">Stripe</span>
          <span class="project-tag">TypeScript</span>
        </div>
      </div>

      <div class="project-card">
        <div class="project-icon">📊</div>
        <div class="project-name">Data Dashboard</div>
        <div class="project-period">JAN 2024 — FEB 2024</div>
        <div class="project-desc">Interactive analytics dashboard for visualizing large datasets with dynamic filtering, export support, and responsive charting.</div>
        <div class="project-tags">
          <span class="project-tag">React</span>
          <span class="project-tag">D3.js</span>
          <span class="project-tag">Python</span>
          <span class="project-tag">FastAPI</span>
        </div>
      </div>

    </div>
  </section>

  <!-- CONTACT -->
  <div id="contact" class="contact-section reveal">
    <h2>Let's work together.</h2>
    <p>Open to internships, projects, and collaborations. Feel free to reach out.</p>
    <a href="mailto:jaikapoor@email.com" class="cta-btn">Say hello →</a>
  </div>

  <!-- FOOTER -->
  <footer class="reveal">
    <span>© 2025 Jai Kapoor</span>
    <div class="foot-links">
      <a href="https://www.linkedin.com/in/jai-kapoor-10376627b" target="_blank">LinkedIn</a>
      <a href="#">GitHub</a>
      <a href="mailto:jaikapoor@email.com">Email</a>
    </div>
  </footer>

</div><!-- /shell -->

<script>
  // Scroll reveal
  const els = document.querySelectorAll('.reveal');
  const obs = new IntersectionObserver((entries) => {
    entries.forEach(e => { if(e.isIntersecting) { e.target.classList.add('visible'); } });
  }, { threshold: 0.08 });
  els.forEach(el => obs.observe(el));

  // Subtle cursor glow follow (desktop)
  const glow = document.createElement('div');
  Object.assign(glow.style, {
    position: 'fixed', width: '340px', height: '340px',
    borderRadius: '50%',
    background: 'radial-gradient(circle, rgba(240,236,227,0.045) 0%, transparent 70%)',
    pointerEvents: 'none', zIndex: '0', transition: 'transform 0.12s ease',
    transform: 'translate(-50%, -50%)',
  });
  document.body.appendChild(glow);
  document.addEventListener('mousemove', e => {
    glow.style.left = e.clientX + 'px';
    glow.style.top = e.clientY + 'px';
  });
</script>

</body>
</html>
