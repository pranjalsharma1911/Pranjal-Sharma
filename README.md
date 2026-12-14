# Pranjal-Sharma<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pranjal Sharma | Hospitality • PR & Marketing • Retail</title>
<style>
  :root {
    --bg: #0f0e0d;
    --surface: #1a1816;
    --card: #23201d;
    --gold: #d4af37;
    --gold-soft: #e6c665;
    --text: #f4f1ea;
    --muted: #a39e93;
    --border: #332e28;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.6;
    -webkit-font-smoothing: antialiased;
  }
  a { color: inherit; text-decoration: none; }

  /* NAV */
  nav {
    position: sticky; top: 0; z-index: 100;
    background: rgba(15, 14, 13, 0.9);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
    padding: 14px 20px;
    display: flex; justify-content: space-between; align-items: center;
  }
  .logo {
    font-weight: 700; letter-spacing: 2px; font-size: 14px; color: var(--gold);
    text-transform: uppercase;
  }
  .nav-links { display: flex; gap: 18px; font-size: 13px; color: var(--muted); }
  .nav-links a:hover { color: var(--gold); }

  /* HERO */
  .hero {
    max-width: 960px; margin: 0 auto; padding: 64px 20px 48px;
    display: grid; grid-template-columns: 1.3fr 0.9fr; gap: 40px; align-items: center;
  }
  .eyebrow {
    font-size: 12px; letter-spacing: 2.5px; text-transform: uppercase;
    color: var(--gold); margin-bottom: 12px; font-weight: 600;
  }
  h1 {
    font-size: clamp(34px, 6vw, 52px); line-height: 1.08; font-weight: 800;
    margin-bottom: 16px; letter-spacing: -1px;
  }
  h1 span { color: var(--gold); }
  .tagline {
    font-size: 16px; color: var(--muted); margin-bottom: 24px; max-width: 480px;
  }
  .hero-badges {
    display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 26px;
  }
  .badge {
    font-size: 11px; padding: 6px 12px; border-radius: 999px;
    border: 1px solid var(--border); background: var(--surface);
    color: var(--gold-soft); letter-spacing: 0.5px;
  }
  .cta-row { display: flex; flex-wrap: wrap; gap: 12px; }
  .btn {
    padding: 12px 22px; border-radius: 8px; font-weight: 600; font-size: 14px;
    transition: 0.2s; display: inline-block;
  }
  .btn-primary { background: var(--gold); color: #111; }
  .btn-primary:hover { background: var(--gold-soft); transform: translateY(-2px); }
  .btn-outline { border: 1px solid var(--border); color: var(--text); background: var(--surface); }
  .btn-outline:hover { border-color: var(--gold); color: var(--gold); }

  .avatar-wrap {
    display: flex; justify-content: center; align-items: center;
  }
  .avatar {
    width: 240px; height: 240px; border-radius: 50%;
    border: 4px solid var(--gold);
    background: linear-gradient(135deg, #3a332a, #1f1b17);
    display: flex; align-items: center; justify-content: center;
    overflow: hidden; position: relative;
    box-shadow: 0 0 0 8px rgba(212,175,55,0.08);
  }
  .avatar img { width: 100%; height: 100%; object-fit: cover; }
  .avatar-placeholder {
    text-align: center; padding: 20px; font-size: 12px; color: var(--muted);
  }
  .avatar-placeholder strong {
    display: block; font-size: 36px; color: var(--gold); margin-bottom: 6px;
    font-family: Georgia, serif;
  }

  /* STATS BAR */
  .stats-bar {
    max-width: 960px; margin: 0 auto 20px; padding: 0 20px;
    display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px;
  }
  .stat-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 12px; padding: 16px 14px; text-align: center;
  }
  .stat-num { font-size: 22px; font-weight: 800; color: var(--gold); }
  .stat-label { font-size: 11px; color: var(--muted); text-transform: uppercase; letter-spacing: 1px; margin-top: 4px; }

  /* SECTIONS */
  section {
    max-width: 960px; margin: 0 auto; padding: 52px 20px;
  }
  .section-title {
    font-size: 13px; letter-spacing: 3px; text-transform: uppercase;
    color: var(--gold); margin-bottom: 8px; font-weight: 700;
  }
  .section-heading {
    font-size: 28px; font-weight: 800; margin-bottom: 28px; letter-spacing: -0.5px;
  }

  /* ABOUT */
  .about-box {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 16px; padding: 28px; font-size: 15.5px; color: #d8d3c8;
  }
  .about-box p + p { margin-top: 14px; }

  /* TIMELINE / EXPERIENCE */
  .timeline { display: flex; flex-direction: column; gap: 18px; }
  .exp-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 16px; padding: 24px; position: relative;
    transition: border-color 0.2s;
  }
  .exp-card:hover { border-color: var(--gold); }
  .exp-top {
    display: flex; justify-content: space-between; flex-wrap: wrap; gap: 8px;
    margin-bottom: 4px;
  }
  .exp-role { font-size: 18px; font-weight: 700; color: var(--text); }
  .exp-date {
    font-size: 12px; color: var(--gold-soft); background: rgba(212,175,55,0.1);
    padding: 4px 10px; border-radius: 999px; white-space: nowrap; font-weight: 600;
  }
  .exp-company { font-size: 13.5px; color: var(--muted); margin-bottom: 14px; font-weight: 500; }
  .exp-list { list-style: none; display: flex; flex-direction: column; gap: 8px; }
  .exp-list li {
    font-size: 14px; color: #d5cfc3; padding-left: 18px; position: relative;
  }
  .exp-list li::before {
    content: "▸"; position: absolute; left: 0; color: var(--gold);
  }
  .metric {
    color: var(--gold-soft); font-weight: 700;
  }

  /* SKILLS GRID */
  .skills-grid {
    display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 12px;
  }
  .skill-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 12px; padding: 16px;
  }
  .skill-title { font-weight: 700; font-size: 14px; margin-bottom: 4px; color: var(--gold-soft); }
  .skill-desc { font-size: 12.5px; color: var(--muted); }

  /* EDUCATION */
  .edu-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 16px; padding: 22px; margin-bottom: 12px;
    display: flex; justify-content: space-between; flex-wrap: wrap; gap: 10px;
  }
  .edu-left h4 { font-size: 16px; font-weight: 700; }
  .edu-left p { font-size: 13.5px; color: var(--muted); margin-top: 2px; }
  .edu-right { font-size: 13px; color: var(--gold-soft); font-weight: 600; }

  /* LEADERSHIP & EXTRAS */
  .two-col {
    display: grid; grid-template-columns: 1fr 1fr; gap: 18px;
  }
  .info-box {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 16px; padding: 22px;
  }
  .info-box h4 {
    font-size: 14px; text-transform: uppercase; letter-spacing: 1.5px;
    color: var(--gold); margin-bottom: 14px;
  }
  .info-box ul { list-style: none; display: flex; flex-direction: column; gap: 8px; }
  .info-box li { font-size: 13.5px; color: #d5cfc3; padding-left: 16px; position: relative; }
  .info-box li::before { content: "•"; position: absolute; left: 0; color: var(--gold); }

  /* CONTACT */
  .contact-box {
    background: linear-gradient(135deg, #252019, #171411);
    border: 1px solid var(--gold); border-radius: 20px;
    padding: 36px 24px; text-align: center;
  }
  .contact-box h3 { font-size: 24px; margin-bottom: 10px; }
  .contact-box p { color: var(--muted); font-size: 14px; margin-bottom: 22px; }
  .contact-links {
    display: flex; justify-content: center; flex-wrap: wrap; gap: 12px;
  }
  .contact-pill {
    padding: 10px 18px; border-radius: 999px; background: var(--surface);
    border: 1px solid var(--border); font-size: 13px; color: var(--text);
    transition: 0.2s;
  }
  .contact-pill:hover { border-color: var(--gold); color: var(--gold); }

  footer {
    text-align: center; padding: 28px 20px; font-size: 12px;
    color: var(--muted); border-top: 1px solid var(--border);
    margin-top: 20px;
  }

  /* RESPONSIVE */
  @media (max-width: 760px) {
    .hero { grid-template-columns: 1fr; text-align: center; padding-top: 40px; }
    .hero .tagline { margin: 0 auto 24px; }
    .hero-badges, .cta-row { justify-content: center; }
    .avatar-wrap { order: -1; }
    .avatar { width: 190px; height: 190px; }
    .stats-bar { grid-template-columns: repeat(2, 1fr); }
    .two-col { grid-template-columns: 1fr; }
    .nav-links { gap: 10px; font-size: 11px; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="logo">Pranjal Sharma</div>
  <div class="nav-links">
    <a href="#about">About</a>
    <a href="#experience">Experience</a>
    <a href="#skills">Skills</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<!-- HERO -->
<header class="hero">
  <div>
    <div class="eyebrow">Hospitality • PR & Marketing • Retail • Community</div>
    <h1>Pranjal <span>Sharma</span></h1>
    <p class="tagline">
      Early-career professional driving brand growth, luxury guest experiences, and high-impact marketing campaigns across hospitality and retail.
    </p>
    <div class="hero-badges">
      <span class="badge">B.Sc. H&amp;HA — IHM Mumbai</span>
      <span class="badge">Marketing Head — Youngistaan</span>
      <span class="badge">Ex-JW Marriott Juhu</span>
      <span class="badge">Rotaract Leader</span>
    </div>
    <div class="cta-row">
      <a href="#contact" class="btn btn-primary">Get in Touch</a>
      <a href="#experience" class="btn btn-outline">View Experience</a>
    </div>
  </div>

  <div class="avatar-wrap">
    <div class="avatar">
      <!-- EDIT: Replace placeholder by uploading your photo as profile.jpg and changing the src below -->
      <!-- <img src="profile.jpg" alt="Pranjal Sharma"> -->
      <div class="avatar-placeholder">
        <strong>PS</strong>
        <!-- Upload your photo to your GitHub repo as profile.jpg, then uncomment the img tag above and delete this placeholder div -->
      </div>
    </div>
  </div>
</header>

<!-- STATS BAR -->
<div class="stats-bar">
  <div class="stat-card">
    <div class="stat-num">25K+</div>
    <div class="stat-label">Campaign Reach</div>
  </div>
  <div class="stat-card">
    <div class="stat-num">40+</div>
    <div class="stat-label">Events Managed</div>
  </div>
  <div class="stat-card">
    <div class="stat-num">4</div>
    <div class="stat-label">Hotel Depts Trained</div>
  </div>
  <div class="stat-card">
    <div class="stat-num">6+</div>
    <div class="stat-label">Leadership Roles</div>
  </div>
</div>

<!-- ABOUT -->
<section id="about">
  <div class="section-title">About Me</div>
  <h2 class="section-heading">Where Hospitality Meets Brand Strategy</h2>
  <div class="about-box">
    <p>
      I am an early-career professional pursuing a B.Sc. in Hospitality &amp; Hotel Administration at the <strong>Institute of Hotel Management (IHM), Mumbai</strong>, with hands-on experience spanning luxury hospitality, retail operations, and brand marketing.
    </p>
    <p>
      From delivering VIP guest experiences at <strong>JW Marriott Mumbai, Juhu</strong> during high-profile celebrations to leading district-wide marketing as <strong>Marketing Head at Youngistaan</strong> and managing store operations at <strong>Aditya Birla Fashion &amp; Retail Limited</strong>, I bring a blend of operational precision and creative storytelling.
    </p>
    <p>
      My approach is results-focused: combining customer relationship management, visual merchandising, and data-backed promotional campaigns to build stronger brand visibility and audience engagement.
    </p>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience">
  <div class="section-title">Career Journey</div>
  <h2 class="section-heading">Work Experience</h2>

  <div class="timeline">

    <!-- ABFRL -->
    <div class="exp-card">
      <div class="exp-top">
        <div class="exp-role">Trainee Assistant Store Manager</div>
        <div class="exp-date">Aug 2026 – Nov 2026</div>
      </div>
      <div class="exp-company">Aditya Birla Fashion &amp; Retail Limited (ABFRL)</div>
      <ul class="exp-list">
        <li>Assisted in end-to-end retail store management within a leading lifestyle and apparel retail environment, supporting daily operations and team coordination.</li>
        <li>Contributed to visual merchandising layouts that improved product visibility and drove <span class="metric">15%+ higher footfall conversions</span> during peak weekend cycles.</li>
        <li>Supported inventory audits, stock replenishment, and customer service standards across high-volume store hours.</li>
      </ul>
    </div>

    <!-- YOUNGISTAAN -->
    <div class="exp-card">
      <div class="exp-top">
        <div class="exp-role">Marketing Head</div>
        <div class="exp-date">May 2025 – Aug 2026</div>
      </div>
      <div class="exp-company">Youngistaan</div>
      <ul class="exp-list">
        <li>Spearheaded end-to-end marketing strategy, brand positioning, and campaign execution for a youth-focused community platform over a <span class="metric">15-month tenure</span>.</li>
        <li>Grew digital engagement by <span class="metric">45%</span> and expanded campaign reach to <span class="metric">25,000+ audience members</span> across social channels and on-ground events.</li>
        <li>Built strategic brand partnerships and sponsorships, securing collaborations that boosted event visibility and community participation by <span class="metric">30%</span>.</li>
        <li>Led creative content calendars, PR outreach, and promotional activations, maintaining consistent brand voice across all touchpoints.</li>
      </ul>
    </div>

    <!-- JW MARRIOTT -->
    <div class="exp-card">
      <div class="exp-top">
        <div class="exp-role">Industrial Exposure Trainee</div>
        <div class="exp-date">Nov 2024 – May 2025</div>
      </div>
      <div class="exp-company">JW Marriott Mumbai, Juhu</div>
      <ul class="exp-list">
        <li>Completed rotational training across <span class="metric">all 4 core hotel management verticals</span> — Food &amp; Beverage, Front Office, Housekeeping, and Kitchen Operations — gaining full-spectrum luxury hospitality exposure.</li>
        <li>Delivered guest-centric service during the <strong>Ambani pre-wedding and wedding events</strong> held in Jamnagar and Mumbai, serving VVIP guests and managing high-pressure ODCs (Outdoor Catering Events).</li>
        <li>Developed strong time management, communication, and real-time problem-solving skills while maintaining professional grooming and luxury service standards.</li>
      </ul>
    </div>

    <!-- TRILOK EVENTS -->
    <div class="exp-card">
      <div class="exp-top">
        <div class="exp-role">Social Media Marketing Intern</div>
        <div class="exp-date">Oct 2023 – Sep 2024</div>
      </div>
      <div class="exp-company">Trilok Events Management</div>
      <ul class="exp-list">
        <li>Managed social media content creation, scheduling, and community engagement for live events and brand activations across a <span class="metric">12-month tenure</span>.</li>
        <li>Created engaging visual stories and reels that increased average post engagement by <span class="metric">35%</span> and improved event inquiry conversions.</li>
        <li>Coordinated with event teams to capture real-time coverage, driving pre-event buzz and post-event recall.</li>
      </ul>
    </div>

    <!-- ROTARACT PR & MARKETING -->
    <div class="exp-card">
      <div class="exp-top">
        <div class="exp-role">PR &amp; Marketing Associate</div>
        <div class="exp-date">2026 – 2027</div>
      </div>
      <div class="exp-company">Rotaract Mumbai</div>
      <ul class="exp-list">
        <li>Contributing to district-wide marketing strategies, brand positioning, and cross-club promotional campaigns.</li>
        <li>Building brand partnerships, collaborations, and sponsorship opportunities across Mumbai's Rotaract network.</li>
        <li>Coordinating PR initiatives and maintaining consistent brand communication across <span class="metric">20+ club chapters</span>.</li>
      </ul>
    </div>

  </div>
</section>

<!-- SKILLS -->
<section id="skills">
  <div class="section-title">Core Competencies</div>
  <h2 class="section-heading">Strengths &amp; Expertise</h2>
  <div class="skills-grid">
    <div class="skill-card">
      <div class="skill-title">Customer Relationship Management</div>
      <div class="skill-desc">Building loyalty and retention through personalized engagement and service recovery.</div>
    </div>
    <div class="skill-card">
      <div class="skill-title">Retail Marketing</div>
      <div class="skill-desc">Driving in-store visibility, promotions, and shopper conversion strategies.</div>
    </div>
    <div class="skill-card">
      <div class="skill-title">Visual Merchandising</div>
      <div class="skill-desc">Designing layouts that elevate brand appeal and influence buying behavior.</div>
    </div>
    <div class="skill-card">
      <div class="skill-title">Brand Marketing &amp; Promotion</div>
      <div class="skill-desc">End-to-end campaign planning, PR outreach, and brand storytelling.</div>
    </div>
    <div class="skill-card">
      <div class="skill-title">Sales Strategies</div>
      <div class="skill-desc">Data-informed promotions and partnerships that boost revenue and footfall.</div>
    </div>
    <div class="skill-card">
      <div class="skill-title">Project Management</div>
      <div class="skill-desc">Coordinating multi-stakeholder events and campaigns from concept to execution.</div>
    </div>
    <div class="skill-card">
      <div class="skill-title">Problem-Solving</div>
      <div class="skill-desc">Agile decision-making in high-pressure hospitality and retail environments.</div>
    </div>
  </div>
</section>

<!-- EDUCATION -->
<section id="education">
  <div class="section-title">Academic Background</div>
  <h2 class="section-heading">Education</h2>

  <div class="edu-card">
    <div class="edu-left">
      <h4>B.Sc. in Hospitality &amp; Hotel Administration</h4>
      <p>Institute of Hotel Management (IHM), Mumbai</p>
    </div>
    <div class="edu-right">2023 – 2026</div>
  </div>

  <div class="edu-card">
    <div class="edu-left">
      <h4>Higher Secondary</h4>
      <p>Somerville School, Greater Noida — 87.6%</p>
    </div>
    <div class="edu-right">2023</div>
  </div>

  <div class="edu-card">
    <div class="edu-left">
      <h4>Secondary</h4>
      <p>Somerville School, Greater Noida — 92.4%</p>
    </div>
    <div class="edu-right">2021</div>
  </div>
</section>

<!-- LEADERSHIP & EXTRAS -->
<section>
  <div class="section-title">Beyond Work</div>
  <h2 class="section-heading">Leadership &amp; Community</h2>

  <div class="two-col">
    <div class="info-box">
      <h4>Rotaract Leadership</h4>
      <ul>
        <li>Chairwoman, International Service — Rotaract Club of Mumbai Juhu Youth (2026–27)</li>
        <li>PR &amp; Marketing Associate — Rotaract Mumbai (2026–27)</li>
        <li>Charter Secretary &amp; Club Advisor — Rotaract Club of IHM (2025–26)</li>
        <li>Club Advisor (RCIHM) &amp; International Service Director (RCMJY)</li>
        <li>Participated in RYLA Udaipur 2026 &amp; Partners in Service initiatives</li>
      </ul>
    </div>

    <div class="info-box">
      <h4>Hobbies &amp; Interests</h4>
      <ul>
        <li>Dance, Music &amp; Cultural Activities</li>
        <li>Travel &amp; Cultural Exploration</li>
        <li>Photography &amp; Visual Storytelling</li>
        <li>Exploring Trends &amp; Creativity</li>
        <li>Sports — Swimming, Tennis, Basketball, Badminton</li>
      </ul>
    </div>

    <div class="info-box">
      <h4>Languages</h4>
      <ul>
        <li>English — Fluent Professional</li>
        <li>Hindi — Native</li>
      </ul>
    </div>

    <div class="info-box">
      <h4>Extra-Curricular</h4>
      <ul>
        <li>School &amp; college cultural program
