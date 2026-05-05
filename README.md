<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>islam_3ln — فنون المونتاج</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;800;900&family=Montserrat:wght@300;400;700;900&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --red:        #e00;
      --red-bright: #ff2020;
      --red-dim:    #7a0000;
      --red-glow:   rgba(220, 0, 0, 0.45);
      --red-soft:   rgba(220, 0, 0, 0.12);
      --white:      #f0f0f0;
      --white-dim:  rgba(240,240,240,0.55);
      --bg:         #050505;
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--bg);
      color: var(--white);
      font-family: 'Tajawal', sans-serif;
      overflow-x: hidden;
      cursor: default;
    }

    /* ── NOISE GRAIN OVERLAY ── */
    body::before {
      content: '';
      position: fixed; inset: 0; z-index: 1000;
      pointer-events: none;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.035'/%3E%3C/svg%3E");
      background-size: 180px;
      opacity: .45;
    }

    /* ── CORNER GLOWS ── */
    .glow-tl, .glow-br {
      position: fixed; border-radius: 50%;
      pointer-events: none; z-index: 0;
      filter: blur(120px);
      animation: pulse-glow 6s ease-in-out infinite alternate;
    }
    .glow-tl {
      width: 520px; height: 520px;
      top: -200px; right: -160px;
      background: radial-gradient(circle, rgba(200,0,0,.35), transparent 70%);
    }
    .glow-br {
      width: 400px; height: 400px;
      bottom: -150px; left: -130px;
      background: radial-gradient(circle, rgba(180,0,0,.28), transparent 70%);
      animation-delay: 3s;
    }
    @keyframes pulse-glow {
      from { opacity: .6; transform: scale(1); }
      to   { opacity: 1;  transform: scale(1.12); }
    }

    /* ── SCANLINES ── */
    .scanlines {
      position: fixed; inset: 0; z-index: 999; pointer-events: none;
      background: repeating-linear-gradient(
        to bottom,
        transparent 0px,
        transparent 3px,
        rgba(0,0,0,.08) 3px,
        rgba(0,0,0,.08) 4px
      );
    }

    /* ── NAV ── */
    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 500;
      display: flex; align-items: center; justify-content: space-between;
      padding: 18px 48px;
      background: linear-gradient(to bottom, rgba(5,5,5,.92), transparent);
      backdrop-filter: blur(2px);
    }
    .nav-logo {
      font-family: 'Montserrat', sans-serif;
      font-weight: 900; font-size: 1.1rem; letter-spacing: .18em;
      color: var(--white);
      text-transform: uppercase;
    }
    .nav-logo span { color: var(--red-bright); }
    .nav-links { display: flex; gap: 28px; }
    .nav-links a {
      color: var(--white-dim); text-decoration: none;
      font-size: .85rem; letter-spacing: .08em;
      transition: color .25s;
      font-weight: 500;
    }
    .nav-links a:hover { color: var(--red-bright); }

    /* ── HERO ── */
    #hero {
      position: relative; z-index: 2;
      min-height: 100vh;
      display: flex; flex-direction: column;
      align-items: center; justify-content: center;
      text-align: center;
      padding: 120px 24px 80px;
      overflow: hidden;
    }

    /* video frame deco */
    .frame-deco {
      position: absolute; inset: 0; pointer-events: none;
    }
    .frame-deco::before, .frame-deco::after {
      content: '';
      position: absolute;
      width: 80px; height: 80px;
      border-color: var(--red);
      border-style: solid;
      opacity: .55;
    }
    .frame-deco::before { top: 100px; right: 40px; border-width: 3px 3px 0 0; }
    .frame-deco::after  { bottom: 80px; left: 40px; border-width: 0 0 3px 3px; }

    .hero-eyebrow {
      font-family: 'Montserrat', sans-serif;
      font-size: .72rem; letter-spacing: .35em; text-transform: uppercase;
      color: var(--red-bright);
      margin-bottom: 22px;
      opacity: 0;
      animation: fade-up .8s .3s forwards;
    }

    .hero-title {
      font-family: 'Montserrat', sans-serif;
      font-weight: 900;
      font-size: clamp(2.8rem, 9vw, 7.5rem);
      line-height: 1;
      letter-spacing: -.02em;
      text-transform: uppercase;
      color: var(--white);
      opacity: 0;
      animation: fade-up .9s .55s forwards;
    }
    .hero-title .accent {
      color: transparent;
      -webkit-text-stroke: 2px var(--red-bright);
      text-shadow: 0 0 60px var(--red-glow), 0 0 120px var(--red-glow);
      display: block;
    }

    .hero-sub {
      margin-top: 30px;
      font-size: clamp(.95rem, 2.2vw, 1.18rem);
      font-weight: 300;
      color: var(--white-dim);
      line-height: 1.8;
      max-width: 560px;
      opacity: 0;
      animation: fade-up .9s .8s forwards;
    }

    .hero-divider {
      margin: 36px auto;
      width: 60px; height: 2px;
      background: linear-gradient(90deg, transparent, var(--red), transparent);
      opacity: 0;
      animation: fade-up .6s 1s forwards;
    }

    .hero-cta {
      display: flex; flex-wrap: wrap; gap: 16px; justify-content: center;
      opacity: 0;
      animation: fade-up .9s 1.1s forwards;
    }

    .btn {
      position: relative; overflow: hidden;
      display: inline-flex; align-items: center; gap: 10px;
      padding: 15px 34px;
      border-radius: 3px;
      font-family: 'Tajawal', sans-serif;
      font-size: 1rem; font-weight: 700; letter-spacing: .04em;
      text-decoration: none;
      transition: transform .25s, box-shadow .3s;
      cursor: pointer;
    }
    .btn::after {
      content: '';
      position: absolute; inset: 0;
      background: rgba(255,255,255,.08);
      transform: translateX(-101%);
      transition: transform .35s ease;
    }
    .btn:hover::after { transform: translateX(0); }
    .btn:hover { transform: translateY(-3px); }

    .btn-yt {
      background: var(--red);
      color: #fff;
      box-shadow: 0 0 28px rgba(220,0,0,.45), 0 4px 20px rgba(0,0,0,.5);
    }
    .btn-yt:hover { box-shadow: 0 0 52px rgba(255,30,30,.65), 0 6px 28px rgba(0,0,0,.55); }

    .btn-tg {
      background: transparent;
      color: var(--white);
      border: 1.5px solid rgba(240,240,240,.25);
      box-shadow: 0 0 0px transparent;
    }
    .btn-tg:hover { border-color: var(--red); box-shadow: 0 0 22px rgba(220,0,0,.3); }

    /* SVG icons */
    .icon { width: 22px; height: 22px; flex-shrink: 0; }

    @keyframes fade-up {
      from { opacity: 0; transform: translateY(28px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    /* floating film strip deco */
    .strip {
      position: absolute;
      width: 4px; border-radius: 2px;
      background: repeating-linear-gradient(to bottom, var(--red-dim) 0, var(--red-dim) 12px, transparent 12px, transparent 20px);
      opacity: .18;
      animation: drift linear infinite;
    }
    @keyframes drift {
      from { transform: translateY(0); }
      to   { transform: translateY(-100vh); }
    }

    /* ── FEATURES ── */
    #features {
      position: relative; z-index: 2;
      padding: 100px 24px;
      max-width: 1100px; margin: 0 auto;
    }
    .section-label {
      text-align: center; margin-bottom: 60px;
    }
    .section-label h2 {
      font-family: 'Montserrat', sans-serif;
      font-size: clamp(1.6rem, 4vw, 2.6rem);
      font-weight: 900; letter-spacing: -.01em; text-transform: uppercase;
    }
    .section-label h2 span { color: var(--red-bright); }
    .section-label p {
      margin-top: 14px; color: var(--white-dim);
      font-size: .98rem; font-weight: 300; line-height: 1.75;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 24px;
    }
    .card {
      background: rgba(255,255,255,.025);
      border: 1px solid rgba(255,255,255,.07);
      border-radius: 6px;
      padding: 36px 28px;
      position: relative; overflow: hidden;
      transition: transform .3s, border-color .3s, box-shadow .3s;
      opacity: 0; transform: translateY(30px);
      transition-property: opacity, transform, border-color, box-shadow;
    }
    .card.visible {
      opacity: 1; transform: translateY(0);
      transition: opacity .7s ease, transform .7s ease, border-color .3s, box-shadow .3s;
    }
    .card:hover {
      border-color: rgba(220,0,0,.45);
      box-shadow: 0 0 38px rgba(220,0,0,.18);
      transform: translateY(-5px);
    }
    .card::before {
      content: '';
      position: absolute; top: 0; left: 0; right: 0; height: 2px;
      background: linear-gradient(90deg, transparent, var(--red), transparent);
      opacity: 0; transition: opacity .3s;
    }
    .card:hover::before { opacity: 1; }

    .card-icon {
      font-size: 2rem; margin-bottom: 18px;
      filter: drop-shadow(0 0 10px var(--red-glow));
    }
    .card h3 {
      font-size: 1.05rem; font-weight: 700; margin-bottom: 10px;
    }
    .card p { font-size: .88rem; font-weight: 300; color: var(--white-dim); line-height: 1.7; }

    /* ── LINKS SECTION ── */
    #links {
      position: relative; z-index: 2;
      padding: 80px 24px 120px;
      text-align: center;
    }
    .links-box {
      display: inline-flex; flex-direction: column; gap: 18px;
      align-items: center;
      background: rgba(255,255,255,.025);
      border: 1px solid rgba(255,255,255,.07);
      border-radius: 8px;
      padding: 52px 60px;
      position: relative; overflow: hidden;
      box-shadow: 0 0 80px rgba(220,0,0,.1);
    }
    .links-box::before {
      content: '';
      position: absolute; inset: 0;
      background: radial-gradient(ellipse at 50% 0%, rgba(220,0,0,.12), transparent 70%);
      pointer-events: none;
    }
    .links-box h2 {
      font-family: 'Montserrat', sans-serif;
      font-size: clamp(1.4rem, 3.5vw, 2.1rem);
      font-weight: 900; text-transform: uppercase; margin-bottom: 8px;
    }
    .links-box p { color: var(--white-dim); font-size: .95rem; margin-bottom: 10px; }
    .links-row {
      display: flex; flex-wrap: wrap; gap: 16px; justify-content: center;
    }

    /* ── FOOTER ── */
    footer {
      position: relative; z-index: 2;
      border-top: 1px solid rgba(255,255,255,.06);
      padding: 28px 48px;
      display: flex; align-items: center; justify-content: space-between;
      flex-wrap: wrap; gap: 12px;
    }
    footer p { font-size: .78rem; color: rgba(240,240,240,.3); }
    .footer-logo {
      font-family: 'Montserrat', sans-serif;
      font-weight: 900; font-size: .9rem; letter-spacing: .2em;
      text-transform: uppercase; color: rgba(240,240,240,.4);
    }
    .footer-logo span { color: var(--red); }

    /* ── SCROLL INDICATOR ── */
    .scroll-hint {
      position: absolute; bottom: 36px; left: 50%; transform: translateX(-50%);
      display: flex; flex-direction: column; align-items: center; gap: 8px;
      opacity: 0; animation: fade-up .6s 1.8s forwards;
    }
    .scroll-hint span { font-size: .68rem; letter-spacing: .2em; color: var(--white-dim); text-transform: uppercase; }
    .scroll-arrow {
      width: 20px; height: 20px;
      border-right: 1.5px solid var(--red);
      border-bottom: 1.5px solid var(--red);
      transform: rotate(45deg);
      animation: bounce 1.4s ease-in-out infinite;
    }
    @keyframes bounce {
      0%,100% { transform: rotate(45deg) translateY(0); }
      50%      { transform: rotate(45deg) translateY(5px); }
    }

    /* ── RESPONSIVE ── */
    @media (max-width: 640px) {
      nav { padding: 16px 20px; }
      .nav-links { display: none; }
      .frame-deco::before, .frame-deco::after { display: none; }
      .links-box { padding: 36px 24px; }
      footer { justify-content: center; text-align: center; }
    }
  </style>
</head>
<body>

  <!-- Background effects -->
  <div class="glow-tl"></div>
  <div class="glow-br"></div>
  <div class="scanlines"></div>

  <!-- Floating film strips -->
  <div class="strip" style="height:180px;right:8%;top:110%;animation-duration:14s;animation-delay:0s"></div>
  <div class="strip" style="height:240px;right:15%;top:120%;animation-duration:18s;animation-delay:4s"></div>
  <div class="strip" style="height:140px;left:6%;top:105%;animation-duration:12s;animation-delay:2s"></div>
  <div class="strip" style="height:200px;left:20%;top:115%;animation-duration:20s;animation-delay:7s"></div>

  <!-- NAV -->
  <nav>
    <div class="nav-logo">islam<span>_3ln</span></div>
    <div class="nav-links">
      <a href="#features">المحتوى</a>
      <a href="#links">الروابط</a>
      <a href="https://youtube.com/@luxx_islam_pro?si=cDArhlRr4vaFHF6a" target="_blank">القناة</a>
    </div>
  </nav>

  <!-- HERO -->
  <section id="hero">
    <div class="frame-deco"></div>

    <p class="hero-eyebrow">✦ قناة متخصصة في فنون المونتاج ✦</p>

    <h1 class="hero-title">
      islam
      <span class="accent">_3ln</span>
    </h1>

    <p class="hero-sub">
      حيث يلتقي الإبداع بالاحتراف — تعلّم فنون تحرير الفيديو والمونتاج الاحترافي،
      واكتشف أدوات وملحقات تأخذ مشاريعك إلى مستوى آخر.
    </p>

    <div class="hero-divider"></div>

    <div class="hero-cta">
      <!-- YouTube -->
      <a href="https://youtube.com/@luxx_islam_pro?si=cDArhlRr4vaFHF6a" target="_blank" class="btn btn-yt">
        <svg class="icon" viewBox="0 0 24 24" fill="currentColor">
          <path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.6 12 3.6 12 3.6s-7.5 0-9.4.5A3 3 0 0 0 .5 6.2C0 8.1 0 12 0 12s0 3.9.5 5.8a3 3 0 0 0 2.1 2.1C4.5 20.4 12 20.4 12 20.4s7.5 0 9.4-.5a3 3 0 0 0 2.1-2.1C24 15.9 24 12 24 12s0-3.9-.5-5.8zM9.7 15.5V8.5l6.3 3.5-6.3 3.5z"/>
        </svg>
        شاهد على يوتيوب
      </a>

      <!-- Telegram -->
      <a href="https://t.me/islam3ln" target="_blank" class="btn btn-tg">
        <svg class="icon" viewBox="0 0 24 24" fill="currentColor">
          <path d="M12 0C5.37 0 0 5.37 0 12s5.37 12 12 12 12-5.37 12-12S18.63 0 12 0zm5.94 8.19-1.97 9.28c-.14.64-.52.8-1.05.5l-2.9-2.14-1.4 1.35c-.15.15-.28.28-.58.28l.2-2.93 5.26-4.75c.23-.2-.05-.32-.35-.11L6.6 14.27l-2.84-.89c-.62-.19-.63-.62.13-.92l11.1-4.28c.51-.19.96.12.95.01z"/>
        </svg>
        حمّل الملحقات — Telegram
      </a>
    </div>

    <div class="scroll-hint">
      <span>تمرير</span>
      <div class="scroll-arrow"></div>
    </div>
  </section>

  <!-- FEATURES -->
  <section id="features">
    <div class="section-label">
      <h2>ماذا ستجد في <span>القناة</span></h2>
      <p>محتوى احترافي موجّه لمن يريد الارتقاء بمهاراته في عالم المونتاج</p>
    </div>

    <div class="cards">
      <div class="card">
        <div class="card-icon">🎬</div>
        <h3>دروس المونتاج الاحترافي</h3>
        <p>شروحات تفصيلية تغطي كل مراحل تحرير الفيديو من الصفر حتى الاحتراف بأسلوب عملي.</p>
      </div>
      <div class="card">
        <div class="card-icon">⚡</div>
        <h3>ملحقات وإضافات حصرية</h3>
        <p>تحميل مجاني لملحقات LUTs وبريسيتات وملفات مشاريع جاهزة عبر قناة التلجرام.</p>
      </div>
      <div class="card">
        <div class="card-icon">🎨</div>
        <h3>Color Grading & VFX</h3>
        <p>تعلّم تقنيات تصحيح الألوان والتأثيرات البصرية المستخدمة في الأعمال السينمائية.</p>
      </div>
      <div class="card">
        <div class="card-icon">🔥</div>
        <h3>ترندات وأساليب حديثة</h3>
        <p>متابعة أحدث اتجاهات المونتاج والريلز لمواكبة منصات التواصل الاجتماعي.</p>
      </div>
    </div>
  </section>

  <!-- LINKS -->
  <section id="links">
    <div class="links-box">
      <h2>انضم إلى المجتمع</h2>
      <p>اشترك في القناة وانضم لمجموعة التلجرام للحصول على آخر الملحقات والتحديثات</p>
      <div class="links-row">
        <a href="https://youtube.com/@luxx_islam_pro?si=cDArhlRr4vaFHF6a" target="_blank" class="btn btn-yt">
          <svg class="icon" viewBox="0 0 24 24" fill="currentColor">
            <path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.6 12 3.6 12 3.6s-7.5 0-9.4.5A3 3 0 0 0 .5 6.2C0 8.1 0 12 0 12s0 3.9.5 5.8a3 3 0 0 0 2.1 2.1C4.5 20.4 12 20.4 12 20.4s7.5 0 9.4-.5a3 3 0 0 0 2.1-2.1C24 15.9 24 12 24 12s0-3.9-.5-5.8zM9.7 15.5V8.5l6.3 3.5-6.3 3.5z"/>
          </svg>
          يوتيوب — اشترك الآن
        </a>
        <a href="https://t.me/islam3ln" target="_blank" class="btn btn-tg">
          <svg class="icon" viewBox="0 0 24 24" fill="currentColor">
            <path d="M12 0C5.37 0 0 5.37 0 12s5.37 12 12 12 12-5.37 12-12S18.63 0 12 0zm5.94 8.19-1.97 9.28c-.14.64-.52.8-1.05.5l-2.9-2.14-1.4 1.35c-.15.15-.28.28-.58.28l.2-2.93 5.26-4.75c.23-.2-.05-.32-.35-.11L6.6 14.27l-2.84-.89c-.62-.19-.63-.62.13-.92l11.1-4.28c.51-.19.96.12.95.01z"/>
          </svg>
          تلجرام — الملحقات
        </a>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="footer-logo">islam<span>_3ln</span></div>
    <p>© 2025 islam_3ln · جميع الحقوق محفوظة</p>
    <p style="color:rgba(240,240,240,.2);font-size:.72rem">صُمِّم بشغف للمونتاج</p>
  </footer>

  <script>
    // Scroll reveal for cards
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry, i) => {
        if (entry.isIntersecting) {
          setTimeout(() => entry.target.classList.add('visible'), i * 120);
          observer.unobserve(entry.target);
        }
      });
    }, { threshold: 0.15 });

    document.querySelectorAll('.card').forEach(el => observer.observe(el));

    // Parallax glow on mouse move
    document.addEventListener('mousemove', (e) => {
      const x = (e.clientX / window.innerWidth - 0.5) * 20;
      const y = (e.clientY / window.innerHeight - 0.5) * 20;
      document.querySelector('.glow-tl').style.transform = `translate(${x}px, ${y}px) scale(1.05)`;
      document.querySelector('.glow-br').style.transform = `translate(${-x}px, ${-y}px) scale(1.05)`;
    });
  </script>
</body>
</html>
