<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>أساطير الكرة العربية — الدوريات الـ 16</title>
  <style>
    :root {
      --bg-dark: #0b0f17;
      --bg-card: #141c2b;
      --bg-card-2: #1b263b;
      --gold: #f5c542;
      --gold-dim: #b88b1e;
      --emerald: #10b981;
      --text: #f3f6fa;
      --muted: #9aa7bd;
      --border: rgba(245, 197, 66, 0.25);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", Tahoma, Arial, sans-serif;
    }

    body {
      background: radial-gradient(circle at top, #172236 0%, var(--bg-dark) 65%);
      color: var(--text);
      min-height: 100vh;
      overflow-x: hidden;
    }

    .screen {
      display: none;
      min-height: 100vh;
    }

    .screen.active {
      display: block;
    }

    /* 1. شاشة البداية: ميسي ورونالدو أمام الشطرنج */
    #splash-screen {
      position: relative;
      min-height: 100vh;
      background:
        linear-gradient(to top, rgba(11, 15, 23, 0.96) 10%, rgba(11, 15, 23, 0.45) 55%, rgba(11, 15, 23, 0.8) 100%),
        url("watermarked_img_10116018714923016631.jpg") center/cover no-repeat;
      display: none;
      flex-direction: column;
      justify-content: space-between;
      padding: 28px 20px 38px;
    }

    #splash-screen.active {
      display: flex;
    }

    .splash-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    .badge-pill {
      background: rgba(20, 28, 43, 0.85);
      border: 1px solid var(--border);
      color: var(--gold);
      padding: 8px 16px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.9rem;
      backdrop-filter: blur(6px);
    }

    .splash-bottom {
      max-width: 780px;
      margin: 0 auto;
      text-align: center;
    }

    .hero-title {
      font-size: clamp(2rem, 5vw, 3.4rem);
      font-weight: 900;
      color: var(--gold);
      text-shadow: 0 4px 24px rgba(0, 0, 0, 0.85);
      margin-bottom: 10px;
    }

    .hero-sub {
      color: #e2e8f0;
      font-size: clamp(1rem, 2.5vw, 1.2rem);
      margin-bottom: 24px;
      line-height: 1.6;
    }

    .btn-gold {
      background: linear-gradient(135deg, #ffd86b, var(--gold-dim));
      color: #111622;
      border: none;
      padding: 15px 38px;
      font-size: 1.15rem;
      font-weight: 900;
      border-radius: 14px;
      cursor: pointer;
      box-shadow: 0 10px 30px rgba(245, 197, 66, 0.35);
      transition: transform 0.18s ease, filter 0.18s ease;
    }

    .btn-gold:hover {
      transform: translateY(-2px);
      filter: brightness(1.06);
    }

    .btn-dark {
      background: var(--bg-card-2);
      color: var(--text);
      border: 1px solid rgba(255, 255, 255, 0.14);
      padding: 10px 18px;
      border-radius: 10px;
      cursor: pointer;
      font-weight: 700;
    }

    .btn-dark:hover {
      border-color: var(--gold);
      color: var(--gold);
    }

    /* شريط علوي للصفحات الداخلية */
    .topbar {
      background: rgba(15, 22, 35, 0.92);
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
      padding: 14px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
      position: sticky;
      top: 0;
      z-index: 20;
      backdrop-filter: blur(8px);
    }

    .topbar-title {
      font-size: 1.2rem;
      font-weight: 800;
      color: var(--gold);
    }

    .container {
      max-width: 1220px;
      margin: 0 auto;
      padding: 24px 18px 60px;
    }

    /* 2. شبكة الدوريات الـ 16 */
    .leagues-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(230px, 1fr));
      gap: 16px;
    }

    .league-card {
      background: linear-gradient(160deg, var(--bg-card-2), var(--bg-card));
      border: 1px solid rgba(255, 255, 255, 0.09);
      border-radius: 16px;
      padding: 18px;
      cursor: pointer;
      transition: transform 0.18s ease, border-color 0.18s ease;
    }

    .league-card:hover {
      transform: translateY(-4px);
      border-color: var(--gold);
    }

    .league-flag {
      font-size: 2rem;
      margin-bottom: 8px;
    }

    .league-name {
      font-size: 1.1rem;
      font-weight: 800;
      margin-bottom: 4px;
    }

    .league-country {
      color: var(--muted);
      font-size: 0.9rem;
    }

    /* 3. شبكة الفرق */
    .teams-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 18px;
    }

    .team-card {
      background: var(--bg-card);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 16px;
      padding: 20px;
      cursor: pointer;
      transition: transform 0.18s ease, border-color 0.18s ease;
    }

    .team-card:hover {
      transform: translateY(-4px);
      border-color: var(--gold);
    }

    .team-crest {
      width: 54px;
      height: 54px;
      border-radius: 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 900;
      font-size: 1.2rem;
      color: #fff;
      margin-bottom: 12px;
    }

    .team-meta {
      display: flex;
      justify-content: space-between;
      margin-top: 12px;
      padding-top: 10px;
      border-top: 1px solid rgba(255, 255, 255, 0.07);
      font-size: 0.9rem;
      color: var(--muted);
    }

    .ovr-pill {
      color: var(--gold);
      font-weight: 800;
    }

    /* 4. التبويبات الثلاثة داخل النادي */
    .club-tabs {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      background: var(--bg-card);
      padding: 8px;
      border-radius: 14px;
      border: 1px solid rgba(255, 255, 255, 0.08);
      margin-bottom: 24px;
    }

    .tab-btn {
      padding: 13px 10px;
      border: none;
      border-radius: 10px;
      background: transparent;
      color: var(--muted);
      font-weight: 800;
      font-size: 1rem;
      cursor: pointer;
      transition: all 0.18s ease;
    }

    .tab-btn.active {
      background: linear-gradient(135deg, #ffd86b, var(--gold-dim));
      color: #111622;
    }

    .tab-panel {
      display: none;
    }

    .tab-panel.active {
      display: block;
    }

    .panel-box {
      background: var(--bg-card);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 16px;
      padding: 20px;
      margin-bottom: 20px;
    }

    .section-heading {
      font-size: 1.15rem;
      font-weight: 800;
      color: var(--gold);
      margin-bottom: 14px;
    }

    /* جدول المواجهات */
    .fixture-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 14px;
      background: var(--bg-card-2);
      border-radius: 12px;
      margin-bottom: 10px;
      gap: 10px;
      flex-wrap: wrap;
    }

    /* بطاقات اللاعبين (FUT Style) */
    .cards-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(185px, 1fr));
      gap: 16px;
    }

    .player-card {
      background: linear-gradient(170deg, #27344d 0%, #141c2b 60%, #0e131f 100%);
      border: 1.5px solid var(--border);
      border-radius: 16px;
      padding: 14px;
      position: relative;
      transition: transform 0.18s ease, border-color 0.18s ease;
    }

    .player-card:hover {
      transform: translateY(-4px);
      border-color: var(--gold);
    }

    .card-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      margin-bottom: 8px;
    }

    .card-ovr {
      font-size: 1.45rem;
      font-weight: 900;
      color: var(--gold);
      line-height: 1;
    }

    .card-pos {
      font-size: 0.85rem;
      font-weight: 800;
      color: #cbd5e1;
      margin-top: 3px;
    }

    .card-nt {
      text-align: left;
      font-size: 0.8rem;
      color: #e2e8f0;
      font-weight: 700;
    }

    .card-avatar {
      width: 84px;
      height: 84px;
      margin: 6px auto 10px;
      border-radius: 50%;
      background: linear-gradient(135deg, #2d3e5e, #182235);
      border: 2px solid var(--gold);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2.3rem;
      overflow: hidden;
    }

    .card-avatar img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .card-name {
      text-align: center;
      font-weight: 900;
      font-size: 1rem;
      margin-bottom: 10px;
      padding-bottom: 8px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    }

    .card-stats {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 6px;
      font-size: 0.8rem;
      color: var(--muted);
      margin-bottom: 10px;
    }

    .card-stats span strong {
      color: var(--text);
    }

    .card-action {
      width: 100%;
      padding: 8px;
      border-radius: 9px;
      border: none;
      font-weight: 800;
      cursor: pointer;
      background: var(--emerald);
      color: #062118;
    }

    .card-action.sell {
      background: #ef4444;
      color: #fff;
    }

    /* الملعب التفاعلي */
    .pitch-box {
      background: repeating-linear-gradient(
        90deg,
        #156b3a 0px,
        #156b3a 60px,
        #187a43 60px,
        #187a43 120px
      );
      border: 3px solid rgba(255, 255, 255, 0.75);
      border-radius: 16px;
      padding: 20px;
      margin-top: 14px;
    }

    .scoreboard {
      display: flex;
      justify-content: space-around;
      align-items: center;
      background: rgba(11, 15, 23, 0.85);
      padding: 16px;
      border-radius: 14px;
      margin-bottom: 14px;
      font-weight: 900;
    }

    .score-num {
      font-size: 2rem;
      color: var(--gold);
    }

    .match-controls {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      justify-content: center;
      margin-top: 14px;
    }

    .match-log {
      margin-top: 14px;
      max-height: 150px;
      overflow-y: auto;
      background: rgba(11, 15, 23, 0.75);
      padding: 12px;
      border-radius: 12px;
      font-size: 0.9rem;
      line-height: 1.7;
    }
  </style>
</head>
<body>

  <!-- شاشة البداية -->
  <section id="splash-screen" class="active">
    <div class="splash-top">
      <div class="badge-pill">النسخة العربية • 16 دوري عربي</div>
      <div class="badge-pill">بطاقات اللاعبين والمنتخبات</div>
    </div>
    <div class="splash-bottom">
      <h1 class="hero-title">أساطير الكرة العربية</h1>
      <p class="hero-sub">
        اختر من بين 16 دوري عربي، قُد ناديك، راقب بطاقات اللاعبين بمنتخباتهم وأرقامهم، ونافس في سوق الانتقالات وأرض الملعب.
      </p>
      <button class="btn-gold" onclick="showScreen('leagues-screen')">ابدأ اللعب</button>
    </div>
  </section>

  <!-- شاشة الدوريات الـ 16 -->
  <section id="leagues-screen" class="screen">
    <div class="topbar">
      <div class="topbar-title">اختر الدوري العربي (16 دوري)</div>
      <button class="btn-dark" onclick="showScreen('splash-screen')">الواجهة الرئيسية</button>
    </div>
    <div class="container">
      <div id="leagues-grid" class="leagues-grid"></div>
    </div>
  </section>

  <!-- شاشة الفرق -->
  <section id="teams-screen" class="screen">
    <div class="topbar">
      <div id="teams-screen-title" class="topbar-title">فرق الدوري</div>
      <button class="btn-dark" onclick="showScreen('leagues-screen')">تغيير الدوري</button>
    </div>
    <div class="container">
      <div id="teams-grid" class="teams-grid"></div>
    </div>
  </section>

  <!-- شاشة إدارة النادي -->
  <section id="club-screen" class="screen">
    <div class="topbar">
      <div>
        <span id="club-header-name" class="topbar-title">النادي</span>
        <span id="club-budget-badge" class="badge-pill" style="margin-right: 10px;">الميزانية: $0M</span>
      </div>
      <button class="btn-dark" onclick="showScreen('teams-screen')">تغيير الفريق</button>
    </div>

    <div class="container">
      <!-- التبويبات الثلاثة -->
      <div class="club-tabs">
        <button class="tab-btn active" data-tab="fixtures" onclick="switchTab('fixtures')">المواجهات</button>
        <button class="tab-btn" data-tab="match" onclick="switchTab('match')">المباراة</button>
        <button class="tab-btn" data-tab="squad-market" onclick="switchTab('squad-market')">التشكيلة وسوق الانتقالات</button>
      </div>

      <!-- 1. المواجهات -->
      <div id="tab-fixtures" class="tab-panel active">
        <div class="panel-box">
          <div class="section-heading">جدول مواجهات الفريق في الدوري</div>
          <div id="fixtures-list"></div>
        </div>
      </div>

      <!-- 2. المباراة -->
      <div id="tab-match" class="tab-panel">
        <div class="panel-box">
          <div class="section-heading">غرفة المباراة والملعب التفاعلي</div>
          <div class="scoreboard">
            <div>
              <div id="home-team-label">فريقك</div>
              <div id="home-score" class="score-num">0</div>
            </div>
            <div id="match-clock" class="badge-pill">00'</div>
            <div>
              <div id="away-team-label">المنافس</div>
              <div id="away-score" class="score-num">0</div>
            </div>
          </div>

          <div class="pitch-box">
            <div style="text-align:center; font-weight:800; margin-bottom:10px;">
              تشكيلتك الأساسية جاهزة لأرض الملعب — متوسط القوة: <span id="match-ovr">--</span>
            </div>
            <div class="match-controls">
              <button class="btn-gold" onclick="simulateMinute(10)">تقدم 10 دقائق</button>
              <button class="btn-dark" onclick="shootChance()">محاولة هجومية / تسديد</button>
              <button class="btn-dark" onclick="resetMatch()">مباراة جديدة</button>
            </div>
            <div id="match-log" class="match-log">اضغط على "تقدم 10 دقائق" أو "محاولة هجومية" لبدء أحداث اللقاء.</div>
          </div>
        </div>
      </div>

      <!-- 3. التشكيلة وسوق الانتقالات -->
      <div id="tab-squad-market" class="tab-panel">
        <div class="panel-box">
          <div class="section-heading">تشكيلة الفريق الحالية (بطاقات اللاعبين)</div>
          <div id="squad-cards" class="cards-grid"></div>
        </div>

        <div class="panel-box">
          <div class="section-heading">سوق الانتقالات العربي والدولي</div>
          <div id="market-cards" class="cards-grid"></div>
        </div>
      </div>
    </div>
  </section>

  <script>
    const ARAB_LEAGUES = [
      { id: "eg", name: "الدوري المصري الممتاز", country: "مصر", flag: "🇪🇬", teams: ["الأهلي", "الزمالك", "بيراميدز", "المصري"] },
      { id: "sa", name: "دوري روشن السعودي", country: "السعودية", flag: "🇸🇦", teams: ["الهلال", "النصر", "الاتحاد", "الأهلي السعودي"] },
      { id: "ae", name: "دوري أدنوك للمحترفين", country: "الإمارات", flag: "🇦🇪", teams: ["العين", "شباب الأهلي", "الشارقة", "الوحدة"] },
      { id: "qa", name: "دوري نجوم قطر", country: "قطر", flag: "🇶🇦", teams: ["السد", "الدحيل", "الريان", "الغرافة"] },
      { id: "ma", name: "البطولة الاحترافية إنوي", country: "المغرب", flag: "🇲🇦", teams: ["الوداد", "الرجاء", "الجيش الملكي", "نهضة بركان"] },
      { id: "tn", name: "الرابطة المحترفة الأولى", country: "تونس", flag: "🇹🇳", teams: ["الترجي", "النجم الساحلي", "الصفاقسي", "الإفريقي"] },
      { id: "dz", name: "الرابطة المحترفة الأولى", country: "الجزائر", flag: "🇩🇿", teams: ["شباب بلوزداد", "مولودية الجزائر", "اتحاد الجزائر", "شبيبة القبائل"] },
      { id: "iq", name: "دوري نجوم العراق", country: "العراق", flag: "🇮🇶", teams: ["الشرطة", "القوة الجوية", "الزوراء", "الطلبة"] },
      { id: "jo", name: "الدوري الأردني للمحترفين", country: "الأردن", flag: "🇯🇴", teams: ["الوحدات", "الفيصلي", "الحسين إربد", "الرمثا"] },
      { id: "kw", name: "دوري زين الممتاز", country: "الكويت", flag: "🇰🇼", teams: ["الكويت", "العربي", "القادسية", "كاظمة"] },
      { id: "bh", name: "دوري ناصر بن حمد الممتاز", country: "البحرين", flag: "🇧🇭", teams: ["المحرق", "الرفاع", "الخالدية", "المنامة"] },
      { id: "om", name: "دوري عمانتل", country: "سلطنة عمان", flag: "🇴🇲", teams: ["السيب", "النهضة", "ظفار", "السويق"] },
      { id: "lb", name: "الدوري اللبناني الممتاز", country: "لبنان", flag: "🇱🇧", teams: ["العهد", "النجمة", "الأنصار", "الصفاء"] },
      { id: "sy", name: "الدوري السوري الممتاز", country: "سوريا", flag: "🇸🇾", teams: ["الجيش", "الاتحاد الأهلي", "تشرين", "الوحدة السوري"] },
      { id: "ly", name: "الدوري الليبي الممتاز", country: "ليبيا", flag: "🇱🇾", teams: ["الأهلي طرابلس", "الاتحاد الليبي", "الأهلي بنغازي", "النصر الليبي"] },
      { id: "sd", name: "الدوري السوداني الممتاز", country: "السودان", flag: "🇸🇩", teams: ["الهلال السوداني", "المريخ", "حي الوادي", "الأمل عطبرة"] }
    ];

    const SAMPLE_PLAYERS = [
      { id: 1, name: "محمد صلاح", pos: "RW", nt: "🇪🇬 مصر", ovr: 89, pac: 89, sho: 87, pas: 82, def: 45, price: 65, emoji: "⚡" },
      { id: 2, name: "سالم الدوسري", pos: "LW", nt: "🇸🇦 السعودية", ovr: 83, pac: 86, sho: 80, pas: 81, def: 42, price: 24, emoji: "🔥" },
      { id: 3, name: "أشرف حكيمي", pos: "RB", nt: "🇲🇦 المغرب", ovr: 85, pac: 93, sho: 76, pas: 80, def: 78, price: 42, emoji: "🚀" },
      { id: 4, name: "أكرم عفيف", pos: "LW", nt: "🇶🇦 قطر", ovr: 82, pac: 85, sho: 78, pas: 83, def: 39, price: 19, emoji: "🎯" },
      { id: 5, name: "يوسف المساكني", pos: "CAM", nt: "🇹🇳 تونس", ovr: 80, pac: 79, sho: 79, pas: 82, def: 40, price: 12, emoji: "🎩" },
      { id: 6, name: "رياض محرز", pos: "RW", nt: "🇩🇿 الجزائر", ovr: 84, pac: 80, sho: 81, pas: 85, def: 38, price: 28, emoji: "✨" },
      { id: 7, name: "أيمن حسين", pos: "ST", nt: "🇮🇶 العراق", ovr: 79, pac: 76, sho: 83, pas: 68, def: 35, price: 10, emoji: "🦁" },
      { id: 8, name: "موسى التعمري", pos: "RW", nt: "🇯🇴 الأردن", ovr: 81, pac: 88, sho: 77, pas: 76, def: 41, price: 15, emoji: "🌪️" },
      { id: 9, name: "إمام عاشور", pos: "CM", nt: "🇪🇬 مصر", ovr: 81, pac: 78, sho: 80, pas: 80, def: 71, price: 16, emoji: "💥" },
      { id: 10, name: "إبراهيم دياز", pos: "CAM", nt: "🇲🇦 المغرب", ovr: 84, pac: 86, sho: 81, pas: 83, def: 44, price: 35, emoji: "👑" }
    ];

    let state = {
      league: null,
      team: null,
      budget: 100,
      squad: [],
      market: [],
      homeScore: 0,
      awayScore: 0,
      minute: 0
    };

    function showScreen(id) {
      document.querySelectorAll(".screen").forEach(s => s.classList.remove("active"));
      document.getElementById(id).classList.add("active");
    }

    function renderLeagues() {
      const grid = document.getElementById("leagues-grid");
      grid.innerHTML = ARAB_LEAGUES.map(l => `
        <div class="league-card" onclick="selectLeague('${l.id}')">
          <div class="league-flag">${l.flag}</div>
          <div class="league-name">${l.name}</div>
          <div class="league-country">${l.country} • ${l.teams.length} أندية رئيسية</div>
        </div>
      `).join("");
    }

    function selectLeague(leagueId) {
      state.league = ARAB_LEAGUES.find(l => l.id === leagueId);
      document.getElementById("teams-screen-title").textContent = `أندية ${state.league.name}`;
      const grid = document.getElementById("teams-grid");
      const palette = ["#1d4ed8", "#b91c1c", "#047857", "#b45309"];

      grid.innerHTML = state.league.teams.map((t, idx) => {
        const ovr = 76 + ((idx * 3 + state.league.name.length) % 9);
        const budget = 65 + idx * 15;
        return `
          <div class="team-card" onclick="selectTeam('${t.replace(/'/g, "\\'")}', ${ovr}, ${budget})">
            <div class="team-crest" style="background:${palette[idx % palette.length]}">${t.slice(0, 2)}</div>
            <div class="league-name">${t}</div>
            <div class="league-country">${state.league.country}</div>
            <div class="team-meta">
              <span>التقييم: <strong class="ovr-pill">${ovr}</strong></span>
              <span>الميزانية: <strong>$${budget}M</strong></span>
            </div>
          </div>
        `;
      }).join("");

      showScreen("teams-screen");
    }

    function selectTeam(teamName, ovr, budget) {
      state.team = teamName;
      state.budget = budget;
      state.squad = SAMPLE_PLAYERS.slice(0, 6).map(p => ({ ...p, ovr: Math.max(72, ovr - 4 + (p.id % 6)) }));
      state.market = SAMPLE_PLAYERS.slice(6).map(p => ({ ...p }));

      document.getElementById("club-header-name").textContent = `${state.team} (${state.league.country})`;
      updateBudgetUI();
      renderFixtures();
      resetMatch();
      renderSquadAndMarket();
      switchTab("fixtures");
      showScreen("club-screen");
    }

    function updateBudgetUI() {
      document.getElementById("club-budget-badge").textContent = `الميزانية: $${state.budget}M`;
      const avg = state.squad.length
        ? Math.round(state.squad.reduce((sum, p) => sum + p.ovr, 0) / state.squad.length)
        : 75;
      document.getElementById("match-ovr").textContent = avg;
    }

    function switchTab(tabName) {
      document.querySelectorAll(".tab-btn").forEach(btn => {
        btn.classList.toggle("active", btn.dataset.tab === tabName);
      });
      document.querySelectorAll(".tab-panel").forEach(panel => {
        panel.classList.remove("active");
      });
      document.getElementById(`tab-${tabName}`).classList.add("active");
    }

    function renderFixtures() {
      const rivals = state.league.teams.filter(t => t !== state.team);
      const list = document.getElementById("fixtures-list");
      list.innerHTML = rivals.map((rival, i) => `
        <div class="fixture-row">
          <span><strong>الجولة ${i + 1}:</strong> ${state.team} 🆚 ${rival}</span>
          <button class="btn-dark" onclick="goToMatchAgainst('${rival.replace(/'/g, "\\'")}')">العب المباراة</button>
        </div>
      `).join("");
    }

    function goToMatchAgainst(rival) {
      document.getElementById("away-team-label").textContent = rival;
      resetMatch();
      switchTab("match");
    }

    function resetMatch() {
      state.homeScore = 0;
      state.awayScore = 0;
      state.minute = 0;
      document.getElementById("home-team-label").textContent = state.team;
      if (!document.getElementById("away-team-label").textContent) {
        document.getElementById("away-team-label").textContent = "المنافس";
      }
      document.getElementById("home-score").textContent = "0";
      document.getElementById("away-score").textContent = "0";
      document.getElementById("match-clock").textContent = "00'";
      document.getElementById("match-log").innerHTML = "صافرة البداية — انطلقت المباراة!";
    }

    function appendLog(msg) {
      const log = document.getElementById("match-log");
      log.innerHTML = `<div>${msg}</div>` + log.innerHTML;
    }

    function simulateMinute(step) {
      if (state.minute >= 90) {
        appendLog("انتهت المباراة (90'). اضغط 'مباراة جديدة' للعب لقاء آخر.");
        return;
      }
      state.minute = Math.min(90, state.minute + step);
      document.getElementById("match-clock").textContent = `${state.minute}'`;

      if (Math.random() < 0.34) {
        state.homeScore++;
        document.getElementById("home-score").textContent = state.homeScore;
        const scorer = state.squad[Math.floor(Math.random() * state.squad.length)]?.name || "لاعب الفريق";
        appendLog(`⚽ هدف لصالح ${state.team} في الدقيقة ${state.minute}' عن طريق ${scorer}!`);
      } else if (Math.random() < 0.24) {
        state.awayScore++;
        document.getElementById("away-score").textContent = state.awayScore;
        appendLog(`🥅 هدف للمنافس في الدقيقة ${state.minute}'.`);
      } else {
        appendLog(`⏱️ الدقيقة ${state.minute}': تبادل للهجمات في وسط الملعب.`);
      }
    }

    function shootChance() {
      if (state.minute >= 90) return;
      state.minute = Math.min(90, state.minute + 3);
      document.getElementById("match-clock").textContent = `${state.minute}'`;
      if (Math.random() < 0.45) {
        state.homeScore++;
        document.getElementById("home-score").textContent = state.homeScore;
        appendLog(`🔥 تسديدة رائعة تسكن الشباك في الدقيقة ${state.minute}'! النتيجة الآن ${state.homeScore} - ${state.awayScore}`);
      } else {
        appendLog(`🧤 حارس المرمى يتصدى لتسديدة خطيرة في الدقيقة ${state.minute}'.`);
      }
    }

    function playerCardHTML(p, mode) {
      const btnHtml = mode === "squad"
        ? `<button class="card-action sell" onclick="sellPlayer(${p.id})">بيع ($${Math.round(p.price * 0.75)}M)</button>`
        : `<button class="card-action" onclick="buyPlayer(${p.id})">تعاقد ($${p.price}M)</button>`;

      return `
        <div class="player-card">
          <div class="card-top">
            <div>
              <div class="card-ovr">${p.ovr}</div>
              <div class="card-pos">${p.pos}</div>
            </div>
            <div class="card-nt">${p.nt}</div>
          </div>
          <div class="card-avatar">${p.emoji}</div>
          <div class="card-name">${p.name}</div>
          <div class="card-stats">
            <span>سرعة: <strong>${p.pac}</strong></span>
            <span>تسديد: <strong>${p.sho}</strong></span>
            <span>تمرير: <strong>${p.pas}</strong></span>
            <span>دفاع: <strong>${p.def}</strong></span>
          </div>
          ${btnHtml}
        </div>
      `;
    }

    function renderSquadAndMarket() {
      document.getElementById("squad-cards").innerHTML = state.squad.map(p => playerCardHTML(p, "squad")).join("");
      document.getElementById("market-cards").innerHTML = state.market.map(p => playerCardHTML(p, "market")).join("");
      updateBudgetUI();
    }

    function buyPlayer(id) {
      const idx = state.market.findIndex(p => p.id === id);
      if (idx === -1) return;
      const player = state.market[idx];
      if (state.budget < player.price) {
        appendLog(`⚠️ ميزانيتك غير كافية للتعاقد مع ${player.name}.`);
        return;
      }
      state.budget -= player.price;
      state.market.splice(idx, 1);
      state.squad.push(player);
      renderSquadAndMarket();
    }

    function sellPlayer(id) {
      if (state.squad.length <= 3) return;
      const idx = state.squad.findIndex(p => p.id === id);
      if (idx === -1) return;
      const [player] = state.squad.splice(idx, 1);
      state.budget += Math.round(player.price * 0.75);
      state.market.push(player);
      renderSquadAndMarket();
    }

    renderLeagues();
  </script>
</body>
</html>
<img width="1529" height="860" alt="95693" src="https://github.com/user-attachments/assets/79876af6-fb14-410a-8f73-0bf3a26dd0cb" />
<img width="984" height="554" alt="95696" src="https://github.com/user-attachments/assets/5e8bc586-62da-4f71-9f86-1c46b0cb18a4" />
<img width="1024" height="1024" alt="95695" src="https://github.com/user-attachments/assets/cbf57969-1551-48c8-b2ad-2c36e878888e" />
<img width="630" height="420" alt="95694" src="https://github.com/user-attachments/assets/8e5a6185-7f14-44ea-a043-2d23b23ba029" />
<img width="1200" height="674" alt="95697" src="https://github.com/user-attachments/assets/2c3255d8-1550-4745-bf6d-5e31a52a1857" />
---
title: Capacitor Android Documentation
sidebar_label: Getting Started
slug: /android
description: Capacitor Android Documentation
contributors:
  - mlynch
  - jcesarmobile
---

# Capacitor Android Documentation

Capacitor features a native Android runtime that enables developers to communicate between JavaScript and Native Java or Kotlin code.

Capacitor Android apps are configured and managed through Android Studio.

## Android Support

API 26+ (Android 8 or later) is supported. Capacitor requires an Android WebView with Chrome version 60 or later. On Android 8-9, [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome) provides the WebView. On Android 10+ Capacitor uses the [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview).

## Adding the Android Platform

First, install the `@capacitor/android` package.

```bash
npm install @capacitor/android
```

Then, add the Android platform.

```bash
npx cap add android
```

## Opening the Android Project

To open the project in Android Studio, run:

```bash
npx cap open android
```

Alternatively, you can open Android Studio and import the `android/` directory as an Android Studio project.

## Running Your App

You can either run your app on the command-line or with Android Studio.

> To use an Android Emulator you must use an API 26+ system image. The System WebView does not automatically update on emulators. Physical devices should work as low as API 26 as long as their System WebView is updated.

### Running on the Command-Line

To run the project on a device or emulator, run:

```bash
npx cap run android
```

The command will prompt you to select a target. [Learn more about `run`](/cli/commands/run.md).

> Either a physical Android device or a downloaded emulator system image is required to use the `run` command. See the [documentation here for creating emulator devices and downloading system images in Android Studio](https://developer.android.com/studio/run/managing-avds).

### Running with Android Studio

In Android Studio, first select the device or emulator and then click the run or debug button to run your app. Unless you're debugging Java or Kotlin code, the run button is preferred.

![Running App](../../../static/img/v6/docs/android/running.png)

## Troubleshooting

If you encountered any issues while getting started, you can consult the [Android Troubleshooting Guide](/main/android/troubleshooting.md). Feel free to [open a discussion](https://github.com/ionic-team/capacitor/discussions/) if you need help.

## Next Steps

If your app ran you are now ready to continue developing and building your app. Use the various APIs available, Capacitor or Cordova plugins, or custom native code to build out the rest of your app.

## Further Reading

Follow these Android-specific guides for more information on setting permissions for your app, updating dependencies, building plugins, and more:

[Configuring and setting permissions for Android &#8250;](/main/android/configuration.md)

[Building Native Plugins for Android &#8250;](/plugins/creating-plugins/android-guide.md)
