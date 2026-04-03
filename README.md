<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kamalesh E. | Commis Chef I — Western Cuisine & Garde Manger</title>
<link href="https://fonts.googleapis.com/css2?family=EB+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;}
:root{
  --navy:#1b2a45;
  --navy-mid:#243558;
  --gold:#9a7b3a;
  --gold-light:#c9a84c;
  --cream:#fdfbf7;
  --off:#f4f1eb;
  --border:#dcd6c8;
  --text:#2c2215;
  --text-mid:#5a4e3c;
  --text-light:#8a7d6a;
  --white:#ffffff;
}

html{scroll-behavior:smooth;}

body{
  font-family:'Lato',sans-serif;
  font-weight:300;
  background:var(--cream);
  color:var(--text);
  font-size:15px;
  line-height:1.7;
}

/* NAV */
nav{
  position:sticky;
  top:0;
  z-index:100;
  background:var(--navy);
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:0 60px;
  height:58px;
  border-bottom:2px solid var(--gold);
}
.nav-logo{
  font-family:'EB Garamond',serif;
  font-size:20px;
  color:var(--white);
  letter-spacing:0.06em;
}
.nav-logo span{color:var(--gold-light);font-style:italic;}
.nav-links{display:flex;gap:32px;}
.nav-links a{
  font-size:11px;
  font-weight:700;
  letter-spacing:0.2em;
  text-transform:uppercase;
  color:rgba(255,255,255,0.65);
  text-decoration:none;
  transition:color 0.2s;
}
.nav-links a:hover{color:var(--gold-light);}

/* HERO */
.hero{
  background:var(--navy);
  color:var(--white);
  padding:80px 0 0;
  overflow:hidden;
  position:relative;
}
.hero-inner{
  max-width:1080px;
  margin:0 auto;
  padding:0 60px;
  display:grid;
  grid-template-columns:1fr auto;
  gap:60px;
  align-items:end;
}
.hero-tag{
  font-size:11px;
  font-weight:700;
  letter-spacing:0.3em;
  text-transform:uppercase;
  color:var(--gold-light);
  margin-bottom:18px;
  display:flex;
  align-items:center;
  gap:12px;
}
.hero-tag::before{content:'';width:28px;height:1px;background:var(--gold-light);}
h1{
  font-family:'EB Garamond',serif;
  font-size:72px;
  font-weight:500;
  line-height:1;
  margin-bottom:10px;
  letter-spacing:-0.01em;
}
h1 em{color:var(--gold-light);}
.hero-subtitle{
  font-size:13px;
  font-weight:400;
  letter-spacing:0.18em;
  text-transform:uppercase;
  color:rgba(255,255,255,0.5);
  margin-bottom:36px;
}
.hero-contacts{display:flex;flex-direction:column;gap:10px;margin-bottom:0;}
.contact-row{
  display:flex;
  align-items:center;
  gap:10px;
  font-size:13px;
  color:rgba(255,255,255,0.6);
}
.contact-row .dot{
  width:5px;height:5px;border-radius:50%;
  background:var(--gold);flex-shrink:0;
}
.hero-meta{
  display:flex;
  flex-direction:column;
  gap:24px;
  padding-bottom:12px;
}
.meta-item label{
  display:block;
  font-size:9px;
  font-weight:700;
  letter-spacing:0.3em;
  text-transform:uppercase;
  color:var(--gold-light);
  margin-bottom:4px;
}
.meta-item .val{
  font-family:'EB Garamond',serif;
  font-size:18px;
  color:rgba(255,255,255,0.85);
}
.hero-bottom{
  background:var(--gold);
  height:5px;
  margin-top:56px;
}

/* SECTIONS */
.container{max-width:1080px;margin:0 auto;padding:0 60px;}

.section{padding:72px 0;}
.section+.section{border-top:1px solid var(--border);}

.section-header{
  display:flex;
  align-items:center;
  gap:20px;
  margin-bottom:48px;
}
.section-num{
  font-family:'EB Garamond',serif;
  font-size:13px;
  color:var(--gold);
  font-style:italic;
  flex-shrink:0;
}
.section-title{
  font-family:'EB Garamond',serif;
  font-size:28px;
  font-weight:500;
  color:var(--navy);
  letter-spacing:0.02em;
}
.section-line{flex:1;height:1px;background:var(--border);}

/* ABOUT */
.about-grid{
  display:grid;
  grid-template-columns:1fr 300px;
  gap:60px;
  align-items:start;
}
.about-text{
  font-size:15.5px;
  line-height:1.85;
  color:var(--text-mid);
}
.about-text p+p{margin-top:16px;}

.about-sidebar{}
.sidebar-box{
  background:var(--navy);
  color:var(--white);
  padding:28px 30px;
  margin-bottom:16px;
}
.sidebar-box h3{
  font-size:9px;
  font-weight:700;
  letter-spacing:0.3em;
  text-transform:uppercase;
  color:var(--gold-light);
  margin-bottom:14px;
}
.lang-list{display:flex;flex-direction:column;gap:8px;}
.lang-row{
  display:flex;
  justify-content:space-between;
  font-size:13px;
  border-bottom:1px solid rgba(255,255,255,0.08);
  padding-bottom:8px;
}
.lang-row:last-child{border-bottom:none;padding-bottom:0;}
.lang-row .lv{
  font-size:10px;
  font-weight:700;
  letter-spacing:0.1em;
  color:var(--gold-light);
}

/* EXPERIENCE */
.exp-list{display:flex;flex-direction:column;gap:0;}
.exp-item{
  display:grid;
  grid-template-columns:160px 1fr;
  gap:40px;
  padding:32px 0;
  border-bottom:1px solid var(--border);
}
.exp-item:first-child{border-top:1px solid var(--border);}
.exp-date{
  font-size:12px;
  font-weight:700;
  letter-spacing:0.08em;
  color:var(--gold);
  text-transform:uppercase;
  padding-top:4px;
  line-height:1.5;
}
.exp-current{
  display:inline-block;
  margin-top:6px;
  background:var(--gold);
  color:var(--white);
  font-size:9px;
  font-weight:700;
  letter-spacing:0.15em;
  text-transform:uppercase;
  padding:3px 8px;
}
.exp-role{
  font-family:'EB Garamond',serif;
  font-size:22px;
  font-weight:500;
  color:var(--navy);
  margin-bottom:4px;
}
.exp-company{
  font-size:12px;
  font-weight:700;
  letter-spacing:0.12em;
  text-transform:uppercase;
  color:var(--text-light);
  margin-bottom:16px;
}
.exp-bullets{list-style:none;display:flex;flex-direction:column;gap:7px;}
.exp-bullets li{
  font-size:14px;
  color:var(--text-mid);
  padding-left:18px;
  position:relative;
}
.exp-bullets li::before{
  content:'';
  position:absolute;left:0;top:10px;
  width:6px;height:1px;background:var(--gold);
}

/* SKILLS */
.skills-grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:40px 60px;
}
.skill-group h3{
  font-family:'EB Garamond',serif;
  font-size:19px;
  font-weight:500;
  color:var(--navy);
  margin-bottom:16px;
  padding-bottom:8px;
  border-bottom:1px solid var(--border);
}
.skill-tags{display:flex;flex-wrap:wrap;gap:8px;}
.skill-tag{
  font-size:11px;
  font-weight:700;
  letter-spacing:0.1em;
  text-transform:uppercase;
  padding:6px 14px;
  border:1px solid var(--border);
  color:var(--navy);
  background:var(--white);
  transition:all 0.2s;
}
.skill-tag:hover{background:var(--navy);color:var(--white);border-color:var(--navy);}

.prof-skills{margin-top:40px;}
.prof-skills h3{
  font-family:'EB Garamond',serif;
  font-size:19px;
  color:var(--navy);
  margin-bottom:20px;
  padding-bottom:8px;
  border-bottom:1px solid var(--border);
}
.skill-bars{display:grid;grid-template-columns:1fr 1fr;gap:16px 60px;}
.sb-item{}
.sb-label{
  display:flex;
  justify-content:space-between;
  font-size:12px;
  font-weight:700;
  letter-spacing:0.05em;
  text-transform:uppercase;
  color:var(--text-mid);
  margin-bottom:6px;
}
.sb-track{height:2px;background:var(--border);}
.sb-fill{height:100%;background:var(--navy);transition:width 1.2s ease;}

/* EDUCATION */
.edu-grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:24px;
}
.edu-card{
  padding:28px 28px 24px;
  border:1px solid var(--border);
  background:var(--white);
  border-top:3px solid var(--navy);
}
.edu-year{
  font-size:11px;
  font-weight:700;
  letter-spacing:0.15em;
  color:var(--gold);
  margin-bottom:10px;
}
.edu-degree{
  font-family:'EB Garamond',serif;
  font-size:18px;
  font-weight:500;
  color:var(--navy);
  margin-bottom:8px;
  line-height:1.3;
}
.edu-school{
  font-size:12.5px;
  color:var(--text-light);
  line-height:1.5;
}

/* SPECIALISATION */
.spec-grid{
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:1px;
  background:var(--border);
  border:1px solid var(--border);
}
.spec-card{
  background:var(--white);
  padding:32px 36px;
  display:flex;
  gap:20px;
  align-items:flex-start;
}
.spec-num{
  font-family:'EB Garamond',serif;
  font-size:40px;
  font-weight:300;
  color:var(--border);
  line-height:1;
  flex-shrink:0;
  margin-top:-4px;
}
.spec-text{
  font-size:14.5px;
  color:var(--text-mid);
  line-height:1.65;
}

/* GALLERY */
.gallery-intro{
  font-size:14.5px;
  color:var(--text-mid);
  margin-bottom:36px;
  max-width:600px;
  line-height:1.7;
}
.gallery-grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:3px;
}
.gallery-item{
  position:relative;
  overflow:hidden;
  background:var(--navy-mid);
  aspect-ratio:4/3;
  cursor:pointer;
}
.gallery-item.large{grid-column:span 2;}
.gallery-placeholder{
  width:100%;height:100%;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  gap:10px;
  background:linear-gradient(135deg,var(--navy) 0%,var(--navy-mid) 100%);
  transition:transform 0.35s ease;
}
.gallery-item:hover .gallery-placeholder{transform:scale(1.04);}
.gallery-icon{
  font-size:36px;
  opacity:0.35;
}
.gallery-caption{
  position:absolute;
  bottom:0;left:0;right:0;
  padding:14px 18px;
  background:linear-gradient(transparent,rgba(0,0,0,0.75));
  color:var(--white);
}
.gallery-caption h4{
  font-family:'EB Garamond',serif;
  font-size:16px;
  font-weight:500;
  margin-bottom:2px;
}
.gallery-caption p{
  font-size:11px;
  letter-spacing:0.08em;
  color:rgba(255,255,255,0.6);
  text-transform:uppercase;
}
.gallery-caption-tag{
  position:absolute;
  top:14px;right:14px;
  font-size:10px;
  font-weight:700;
  letter-spacing:0.15em;
  text-transform:uppercase;
  padding:4px 10px;
  background:var(--gold);
  color:var(--white);
}
.gallery-note{
  margin-top:20px;
  font-size:12.5px;
  color:var(--text-light);
  font-style:italic;
  text-align:center;
}

/* CONTACT */
.contact-section{
  background:var(--navy);
  color:var(--white);
  padding:72px 0;
}
.contact-section .section-title{color:var(--white);}
.contact-section .section-line{background:rgba(255,255,255,0.15);}
.contact-section .section-num{color:var(--gold-light);}
.contact-grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:60px;
  align-items:start;
}
.contact-info p{
  font-size:15px;
  color:rgba(255,255,255,0.6);
  margin-bottom:32px;
  line-height:1.7;
}
.contact-detail{
  display:flex;
  align-items:center;
  gap:14px;
  padding:14px 0;
  border-bottom:1px solid rgba(255,255,255,0.08);
  font-size:14px;
  color:rgba(255,255,255,0.8);
}
.contact-detail:first-of-type{border-top:1px solid rgba(255,255,255,0.08);}
.detail-label{
  font-size:10px;
  font-weight:700;
  letter-spacing:0.2em;
  text-transform:uppercase;
  color:var(--gold-light);
  width:80px;
  flex-shrink:0;
}

.contact-form{display:flex;flex-direction:column;gap:16px;}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:16px;}
.form-field{display:flex;flex-direction:column;gap:6px;}
.form-field label{
  font-size:10px;
  font-weight:700;
  letter-spacing:0.2em;
  text-transform:uppercase;
  color:rgba(255,255,255,0.5);
}
.form-field input,
.form-field textarea{
  background:rgba(255,255,255,0.06);
  border:1px solid rgba(255,255,255,0.12);
  color:var(--white);
  padding:11px 14px;
  font-family:'Lato',sans-serif;
  font-size:14px;
  font-weight:300;
  outline:none;
  transition:border 0.2s;
  resize:none;
  border-radius:0;
}
.form-field input::placeholder,
.form-field textarea::placeholder{color:rgba(255,255,255,0.25);}
.form-field input:focus,
.form-field textarea:focus{border-color:var(--gold-light);}
.btn-submit{
  background:var(--gold);
  color:var(--white);
  border:none;
  padding:13px 32px;
  font-family:'Lato',sans-serif;
  font-size:11px;
  font-weight:700;
  letter-spacing:0.2em;
  text-transform:uppercase;
  cursor:pointer;
  align-self:flex-start;
  transition:background 0.2s;
}
.btn-submit:hover{background:var(--gold-light);}
.form-success{
  display:none;
  background:rgba(154,123,58,0.2);
  border:1px solid var(--gold);
  padding:14px 20px;
  color:var(--gold-light);
  font-size:14px;
}

/* FOOTER */
footer{
  background:var(--navy-mid);
  padding:24px 60px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  border-top:1px solid rgba(255,255,255,0.06);
}
.footer-name{
  font-family:'EB Garamond',serif;
  font-size:17px;
  color:rgba(255,255,255,0.5);
  font-style:italic;
}
.footer-note{
  font-size:11px;
  color:rgba(255,255,255,0.3);
  letter-spacing:0.08em;
}

/* Responsive */
@media(max-width:820px){
  nav{padding:0 24px;}
  .nav-links{gap:16px;}
  .container{padding:0 24px;}
  h1{font-size:48px;}
  .hero-inner{grid-template-columns:1fr;gap:32px;}
  .about-grid{grid-template-columns:1fr;}
  .skills-grid{grid-template-columns:1fr;}
  .skill-bars{grid-template-columns:1fr;}
  .edu-grid{grid-template-columns:1fr;}
  .spec-grid{grid-template-columns:1fr;}
  .gallery-grid{grid-template-columns:1fr 1fr;}
  .gallery-item.large{grid-column:span 1;}
  .contact-grid{grid-template-columns:1fr;}
  .form-row{grid-template-columns:1fr;}
  footer{flex-direction:column;gap:8px;text-align:center;padding:20px 24px;}
  .exp-item{grid-template-columns:1fr;gap:8px;}
}
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo">Kamalesh <span>E.</span></div>
  <div class="nav-links">
    <a href="#about">About</a>
    <a href="#experience">Experience</a>
    <a href="#skills">Skills</a>
    <a href="#education">Education</a>
    <a href="#gallery">Gallery</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<!-- HERO -->
<section class="hero" id="top">
  <div class="hero-inner">
    <div>
      <div class="hero-tag">Culinary Professional · 4+ Years Experience</div>
      <h1>Kamalesh <em>E.</em></h1>
      <div class="hero-subtitle">Commis Chef I &nbsp;·&nbsp; Western Cuisine &amp; Garde Manger Specialist</div>
      <div class="hero-contacts">
        <div class="contact-row"><span class="dot"></span>Chennai, India</div>
        <div class="contact-row"><span class="dot"></span>+91 8925677645</div>
        <div class="contact-row"><span class="dot"></span>Kamaleshekamalesh360@gmail.com</div>
      </div>
    </div>
    <div class="hero-meta">
      <div class="meta-item">
        <label>Date of Birth</label>
        <div class="val">29 December 2001</div>
      </div>
      <div class="meta-item">
        <label>Nationality</label>
        <div class="val">Indian</div>
      </div>
      <div class="meta-item">
        <label>Current Role</label>
        <div class="val">Le Royal Meridien</div>
      </div>
    </div>
  </div>
  <div class="hero-bottom"></div>
</section>

<!-- ABOUT -->
<section class="section" id="about">
  <div class="container">
    <div class="section-header">
      <span class="section-num">01</span>
      <h2 class="section-title">Professional Profile</h2>
      <div class="section-line"></div>
    </div>
    <div class="about-grid">
      <div class="about-text">
        <p>Dedicated and passionate Commis Chef I with over 4 years of progressive experience in luxury five-star hotel kitchens across Chennai, India. Specialised in Western Cuisine and Garde Manger, with demonstrated expertise in continental food production, cold kitchen management, and high-volume banquet service.</p>
        <p>Currently contributing to the kitchen brigade at Le Royal Meridien, with prior roles at The Leela Palace Chennai and The Residency Towers. Holds a Diploma in Food Production from a government-accredited hotel management institute.</p>
        <p>Committed to maintaining the highest standards of food quality, hygiene, and kitchen efficiency. Seeking an opportunity to grow within a European luxury hospitality environment.</p>
      </div>
      <div class="about-sidebar">
        <div class="sidebar-box">
          <h3>Languages</h3>
          <div class="lang-list">
            <div class="lang-row">English <span class="lv">Proficient</span></div>
            <div class="lang-row">Tamil <span class="lv">Native</span></div>
            <div class="lang-row">Hindi <span class="lv">Conversational</span></div>
          </div>
        </div>
        <div class="sidebar-box" style="background:var(--gold);">
          <h3 style="color:rgba(255,255,255,0.75);">References</h3>
          <p style="font-family:'EB Garamond',serif;font-style:italic;font-size:15px;color:rgba(255,255,255,0.9);line-height:1.6;">Professional references available upon request.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section class="section" id="experience">
  <div class="container">
    <div class="section-header">
      <span class="section-num">02</span>
      <h2 class="section-title">Work Experience</h2>
      <div class="section-line"></div>
    </div>
    <div class="exp-list">

      <div class="exp-item">
        <div>
          <div class="exp-date">Aug 2025<br>Present</div>
          <div class="exp-current">Current</div>
        </div>
        <div>
          <div class="exp-role">Commis Chef I — Western Cuisine</div>
          <div class="exp-company">Le Royal Meridien · Chennai, India</div>
          <ul class="exp-bullets">
            <li>Execute high-quality Western cuisine dishes as part of the main kitchen brigade in a 5-star international hotel</li>
            <li>Manage mise en place, station setup, and food preparation for à la carte and banquet services</li>
            <li>Maintain strict HACCP food safety and hygiene standards across all food production areas</li>
            <li>Support senior chefs in menu preparation, plating consistency, and kitchen workflow optimisation</li>
            <li>Collaborate effectively with a multicultural team during high-pressure service periods</li>
          </ul>
        </div>
      </div>

      <div class="exp-item">
        <div>
          <div class="exp-date">Mar 2024<br>Aug 2025</div>
        </div>
        <div>
          <div class="exp-role">Commis Chef II — Western Cuisine</div>
          <div class="exp-company">The Leela Palace Chennai · India</div>
          <ul class="exp-bullets">
            <li>Prepared and presented Western cuisine dishes in line with the luxury standards of a leading 5-star property</li>
            <li>Assisted in daily kitchen operations including stock management, portion control, and quality checks</li>
            <li>Contributed to smooth service delivery during large-scale events and banquet operations</li>
            <li>Demonstrated strong time management to ensure timely preparation and plating of all dishes</li>
            <li>Received recognition for cleanliness, reliability, and consistent food quality</li>
          </ul>
        </div>
      </div>

      <div class="exp-item">
        <div>
          <div class="exp-date">Sep 2021<br>Mar 2023</div>
        </div>
        <div>
          <div class="exp-role">Commis Chef III — Western Cuisine &amp; Garde Manger</div>
          <div class="exp-company">The Residency Towers · Chennai, India</div>
          <ul class="exp-bullets">
            <li>Handled cold kitchen (Garde Manger) and Western cuisine stations in a reputed city hotel</li>
            <li>Prepared salads, cold appetisers, terrines, canapés, and buffet cold displays</li>
            <li>Worked alongside senior chefs to develop foundational skills in sauces, stocks, and classical techniques</li>
            <li>Ensured all cold kitchen output met presentation and hygiene standards</li>
          </ul>
        </div>
      </div>

      <div class="exp-item">
        <div>
          <div class="exp-date">Dec 2020<br>Apr 2021</div>
        </div>
        <div>
          <div class="exp-role">Industrial Training — Kitchen Operations</div>
          <div class="exp-company">The Residency Towers · Chennai, India</div>
          <ul class="exp-bullets">
            <li>Completed structured training covering Western, Garde Manger, and Pastry kitchen sections</li>
            <li>Gained practical knowledge in bulk food production, equipment handling, and kitchen safety protocols</li>
          </ul>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- SKILLS -->
<section class="section" id="skills" style="background:var(--off);">
  <div class="container">
    <div class="section-header">
      <span class="section-num">03</span>
      <h2 class="section-title">Skills &amp; Competencies</h2>
      <div class="section-line"></div>
    </div>
    <div class="skills-grid">
      <div class="skill-group">
        <h3>Core Culinary Competencies</h3>
        <div class="skill-tags">
          <div class="skill-tag">Western Cuisine</div>
          <div class="skill-tag">Garde Manger</div>
          <div class="skill-tag">Continental Cooking</div>
          <div class="skill-tag">Mise en Place</div>
          <div class="skill-tag">Banquet Service</div>
          <div class="skill-tag">Cold Kitchen</div>
          <div class="skill-tag">Stock Management</div>
          <div class="skill-tag">HACCP</div>
        </div>
      </div>
      <div class="skill-group">
        <h3>Specialisations</h3>
        <div class="skill-tags">
          <div class="skill-tag">Sauces &amp; Stocks</div>
          <div class="skill-tag">Terrines</div>
          <div class="skill-tag">Canapés</div>
          <div class="skill-tag">Cold Platters</div>
          <div class="skill-tag">Buffet Displays</div>
          <div class="skill-tag">À La Carte</div>
          <div class="skill-tag">Grills</div>
          <div class="skill-tag">Portion Control</div>
        </div>
      </div>
    </div>
    <div class="prof-skills">
      <h3>Professional Skills</h3>
      <div class="skill-bars" id="skillBars">
        <div class="sb-item">
          <div class="sb-label"><span>Team Collaboration</span></div>
          <div class="sb-track"><div class="sb-fill" data-w="95" style="width:0%"></div></div>
        </div>
        <div class="sb-item">
          <div class="sb-label"><span>Time Management</span></div>
          <div class="sb-track"><div class="sb-fill" data-w="90" style="width:0%"></div></div>
        </div>
        <div class="sb-item">
          <div class="sb-label"><span>Cleanliness &amp; Hygiene</span></div>
          <div class="sb-track"><div class="sb-fill" data-w="97" style="width:0%"></div></div>
        </div>
        <div class="sb-item">
          <div class="sb-label"><span>Adaptability</span></div>
          <div class="sb-track"><div class="sb-fill" data-w="88" style="width:0%"></div></div>
        </div>
        <div class="sb-item">
          <div class="sb-label"><span>Communication</span></div>
          <div class="sb-track"><div class="sb-fill" data-w="83" style="width:0%"></div></div>
        </div>
        <div class="sb-item">
          <div class="sb-label"><span>Passion for Quality</span></div>
          <div class="sb-track"><div class="sb-fill" data-w="99" style="width:0%"></div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- EDUCATION -->
<section class="section" id="education">
  <div class="container">
    <div class="section-header">
      <span class="section-num">04</span>
      <h2 class="section-title">Education &amp; Qualifications</h2>
      <div class="section-line"></div>
    </div>
    <div class="edu-grid">
      <div class="edu-card">
        <div class="edu-year">2019 — 2020</div>
        <div class="edu-degree">Diploma in Food Production</div>
        <div class="edu-school">State Institute of Hotel Management and Catering Technology (SIHMCT), Trichy, Tamil Nadu</div>
      </div>
      <div class="edu-card">
        <div class="edu-year">2019</div>
        <div class="edu-degree">Higher Secondary Certificate (HSC)</div>
        <div class="edu-school">Government Higher Secondary School, Thiruchitrambalam, Tamil Nadu<br><br>Score: 68%</div>
      </div>
      <div class="edu-card">
        <div class="edu-year">2017</div>
        <div class="edu-degree">Secondary School Leaving Certificate (SSLC)</div>
        <div class="edu-school">Government Higher Secondary School, Thiruchitrambalam, Tamil Nadu<br><br>Score: 70%</div>
      </div>
    </div>
  </div>
</section>

<!-- SPECIALISATION -->
<section class="section" style="background:var(--off);">
  <div class="container">
    <div class="section-header">
      <span class="section-num">05</span>
      <h2 class="section-title">Areas of Specialisation</h2>
      <div class="section-line"></div>
    </div>
    <div class="spec-grid">
      <div class="spec-card">
        <div class="spec-num">01</div>
        <div class="spec-text">Continental and Western European cuisine — sauces, stocks, grills, and classical cooking techniques</div>
      </div>
      <div class="spec-card">
        <div class="spec-num">02</div>
        <div class="spec-text">Garde Manger / Cold Kitchen — salads, terrines, cold platters, canapés, and buffet cold displays</div>
      </div>
      <div class="spec-card">
        <div class="spec-num">03</div>
        <div class="spec-text">Luxury hotel kitchen environment — à la carte and banquet production at 5-star level</div>
      </div>
      <div class="spec-card">
        <div class="spec-num">04</div>
        <div class="spec-text">Food safety and HACCP compliance in high-volume professional kitchen settings</div>
      </div>
    </div>
  </div>
</section>

<!-- GALLERY -->
<section class="section" id="gallery">
  <div class="container">
    <div class="section-header">
      <span class="section-num">06</span>
      <h2 class="section-title">Portfolio &amp; Gallery</h2>
      <div class="section-line"></div>
    </div>
    <p class="gallery-intro">A showcase of culinary work, kitchen craft, and fine dining presentations. Upload your own photos to personalise this section.</p>
    <div class="gallery-grid">

      <div class="gallery-item large">
        <div class="gallery-placeholder">
          <div class="gallery-icon">🍽</div>
        </div>
        <div class="gallery-caption-tag">Featured</div>
        <div class="gallery-caption">
          <h4>Western Cuisine — Fine Dining Plate</h4>
          <p>Le Royal Meridien · Chennai</p>
        </div>
      </div>

      <div class="gallery-item">
        <div class="gallery-placeholder" style="background:linear-gradient(135deg,#243558,#1b2a45);">
          <div class="gallery-icon">🥗</div>
        </div>
        <div class="gallery-caption">
          <h4>Garde Manger — Cold Display</h4>
          <p>Buffet Service</p>
        </div>
      </div>

      <div class="gallery-item">
        <div class="gallery-placeholder" style="background:linear-gradient(135deg,#3d2a10,#5c3d1e);">
          <div class="gallery-icon">🥩</div>
        </div>
        <div class="gallery-caption">
          <h4>Grill Station — À La Carte</h4>
          <p>The Leela Palace</p>
        </div>
      </div>

      <div class="gallery-item">
        <div class="gallery-placeholder" style="background:linear-gradient(135deg,#1a3020,#243558);">
          <div class="gallery-icon">🫙</div>
        </div>
        <div class="gallery-caption">
          <h4>Terrines &amp; Cold Starters</h4>
          <p>Garde Manger Specialisation</p>
        </div>
      </div>

      <div class="gallery-item large">
        <div class="gallery-placeholder" style="background:linear-gradient(135deg,#2a1b3d,#1b2a45);">
          <div class="gallery-icon">🎂</div>
        </div>
        <div class="gallery-caption">
          <h4>Banquet Service — Large Scale Event</h4>
          <p>The Residency Towers · Chennai</p>
        </div>
      </div>

      <div class="gallery-item">
        <div class="gallery-placeholder" style="background:linear-gradient(135deg,#3d1a10,#243558);">
          <div class="gallery-icon">🫕</div>
        </div>
        <div class="gallery-caption">
          <h4>Sauce &amp; Stock Preparation</h4>
          <p>Classical French Techniques</p>
        </div>
      </div>

    </div>
    <p class="gallery-note">💡 To personalise this gallery, replace the placeholder tiles with your own food photography.</p>
  </div>
</section>

<!-- CONTACT -->
<section class="contact-section" id="contact">
  <div class="container">
    <div class="section-header">
      <span class="section-num">07</span>
      <h2 class="section-title">Get in Touch</h2>
      <div class="section-line"></div>
    </div>
    <div class="contact-grid">
      <div class="contact-info">
        <p>Open to exciting opportunities in luxury hospitality environments, particularly within European fine dining and 5-star hotel kitchens. Feel free to reach out for collaboration or employment enquiries.</p>
        <div class="contact-detail">
          <span class="detail-label">Phone</span>
          +91 8925677645
        </div>
        <div class="contact-detail">
          <span class="detail-label">Email</span>
          Kamaleshekamalesh360@gmail.com
        </div>
        <div class="contact-detail">
          <span class="detail-label">Location</span>
          Chennai, India
        </div>
        <div class="contact-detail">
          <span class="detail-label">Available</span>
          Open to Opportunities
        </div>
      </div>
      <div>
        <form class="contact-form" onsubmit="submitForm(event)">
          <div class="form-row">
            <div class="form-field">
              <label>Your Name</label>
              <input type="text" placeholder="John Smith" required>
            </div>
            <div class="form-field">
              <label>Your Email</label>
              <input type="email" placeholder="john@hotel.com" required>
            </div>
          </div>
          <div class="form-field">
            <label>Subject</label>
            <input type="text" placeholder="Employment Enquiry" required>
          </div>
          <div class="form-field">
            <label>Message</label>
            <textarea rows="5" placeholder="Write your message here..." required></textarea>
          </div>
          <button class="btn-submit" type="submit">Send Message</button>
          <div class="form-success" id="formSuccess">
            ✓ Thank you — your message has been sent. Kamalesh will get back to you shortly.
          </div>
        </form>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-name">Kamalesh E. — Commis Chef I</div>
  <div class="footer-note">Western Cuisine &amp; Garde Manger Specialist · Chennai, India</div>
</footer>

<script>
// Animate skill bars on scroll
(function(){
  var bars = document.querySelectorAll('.sb-fill');
  var animated = false;
  function animateBars(){
    if(animated) return;
    var section = document.getElementById('skillBars');
    if(!section) return;
    var rect = section.getBoundingClientRect();
    if(rect.top < window.innerHeight - 80){
      animated = true;
      bars.forEach(function(b){
        b.style.width = b.getAttribute('data-w') + '%';
      });
    }
  }
  window.addEventListener('scroll', animateBars);
  animateBars();
})();

// Contact form
function submitForm(e){
  e.preventDefault();
  var btn = e.target.querySelector('.btn-submit');
  btn.textContent = 'Sending...';
  btn.disabled = true;
  setTimeout(function(){
    e.target.style.display = 'none';
    document.getElementById('formSuccess').style.display = 'block';
  }, 900);
}
</script>
</body>
</html># KAMALESH-RESUME
