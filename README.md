# My-portfolio-
My portfolio includes my profisional information like about my skills , my education ect
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nazima Zahoor — Creative Designer Portfolio</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;1,400&family=DM+Sans:wght@300;400;500;700&display=swap" rel="stylesheet">
<style>
  :root {
    --ink: #0d0d0d;
    --cream: #f5f0e8;
    --gold: #c9a84c;
    --rust: #c0392b;
    --muted: #7a7267;
    --card-bg: #181818;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--cream);
    color: var(--ink);
    font-family: 'DM Sans', sans-serif;
    overflow-x: hidden;
  }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    position: relative;
    overflow: hidden;
  }

  .hero-left {
    background: var(--ink);
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 60px 50px;
    position: relative;
  }

  .badge {
    display: inline-block;
    background: var(--gold);
    color: var(--ink);
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    padding: 6px 14px;
    margin-bottom: 25px;
    width: fit-content;
    border-radius: 2px;
  }

  .hero-name {
    font-family: 'Playfair Display', serif;
    font-size: clamp(42px, 6vw, 72px);
    color: var(--cream);
    line-height: 1.05;
    margin-bottom: 20px;
  }

  .hero-name span {
    color: var(--gold);
    font-style: italic;
  }

  .hero-tagline {
    color: #aaa;
    font-size: 15px;
    font-weight: 300;
    line-height: 1.7;
    max-width: 340px;
    margin-bottom: 35px;
  }

  .contact-pills {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .pill {
    display: flex;
    align-items: center;
    gap: 10px;
    color: #ccc;
    font-size: 13px;
  }

  .pill-dot {
    width: 8px;
    height: 8px;
    background: var(--gold);
    border-radius: 50%;
    flex-shrink: 0;
  }

  .hero-right {
    background: var(--cream);
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 60px 50px 60px 60px;
  }

  .section-label {
    font-size: 11px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--rust);
    margin-bottom: 16px;
    font-weight: 700;
  }

  .about-text {
    font-family: 'Playfair Display', serif;
    font-size: clamp(24px, 3.5vw, 36px);
    line-height: 1.3;
    color: var(--ink);
    margin-bottom: 24px;
  }

  .about-body {
    font-size: 15px;
    color: var(--muted);
    line-height: 1.8;
    max-width: 420px;
  }

  /* PORTFOLIO GALLERY SECTION */
  .portfolio-section {
    padding: 90px 60px;
    background: #111111;
    color: var(--cream);
  }

  .portfolio-section .section-label {
    color: var(--gold);
  }

  .portfolio-heading {
    font-family: 'Playfair Display', serif;
    font-size: clamp(32px, 4vw, 52px);
    color: var(--cream);
    margin-bottom: 15px;
  }

  .portfolio-sub {
    color: #999;
    font-size: 15px;
    margin-bottom: 50px;
    max-width: 600px;
  }

  /* GALLERY GRID */
  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 30px;
  }

  .work-card {
    background: var(--card-bg);
    border: 1px solid #282828;
    border-radius: 8px;
    overflow: hidden;
    transition: transform 0.3s ease, border-color 0.3s ease;
    display: flex;
    flex-direction: column;
  }

  .work-card:hover {
    transform: translateY(-5px);
    border-color: var(--gold);
  }

  .work-img-wrap {
    width: 100%;
    background: #000;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    padding: 10px;
  }

  .work-img-wrap img {
    width: 100%;
    height: auto;
    max-height: 380px;
    object-fit: contain;
    border-radius: 4px;
  }

  .work-info {
    padding: 24px;
    display: flex;
    flex-direction: column;
    flex-grow: 1;
  }

  .work-tag {
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--gold);
    font-weight: 700;
    margin-bottom: 8px;
  }

  .work-title {
    font-family: 'Playfair Display', serif;
    font-size: 20px;
    color: var(--cream);
    margin-bottom: 10px;
  }

  .work-desc {
    font-size: 13px;
    color: #aaa;
    line-height: 1.6;
    margin-bottom: 15px;
  }

  .work-btn {
    display: inline-block;
    margin-top: auto;
    padding: 10px 20px;
    background: var(--gold);
    color: var(--ink);
    font-size: 12px;
    font-weight: 700;
    text-decoration: none;
    border-radius: 4px;
    text-transform: uppercase;
    letter-spacing: 1px;
    text-align: center;
  }

  .work-btn:hover {
    background: var(--cream);
  }

  /* SKILLS */
  .skills-section {
    padding: 80px 60px;
    background: var(--ink);
  }

  .skills-section .section-label {
    color: var(--gold);
  }

  .skills-heading {
    font-family: 'Playfair Display', serif;
    font-size: clamp(32px, 4vw, 52px);
    color: var(--cream);
    margin-bottom: 50px;
  }

  .skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 15px;
  }

  .skill-card {
    background: #1a1a1a;
    padding: 25px 20px;
    border-left: 3px solid transparent;
    border-radius: 4px;
    transition: border-color 0.3s, background 0.3s;
  }

  .skill-card:hover {
    border-left-color: var(--gold);
    background: #222;
  }

  .skill-icon { font-size: 28px; margin-bottom: 12px; }
  .skill-name { color: var(--cream); font-size: 15px; font-weight: 500; margin-bottom: 6px; }
  .skill-desc { color: #777; font-size: 12px; line-height: 1.5; }

  /* EDUCATION & CERTIFICATION */
  .edu-section {
    display: grid;
    grid-template-columns: 1fr 1fr;
    min-height: 400px;
  }

  .edu-left {
    background: var(--cream);
    padding: 70px 60px;
    border-right: 1px solid #e0d9ce;
  }

  .edu-right {
    background: #f0ebe0;
    padding: 70px 60px;
  }

  .edu-card {
    margin-top: 20px;
    padding: 28px;
    background: white;
    border-bottom: 3px solid var(--gold);
    border-radius: 4px;
    box-shadow: 0 4px 20px rgba(0,0,0,0.04);
  }

  .edu-year {
    font-size: 11px;
    letter-spacing: 2px;
    color: var(--rust);
    text-transform: uppercase;
    font-weight: 700;
    margin-bottom: 8px;
  }

  .edu-title {
    font-family: 'Playfair Display', serif;
    font-size: 22px;
    color: var(--ink);
    margin-bottom: 6px;
  }

  .edu-school {
    font-size: 13px;
    color: var(--muted);
    margin-bottom: 10px;
  }

  .edu-score {
    display: inline-block;
    background: var(--ink);
    color: var(--gold);
    font-size: 11px;
    font-weight: 700;
    padding: 4px 12px;
    letter-spacing: 1px;
    border-radius: 2px;
  }

  .cert-card {
    margin-top: 20px;
    padding: 28px;
    background: var(--ink);
    border-radius: 4px;
    position: relative;
  }

  .cert-title {
    font-family: 'Playfair Display', serif;
    font-size: 20px;
    color: var(--cream);
    margin-bottom: 8px;
  }

  .cert-detail {
    font-size: 13px;
    color: #888;
    line-height: 1.6;
  }

  /* SERVICES */
  .services-section {
    padding: 80px 60px;
    background: var(--cream);
  }

  .services-heading {
    font-family: 'Playfair Display', serif;
    font-size: clamp(32px, 4vw, 52px);
    color: var(--ink);
    margin-bottom: 50px;
  }

  .services-list {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 20px;
  }

  .service-item {
    background: #ffffff;
    padding: 36px 30px;
    border-radius: 6px;
    border: 1px solid #e2dad0;
    transition: all 0.3s ease;
  }

  .service-item:hover {
    background: var(--ink);
    border-color: var(--ink);
  }

  .service-item:hover .service-title,
  .service-item:hover .service-text {
    color: var(--cream);
  }

  .service-num {
    font-family: 'Playfair Display', serif;
    font-size: 44px;
    color: var(--gold);
    opacity: 0.8;
    line-height: 1;
    margin-bottom: 16px;
  }

  .service-title {
    font-size: 16px;
    font-weight: 700;
    color: var(--ink);
    margin-bottom: 8px;
  }

  .service-text {
    font-size: 13px;
    color: var(--muted);
    line-height: 1.6;
  }

  /* CTA */
  .cta-section {
    background: var(--rust);
    padding: 80px 60px;
    text-align: center;
  }

  .cta-heading {
    font-family: 'Playfair Display', serif;
    font-size: clamp(32px, 5vw, 58px);
    color: white;
    margin-bottom: 16px;
  }

  .cta-sub {
    color: rgba(255,255,255,0.85);
    font-size: 15px;
    margin-bottom: 40px;
  }

  .cta-btn {
    display: inline-block;
    background: white;
    color: var(--rust);
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 2px;
    text-transform: uppercase;
    padding: 16px 40px;
    text-decoration: none;
    border-radius: 4px;
    transition: background 0.3s, color 0.3s;
  }

  .cta-btn:hover {
    background: var(--ink);
    color: var(--gold);
  }

  /* FOOTER */
  footer {
    background: var(--ink);
    padding: 35px 60px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 16px;
  }

  .footer-name {
    font-family: 'Playfair Display', serif;
    color: var(--cream);
    font-size: 20px;
  }

  .footer-links {
    display: flex;
    gap: 24px;
  }

  .footer-links a {
    color: #888;
    text-decoration: none;
    font-size: 12px;
    letter-spacing: 1px;
    text-transform: uppercase;
  }

  .footer-links a:hover { color: var(--gold); }

  @media (max-width: 768px) {
    .hero { grid-template-columns: 1fr; }
    .hero-right, .hero-left, .portfolio-section, .skills-section, .services-section, .cta-section, .edu-left, .edu-right { padding: 40px 24px; }
    .edu-section { grid-template-columns: 1fr; }
    .gallery-grid { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<!-- HERO -->
<section class="hero">
  <div class="hero-left">
    <div class="badge">Available for Work</div>
    <h1 class="hero-name">Nazima<br><span>Zahoor</span></h1>
    <p class="hero-tagline">Graphic Designer · Brand Identity · Web Design · AI & Tech — Srinagar, J&K</p>
    <div class="contact-pills">
      <div class="pill"><span class="pill-dot"></span> Srinagar, Jammu & Kashmir</div>
      <div class="pill"><span class="pill-dot"></span> +91 60063 65229</div>
      <div class="pill"><span class="pill-dot"></span> instagram.com/nazima.zahoor</div>
      <div class="pill"><span class="pill-dot"></span> linkedin.com/in/nazima-zahoor-007797405</div>
    </div>
  </div>
  <div class="hero-right">
    <div class="section-label">About Me</div>
    <h2 class="about-text">Creativity meets<br>technical skill.</h2>
    <p class="about-body">I'm a creative graphic designer and developer with hands-on experience in brand identity, custom logo design, marketing collateral, social media graphics, and web design. Alongside my academic focus in Science (PCM) at Green Valley Educational Institute, I actively advance in AI tools, web development, and coding—combining visual art with technical innovation.</p>
  </div>
</section>

<!-- PORTFOLIO GALLERY -->
<section class="portfolio-section">
  <div class="section-label">Selected Projects</div>
  <h2 class="portfolio-heading">Featured Work & Client Showcase</h2>
  <p class="portfolio-sub">Explore my recent freelance client projects spanning posters, brand logos, luxury menus, corporate business cards, and interactive websites.</p>

  <div class="gallery-grid">

    <!-- PROJECT 1: WEBSITE -->
    <div class="work-card">
      <div class="work-img-wrap" style="padding:25px; background:#181818; text-align:center;">
        <div style="font-size:50px; margin-bottom:10px;">🌐</div>
        <div style="color:var(--gold); font-weight:700; font-size:14px;">Interactive Live Site</div>
      </div>
      <div class="work-info">
        <div class="work-tag">Web Design & Development</div>
        <div class="work-title">Interactive Sample Website</div>
        <div class="work-desc">Designed and coded a clean, responsive layout built for modern brand presentation and seamless user navigation.</div>
        <a href="https://drive.google.com/file/d/1edZ3qLPLnXvYwfeskA4zsorTW_zf7Tn9/view?usp=drivesdk" target="_blank" class="work-btn">View Website Sample</a>
      </div>
    </div>

    <!-- PROJECT 2: POSTER -->
    <div class="work-card">
      <div class="work-img-wrap">
        <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='300' height='400'%3E%3Crect fill='%23181818' width='300' height='400'/%3E%3Ctext x='50%25' y='50%25' font-size='48' fill='%23c9a84c' text-anchor='middle' dominant-baseline='middle' font-family='serif'%3EDesign Sample%3C/text%3E%3C/svg%3E" alt="Poster Design">
      </div>
      <div class="work-info">
        <div class="work-tag">Graphic Design</div>
        <div class="work-title">Creative Event Poster</div>
        <div class="work-desc">Eye-catching poster design with bold typography and modern aesthetics for brand awareness campaigns.</div>
        <a href="#" class="work-btn">View Project</a>
      </div>
    </div>

    <!-- PROJECT 3: BRANDING -->
    <div class="work-card">
      <div class="work-img-wrap">
        <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='300' height='400'%3E%3Crect fill='%23181818' width='300' height='400'/%3E%3Ccircle cx='150' cy='200' r='60' fill='%23c9a84c'/%3E%3Ctext x='50%25' y='50%25' font-size='32' fill='%23f5f0e8' text-anchor='middle' dominant-baseline='middle' font-family='serif'%3EBrand Logo%3C/text%3E%3C/svg%3E" alt="Brand Logo">
      </div>
      <div class="work-info">
        <div class="work-tag">Brand Identity</div>
        <div class="work-title">Luxury Brand Logo</div>
        <div class="work-desc">Sophisticated logo design with timeless appeal, perfect for premium brand positioning and market differentiation.</div>
        <a href="#" class="work-btn">View Project</a>
      </div>
    </div>

  </div>
</section>

<!-- SKILLS -->
<section class="skills-section">
  <div class="section-label">Expertise</div>
  <h2 class="skills-heading">Core Skills & Tools</h2>

  <div class="skills-grid">
    <div class="skill-card">
      <div class="skill-icon">🎨</div>
      <div class="skill-name">Graphic Design</div>
      <div class="skill-desc">Logo, poster, and brand collateral design</div>
    </div>
    <div class="skill-card">
      <div class="skill-icon">🌐</div>
      <div class="skill-name">Web Design</div>
      <div class="skill-desc">Responsive UI/UX and interactive layouts</div>
    </div>
    <div class="skill-card">
      <div class="skill-icon">💻</div>
      <div class="skill-name">Web Development</div>
      <div class="skill-desc">HTML, CSS, JavaScript, and modern frameworks</div>
    </div>
    <div class="skill-card">
      <div class="skill-icon">🤖</div>
      <div class="skill-name">AI & Tech</div>
      <div class="skill-desc">AI tools integration and automation</div>
    </div>
    <div class="skill-card">
      <div class="skill-icon">📱</div>
      <div class="skill-name">Social Media Design</div>
      <div class="skill-desc">Graphics for Instagram, Facebook, LinkedIn</div>
    </div>
    <div class="skill-card">
      <div class="skill-icon">🎯</div>
      <div class="skill-name">Brand Strategy</div>
      <div class="skill-desc">Identity development and positioning</div>
    </div>
  </div>
</section>

<!-- EDUCATION & CERTIFICATION -->
<section class="edu-section">
  <div class="edu-left">
    <div class="section-label">Background</div>
    <h2 class="portfolio-heading">Education</h2>
    
    <div class="edu-card">
      <div class="edu-year">2024 - Present</div>
      <div class="edu-title">Senior Secondary (12th)</div>
      <div class="edu-school">Green Valley Educational Institute, Srinagar</div>
      <div class="edu-score">Science (PCM)</div>
    </div>

    <div class="edu-card">
      <div class="edu-year">2022 - 2024</div>
      <div class="edu-title">Secondary (10th)</div>
      <div class="edu-school">Green Valley Educational Institute, Srinagar</div>
      <div class="edu-score">CGPA: 9.2/10</div>
    </div>
  </div>

  <div class="edu-right">
    <div class="section-label">Credentials</div>
    <h2 class="portfolio-heading">Certifications</h2>

    <div class="cert-card">
      <div class="cert-title">Graphic Design Fundamentals</div>
      <div class="cert-detail">Completed professional training in design principles, color theory, and typography.</div>
    </div>

    <div class="cert-card">
      <div class="cert-title">Web Development Bootcamp</div>
      <div class="cert-detail">Hands-on training in HTML, CSS, JavaScript, and responsive design practices.</div>
    </div>

    <div class="cert-card">
      <div class="cert-title">AI & Machine Learning Basics</div>
      <div class="cert-detail">Introduction to AI tools and their creative applications in design and development.</div>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section class="services-section">
  <div class="section-label">What I Offer</div>
  <h2 class="services-heading">Services</h2>

  <div class="services-list">
    <div class="service-item">
      <div class="service-num">01</div>
      <div class="service-title">Logo Design</div>
      <div class="service-text">Custom, unique logo designs that capture your brand's essence and leave lasting impressions.</div>
    </div>
    <div class="service-item">
      <div class="service-num">02</div>
      <div class="service-title">Brand Identity</div>
      <div class="service-text">Complete brand identity packages including guidelines, color palettes, and visual standards.</div>
    </div>
    <div class="service-item">
      <div class="service-num">03</div>
      <div class="service-title">Web Design</div>
      <div class="service-text">Modern, responsive websites designed for user engagement and conversion optimization.</div>
    </div>
    <div class="service-item">
      <div class="service-num">04</div>
      <div class="service-title">Social Media Graphics</div>
      <div class="service-text">Eye-catching graphics and content design for all major social media platforms.</div>
    </div>
    <div class="service-item">
      <div class="service-num">05</div>
      <div class="service-title">Marketing Collateral</div>
      <div class="service-text">Business cards, brochures, flyers, and promotional materials that stand out.</div>
    </div>
    <div class="service-item">
      <div class="service-num">06</div>
      <div class="service-title">Web Development</div>
      <div class="service-text">Front-end development services to bring designs to life with clean, efficient code.</div>
    </div>
  </div>
</section>

<!-- CTA -->
<section class="cta-section">
  <h2 class="cta-heading">Ready to Bring Your Vision to Life?</h2>
  <p class="cta-sub">Let's collaborate on your next project. Get in touch to discuss your design and development needs.</p>
  <a href="mailto:nazima@example.com" class="cta-btn">Get in Touch</a>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-name">Nazima Zahoor</div>
  <div class="footer-links">
    <a href="https://instagram.com/nazima.zahoor" target="_blank">Instagram</a>
    <a href="https://linkedin.com/in/nazima-zahoor-007797405" target="_blank">LinkedIn</a>
    <a href="tel:+916006365229">Phone</a>
    <a href="mailto:nazima@example.com">Email</a>
  </div>
</footer>

</body>
</html>
