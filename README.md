<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Daniel Makki — Transformational Leader</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Manrope:wght@300;400;500;600;700&display=swap" rel="stylesheet"/>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
--ink:#0A0E1A;
--ink2:#1C2135;
--gold:#B8933A;
--gold2:#D4AC5A;
--gold3:#F0CC80;
--goldpale:#FBF5E8;
--cream:#F7F5F0;
--white:#FFFFFF;
--muted:#6B7280;
--light:#9CA3AF;
--border:rgba(10,14,26,0.08);
--borderl:rgba(10,14,26,0.05);
}
html{scroll-behavior:smooth}
body{font-family:'Manrope',sans-serif;background:var(--cream);color:var(--ink);line-height:1.7;overflow-x:hidden}

/* SCROLLBAR */
::-webkit-scrollbar{width:4px}
::-webkit-scrollbar-track{background:transparent}
::-webkit-scrollbar-thumb{background:var(--gold);border-radius:2px}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:200;height:68px;display:flex;align-items:center;justify-content:space-between;padding:0 4rem;transition:all 0.4s}
nav.scrolled{background:rgba(247,245,240,0.96);backdrop-filter:blur(16px);border-bottom:1px solid var(--border)}
.nav-brand{display:flex;align-items:center;gap:12px;text-decoration:none}
.nav-monogram{width:36px;height:36px;background:var(--ink);border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:14px;color:var(--gold3);letter-spacing:0.05em}
.nav-name{font-size:0.88rem;font-weight:700;color:var(--ink);letter-spacing:0.04em;text-transform:uppercase}
.nav-links{display:flex;gap:2.5rem;list-style:none}
.nav-links a{font-size:0.78rem;font-weight:600;text-decoration:none;color:var(--muted);letter-spacing:0.1em;text-transform:uppercase;transition:color 0.2s;position:relative}
.nav-links a::after{content:'';position:absolute;bottom:-4px;left:0;right:0;height:1px;background:var(--gold);transform:scaleX(0);transition:transform 0.3s}
.nav-links a:hover{color:var(--ink)}
.nav-links a:hover::after{transform:scaleX(1)}
.nav-cta{font-size:0.78rem;font-weight:700;text-decoration:none;color:var(--gold);border:1.5px solid var(--gold);padding:0.5rem 1.25rem;border-radius:2px;letter-spacing:0.08em;text-transform:uppercase;transition:all 0.25s}
.nav-cta:hover{background:var(--gold);color:var(--ink)}

/* HERO */
.hero{min-height:100vh;background:var(--ink);display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden;padding:8rem 4rem 6rem}
#heroCanvas{position:absolute;inset:0;opacity:0.6}
.hero-content{position:relative;z-index:2;max-width:900px;text-align:center}
.hero-badge{display:inline-flex;align-items:center;gap:8px;font-size:0.7rem;font-weight:700;letter-spacing:0.2em;text-transform:uppercase;color:var(--gold);border:1px solid rgba(184,147,58,0.3);padding:0.4rem 1.2rem;border-radius:20px;margin-bottom:2.5rem;backdrop-filter:blur(4px)}
.hero-badge-dot{width:6px;height:6px;border-radius:50%;background:var(--gold);animation:pulse 2s ease-in-out infinite}
@keyframes pulse{0%,100%{opacity:0.4;transform:scale(0.8)}50%{opacity:1;transform:scale(1.2)}}
.hero-title{font-family:'Playfair Display',serif;font-size:clamp(3.5rem,8vw,7rem);color:#fff;line-height:1.0;letter-spacing:-0.02em;margin-bottom:1.5rem}
.hero-title .line2{display:block;font-style:italic;color:var(--gold3)}
.hero-sub{font-size:clamp(1rem,1.8vw,1.15rem);color:rgba(255,255,255,0.5);font-weight:300;max-width:580px;margin:0 auto 3rem;line-height:1.9;letter-spacing:0.01em}
.hero-actions{display:flex;align-items:center;justify-content:center;gap:1.25rem;flex-wrap:wrap}
.btn-primary{display:inline-flex;align-items:center;gap:8px;background:var(--gold);color:var(--ink);font-weight:700;font-size:0.85rem;text-decoration:none;padding:1rem 2.25rem;border-radius:2px;letter-spacing:0.06em;text-transform:uppercase;transition:all 0.25s}
.btn-primary:hover{background:var(--gold3);transform:translateY(-2px)}
.btn-outline{display:inline-flex;align-items:center;gap:8px;color:rgba(255,255,255,0.7);font-weight:600;font-size:0.85rem;text-decoration:none;padding:1rem 2.25rem;border-radius:2px;border:1px solid rgba(255,255,255,0.2);letter-spacing:0.06em;text-transform:uppercase;transition:all 0.25s}
.btn-outline:hover{color:#fff;border-color:rgba(255,255,255,0.5)}
.hero-stats{display:flex;align-items:center;justify-content:center;gap:3rem;margin-top:5rem;padding-top:3rem;border-top:1px solid rgba(255,255,255,0.07)}
.hero-stat-num{font-family:'Playfair Display',serif;font-size:2.2rem;color:#fff;font-weight:700;display:block;line-height:1}
.hero-stat-label{font-size:0.7rem;font-weight:600;color:rgba(255,255,255,0.35);letter-spacing:0.14em;text-transform:uppercase;margin-top:6px;display:block}
.hero-stat-divider{width:1px;height:40px;background:rgba(255,255,255,0.1)}
.scroll-indicator{position:absolute;bottom:2.5rem;left:50%;transform:translateX(-50%);display:flex;flex-direction:column;align-items:center;gap:8px}
.scroll-line{width:1px;height:50px;background:linear-gradient(to bottom,var(--gold),transparent);animation:scrollAnim 1.8s ease-in-out infinite}
@keyframes scrollAnim{0%{opacity:0;transform:scaleY(0);transform-origin:top}50%{opacity:1;transform:scaleY(1)}100%{opacity:0;transform:scaleY(0);transform-origin:bottom}}
.scroll-label{font-size:0.62rem;letter-spacing:0.2em;text-transform:uppercase;color:rgba(255,255,255,0.2)}

/* SECTIONS */
section{padding:7rem 4rem}
.container{max-width:1100px;margin:0 auto}
.eyebrow{font-size:0.68rem;font-weight:700;letter-spacing:0.22em;text-transform:uppercase;color:var(--gold);margin-bottom:0.75rem;display:flex;align-items:center;gap:10px}
.eyebrow::before{content:'';display:block;width:24px;height:1px;background:var(--gold)}
.section-headline{font-family:'Playfair Display',serif;font-size:clamp(2rem,4vw,3.2rem);color:var(--ink);line-height:1.12;margin-bottom:1.25rem;letter-spacing:-0.01em}
.section-headline em{font-style:italic;color:var(--gold)}
.reveal{opacity:0;transform:translateY(30px);transition:opacity 0.7s ease,transform 0.7s ease}
.reveal.visible{opacity:1;transform:translateY(0)}

/* ABOUT */
#about{background:var(--white)}
.about-wrap{display:grid;grid-template-columns:1fr 1.1fr;gap:6rem;align-items:center}
.about-left{position:relative}
.portrait-frame{position:relative;width:100%;max-width:420px}
.portrait-inner{width:100%;aspect-ratio:3/4;background:var(--ink2);border-radius:3px;overflow:hidden;position:relative;display:flex;align-items:center;justify-content:center}
.portrait-grid{position:absolute;inset:0;background-image:linear-gradient(rgba(184,147,58,0.07) 1px,transparent 1px),linear-gradient(90deg,rgba(184,147,58,0.07) 1px,transparent 1px);background-size:28px 28px}
.portrait-initials{font-family:'Playfair Display',serif;font-size:9rem;color:rgba(255,255,255,0.04);position:absolute;user-select:none;letter-spacing:-0.05em}
.portrait-center{position:relative;text-align:center;padding:2.5rem}
.portrait-icon-big{font-size:4rem;margin-bottom:1.25rem;display:block}
.portrait-quote{font-family:'Playfair Display',serif;font-style:italic;color:var(--gold2);font-size:1rem;line-height:1.7}
.frame-accent{position:absolute;bottom:-16px;right:-16px;width:55%;height:55%;border:2px solid var(--gold);border-radius:2px;z-index:-1}
.frame-accent2{position:absolute;top:-10px;left:-10px;width:30%;height:30%;border-top:2px solid rgba(184,147,58,0.3);border-left:2px solid rgba(184,147,58,0.3)}
.about-right p{color:var(--muted);font-size:1.05rem;line-height:1.85;margin-bottom:1.25rem}
.about-tags{display:flex;flex-wrap:wrap;gap:8px;margin-top:2rem}
.tag{font-size:0.75rem;font-weight:600;padding:0.4rem 1rem;border-radius:20px;background:var(--goldpale);color:#7A5C1A;border:1px solid rgba(184,147,58,0.2);letter-spacing:0.03em}
.about-deco-line{width:48px;height:3px;background:var(--gold);margin-bottom:2rem;border-radius:2px}

/* PHILOSOPHY */
#philosophy{background:var(--cream)}
.philosophy-intro{color:var(--muted);font-size:1.05rem;max-width:600px;margin-bottom:4rem;line-height:1.9}
.pillars{display:grid;grid-template-columns:repeat(2,1fr);gap:1.5px;background:var(--border)}
.pillar{background:var(--white);padding:2.5rem 2rem;position:relative;overflow:hidden;transition:all 0.3s}
.pillar:hover{background:var(--ink);transform:none}
.pillar:hover .pillar-num{color:rgba(184,147,58,0.15)}
.pillar:hover .pillar-title{color:#fff}
.pillar:hover .pillar-text{color:rgba(255,255,255,0.55)}
.pillar:hover .pillar-icon-wrap{background:rgba(184,147,58,0.15);color:var(--gold2)}
.pillar-num{font-family:'Playfair Display',serif;font-size:5rem;color:rgba(10,14,26,0.04);position:absolute;top:1rem;right:1.5rem;line-height:1;user-select:none;transition:color 0.3s}
.pillar-icon-wrap{width:48px;height:48px;background:var(--goldpale);border-radius:3px;display:flex;align-items:center;justify-content:center;font-size:1.4rem;margin-bottom:1.25rem;transition:all 0.3s;color:var(--gold)}
.pillar-title{font-weight:700;font-size:1.05rem;color:var(--ink);margin-bottom:0.6rem;transition:color 0.3s}
.pillar-text{font-size:0.9rem;color:var(--muted);line-height:1.75;transition:color 0.3s}
.manifesto{margin-top:3rem;background:var(--ink);padding:4rem;border-radius:3px;position:relative;overflow:hidden}
.manifesto-bg{position:absolute;inset:0;background-image:repeating-linear-gradient(-45deg,rgba(184,147,58,0.03) 0,rgba(184,147,58,0.03) 1px,transparent 0,transparent 50%);background-size:20px 20px}
.manifesto blockquote{position:relative;font-family:'Playfair Display',serif;font-size:clamp(1.2rem,2.2vw,1.6rem);font-style:italic;color:rgba(255,255,255,0.85);line-height:1.6;max-width:820px}
.manifesto blockquote::before{content:'\201C';font-size:6rem;color:rgba(184,147,58,0.12);position:absolute;top:-2rem;left:-1.5rem;line-height:1;font-family:'Playfair Display',serif}
.manifesto cite{display:block;margin-top:1.5rem;font-style:normal;font-family:'Manrope',sans-serif;font-size:0.78rem;font-weight:700;color:var(--gold);letter-spacing:0.15em;text-transform:uppercase}

/* SKILLS */
#skills{background:var(--white)}
.skills-wrap{display:grid;grid-template-columns:1fr 1fr;gap:5rem;align-items:center}
.skills-left{}
.skill-bar-label{display:flex;justify-content:space-between;margin-bottom:6px}
.skill-name{font-size:0.85rem;font-weight:600;color:var(--ink)}
.skill-pct{font-size:0.78rem;font-weight:700;color:var(--gold)}
.skill-track{height:3px;background:var(--border);border-radius:2px;margin-bottom:1.5rem;overflow:hidden}
.skill-fill{height:100%;background:linear-gradient(to right,var(--gold),var(--gold3));border-radius:2px;width:0;transition:width 1.2s cubic-bezier(0.4,0,0.2,1)}
.skills-right{position:relative}
.radar-wrap{width:100%;max-width:360px;margin:0 auto}
canvas#radar{width:100%;height:auto}

/* JOURNEY */
#journey{background:var(--cream)}
.timeline{position:relative;padding-left:3rem}
.timeline::before{content:'';position:absolute;left:0;top:0;bottom:0;width:1px;background:linear-gradient(to bottom,var(--gold),rgba(184,147,58,0.1))}
.timeline-item{position:relative;margin-bottom:3rem;padding-left:1.5rem}
.timeline-dot{position:absolute;left:-3rem;top:4px;width:14px;height:14px;border-radius:50%;background:var(--white);border:2px solid var(--gold);z-index:1;transition:all 0.3s}
.timeline-item:hover .timeline-dot{background:var(--gold);transform:scale(1.3)}
.timeline-year{font-size:0.68rem;font-weight:700;letter-spacing:0.18em;text-transform:uppercase;color:var(--gold);margin-bottom:0.4rem}
.timeline-title{font-weight:700;font-size:1.05rem;color:var(--ink);margin-bottom:0.3rem}
.timeline-org{font-size:0.85rem;color:var(--muted);margin-bottom:0.5rem;font-weight:500}
.timeline-desc{font-size:0.9rem;color:var(--muted);line-height:1.75}
.timeline-chip{display:inline-block;margin-top:0.6rem;font-size:0.7rem;font-weight:700;background:var(--goldpale);color:#7A5C1A;border:1px solid rgba(184,147,58,0.2);padding:0.2rem 0.7rem;border-radius:10px;letter-spacing:0.05em}

/* ACHIEVEMENTS */
#achievements{background:var(--white)}
.achievements-header{display:flex;justify-content:space-between;align-items:flex-end;margin-bottom:3rem}
.achiev-grid{display:grid;grid-template-columns:1.4fr 1fr 1fr;gap:1.25rem}
.achiev-card{background:var(--cream);border:1px solid var(--border);border-radius:3px;padding:2rem 1.75rem;transition:all 0.3s;position:relative;overflow:hidden}
.achiev-card::before{content:'';position:absolute;bottom:0;left:0;right:0;height:2px;background:linear-gradient(to right,var(--gold),var(--gold3));transform:scaleX(0);transform-origin:left;transition:transform 0.4s}
.achiev-card:hover{transform:translateY(-4px);border-color:rgba(184,147,58,0.3);background:var(--white)}
.achiev-card:hover::before{transform:scaleX(1)}
.achiev-card.hero-card{grid-column:span 1;background:var(--ink);border-color:transparent}
.achiev-card.hero-card .achiev-icon-box{background:rgba(184,147,58,0.15);color:var(--gold2)}
.achiev-card.hero-card .achiev-title{color:#fff}
.achiev-card.hero-card .achiev-desc{color:rgba(255,255,255,0.5)}
.achiev-card.hero-card .achiev-chip{color:var(--gold2);background:rgba(184,147,58,0.15);border-color:rgba(184,147,58,0.25)}
.achiev-icon-box{width:44px;height:44px;background:var(--goldpale);border-radius:3px;display:flex;align-items:center;justify-content:center;font-size:1.25rem;margin-bottom:1.25rem;color:var(--gold)}
.achiev-title{font-weight:700;font-size:0.95rem;color:var(--ink);margin-bottom:0.4rem;line-height:1.4}
.achiev-desc{font-size:0.85rem;color:var(--muted);line-height:1.7}
.achiev-chip{display:inline-block;margin-top:0.75rem;font-size:0.68rem;font-weight:700;background:var(--goldpale);color:#7A5C1A;border:1px solid rgba(184,147,58,0.18);padding:0.2rem 0.65rem;border-radius:10px;letter-spacing:0.07em;text-transform:uppercase}

/* CONTACT */
#contact{background:var(--ink);position:relative;overflow:hidden}
.contact-bg-text{position:absolute;bottom:-4rem;right:-2rem;font-family:'Playfair Display',serif;font-size:14rem;color:rgba(255,255,255,0.015);user-select:none;line-height:1;font-style:italic}
#contact .eyebrow{color:var(--gold)}
#contact .section-headline{color:#fff}
.contact-layout{display:grid;grid-template-columns:1fr 1fr;gap:5rem;align-items:start;margin-top:3.5rem}
.contact-intro{color:rgba(255,255,255,0.5);font-size:1rem;line-height:1.9;margin-bottom:2.5rem}
.contact-links{display:flex;flex-direction:column;gap:1rem}
.contact-link{display:flex;align-items:center;gap:1rem;padding:1.25rem 1.5rem;background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.08);border-radius:3px;text-decoration:none;transition:all 0.25s;group:true}
.contact-link:hover{background:rgba(255,255,255,0.07);border-color:rgba(184,147,58,0.3);transform:translateX(4px)}
.contact-link-icon{width:40px;height:40px;background:rgba(184,147,58,0.12);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:1.1rem;flex-shrink:0}
.contact-link-label{font-size:0.68rem;font-weight:700;letter-spacing:0.14em;text-transform:uppercase;color:rgba(255,255,255,0.3);margin-bottom:2px}
.contact-link-val{font-size:0.92rem;font-weight:600;color:rgba(255,255,255,0.8)}
.contact-form{display:flex;flex-direction:column;gap:1rem}
.form-row-2{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
.contact-form input,.contact-form textarea,.contact-form select{width:100%;background:rgba(255,255,255,0.05);border:1px solid rgba(255,255,255,0.1);border-radius:2px;padding:0.85rem 1.1rem;color:#fff;font-family:'Manrope',sans-serif;font-size:0.9rem;outline:none;transition:border-color 0.2s}
.contact-form input::placeholder,.contact-form textarea::placeholder{color:rgba(255,255,255,0.25)}
.contact-form input:focus,.contact-form textarea:focus{border-color:rgba(184,147,58,0.5)}
.contact-form textarea{min-height:130px;resize:vertical}
.btn-send{align-self:flex-start;background:var(--gold);color:var(--ink);font-family:'Manrope',sans-serif;font-weight:700;font-size:0.82rem;padding:0.9rem 2.2rem;border:none;border-radius:2px;cursor:pointer;letter-spacing:0.1em;text-transform:uppercase;transition:all 0.25s}
.btn-send:hover{background:var(--gold3);transform:translateY(-2px)}
#form-success{color:var(--gold2);font-size:0.85rem;display:none;padding:0.75rem 0;font-weight:500}

/* FOOTER */
footer{background:#050810;text-align:center;padding:2.5rem 2rem;color:rgba(255,255,255,0.15);font-size:0.78rem;letter-spacing:0.06em}
footer strong{color:var(--gold);font-weight:600}

/* RESPONSIVE */
@media(max-width:900px){
  nav{padding:0 1.5rem}
  .nav-links,.nav-cta{display:none}
  section{padding:5rem 1.5rem}
  .hero{padding:7rem 1.5rem 5rem}
  .hero-stats{gap:1.5rem}
  .about-wrap,.skills-wrap,.contact-layout{grid-template-columns:1fr;gap:3rem}
  .pillars{grid-template-columns:1fr}
  .achiev-grid{grid-template-columns:1fr}
  .achiev-card.hero-card{grid-column:auto}
  .manifesto{padding:2.5rem}
}
</style>
</head>
<body>

<nav id="mainNav">
  <a href="#" class="nav-brand">
    <div class="nav-monogram">DM</div>
    <span class="nav-name">Daniel Makki</span>
  </a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#philosophy">Philosophy</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#journey">Journey</a></li>
    <li><a href="#achievements">Achievements</a></li>
  </ul>
  <a href="#contact" class="nav-cta">Connect</a>
</nav>

<section class="hero" id="home">
  <canvas id="heroCanvas"></canvas>
  <div class="hero-content">
    <div class="hero-badge">
      <span class="hero-badge-dot"></span>
      Available for Leadership Roles
    </div>
    <h1 class="hero-title">
      Daniel Makki
      <span class="line2">Leads With Purpose</span>
    </h1>
    <p class="hero-sub">DBA Scholar and transformational leader dedicated to inspiring organizations, building high-trust cultures, and creating change that outlasts any single individual.</p>
    <div class="hero-actions">
      <a href="#about" class="btn-primary">Discover My Story ↓</a>
      <a href="#contact" class="btn-outline">Let's Connect</a>
    </div>
    <div class="hero-stats">
      <div>
        <span class="hero-stat-num">DBA</span>
        <span class="hero-stat-label">Scholar</span>
      </div>
      <div class="hero-stat-divider"></div>
      <div>
        <span class="hero-stat-num">4</span>
        <span class="hero-stat-label">Core Pillars</span>
      </div>
      <div class="hero-stat-divider"></div>
      <div>
        <span class="hero-stat-num">∞</span>
        <span class="hero-stat-label">Drive to Lead</span>
      </div>
    </div>
  </div>
  <div class="scroll-indicator">
    <div class="scroll-line"></div>
    <span class="scroll-label">Scroll</span>
  </div>
</section>

<section id="about">
  <div class="container">
    <div class="about-wrap">
      <div class="about-left reveal">
        <div class="portrait-frame">
          <div class="portrait-inner">
            <div class="portrait-grid"></div>
            <div class="portrait-initials">DM</div>
            <div class="portrait-center">
              <span class="portrait-icon-big">🌟</span>
              <p class="portrait-quote">"Leadership is not a position — it is a practice, a choice made daily."</p>
            </div>
          </div>
          <div class="frame-accent"></div>
          <div class="frame-accent2"></div>
        </div>
      </div>
      <div class="about-right reveal">
        <div class="eyebrow">About Me</div>
        <h2 class="section-headline">Shaping the future through <em>organizational leadership</em></h2>
        <div class="about-deco-line"></div>
        <p>I'm Daniel Makki — a dedicated scholar and emerging leader currently pursuing a Doctor of Business Administration (DBA) with a deep focus on organizational leadership. My academic path is driven by one conviction: the right leadership doesn't just move organizations forward, it fundamentally transforms the people within them.</p>
        <p>I bring a transformational lens to every environment I enter — listening deeply before acting, inspiring through authenticity, and designing conditions where people consistently exceed what they thought possible.</p>
        <p>I am actively pursuing leadership roles where I can bridge rigorous organizational research with the real, messy, human work of building great teams and cultures.</p>
        <div class="about-tags">
          <span class="tag">Transformational Leadership</span>
          <span class="tag">Organizational Behavior</span>
          <span class="tag">Strategic Management</span>
          <span class="tag">Change Leadership</span>
          <span class="tag">Team Development</span>
          <span class="tag">Research and Analysis</span>
          <span class="tag">Cultural Intelligence</span>
          <span class="tag">Executive Communication</span>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="philosophy">
  <div class="container">
    <div class="reveal">
      <div class="eyebrow">Leadership Philosophy</div>
      <h2 class="section-headline">The principles that guide <em>every decision</em></h2>
      <p class="philosophy-intro">Transformational leadership is not a style to adopt — it is a fundamental commitment to human potential and organizational excellence. These four pillars define how I lead.</p>
    </div>
    <div class="pillars reveal">
      <div class="pillar">
        <div class="pillar-num">01</div>
        <div class="pillar-icon-wrap">🔭</div>
        <div class="pillar-title">Visionary Thinking</div>
        <p class="pillar-text">Great leaders see beyond the immediate horizon. I craft compelling visions that give teams direction, meaning, and the motivation to push beyond perceived limits.</p>
      </div>
      <div class="pillar">
        <div class="pillar-num">02</div>
        <div class="pillar-icon-wrap">🤝</div>
        <div class="pillar-title">Empowering Others</div>
        <p class="pillar-text">True leadership multiplies capability. I invest in people's strengths, clear barriers, and build the psychological safety where initiative and creativity thrive at every level.</p>
      </div>
      <div class="pillar">
        <div class="pillar-num">03</div>
        <div class="pillar-icon-wrap">🧠</div>
        <div class="pillar-title">Intellectual Curiosity</div>
        <p class="pillar-text">Leaders who stop learning stop leading. My DBA research keeps me grounded in the latest evidence about what actually drives human performance and lasting change.</p>
      </div>
      <div class="pillar">
        <div class="pillar-num">04</div>
        <div class="pillar-icon-wrap">🌱</div>
        <div class="pillar-title">Sustainable Change</div>
        <p class="pillar-text">Transformation that lasts is rooted in culture, not mandate. I build adaptive capacity and shared values so organizations can evolve long after the initial impetus.</p>
      </div>
    </div>
    <div class="manifesto reveal">
      <div class="manifesto-bg"></div>
      <blockquote>
        "The measure of a leader is not what they achieve alone — it is what they inspire others to achieve, and the culture of excellence they leave behind long after they are gone."
        <cite>Daniel Makki</cite>
      </blockquote>
    </div>
  </div>
</section>

<section id="skills">
  <div class="container">
    <div class="reveal">
      <div class="eyebrow">Core Competencies</div>
      <h2 class="section-headline">Skills built through <em>research and practice</em></h2>
    </div>
    <div class="skills-wrap">
      <div class="skills-left reveal" id="skillBars">
        <div class="skill-bar-label"><span class="skill-name">Transformational Leadership</span><span class="skill-pct">95%</span></div>
        <div class="skill-track"><div class="skill-fill" data-w="95"></div></div>
        <div class="skill-bar-label"><span class="skill-name">Organizational Strategy</span><span class="skill-pct">88%</span></div>
        <div class="skill-track"><div class="skill-fill" data-w="88"></div></div>
        <div class="skill-bar-label"><span class="skill-name">Research and Analysis</span><span class="skill-pct">90%</span></div>
        <div class="skill-track"><div class="skill-fill" data-w="90"></div></div>
        <div class="skill-bar-label"><span class="skill-name">Change Management</span><span class="skill-pct">85%</span></div>
        <div class="skill-track"><div class="skill-fill" data-w="85"></div></div>
        <div class="skill-bar-label"><span class="skill-name">Team Development</span><span class="skill-pct">92%</span></div>
        <div class="skill-track"><div class="skill-fill" data-w="92"></div></div>
        <div class="skill-bar-label"><span class="skill-name">Executive Communication</span><span class="skill-pct">87%</span></div>
        <div class="skill-track"><div class="skill-fill" data-w="87"></div></div>
      </div>
      <div class="skills-right reveal">
        <div class="radar-wrap"><canvas id="radar" width="360" height="360"></canvas></div>
      </div>
    </div>
  </div>
</section>

<section id="journey">
  <div class="container">
    <div class="reveal">
      <div class="eyebrow">My Journey</div>
      <h2 class="section-headline">The path that shaped <em>who I am</em></h2>
    </div>
    <div class="timeline reveal" style="margin-top:3.5rem">
      <div class="timeline-item">
        <div class="timeline-dot"></div>
        <div class="timeline-year">Present — 2026</div>
        <div class="timeline-title">Doctor of Business Administration</div>
        <div class="timeline-org">Graduate School of Business</div>
        <p class="timeline-desc">Pursuing advanced doctoral research in organizational leadership. Investigating how transformational leadership practices drive long-term performance, employee engagement, and cultural resilience in complex organizations.</p>
        <span class="timeline-chip">In Progress</span>
        <span class="timeline-chip" style="margin-left:6px">Organizational Leadership</span>
      </div>
      <div class="timeline-item">
        <div class="timeline-dot"></div>
        <div class="timeline-year">2024</div>
        <div class="timeline-title">Advanced Leadership Research</div>
        <div class="timeline-org">Academic Research Track</div>
        <p class="timeline-desc">Conducted graduate-level research into leadership effectiveness, organizational dynamics, and the behavioral science of high-performance team cultures.</p>
        <span class="timeline-chip">Research</span>
      </div>
      <div class="timeline-item">
        <div class="timeline-dot"></div>
        <div class="timeline-year">2023</div>
        <div class="timeline-title">Transformational Leadership Practice</div>
        <div class="timeline-org">Professional Experience</div>
        <p class="timeline-desc">Applied transformational leadership frameworks to real team environments — developing trust, aligning values, and driving motivation through authentic, mission-centered influence.</p>
        <span class="timeline-chip">Leadership Practice</span>
      </div>
      <div class="timeline-item">
        <div class="timeline-dot"></div>
        <div class="timeline-year">Foundation</div>
        <div class="timeline-title">Cross-Cultural Leadership Exposure</div>
        <div class="timeline-org">Diverse Professional Environments</div>
        <p class="timeline-desc">Built early leadership instincts through diverse, cross-cultural experiences — developing adaptability, empathy, and the ability to connect authentically across different professional backgrounds.</p>
        <span class="timeline-chip">Cultural Intelligence</span>
      </div>
    </div>
  </div>
</section>

<section id="achievements">
  <div class="container">
    <div class="reveal">
      <div class="eyebrow">Achievements</div>
      <h2 class="section-headline">Milestones along <em>the journey</em></h2>
    </div>
    <div class="achiev-grid reveal" style="margin-top:3rem">
      <div class="achiev-card hero-card">
        <div class="achiev-icon-box">🎓</div>
        <div class="achiev-title">Doctor of Business Administration — In Progress</div>
        <p class="achiev-desc">Enrolled in a rigorous doctoral program specializing in organizational leadership. Conducting advanced research on how transformational practices drive long-term performance and engagement. This work bridges academic theory with practical leadership application.</p>
        <span class="achiev-chip">Academic Excellence</span>
      </div>
      <div class="achiev-card">
        <div class="achiev-icon-box">📖</div>
        <div class="achiev-title">Advanced Leadership Coursework</div>
        <p class="achiev-desc">Completed graduate-level work spanning organizational behavior, leadership theory, strategic management, and evidence-based change practices.</p>
        <span class="achiev-chip">DBA Program</span>
      </div>
      <div class="achiev-card">
        <div class="achiev-icon-box">🔬</div>
        <div class="achiev-title">Organizational Research Expertise</div>
        <p class="achiev-desc">Developing mastery in both qualitative and quantitative research methodologies, applying them to real-world leadership and culture challenges.</p>
        <span class="achiev-chip">Research</span>
      </div>
      <div class="achiev-card">
        <div class="achiev-icon-box">💡</div>
        <div class="achiev-title">Transformational Framework Application</div>
        <p class="achiev-desc">Successfully applied transformational leadership models in team environments — creating measurable improvements in motivation, alignment, and collective performance.</p>
        <span class="achiev-chip">Leadership Practice</span>
      </div>
      <div class="achiev-card">
        <div class="achiev-icon-box">🌍</div>
        <div class="achiev-title">Cross-Cultural Leadership</div>
        <p class="achiev-desc">Demonstrated consistent ability to lead, motivate, and connect with people across diverse cultural and professional backgrounds.</p>
        <span class="achiev-chip">Diversity</span>
      </div>
    </div>
  </div>
</section>

<section id="contact">
  <div class="contact-bg-text">Connect</div>
  <div class="container">
    <div class="eyebrow">Contact and Connect</div>
    <h2 class="section-headline">Ready to build something <em>remarkable</em>?</h2>
    <div class="contact-layout">
      <div>
        <p class="contact-intro">Whether you're looking for a transformational organizational leader, a research collaborator, or simply want to have an honest conversation about leadership — reach out. I respond to every message personally.</p>
        <div class="contact-links">
          <a href="mailto:daniel.makki@email.com" class="contact-link">
            <div class="contact-link-icon">✉️</div>
            <div>
              <div class="contact-link-label">Email</div>
              <div class="contact-link-val">daniel.makki@email.com</div>
            </div>
          </a>
          <a href="https://www.linkedin.com/in/daniel-makki-m-a-b-a-a-s-d-b-a-candidate-428a26396" class="contact-link" target="_blank" rel="noopener">
            <div class="contact-link-icon">🔗</div>
            <div>
              <div class="contact-link-label">LinkedIn</div>
              <div class="contact-link-val">Daniel Makki — DBA Candidate</div>
            </div>
          </a>
          <a href="#" class="contact-link">
            <div class="contact-link-icon">📍</div>
            <div>
              <div class="contact-link-label">Location</div>
              <div class="contact-link-val">United States — Open to Relocation</div>
            </div>
          </a>
        </div>
      </div>
      <form class="contact-form" onsubmit="handleSubmit(event)">
        <div class="form-row-2">
          <input type="text" placeholder="Your name" required/>
          <input type="email" placeholder="Your email" required/>
        </div>
        <input type="text" placeholder="Your organization (optional)"/>
        <textarea placeholder="Tell me about the opportunity or just say hello..."></textarea>
        <button type="submit" class="btn-send">Send Message →</button>
        <p id="form-success">Thank you — Daniel will be in touch with you personally.</p>
      </form>
    </div>
  </div>
</section>

<footer>
  <p>© 2026 <strong>Daniel Makki</strong> &nbsp;·&nbsp; Transformational Leader &nbsp;·&nbsp; DBA Scholar &nbsp;·&nbsp; Building the future of organizational leadership</p>
</footer>

<script>
const nav = document.getElementById('mainNav');
window.addEventListener('scroll', () => {
  nav.classList.toggle('scrolled', window.scrollY > 40);
});

const reveals = document.querySelectorAll('.reveal');
const revealObs = new IntersectionObserver((entries) => {
  entries.forEach((e, i) => {
    if (e.isIntersecting) {
      setTimeout(() => e.target.classList.add('visible'), i * 80);
    }
  });
}, { threshold: 0.1 });
reveals.forEach(r => revealObs.observe(r));

const skillObs = new IntersectionObserver((entries) => {
  if (entries[0].isIntersecting) {
    document.querySelectorAll('.skill-fill').forEach(fill => {
      fill.style.width = fill.dataset.w + '%';
    });
    skillObs.disconnect();
  }
}, { threshold: 0.3 });
const sb = document.getElementById('skillBars');
if (sb) skillObs.observe(sb);

function handleSubmit(e) {
  e.preventDefault();
  document.getElementById('form-success').style.display = 'block';
  e.target.reset();
}

// HERO PARTICLE CANVAS
const canvas = document.getElementById('heroCanvas');
const ctx = canvas.getContext('2d');
let particles = [];
let W, H;
function resize() {
  W = canvas.width = canvas.offsetWidth;
  H = canvas.height = canvas.offsetHeight;
}
resize();
window.addEventListener('resize', () => { resize(); particles = []; init(); });
class Particle {
  constructor() { this.reset(); }
  reset() {
    this.x = Math.random() * W;
    this.y = Math.random() * H;
    this.size = Math.random() * 1.5 + 0.3;
    this.speedX = (Math.random() - 0.5) * 0.3;
    this.speedY = (Math.random() - 0.5) * 0.3;
    this.alpha = Math.random() * 0.4 + 0.05;
    this.gold = Math.random() > 0.85;
  }
  update() {
    this.x += this.speedX;
    this.y += this.speedY;
    if (this.x < 0 || this.x > W || this.y < 0 || this.y > H) this.reset();
  }
  draw() {
    ctx.globalAlpha = this.alpha;
    ctx.fillStyle = this.gold ? '#C9973A' : '#ffffff';
    ctx.beginPath();
    ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
    ctx.fill();
  }
}
function init() {
  for (let i = 0; i < 120; i++) particles.push(new Particle());
}
function animate() {
  ctx.clearRect(0, 0, W, H);
  particles.forEach(p => { p.update(); p.draw(); });
  ctx.globalAlpha = 1;
  requestAnimationFrame(animate);
}
init();
animate();

// RADAR CHART
const radarCanvas = document.getElementById('radar');
const rc = radarCanvas.getContext('2d');
const radarData = [
  { label: 'Vision', value: 0.95 },
  { label: 'Empathy', value: 0.92 },
  { label: 'Strategy', value: 0.88 },
  { label: 'Research', value: 0.90 },
  { label: 'Communication', value: 0.87 },
  { label: 'Change Mgmt', value: 0.85 },
];
function drawRadar() {
  const cx = 180, cy = 180, r = 130;
  const n = radarData.length;
  rc.clearRect(0, 0, 360, 360);
  [0.25, 0.5, 0.75, 1].forEach(ring => {
    rc.beginPath();
    for (let i = 0; i < n; i++) {
      const angle = (i / n) * Math.PI * 2 - Math.PI / 2;
      const x = cx + Math.cos(angle) * r * ring;
      const y = cy + Math.sin(angle) * r * ring;
      i === 0 ? rc.moveTo(x, y) : rc.lineTo(x, y);
    }
    rc.closePath();
    rc.strokeStyle = 'rgba(10,14,26,0.07)';
    rc.lineWidth = 1;
    rc.stroke();
  });
  for (let i = 0; i < n; i++) {
    const angle = (i / n) * Math.PI * 2 - Math.PI / 2;
    rc.beginPath();
    rc.moveTo(cx, cy);
    rc.lineTo(cx + Math.cos(angle) * r, cy + Math.sin(angle) * r);
    rc.strokeStyle = 'rgba(10,14,26,0.07)';
    rc.lineWidth = 1;
    rc.stroke();
  }
  rc.beginPath();
  for (let i = 0; i < n; i++) {
    const angle = (i / n) * Math.PI * 2 - Math.PI / 2;
    const x = cx + Math.cos(angle) * r * radarData[i].value;
    const y = cy + Math.sin(angle) * r * radarData[i].value;
    i === 0 ? rc.moveTo(x, y) : rc.lineTo(x, y);
  }
  rc.closePath();
  rc.fillStyle = 'rgba(184,147,58,0.12)';
  rc.fill();
  rc.strokeStyle = '#B8933A';
  rc.lineWidth = 2;
  rc.stroke();
  for (let i = 0; i < n; i++) {
    const angle = (i / n) * Math.PI * 2 - Math.PI / 2;
    const x = cx + Math.cos(angle) * r * radarData[i].value;
    const y = cy + Math.sin(angle) * r * radarData[i].value;
    rc.beginPath();
    rc.arc(x, y, 4, 0, Math.PI * 2);
    rc.fillStyle = '#B8933A';
    rc.fill();
  }
  radarData.forEach((d, i) => {
    const angle = (i / n) * Math.PI * 2 - Math.PI / 2;
    const lx = cx + Math.cos(angle) * (r + 24);
    const ly = cy + Math.sin(angle) * (r + 24);
    rc.font = '600 11px Manrope, sans-serif';
    rc.fillStyle = '#6B7280';
    rc.textAlign = 'center';
    rc.textBaseline = 'middle';
    rc.fillText(d.label, lx, ly);
  });
}
drawRadar();
</script>
</body>
</html>
