<!DOCTYPE html>
<html lang="sv">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kerstin Caddick – Projektledare Hållbarhet</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Libre+Baskerville:ital,wght@0,400;0,700;1,400&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
 
:root {
  --white: #ffffff;
  --warm-white: #faf9f7;
  --light-gray: #f2f1ef;
  --border: #e0ddd8;
  --text: #1a1a18;
  --muted: #7a7870;
  --green: #3a6b40;
  --green-light: #eef4ef;
  --font-serif: 'Libre Baskerville', Georgia, serif;
  --font-sans: 'Inter', system-ui, sans-serif;
}
 
html { scroll-behavior: smooth; }
 
body {
  font-family: var(--font-sans);
  background: var(--white);
  color: var(--text);
  line-height: 1.6;
  font-size: 15px;
}
 
/* ── NAV ── */
nav {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 100;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 3rem;
  height: 64px;
  background: rgba(255,255,255,0.96);
  backdrop-filter: blur(6px);
  border-bottom: 1px solid var(--border);
}
 
.nav-logo {
  font-family: var(--font-sans);
  font-size: 0.85rem;
  font-weight: 500;
  color: var(--text);
  letter-spacing: 0.06em;
  text-transform: uppercase;
  text-decoration: none;
}
 
.nav-links {
  display: flex;
  gap: 2.5rem;
  list-style: none;
}
 
.nav-links a {
  text-decoration: none;
  color: var(--muted);
  font-size: 0.8rem;
  font-weight: 400;
  letter-spacing: 0.04em;
  transition: color 0.2s;
}
 
.nav-links a:hover { color: var(--text); }
 
/* ── HERO ── */
.hero {
  padding-top: 64px;
  min-height: 88vh;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding-bottom: 5rem;
  padding-left: 3rem;
  padding-right: 3rem;
  border-bottom: 1px solid var(--border);
}
 
.hero-eyebrow {
  font-size: 0.75rem;
  font-weight: 400;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--muted);
  margin-bottom: 2rem;
}
 
.hero-headline {
  font-family: var(--font-serif);
  font-size: clamp(3.5rem, 7vw, 7rem);
  font-weight: 700;
  line-height: 1.02;
  color: var(--text);
  max-width: 900px;
  margin-bottom: 3rem;
}
 
.hero-headline em {
  font-style: italic;
  font-weight: 400;
}
 
.hero-bottom {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 3rem;
}
 
.hero-intro {
  max-width: 420px;
  font-size: 0.95rem;
  color: var(--muted);
  font-weight: 300;
  line-height: 1.8;
}
 
.hero-stats {
  display: flex;
  gap: 4rem;
  flex-shrink: 0;
}
 
.stat {
  text-align: right;
}
 
.stat-num {
  font-family: var(--font-serif);
  font-size: 2.4rem;
  font-weight: 700;
  color: var(--text);
  line-height: 1;
  display: block;
}
 
.stat-label {
  font-size: 0.72rem;
  color: var(--muted);
  letter-spacing: 0.04em;
  font-weight: 300;
  display: block;
  margin-top: 0.3rem;
}
 
/* ── INTRO STRIP ── */
.intro-strip {
  padding: 4rem 3rem;
  border-bottom: 1px solid var(--border);
  display: flex;
  gap: 6rem;
  align-items: center;
}
 
.intro-strip-label {
  font-size: 0.72rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--muted);
  font-weight: 400;
  white-space: nowrap;
  flex-shrink: 0;
}
 
.intro-strip-text {
  font-family: var(--font-serif);
  font-size: 1.35rem;
  font-weight: 400;
  line-height: 1.6;
  color: var(--text);
  max-width: 780px;
}
 
/* ── PROJECT GRID ── */
.projects-header {
  padding: 4rem 3rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  border-bottom: 1px solid var(--border);
}
 
.projects-header-label {
  font-size: 0.72rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--muted);
}
 
.projects-header-count {
  font-size: 0.75rem;
  color: var(--muted);
  font-weight: 300;
}
 
.projects-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
}
 
.project-item {
  border-bottom: 1px solid var(--border);
  text-decoration: none;
  color: inherit;
  display: block;
  cursor: pointer;
  transition: background 0.25s;
  position: relative;
}
 
.project-item:nth-child(odd) {
  border-right: 1px solid var(--border);
}
 
.project-item:hover {
  background: var(--light-gray);
}
 
.project-img {
  width: 100%;
  aspect-ratio: 4 / 3;
  background: var(--light-gray);
  overflow: hidden;
  position: relative;
}
 
.project-img-inner {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.5s ease;
}
 
.project-item:hover .project-img-inner {
  transform: scale(1.03);
}
 
/* Placeholder colored backgrounds for images */
.img-sage { background: #c8d5c5; }
.img-stone { background: #d5cfc5; }
.img-clay { background: #d4c8bc; }
.img-moss { background: #b8c9b5; }
.img-linen { background: #ddd8cf; }
.img-bark { background: #c4b8a8; }
 
.project-img-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}
 
.project-img-placeholder svg {
  opacity: 0.25;
  width: 48px;
  height: 48px;
}
 
.project-meta {
  padding: 2rem 2.5rem 2.5rem;
}
 
.project-client {
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--green);
  margin-bottom: 0.6rem;
}
 
.project-title {
  font-family: var(--font-serif);
  font-size: 1.4rem;
  font-weight: 700;
  line-height: 1.25;
  color: var(--text);
  margin-bottom: 0.75rem;
}
 
.project-desc {
  font-size: 0.85rem;
  color: var(--muted);
  line-height: 1.75;
  font-weight: 300;
  max-width: 420px;
}
 
.project-arrow {
  position: absolute;
  bottom: 2rem;
  right: 2.5rem;
  font-size: 1.1rem;
  color: var(--muted);
  transition: transform 0.2s;
}
 
.project-item:hover .project-arrow {
  transform: translate(3px, -3px);
}
 
/* ── ABOUT SECTION ── */
.about-section {
  border-bottom: 1px solid var(--border);
  display: grid;
  grid-template-columns: 1fr 1fr;
}
 
.about-left {
  padding: 5rem 3rem;
  border-right: 1px solid var(--border);
}
 
.about-right {
  padding: 5rem 3rem;
  background: var(--warm-white);
}
 
.section-eyebrow {
  font-size: 0.72rem;
  font-weight: 400;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--muted);
  margin-bottom: 2rem;
}
 
.about-heading {
  font-family: var(--font-serif);
  font-size: clamp(1.8rem, 3vw, 2.6rem);
  font-weight: 700;
  line-height: 1.2;
  color: var(--text);
  margin-bottom: 2rem;
}
 
.about-text {
  font-size: 0.9rem;
  color: var(--muted);
  line-height: 1.9;
  font-weight: 300;
  margin-bottom: 2rem;
}
 
.skills-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-top: 2rem;
}
 
.skill-tag {
  border: 1px solid var(--border);
  color: var(--text);
  padding: 0.35rem 0.9rem;
  font-size: 0.75rem;
  font-weight: 400;
  letter-spacing: 0.03em;
  background: var(--white);
}
 
.highlights-list {
  display: flex;
  flex-direction: column;
  gap: 0;
}
 
.highlight-row {
  padding: 1.75rem 0;
  border-bottom: 1px solid var(--border);
}
 
.highlight-row:first-child {
  padding-top: 0;
}
 
.highlight-row:last-child {
  border-bottom: none;
}
 
.highlight-title {
  font-size: 0.82rem;
  font-weight: 500;
  color: var(--text);
  margin-bottom: 0.4rem;
  letter-spacing: 0.01em;
}
 
.highlight-text {
  font-size: 0.82rem;
  color: var(--muted);
  font-weight: 300;
  line-height: 1.7;
}
 
/* ── EXPERIENCE ── */
.experience-section {
  border-bottom: 1px solid var(--border);
  display: grid;
  grid-template-columns: 1fr 1fr;
}
 
.exp-left {
  padding: 5rem 3rem;
  border-right: 1px solid var(--border);
}
 
.exp-right {
  padding: 5rem 3rem;
}
 
.exp-heading {
  font-family: var(--font-serif);
  font-size: 2rem;
  font-weight: 700;
  color: var(--text);
  margin-bottom: 3rem;
  line-height: 1.2;
}
 
.timeline {
  display: flex;
  flex-direction: column;
  gap: 0;
}
 
.timeline-item {
  padding: 1.75rem 0;
  border-bottom: 1px solid var(--border);
  display: grid;
  grid-template-columns: 90px 1fr;
  gap: 1.5rem;
  align-items: start;
}
 
.timeline-item:last-child { border-bottom: none; }
 
.timeline-year {
  font-size: 0.72rem;
  font-weight: 400;
  color: var(--muted);
  letter-spacing: 0.08em;
  padding-top: 0.15rem;
}
 
.timeline-content {}
 
.timeline-role {
  font-family: var(--font-serif);
  font-size: 0.95rem;
  font-weight: 700;
  color: var(--text);
  margin-bottom: 0.2rem;
}
 
.timeline-org {
  font-size: 0.78rem;
  color: var(--green);
  font-weight: 400;
  margin-bottom: 0.6rem;
  letter-spacing: 0.02em;
}
 
.timeline-desc {
  font-size: 0.8rem;
  color: var(--muted);
  line-height: 1.75;
  font-weight: 300;
}
 
/* Education in right column */
.edu-list {
  display: flex;
  flex-direction: column;
}
 
.edu-item {
  padding: 1.75rem 0;
  border-bottom: 1px solid var(--border);
  display: grid;
  grid-template-columns: 90px 1fr;
  gap: 1.5rem;
}
 
.edu-item:last-child { border-bottom: none; }
 
.edu-year {
  font-size: 0.72rem;
  color: var(--muted);
  font-weight: 400;
  letter-spacing: 0.06em;
  padding-top: 0.15rem;
}
 
.edu-title {
  font-size: 0.88rem;
  font-weight: 500;
  color: var(--text);
  line-height: 1.45;
  margin-bottom: 0.2rem;
}
 
.edu-org {
  font-size: 0.78rem;
  color: var(--muted);
  font-weight: 300;
}
 
/* ── CONTACT ── */
.contact-section {
  padding: 6rem 3rem;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  border-bottom: 1px solid var(--border);
  align-items: start;
}
 
.contact-heading {
  font-family: var(--font-serif);
  font-size: clamp(2rem, 4vw, 3.5rem);
  font-weight: 700;
  line-height: 1.1;
  color: var(--text);
}
 
.contact-heading em {
  font-style: italic;
  font-weight: 400;
}
 
.contact-info {
  display: flex;
  flex-direction: column;
  gap: 2rem;
  padding-top: 0.5rem;
}
 
.contact-row {
  padding: 1.5rem 0;
  border-bottom: 1px solid var(--border);
}
 
.contact-row:first-child { padding-top: 0; border-top: 1px solid var(--border); }
 
.contact-row-label {
  font-size: 0.7rem;
  font-weight: 400;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--muted);
  margin-bottom: 0.4rem;
}
 
.contact-row-value {
  font-size: 0.88rem;
  color: var(--text);
  font-weight: 400;
}
 
.contact-row-value a {
  color: var(--text);
  text-decoration: none;
  transition: color 0.2s;
}
 
.contact-row-value a:hover {
  color: var(--green);
}
 
.contact-cta {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  background: var(--text);
  color: var(--white);
  padding: 1rem 2rem;
  text-decoration: none;
  font-size: 0.8rem;
  font-weight: 500;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  transition: background 0.2s;
  margin-top: 2rem;
}
 
.contact-cta:hover { background: var(--green); }
 
/* ── FOOTER ── */
footer {
  padding: 2rem 3rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.75rem;
  color: var(--muted);
  font-weight: 300;
  letter-spacing: 0.03em;
}
 
.footer-links {
  display: flex;
  gap: 2rem;
}
 
.footer-links a {
  color: var(--muted);
  text-decoration: none;
  transition: color 0.2s;
}
 
.footer-links a:hover { color: var(--text); }
 
/* ── RESPONSIVE ── */
@media (max-width: 860px) {
  nav { padding: 0 1.5rem; }
  .nav-links { gap: 1.5rem; }
  .hero { padding: 80px 1.5rem 3rem; }
  .hero-headline { font-size: 2.8rem; }
  .hero-bottom { flex-direction: column; align-items: flex-start; }
  .hero-stats { gap: 2rem; }
  .stat { text-align: left; }
  .intro-strip { flex-direction: column; gap: 1rem; padding: 3rem 1.5rem; }
  .projects-header { padding: 2rem 1.5rem 1.5rem; }
  .projects-grid { grid-template-columns: 1fr; }
  .project-item:nth-child(odd) { border-right: none; }
  .about-section { grid-template-columns: 1fr; }
  .about-left { border-right: none; border-bottom: 1px solid var(--border); padding: 3rem 1.5rem; }
  .about-right { padding: 3rem 1.5rem; }
  .experience-section { grid-template-columns: 1fr; }
  .exp-left { border-right: none; border-bottom: 1px solid var(--border); padding: 3rem 1.5rem; }
  .exp-right { padding: 3rem 1.5rem; }
  .contact-section { grid-template-columns: 1fr; gap: 2rem; padding: 3rem 1.5rem; }
  footer { flex-direction: column; gap: 1rem; padding: 2rem 1.5rem; text-align: center; }
}
</style>
</head>
<body>
 
<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">Kerstin Caddick</a>
  <ul class="nav-links">
    <li><a href="#om">Om mig</a></li>
    <li><a href="#projekt">Projekt</a></li>
    <li><a href="#erfarenhet">Erfarenhet</a></li>
    <li><a href="#kontakt">Kontakt</a></li>
  </ul>
</nav>
 
<!-- HERO -->
<section class="hero">
  <p class="hero-eyebrow">Projektledare Hållbarhet &nbsp;·&nbsp; Alingsås</p>
  <h1 class="hero-headline">Hållbarhet som<br><em>driver affärer</em></h1>
  <div class="hero-bottom">
    <p class="hero-intro">Affärsdriven projektledare med specialisering inom hållbar fastighetsutveckling, cirkulär ekonomi och strategisk miljösamordning. Civilekonom och certifierad YH med internationell bakgrund.</p>
    <div class="hero-stats">
      <div class="stat">
        <span class="stat-num">50%</span>
        <span class="stat-label">Lägre CO₂</span>
      </div>
      <div class="stat">
        <span class="stat-num">50%</span>
        <span class="stat-label">Kostnadsbesparing</span>
      </div>
      <div class="stat">
        <span class="stat-num">25+</span>
        <span class="stat-label">Projekt</span>
      </div>
    </div>
  </div>
</section>
 
<!-- INTRO STRIP -->
<div class="intro-strip">
  <span class="intro-strip-label">Profil</span>
  <p class="intro-strip-text">Jag tror på kraften i att kombinera ekonomisk lönsamhet med genuint miljöansvar. Min unika mix av civilekonomi, internationell erfarenhet och operativ projektledning skapar mätbara resultat – inte bara vackra ord om hållbarhet.</p>
</div>
 
<!-- PROJECTS -->
<div class="projects-header" id="projekt">
  <span class="projects-header-label">Projekt</span>
  <span class="projects-header-count">06 arbeten</span>
</div>
 
<div class="projects-grid">
 
  <a class="project-item" href="Hallbarhetsplan_Bananen_Alingashem.pdf" target="_blank">
    <div class="project-img img-sage">
      <div class="project-img-placeholder">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>
      </div>
    </div>
    <div class="project-meta">
      <p class="project-client">Alingsåshem</p>
      <h3 class="project-title">Hållbarhetsplan – Bananen</h3>
      <p class="project-desc">Komplett hållbarhetsplan för ett bostadshus från 1966 med 127 lägenheter. Åtgärdsplan för energi, vatten, biologisk mångfald och social hållbarhet fram till nettonoll 2050.</p>
    </div>
    <span class="project-arrow">↗</span>
  </a>
 
  <a class="project-item" href="Tidslinje_Hallbarhetsplan.pdf" target="_blank">
    <div class="project-img img-stone">
      <div class="project-img-placeholder">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1"><line x1="8" y1="6" x2="21" y2="6"/><line x1="8" y1="12" x2="21" y2="12"/><line x1="8" y1="18" x2="21" y2="18"/><line x1="3" y1="6" x2="3.01" y2="6"/><line x1="3" y1="12" x2="3.01" y2="12"/><line x1="3" y1="18" x2="3.01" y2="18"/></svg>
      </div>
    </div>
    <div class="project-meta">
      <p class="project-client">Examensarbete</p>
      <h3 class="project-title">Hållbarhetstidslinje 2026–2050</h3>
      <p class="project-desc">Visuell strategi med konkreta åtgärder fördelade längs milstolpar – från LED-konvertering och solpaneler 2026 till nettonoll CO₂ år 2050.</p>
    </div>
    <span class="project-arrow">↗</span>
  </a>
 
  <div class="project-item">
    <div class="project-img img-moss">
      <div class="project-img-placeholder">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1"><circle cx="12" cy="12" r="10"/><path d="M12 8v4l3 3"/></svg>
      </div>
    </div>
    <div class="project-meta">
      <p class="project-client">APM Project · Alecta</p>
      <h3 class="project-title">Vi på Hörnet – återbruksprojekt</h3>
      <p class="project-desc">Projektledning och inredning genom cirkulärt återbruk. Resulterade i 50% lägre kostnad och halverade CO₂-utsläpp jämfört med nyproduktion.</p>
    </div>
    <span class="project-arrow">↗</span>
  </div>
 
  <div class="project-item">
    <div class="project-img img-clay">
      <div class="project-img-placeholder">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1"><path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/><path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/></svg>
      </div>
    </div>
    <div class="project-meta">
      <p class="project-client">Examensarbete · Lidköpings Kommun</p>
      <h3 class="project-title">Återbruk av möbler i skolmiljö</h3>
      <p class="project-desc">Analys av cirkulär möbelanvändning med fokus på logistik, livscykelanalys och ekonomisk lönsamhet vid återbruk framför nyinköp i kommunal miljö.</p>
    </div>
    <span class="project-arrow">↗</span>
  </div>
 
  <div class="project-item">
    <div class="project-img img-linen">
      <div class="project-img-placeholder">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>
      </div>
    </div>
    <div class="project-meta">
      <p class="project-client">LIA-praktik · Alingsås Kommun</p>
      <h3 class="project-title">Förstudie belysning – Nolhaga slott</h3>
      <p class="project-desc">Analys och förstudie för belysningslösningar med hänsyn till kulturmiljö, energieffektivitet och visuell estetik för ett av Alingsås landmärken.</p>
    </div>
    <span class="project-arrow">↗</span>
  </div>
 
  <div class="project-item">
    <div class="project-img img-bark">
      <div class="project-img-placeholder">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/></svg>
      </div>
    </div>
    <div class="project-meta">
      <p class="project-client">Globen Montessori</p>
      <h3 class="project-title">Färgsättning av pedagogiska lokaler</h3>
      <p class="project-desc">Gestaltning och färgsättning av högstadielokaler med fokus på en miljö som stödjer lärande, trivsel och hållbar materialfilosofi.</p>
    </div>
    <span class="project-arrow">↗</span>
  </div>
 
</div>
 
<!-- ABOUT -->
<section class="about-section" id="om">
  <div class="about-left">
    <p class="section-eyebrow">Om mig</p>
    <h2 class="about-heading">Affärsnytta och<br>miljöansvar<br><em>i ett</em></h2>
    <p class="about-text">Jag är en strukturerad projektledare med specialistkompetens inom hållbarhet, miljöstrategi och cirkulär ekonomi för inrednings- och fastighetsbranschen. Med internationell bakgrund från Australien och erfarenhet av strategisk miljösamordning till operativ projektledning trivs jag i gränslandet mellan affärsnytta, kvalitet och miljöansvar.</p>
    <p class="about-text">Mitt lösningsorienterade arbetssätt gör att jag smidigt skapar förtroende hos leverantörer, entreprenörer och kunder för att driva komplexa uppdrag tryggt från tidig förstudie fram till slutleverans.</p>
    <div class="skills-list">
      <span class="skill-tag">Cirkulär ekonomi</span>
      <span class="skill-tag">Hållbarhetsstrategi</span>
      <span class="skill-tag">Projektledning</span>
      <span class="skill-tag">LCA-beräkningar</span>
      <span class="skill-tag">Upphandling</span>
      <span class="skill-tag">Palats &amp; Sajkla</span>
      <span class="skill-tag">Fastighetsutveckling</span>
      <span class="skill-tag">KMA</span>
      <span class="skill-tag">Marknadsföring</span>
    </div>
  </div>
  <div class="about-right">
    <p class="section-eyebrow">Styrkor</p>
    <div class="highlights-list">
      <div class="highlight-row">
        <p class="highlight-title">Mätbara hållbarhetsresultat</p>
        <p class="highlight-text">Bevisad förmåga att kombinera ekonomisk lönsamhet med genuint miljöansvar – 50% kostnadsbesparing och halverade CO₂-utsläpp i genomförda återbruksuppdrag.</p>
      </div>
      <div class="highlight-row">
        <p class="highlight-title">Internationell erfarenhet</p>
        <p class="highlight-text">Bott och arbetat flera år i Adelaide, Australien, som Marketing &amp; Admin Manager på Water Industry Alliance med 250 anslutna företag och en årlig gala med 350 gäster.</p>
      </div>
      <div class="highlight-row">
        <p class="highlight-title">Tvärvetenskaplig kompetens</p>
        <p class="highlight-text">Civilekonom med inriktning marknadsföring, YH-utbildad projektledare samt specialist i ekonomi och lönsamhet i hållbara fastigheter.</p>
      </div>
      <div class="highlight-row">
        <p class="highlight-title">Systemtänkande i praktiken</p>
        <p class="highlight-text">Avancerad vana av cirkulära inventeringsverktyg, LCA-beräkningar och att integrera hållbarhet i hela projektcykeln – från förstudie till kvalitetssäkrad slutleverans.</p>
      </div>
      <div class="highlight-row">
        <p class="highlight-title">Prestigelöst ledarskap</p>
        <p class="highlight-text">Uppskattas för förmågan att skapa trygghet i föränderliga projekt, förutse risker och fungera som den sammanhållande länken i en projektorganisation.</p>
      </div>
    </div>
  </div>
</section>
 
<!-- EXPERIENCE & EDUCATION -->
<section class="experience-section" id="erfarenhet">
  <div class="exp-left">
    <p class="section-eyebrow">Arbetslivserfarenhet</p>
    <h2 class="exp-heading">Karriär</h2>
    <div class="timeline">
      <div class="timeline-item">
        <span class="timeline-year">2024–2025</span>
        <div class="timeline-content">
          <p class="timeline-role">Projektledare med hållbarhetsfokus</p>
          <p class="timeline-org">APM Project · Göteborg</p>
          <p class="timeline-desc">Drev 25–35 parallella inrednings- och anpassningsprojekt från förstudie till slutleverans. Uppnådde 50% kostnadsbesparing och halverade CO₂-utsläpp i återbruksuppdrag.</p>
        </div>
      </div>
      <div class="timeline-item">
        <span class="timeline-year">2011–2012</span>
        <div class="timeline-content">
          <p class="timeline-role">Inredningsdesigner och projektansvarig</p>
          <p class="timeline-org">Colorama · Alingsås</p>
          <p class="timeline-desc">Kundnära inredningsrådgivning och projektledning med fokus på estetik, hållbara materialval och helhetslösningar.</p>
        </div>
      </div>
      <div class="timeline-item">
        <span class="timeline-year">2004–2005</span>
        <div class="timeline-content">
          <p class="timeline-role">Marketing &amp; Admin Manager</p>
          <p class="timeline-org">Water Industry Alliance · Adelaide, AU</p>
          <p class="timeline-desc">Verksamhetsansvarig för marknadsföring och kommunikation i branschorganisation med 250 anslutna företag. Projektledde WIA Awards med 350 gäster.</p>
        </div>
      </div>
    </div>
  </div>
  <div class="exp-right">
    <p class="section-eyebrow">Utbildning</p>
    <h2 class="exp-heading">Akademisk bakgrund</h2>
    <div class="edu-list">
      <div class="edu-item">
        <span class="edu-year">2026</span>
        <div>
          <p class="edu-title">Ekonomi och lönsamhet i hållbara fastigheter</p>
          <p class="edu-org">Folkuniversitetet / Stockholms Universitet</p>
        </div>
      </div>
      <div class="edu-item">
        <span class="edu-year">2023–2025</span>
        <div>
          <p class="edu-title">Projektledare inom möbel- och inredningsbranschen (YH)</p>
          <p class="edu-org">Tibro Hantverksakademi &amp; Folkuniversitetet</p>
        </div>
      </div>
      <div class="edu-item">
        <span class="edu-year">LIA</span>
        <div>
          <p class="edu-title">Nolhaga slott &amp; Arbetsplatsmiljö Göteborg</p>
          <p class="edu-org">Praktikperioder via YH-utbildningen</p>
        </div>
      </div>
      <div class="edu-item">
        <span class="edu-year">2012–2014</span>
        <div>
          <p class="edu-title">Arkitektskolen for indretningsdesign</p>
          <p class="edu-org">Köpenhamn</p>
        </div>
      </div>
      <div class="edu-item">
        <span class="edu-year">Tidig</span>
        <div>
          <p class="edu-title">Byggnadsteknik för fastighetsmäklare &amp; ekonomer</p>
          <p class="edu-org">Högskolan Gävle</p>
        </div>
      </div>
    </div>
  </div>
</section>
 
<!-- CONTACT -->
<section class="contact-section" id="kontakt">
  <div>
    <h2 class="contact-heading">Låt oss skapa<br><em>verklig förändring</em><br>tillsammans</h2>
    <a href="mailto:kerstin.caddick1@gmail.com" class="contact-cta">Kontakta mig ↗</a>
  </div>
  <div class="contact-info">
    <div class="contact-row">
      <p class="contact-row-label">E-post</p>
      <p class="contact-row-value"><a href="mailto:kerstin.caddick1@gmail.com">kerstin.caddick1@gmail.com</a></p>
    </div>
    <div class="contact-row">
      <p class="contact-row-label">Telefon</p>
      <p class="contact-row-value"><a href="tel:+46720167699">+46 (0)72 01 67 699</a></p>
    </div>
    <div class="contact-row">
      <p class="contact-row-label">LinkedIn</p>
      <p class="contact-row-value"><a href="https://www.linkedin.com/in/kerstin-caddick" target="_blank">linkedin.com/in/kerstin-caddick</a></p>
    </div>
    <div class="contact-row">
      <p class="contact-row-label">CV</p>
      <p class="contact-row-value"><a href="Kerstin_Caddick_CV_ATS.docx">Ladda ner CV (.docx)</a></p>
    </div>
    <div class="contact-row">
      <p class="contact-row-label">Ort</p>
      <p class="contact-row-value">Alingsås, Västra Götaland</p>
    </div>
  </div>
</section>
 
<!-- FOOTER -->
<footer>
  <span>© 2026 Kerstin Caddick</span>
  <div class="footer-links">
    <a href="mailto:kerstin.caddick1@gmail.com">E-post</a>
    <a href="https://www.linkedin.com/in/kerstin-caddick" target="_blank">LinkedIn</a>
    <a href="Kerstin_Caddick_CV_ATS.docx">CV</a>
  </div>
</footer>
 
</body>
</html>
