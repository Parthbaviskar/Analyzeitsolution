<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AnalyzeIT Solution – We Visualize The World Of Data</title>
<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
html { scroll-behavior: smooth; }

body {
  font-family: Arial, sans-serif;
  background-color: #12101a;
  color: #ffffff;
  overflow-x: hidden;
}

/* NAV */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 999;
  display: flex; align-items: center; justify-content: space-between;
  padding: 16px 5%;
  background-color: #1a1228;
  border-bottom: 2px solid #f5a623;
}
.nav-brand {
  display: flex; align-items: center; gap: 10px;
  font-size: 1.3rem; font-weight: 900; color: #ffffff;
  text-decoration: none;
}
.nav-brand .gold { color: #f5a623; }
.nav-hex {
  width: 38px; height: 38px; background-color: #f5a623;
  display: flex; align-items: center; justify-content: center;
  font-weight: 900; color: #12101a; font-size: 1rem;
  clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
}
.nav-links { display: flex; gap: 28px; list-style: none; }
.nav-links a {
  color: #c0b8d8; text-decoration: none; font-size: 0.9rem; font-weight: 600;
}
.nav-links a:hover { color: #f5a623; }
.nav-btn {
  background-color: #f5a623; color: #12101a;
  padding: 10px 22px; border-radius: 50px;
  font-weight: 700; font-size: 0.88rem; text-decoration: none;
}
.nav-btn:hover { background-color: #ffd580; }

/* HERO */
.hero {
  min-height: 100vh;
  background-color: #12101a;
  display: flex; align-items: center;
  padding: 130px 5% 80px;
}
.hero-inner {
  display: flex; justify-content: space-between;
  align-items: center; gap: 40px; width: 100%; flex-wrap: wrap;
}
.hero-text { max-width: 600px; }
.hero-badge {
  display: inline-block;
  background-color: #1f1730;
  border: 1px solid #f5a623;
  color: #f5a623; padding: 6px 18px; border-radius: 50px;
  font-size: 0.78rem; font-weight: 700; letter-spacing: 0.06em;
  text-transform: uppercase; margin-bottom: 24px;
}
.hero-text h1 {
  font-size: 3.2rem; font-weight: 900; line-height: 1.1;
  color: #ffffff; margin-bottom: 20px;
}
.hero-text h1 .gold { color: #f5a623; }
.hero-text p {
  font-size: 1rem; color: #b0a8c8; line-height: 1.75;
  margin-bottom: 36px; max-width: 500px;
}
.hero-btns { display: flex; gap: 14px; flex-wrap: wrap; }
.btn-gold {
  background-color: #f5a623; color: #12101a;
  padding: 13px 30px; border-radius: 50px;
  font-weight: 700; font-size: 0.95rem; text-decoration: none;
  display: inline-block;
}
.btn-gold:hover { background-color: #ffd580; }
.btn-ghost {
  background-color: transparent; color: #ffffff;
  padding: 13px 30px; border-radius: 50px;
  font-weight: 700; font-size: 0.95rem; text-decoration: none;
  border: 2px solid rgba(255,255,255,0.3); display: inline-block;
}
.btn-ghost:hover { border-color: #f5a623; color: #f5a623; }

.hero-stats { display: flex; flex-direction: column; gap: 18px; }
.stat-card {
  background-color: #1f1730;
  border: 1px solid rgba(245,166,35,0.35);
  border-radius: 16px; padding: 20px 28px; min-width: 200px;
}
.stat-card .num { font-size: 2.2rem; font-weight: 900; color: #f5a623; }
.stat-card .lbl { font-size: 0.82rem; color: #b0a8c8; margin-top: 3px; }

/* SECTIONS */
section { padding: 90px 5%; }
.sec-tag {
  display: inline-block; color: #f5a623;
  font-size: 0.75rem; font-weight: 700; letter-spacing: 0.12em;
  text-transform: uppercase; margin-bottom: 12px;
}
.sec-title {
  font-size: 2.3rem; font-weight: 900; line-height: 1.12;
  color: #ffffff; margin-bottom: 14px;
}
.sec-sub {
  color: #b0a8c8; font-size: 1rem; line-height: 1.7; max-width: 540px;
}
.sec-header { margin-bottom: 56px; }
.sec-header.center { text-align: center; }
.sec-header.center .sec-sub { margin: 0 auto; }

/* ABOUT */
#about { background-color: #1a1228; }
.about-grid {
  display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center;
}
.about-card {
  background-color: #221535;
  border: 1px solid rgba(245,166,35,0.25);
  border-radius: 22px; padding: 40px;
}
.about-card blockquote {
  font-size: 1.05rem; font-style: italic; color: #f0ecff;
  line-height: 1.7; border-left: 4px solid #f5a623;
  padding-left: 18px; margin-bottom: 16px;
}
.about-card cite { color: #f5a623; font-style: normal; font-weight: 700; font-size: 0.88rem; }
.about-pill-list { display: flex; flex-direction: column; gap: 12px; margin-top: 26px; }
.about-pill {
  background-color: rgba(245,166,35,0.1);
  border: 1px solid rgba(245,166,35,0.2);
  border-radius: 12px; padding: 12px 16px;
  font-size: 0.9rem; color: #f0ecff; font-weight: 500;
}

/* WHY */
#why { background-color: #12101a; }
.why-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; }
.why-card {
  background-color: #1a1228;
  border: 1px solid rgba(245,166,35,0.12);
  border-bottom: 3px solid transparent;
  border-radius: 18px; padding: 32px 26px; transition: all 0.3s;
}
.why-card:hover { border-bottom-color: #f5a623; transform: translateY(-5px); }
.why-icon {
  width: 50px; height: 50px; background-color: #221535;
  border-radius: 12px; display: flex; align-items: center;
  justify-content: center; font-size: 1.4rem; margin-bottom: 18px;
}
.why-card h3 { color: #f5a623; font-size: 1rem; font-weight: 700; margin-bottom: 10px; }
.why-card p { color: #b0a8c8; font-size: 0.88rem; line-height: 1.65; }

/* COURSES */
#courses { background-color: #1a1228; }
.courses-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }
.course-card {
  background-color: #12101a;
  border: 1px solid rgba(245,166,35,0.15);
  border-radius: 18px; padding: 34px; position: relative; transition: all 0.3s;
}
.course-card:hover { border-color: #f5a623; }
.course-num {
  position: absolute; top: 20px; right: 22px;
  font-size: 3.5rem; font-weight: 900;
  color: rgba(245,166,35,0.07); line-height: 1;
}
.course-chip {
  display: inline-block; background-color: #1f1730;
  color: #f5a623; font-size: 0.72rem; font-weight: 700;
  letter-spacing: 0.08em; text-transform: uppercase;
  padding: 4px 12px; border-radius: 50px; margin-bottom: 14px;
  border: 1px solid rgba(245,166,35,0.3);
}
.course-card h3 { font-size: 1.3rem; font-weight: 900; color: #ffffff; margin-bottom: 10px; }
.course-card p { font-size: 0.88rem; color: #b0a8c8; line-height: 1.65; margin-bottom: 22px; }
.course-meta { display: flex; gap: 18px; }
.course-meta span { font-size: 0.8rem; color: #b0a8c8; }
.course-meta strong { color: #f0ecff; }

.eligibility-bar {
  margin-top: 26px;
  background-color: #221535;
  border: 1px solid rgba(245,166,35,0.15);
  border-radius: 14px; padding: 22px 28px;
  display: flex; align-items: center; justify-content: space-between; gap: 20px; flex-wrap: wrap;
}
.eligibility-bar p { font-size: 0.78rem; color: #b0a8c8; text-transform: uppercase; letter-spacing: 0.06em; margin-bottom: 6px; }
.eligibility-bar span { font-size: 0.9rem; color: #f0ecff; }

/* OFFER */
.offer-wrap { padding: 0 5% 90px; background-color: #1a1228; }
.offer-banner {
  background-color: #f5a623;
  border-radius: 24px; padding: 52px 50px;
  display: flex; align-items: center; justify-content: space-between;
  gap: 36px; flex-wrap: wrap; position: relative; overflow: hidden;
}
.offer-left h2 { font-size: 1.9rem; font-weight: 900; color: #12101a; margin-bottom: 8px; }
.offer-left p { color: rgba(18,16,26,0.75); font-size: 0.98rem; }
.offer-right { text-align: right; }
.old-price { color: rgba(18,16,26,0.5); font-size: 1.1rem; text-decoration: line-through; }
.new-price { font-size: 2.8rem; font-weight: 900; color: #12101a; line-height: 1; }
.emi-note { font-size: 0.82rem; color: rgba(18,16,26,0.6); margin-top: 5px; }
.btn-dark {
  display: inline-block; background-color: #12101a; color: #f5a623;
  padding: 13px 28px; border-radius: 50px;
  font-weight: 700; font-size: 0.9rem; text-decoration: none; margin-top: 18px;
}
.btn-dark:hover { background-color: #221535; }

/* SERVICES */
#services { background-color: #12101a; }
.services-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 18px; }
.service-card {
  background-color: #1a1228;
  border: 1px solid rgba(255,255,255,0.07);
  border-radius: 14px; padding: 26px 20px; text-align: center; transition: all 0.3s;
}
.service-card:hover { border-color: rgba(245,166,35,0.4); background-color: #221535; transform: translateY(-4px); }
.service-card .ico { font-size: 1.8rem; margin-bottom: 12px; }
.service-card h4 { font-size: 0.88rem; font-weight: 700; color: #f0ecff; line-height: 1.4; }

/* COMPANIES */
#companies { background-color: #1a1228; }
.companies-wrap {
  display: flex; flex-wrap: wrap; gap: 14px; justify-content: center; margin-top: 16px;
}
.co-pill {
  background-color: #12101a;
  border: 1px solid rgba(255,255,255,0.12);
  border-radius: 50px; padding: 11px 22px;
  font-size: 0.88rem; font-weight: 600; color: #b0a8c8;
}
.co-pill:hover { border-color: #f5a623; color: #f5a623; }

/* CONTACT */
#contact { background-color: #12101a; }
.contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 52px; align-items: start; }
.contact-items { display: flex; flex-direction: column; gap: 18px; }
.contact-row {
  display: flex; align-items: flex-start; gap: 14px;
  background-color: #1a1228;
  border: 1px solid rgba(245,166,35,0.12);
  border-radius: 14px; padding: 18px 22px;
}
.c-icon {
  width: 42px; height: 42px; flex-shrink: 0;
  background-color: #221535;
  border-radius: 10px; display: flex; align-items: center;
  justify-content: center; font-size: 1.1rem;
}
.contact-row h4 { font-size: 0.75rem; color: #b0a8c8; text-transform: uppercase; letter-spacing: 0.06em; margin-bottom: 4px; }
.contact-row p { font-size: 0.92rem; color: #ffffff; font-weight: 500; }
.contact-row a { color: #f5a623; text-decoration: none; }
.contact-row a:hover { text-decoration: underline; }

.founder-card {
  background-color: #221535;
  border: 1px solid rgba(245,166,35,0.25);
  border-radius: 22px; padding: 40px; text-align: center;
}
.f-avatar {
  width: 96px; height: 96px; border-radius: 50%;
  background-color: #f5a623;
  margin: 0 auto 18px;
  display: flex; align-items: center; justify-content: center;
  font-size: 2.4rem; font-weight: 900; color: #12101a;
  border: 3px solid #f5a623;
}
.founder-card h3 { font-size: 1.45rem; font-weight: 900; color: #ffffff; margin-bottom: 4px; }
.f-role {
  color: #f5a623; font-size: 0.78rem; font-weight: 700;
  letter-spacing: 0.1em; text-transform: uppercase; margin-bottom: 22px;
}
.f-details { display: flex; flex-direction: column; gap: 8px; margin-bottom: 22px; }
.f-details span { font-size: 0.9rem; color: #b0a8c8; }
.f-details a { color: #f5a623; text-decoration: none; }
.f-divider { border: none; border-top: 1px solid rgba(255,255,255,0.08); margin: 18px 0; }
.f-office p { font-size: 0.75rem; color: #b0a8c8; text-transform: uppercase; letter-spacing: 0.06em; margin-bottom: 6px; }
.f-office strong { color: #f0ecff; font-size: 0.95rem; }

/* FOOTER */
footer {
  background-color: #0e0c15;
  border-top: 2px solid #f5a623;
  padding: 36px 5%; text-align: center;
}
.footer-logo { font-size: 1.25rem; font-weight: 900; color: #ffffff; margin-bottom: 8px; }
.footer-logo .gold { color: #f5a623; }
footer p { color: #7a7090; font-size: 0.85rem; line-height: 1.6; }

/* RESPONSIVE */
@media (max-width: 900px) {
  .nav-links { display: none; }
  .hero-inner { flex-direction: column; }
  .hero-stats { flex-direction: row; flex-wrap: wrap; }
  .about-grid, .contact-grid { grid-template-columns: 1fr; }
  .why-grid { grid-template-columns: 1fr 1fr; }
  .courses-grid { grid-template-columns: 1fr; }
  .services-grid { grid-template-columns: 1fr 1fr; }
  .offer-banner { flex-direction: column; text-align: center; }
  .offer-right { text-align: center; }
  .hero-text h1 { font-size: 2.2rem; }
}
@media (max-width: 560px) {
  .why-grid, .services-grid { grid-template-columns: 1fr; }
  section { padding: 64px 5%; }
}
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#" class="nav-brand">
    <div class="nav-hex">A</div>
    Analyze<span class="gold">IT</span> Solution
  </a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#why">Why Us</a></li>
    <li><a href="#courses">Courses</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#companies">Placement</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <a href="#contact" class="nav-btn">Enroll Now</a>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-inner">
    <div class="hero-text">
      <div class="hero-badge">India's Leading Career-Oriented Training Institute</div>
      <h1>We Visualize<br>The World Of <span class="gold">Data</span></h1>
      <p>Master Data Analytics with industry-focused, expert-led training. Hands-on projects, real-world tools, and 100% lifetime career support — your gateway to the data-driven world.</p>
      <div class="hero-btns">
        <a href="#courses" class="btn-gold">Explore Courses</a>
        <a href="#contact" class="btn-ghost">Talk to Us</a>
      </div>
    </div>
    <div class="hero-stats">
      <div class="stat-card">
        <div class="num">3 Mo</div>
        <div class="lbl">Course Duration</div>
      </div>
      <div class="stat-card">
        <div class="num">4+</div>
        <div class="lbl">Power Tools Taught</div>
      </div>
      <div class="stat-card">
        <div class="num">100%</div>
        <div class="lbl">Lifetime Career Support</div>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="about-grid">
    <div>
      <span class="sec-tag">About Us</span>
      <h2 class="sec-title">Your Gateway to a Successful Data Career</h2>
      <p class="sec-sub" style="margin-bottom:22px;">AnalyzeIT Solution provides comprehensive &amp; industry-focused online training designed to equip students and professionals with the skills needed to thrive in the field of Data Analytics.</p>
      <p class="sec-sub">Our mission is to provide high-quality, accessible, and industry-aligned education through expert-led instruction, hands-on projects, and real-world applications.</p>
    </div>
    <div class="about-card">
      <blockquote>"People Throw Stones At You, And You Convert Them Into The Milestones."</blockquote>
      <cite>— Shri. Sachin Tendulkar</cite>
      <div class="about-pill-list">
        <div class="about-pill">&#127919; Industry-Focused Curriculum</div>
        <div class="about-pill">&#127942; Certificate of Excellence on Completion</div>
        <div class="about-pill">&#129309; New Batches Starting — Enroll Now!</div>
        <div class="about-pill">&#127760; 100% Online Live Sessions</div>
      </div>
    </div>
  </div>
</section>

<!-- WHY CHOOSE US -->
<section id="why">
  <div class="sec-header center">
    <span class="sec-tag">Why Choose Us</span>
    <h2 class="sec-title">Built for Your Success</h2>
    <p class="sec-sub">Everything you need to launch or accelerate your career in Data Analytics.</p>
  </div>
  <div class="why-grid">
    <div class="why-card">
      <div class="why-icon">&#128188;</div>
      <h3>Job-Oriented Training</h3>
      <p>Learn industry-relevant skills specifically designed to help you land your dream job in the data field.</p>
    </div>
    <div class="why-card">
      <div class="why-icon">&#128104;&#8205;&#127979;</div>
      <h3>Expert-Led Classes</h3>
      <p>Get trained by experienced data analytics professionals with real industry exposure and insights.</p>
    </div>
    <div class="why-card">
      <div class="why-icon">&#128300;</div>
      <h3>Hands-On Learning</h3>
      <p>Real-world projects, case studies and interactive sessions that bridge theory to practice.</p>
    </div>
    <div class="why-card">
      <div class="why-icon">&#128640;</div>
      <h3>Career Support</h3>
      <p>Resume building, interview preparation and job placement assistance throughout your journey.</p>
    </div>
    <div class="why-card">
      <div class="why-icon">&#128336;</div>
      <h3>Flexible &amp; Affordable</h3>
      <p>Live training at flexible timings with budget-friendly pricing to suit your lifestyle.</p>
    </div>
    <div class="why-card">
      <div class="why-icon">&#127891;</div>
      <h3>Certification</h3>
      <p>Receive a Certificate of Excellence upon completing your course with an A+ grade.</p>
    </div>
  </div>
</section>

<!-- COURSES -->
<section id="courses">
  <div class="sec-header">
    <span class="sec-tag">Courses Available</span>
    <h2 class="sec-title">Master the Most In-Demand Data Tools</h2>
    <p class="sec-sub">A 3-month intensive program covering the full data analytics stack used by top companies worldwide.</p>
  </div>
  <div class="courses-grid">
    <div class="course-card">
      <div class="course-num">01</div>
      <span class="course-chip">Visualization</span>
      <h3>Microsoft Power BI</h3>
      <p>Build powerful dashboards, interactive reports and data models using Microsoft's leading business intelligence platform.</p>
      <div class="course-meta">
        <span>&#9200; <strong>3 Months</strong></span>
        <span>&#127760; <strong>Online Live</strong></span>
      </div>
    </div>
    <div class="course-card">
      <div class="course-num">02</div>
      <span class="course-chip">Visualization</span>
      <h3>Tableau</h3>
      <p>Create stunning visual analytics and storytelling dashboards with Tableau — the world's most popular analytics platform.</p>
      <div class="course-meta">
        <span>&#9200; <strong>3 Months</strong></span>
        <span>&#127760; <strong>Online Live</strong></span>
      </div>
    </div>
    <div class="course-card">
      <div class="course-num">03</div>
      <span class="course-chip">Database</span>
      <h3>SQL</h3>
      <p>Master Structured Query Language — the foundation of data extraction, manipulation and management in every data role.</p>
      <div class="course-meta">
        <span>&#9200; <strong>3 Months</strong></span>
        <span>&#127760; <strong>Online Live</strong></span>
      </div>
    </div>
    <div class="course-card">
      <div class="course-num">04</div>
      <span class="course-chip">Cloud &amp; ETL</span>
      <h3>Azure Data Factory</h3>
      <p>Learn cloud-based data integration and ETL pipelines with Microsoft Azure — a highly sought-after enterprise skill.</p>
      <div class="course-meta">
        <span>&#9200; <strong>3 Months</strong></span>
        <span>&#127760; <strong>Online Live</strong></span>
      </div>
    </div>
  </div>
  <div class="eligibility-bar">
    <div>
      <p>Eligibility</p>
      <span>BSC &middot; MSC &middot; BCA &middot; MCA &middot; BBA &middot; MBA &middot; BCS &middot; MCS &middot; B-Pharmacy &middot; Bachelor of Engineering (All Branches)</span>
    </div>
    <a href="#contact" class="btn-gold">Apply Now</a>
  </div>
</section>

<!-- OFFER BANNER -->
<div class="offer-wrap">
  <div class="offer-banner">
    <div class="offer-left">
      <h2>Exciting Offer Just For You!</h2>
      <p>Buy <strong>"Microsoft Power BI"</strong> and get <strong>3 other courses absolutely FREE!</strong></p>
      <a href="#contact" class="btn-dark">Grab the Offer</a>
    </div>
    <div class="offer-right">
      <div class="old-price">Rs. 29,999/-</div>
      <div class="new-price">&#8377;14,999</div>
      <div class="emi-note">Only &middot; 2 Installments Available</div>
    </div>
  </div>
</div>

<!-- SERVICES -->
<section id="services">
  <div class="sec-header center">
    <span class="sec-tag">Services Provided</span>
    <h2 class="sec-title">Everything You Need, Under One Roof</h2>
  </div>
  <div class="services-grid">
    <div class="service-card"><div class="ico">&#128225;</div><h4>Live Training Sessions</h4></div>
    <div class="service-card"><div class="ico">&#127970;</div><h4>Corporate Level Training</h4></div>
    <div class="service-card"><div class="ico">&#128193;</div><h4>Portfolio Building Programs</h4></div>
    <div class="service-card"><div class="ico">&#127760;</div><h4>Career Portals Guidance</h4></div>
    <div class="service-card"><div class="ico">&#129504;</div><h4>Personality Development</h4></div>
    <div class="service-card"><div class="ico">&#127897;</div><h4>Mock Interviews</h4></div>
    <div class="service-card"><div class="ico">&#128161;</div><h4>Doubt Solving Sessions</h4></div>
    <div class="service-card"><div class="ico">&#128188;</div><h4>Internship Opportunities</h4></div>
  </div>
</section>

<!-- COMPANIES -->
<section id="companies">
  <div class="sec-header center">
    <span class="sec-tag">Our Students Work In</span>
    <h2 class="sec-title">Top Companies Hire Our Graduates</h2>
    <p class="sec-sub">Our alumni are placed in prestigious companies across the globe.</p>
  </div>
  <div class="companies-wrap">
    <div class="co-pill">Adobe</div>
    <div class="co-pill">Bosch</div>
    <div class="co-pill">Wipro</div>
    <div class="co-pill">PayPal</div>
    <div class="co-pill">Google</div>
    <div class="co-pill">Sony</div>
    <div class="co-pill">Genpact</div>
    <div class="co-pill">Microsoft</div>
    <div class="co-pill">TCS</div>
    <div class="co-pill">Tech Mahindra</div>
    <div class="co-pill">Ericsson</div>
    <div class="co-pill">HCL</div>
    <div class="co-pill">Amazon</div>
    <div class="co-pill">Saint-Gobain</div>
    <div class="co-pill">DHL</div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="sec-header">
    <span class="sec-tag">Contact Us</span>
    <h2 class="sec-title">Ready to Start Your Data Journey?</h2>
    <p class="sec-sub">Reach out today and take your first step towards a rewarding career in Data Analytics!</p>
  </div>
  <div class="contact-grid">
    <div class="contact-items">
      <div class="contact-row">
        <div class="c-icon">&#128222;</div>
        <div>
          <h4>Phone</h4>
          <p><a href="tel:+919309761016">+91 9309761016</a></p>
          <p><a href="tel:+919145166836">+91 9145166836</a></p>
        </div>
      </div>
      <div class="contact-row">
        <div class="c-icon">&#9993;</div>
        <div>
          <h4>Email</h4>
          <p><a href="mailto:analyzeitsolution@gmail.com">analyzeitsolution@gmail.com</a></p>
        </div>
      </div>
      <div class="contact-row">
        <div class="c-icon">&#128247;</div>
        <div>
          <h4>Instagram</h4>
          <p><a href="#">@analyzeit_solution</a></p>
        </div>
      </div>
      <div class="contact-row">
        <div class="c-icon">&#128205;</div>
        <div>
          <h4>Location</h4>
          <p>Pune, Maharashtra, India</p>
        </div>
      </div>
    </div>

    <div class="founder-card">
      <div class="f-avatar">S</div>
      <h3>Sairaj DK Shinde</h3>
      <div class="f-role">Founder &amp; CEO</div>
      <div class="f-details">
        <span>&#128222; <a href="tel:+919309761016">+91 9309761016</a> &nbsp;|&nbsp; <a href="tel:+919145166836">+91 9145166836</a></span>
        <span>&#9993; <a href="mailto:analyzeitsolution@gmail.com">analyzeitsolution@gmail.com</a></span>
        <span>&#128247; <a href="#">@analyzeit_solution</a></span>
      </div>
      <hr class="f-divider">
      <div class="f-office">
        <p>Corporate Office</p>
        <strong>Jamner | Pune, Maharashtra</strong>
      </div>
      <a href="mailto:analyzeitsolution@gmail.com" class="btn-gold" style="margin-top:26px; display:inline-block;">Send a Message</a>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">Analyze<span class="gold">IT</span> Solution</div>
  <p>We Visualize The World Of Data</p>
  <p style="margin-top:8px;">&#169; 2024 AnalyzeIT Solution. All rights reserved. | Pune, Maharashtra, India</p>
</footer>

</body>
</html>
