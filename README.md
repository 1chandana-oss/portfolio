<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Your Name — ML Engineer & Data Scientist</title>
<meta name="description" content="Portfolio of Your Name — Machine Learning Engineer, Data Scientist, Data Analyst">

<!-- Fonts -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">

<link rel="stylesheet" href="css/style.css">
</head>
<body>

<div class="grain"></div>

<header>
  <nav class="wrap">
    <div class="logo">your_name<span>.py</span></div>
    <div class="navlinks">
      <a href="#about">about</a>
      <a href="#projects">projects</a>
      <a href="#experience">experience</a>
      <a href="#contact">contact</a>
    </div>
  </nav>
</header>

<main>

  <!-- ============ HERO ============ -->
  <section class="hero wrap">
    <div class="eyebrow">Open to work — ML / Data roles</div>
    <h1>Hi, I'm <span class="accent">Your Name.</span><br>I build models that ship, not just notebooks that run.</h1>
    <p class="hero-sub">
      Machine Learning Engineer & Data Scientist focused on [your specialty — e.g. NLP, recommender systems, forecasting].
      I turn messy data into production systems that make measurable impact.
    </p>
    <div class="hero-cta">
      <a href="#projects" class="btn btn-primary">View projects →</a>
      <a href="/resume.pdf" class="btn btn-ghost">Download résumé</a>
    </div>

    <div class="stats">
      <div class="stat"><b>X+</b><span>years experience</span></div>
      <div class="stat"><b>X</b><span>models in production</span></div>
      <div class="stat"><b>X%</b><span>best metric improvement</span></div>
    </div>
  </section>

  <!-- ============ ABOUT ============ -->
  <section id="about" class="wrap">
    <div class="section-head">
      <div class="section-tag">01 · About</div>
      <div class="section-title">Background & toolkit</div>
    </div>
    <div class="about-grid">
      <div class="about-text">
        <p>[Opening line — who you are and what you focus on in one strong sentence.]</p>
        <p>[2-3 sentences: your background, what problems you like solving, and what kind of impact you've had — use real numbers where you can.]</p>
        <p>[Optional: something personal/human — how you got into ML/data, or what you do outside of it.]</p>
      </div>
      <div class="skill-block">
        <h3>Languages & Core</h3>
        <div class="tag-row">
          <span class="tag">Python</span><span class="tag">SQL</span><span class="tag">R</span>
        </div>
        <h3>ML / DS</h3>
        <div class="tag-row">
          <span class="tag">PyTorch</span><span class="tag">scikit-learn</span><span class="tag">XGBoost</span><span class="tag">Pandas</span>
        </div>
        <h3>Tools & Infra</h3>
        <div class="tag-row">
          <span class="tag">Tableau</span><span class="tag">Docker</span><span class="tag">AWS</span><span class="tag">Airflow</span>
        </div>
      </div>
    </div>
  </section>

  <!-- ============ PROJECTS ============ -->
  <section id="projects" class="wrap">
    <div class="section-head">
      <div class="section-tag">02 · Projects</div>
      <div class="section-title">Selected work</div>
    </div>

    <div class="projects">
      <!-- PROJECT CARD — duplicate this block for each project -->
      <div class="card">
        <div class="card-head">
          <h3>Project Title</h3>
          <span class="card-status">Deployed</span>
        </div>
        <div class="card-body">
          <p>[1-2 sentence description: what problem it solves and the approach you took.]</p>
          <div class="card-fields">
            <div class="field"><label>Task</label><div>Classification</div></div>
            <div class="field"><label>Data</label><div>50K records</div></div>
            <div class="field"><label>Stack</label><div>PyTorch, FastAPI</div></div>
            <div class="field"><label>Result</label><div>+18% accuracy</div></div>
          </div>
          <div class="card-links">
            <a href="#" target="_blank">GitHub →</a>
            <a href="#" target="_blank">Live demo →</a>
          </div>
        </div>
      </div>

      <!-- copy the .card block above again for project 2, 3, etc. -->
    </div>
  </section>

  <!-- ============ EXPERIENCE ============ -->
  <section id="experience" class="wrap">
    <div class="section-head">
      <div class="section-tag">03 · Experience</div>
      <div class="section-title">Where I've worked</div>
    </div>
    <div class="timeline">
      <div class="tl-item">
        <div class="tl-date">2023 — Present</div>
        <div>
          <div class="tl-role">Job Title</div>
          <div class="tl-org">Company Name</div>
          <div class="tl-desc">[What you did, focused on outcomes: "Built X that improved Y by Z%."]</div>
        </div>
      </div>
      <!-- duplicate .tl-item for each role / degree -->
    </div>
  </section>

  <!-- ============ CONTACT ============ -->
  <section id="contact" class="wrap">
    <div class="contact-box">
      <h2>Let's build something together.</h2>
      <p>Open to full-time roles, freelance projects, and interesting conversations about data.</p>
      <div class="contact-links">
        <a href="mailto:you@email.com" class="btn btn-primary">Email me</a>
        <a href="https://linkedin.com/in/yourname" class="btn btn-ghost" target="_blank">LinkedIn</a>
        <a href="https://github.com/yourname" class="btn btn-ghost" target="_blank">GitHub</a>
      </div>
    </div>
  </section>

</main>

<footer>© <span id="year"></span> Your Name — built with HTML/CSS</footer>

<script src="js/script.js"></script>

</body>
</html>