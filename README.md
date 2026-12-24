<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>深海 / ミコチ神社⛩️｜バーチャル神社</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Shippori+Mincho:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-abyss: #020712;
      --bg-deep: #061833;
      --bg-panel: rgba(7, 22, 47, 0.76);
      --bg-card: rgba(4, 15, 34, 0.84);
      --gold: #f2da92;
      --gold-bright: #fff0bd;
      --gold-soft: rgba(242, 218, 146, 0.36);
      --cyan: #8ce8ff;
      --cyan-soft: rgba(140, 232, 255, 0.25);
      --text-main: #f2f8ff;
      --text-muted: #b7cee8;
      --border: rgba(158, 216, 255, 0.22);
      --shadow: 0 22px 64px rgba(0, 0, 0, 0.5);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }

    body {
      font-family: "Shippori Mincho", serif;
      background:
        radial-gradient(ellipse 120% 70% at 50% -8%, #123b73 0%, var(--bg-deep) 45%, var(--bg-abyss) 100%);
      color: var(--text-main);
      line-height: 1.92;
      min-height: 100vh;
      overflow-x: hidden;
      position: relative;
    }

    #bg-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
      pointer-events: none;
    }

    .topbar {
      position: sticky;
      top: 0;
      z-index: 40;
      backdrop-filter: blur(14px);
      background: rgba(3, 11, 26, 0.78);
      border-bottom: 1px solid var(--border);
      padding: 10px 18px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    .brand-mini {
      display: flex;
      flex-direction: column;
      line-height: 1.18;
      color: var(--gold);
      font-weight: 700;
      letter-spacing: 0.16em;
      font-size: 0.88rem;
    }

    .brand-mini .mini-sub {
      color: var(--cyan);
      font-size: 0.72rem;
      letter-spacing: 0.34em;
    }

    .nav-links {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
      align-items: center;
    }

    .nav-links a {
      color: var(--text-muted);
      text-decoration: none;
      font-size: 0.78rem;
      padding: 5px 11px;
      border-radius: 999px;
      border: 1px solid transparent;
      transition: 0.25s ease;
    }

    .nav-links a:hover {
      color: var(--gold);
      border-color: var(--gold-soft);
      background: rgba(242, 218, 146, 0.09);
    }

    .audio-controls {
      display: flex;
      gap: 8px;
      align-items: center;
    }

    .pill-btn {
      background: rgba(11, 32, 65, 0.9);
      color: var(--gold);
      border: 1px solid var(--gold-soft);
      border-radius: 999px;
      padding: 6px 14px;
      font-family: inherit;
      font-size: 0.79rem;
      cursor: pointer;
      transition: 0.25s ease;
    }

    .pill-btn:hover,
    .pill-btn.active {
      background: linear-gradient(135deg, rgba(242, 218, 146, 0.28), rgba(140, 232, 255, 0.18));
      box-shadow: 0 0 18px rgba(242, 218, 146, 0.3);
      border-color: var(--gold);
    }

    main {
      position: relative;
      z-index: 10;
      max-width: 940px;
      margin: 0 auto;
      padding: 28px 18px 72px;
    }

    .hero-card,
    .footer-card {
      position: relative;
      overflow: hidden;
      background: linear-gradient(180deg, rgba(11, 33, 68, 0.82), rgba(3, 12, 27, 0.9));
      border: 1px solid var(--gold-soft);
      border-radius: 28px;
      padding: 52px 24px;
      text-align: center;
      box-shadow: var(--shadow), inset 0 0 48px rgba(140, 232, 255, 0.08);
      margin-bottom: 34px;
    }

    .hero-card::before,
    .footer-card::before {
      content: "";
      position: absolute;
      inset: 10px;
      border-radius: 20px;
      border: 1px solid rgba(242, 218, 146, 0.16);
      pointer-events: none;
    }

    .shrine-eyebrow {
      color: var(--cyan);
      font-size: 0.82rem;
      letter-spacing: 0.3em;
      margin-bottom: 14px;
    }

    .shrine-title {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 4px;
      margin-bottom: 20px;
    }

    .title-sub {
      font-size: clamp(1.2rem, 3.2vw, 1.65rem);
      letter-spacing: 0.55em;
      padding-left: 0.55em;
      color: var(--cyan);
      text-shadow: 0 0 24px rgba(140, 232, 255, 0.5);
    }

    .title-main {
      font-size: clamp(2.15rem, 6.4vw, 3.45rem);
      font-weight: 800;
      letter-spacing: 0.18em;
      padding-left: 0.18em;
      background: linear-gradient(180deg, var(--gold-bright) 0%, var(--gold) 55%, #c79c43 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 0 20px rgba(242, 218, 146, 0.35));
    }

    .nameplate {
      display: inline-block;
      padding: 10px 26px;
      border-radius: 999px;
      border: 1px solid var(--gold-soft);
      background: rgba(5, 17, 37, 0.78);
      color: var(--text-main);
      font-size: 0.96rem;
      letter-spacing: 0.14em;
      margin-bottom: 24px;
    }

    .hero-copy {
      max-width: 660px;
      margin: 0 auto 30px;
      color: var(--text-muted);
      font-size: 0.98rem;
    }

    .hero-tags {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 8px;
      margin-bottom: 28px;
    }

    .hero-tag {
      font-size: 0.82rem;
      padding: 5px 13px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: rgba(6, 20, 44, 0.72);
      color: var(--text-main);
    }

    .sns-stack {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
      max-width: 350px;
      margin: 0 auto;
      position: relative;
      z-index: 2;
    }

    .sns-btn {
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      text-decoration: none;
      padding: 13px 22px;
      border-radius: 15px;
      font-weight: 700;
      letter-spacing: 0.1em;
      transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
    }

    .sns-btn.x-btn {
      background: linear-gradient(135deg, rgba(242, 218, 146, 0.25), rgba(140, 232, 255, 0.14));
      border: 1px solid var(--gold);
      color: var(--gold-bright);
    }

    .sns-btn.palmu-btn {
      background: rgba(9, 28, 58, 0.92);
      border: 1px solid var(--cyan-soft);
      color: var(--cyan);
    }

    .sns-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 12px 30px rgba(140, 232, 255, 0.24);
    }

    section.panel {
      background: var(--bg-panel);
      backdrop-filter: blur(12px);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 36px 26px;
      margin-bottom: 30px;
      box-shadow: var(--shadow);
    }

    .section-title {
      text-align: center;
      font-size: clamp(1.32rem, 3vw, 1.62rem);
      color: var(--gold);
      letter-spacing: 0.2em;
      margin-bottom: 24px;
      position: relative;
      padding-bottom: 12px;
    }

    .section-title::after {
      content: "";
      position: absolute;
      left: 50%;
      bottom: 0;
      transform: translateX(-50%);
      width: 84px;
      height: 2px;
      background: linear-gradient(90deg, transparent, var(--gold), transparent);
    }

    .lore-lead {
      text-align: center;
      color: var(--text-muted);
      white-space: pre-line;
      max-width: 680px;
      margin: 0 auto;
    }

    .lore-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 14px;
      margin-top: 22px;
    }

    .lore-chip {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 16px;
      text-align: center;
    }

    .lore-chip small {
      display: block;
      color: var(--cyan);
      font-size: 0.78rem;
      letter-spacing: 0.14em;
      margin-bottom: 4px;
    }

    .lore-chip strong {
      font-size: 1.06rem;
      color: var(--gold-bright);
    }

    .worship-box {
      text-align: center;
      max-width: 680px;
      margin: 0 auto;
    }

    .bell-stage {
      margin: 12px auto 18px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
    }

    .suzu-icon {
      font-size: 3.1rem;
      filter: drop-shadow(0 0 18px rgba(242, 218, 146, 0.5));
      transition: transform 0.25s ease;
    }

    .suzu-icon.ringing {
      animation: suzuShake 0.65s ease-in-out 2;
    }

    @keyframes suzuShake {
      0%, 100% { transform: rotate(0deg) scale(1); }
      20% { transform: rotate(-16deg) scale(1.08); }
      40% { transform: rotate(16deg) scale(1.1); }
      60% { transform: rotate(-11deg) scale(1.05); }
      80% { transform: rotate(10deg) scale(1.03); }
    }

    .ritual-steps {
      display: flex;
      gap: 8px;
      justify-content: center;
      flex-wrap: wrap;
    }

    .ritual-pill {
      font-size: 0.78rem;
      padding: 4px 12px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: rgba(5, 16, 36, 0.75);
      color: var(--text-muted);
      transition: 0.25s ease;
    }

    .ritual-pill.active {
      color: var(--gold-bright);
      border-color: var(--gold);
      background: rgba(242, 218, 146, 0.2);
      box-shadow: 0 0 14px rgba(242, 218, 146, 0.35);
    }

    .offering-row {
      display: flex;
      gap: 8px;
      justify-content: center;
      flex-wrap: wrap;
      margin: 16px 0;
    }

    .offering-btn {
      background: rgba(10, 30, 62, 0.88);
      color: var(--gold);
      border: 1px solid var(--gold-soft);
      border-radius: 999px;
      padding: 8px 16px;
      font-family: inherit;
      font-size: 0.86rem;
      cursor: pointer;
      transition: 0.2s ease;
    }

    .offering-btn.selected {
      background: linear-gradient(135deg, var(--gold-bright), #cfa74d);
      color: #061226;
      font-weight: 800;
      border-color: var(--gold-bright);
    }

    .wish-input {
      width: 100%;
      min-height: 86px;
      border-radius: 16px;
      border: 1px solid var(--border);
      background: rgba(4, 13, 29, 0.88);
      color: var(--text-main);
      font-family: inherit;
      padding: 13px 15px;
      margin-bottom: 16px;
      resize: vertical;
    }

    .gold-btn {
      background: linear-gradient(135deg, var(--gold-bright), #cfa74d);
      color: #061226;
      border: none;
      border-radius: 999px;
      padding: 13px 30px;
      font-family: inherit;
      font-size: 0.96rem;
      font-weight: 800;
      letter-spacing: 0.14em;
      cursor: pointer;
      box-shadow: 0 10px 28px rgba(242, 218, 146, 0.32);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .gold-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 14px 34px rgba(242, 218, 146, 0.46);
    }

    .status-note {
      margin-top: 18px;
      padding: 15px 18px;
      border-radius: 16px;
      background: rgba(242, 218, 146, 0.1);
      border: 1px solid var(--gold-soft);
      color: var(--gold-bright);
      min-height: 54px;
    }

    .omikuji-result {
      margin-top: 22px;
      padding: 24px 20px;
      border-radius: 20px;
      border: 1px solid var(--gold);
      background: linear-gradient(180deg, rgba(14, 38, 76, 0.92), rgba(4, 14, 31, 0.96));
      display: none;
      text-align: left;
    }

    .omikuji-result.show { display: block; animation: fadeUp 0.45s ease; }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .omikuji-rank {
      font-size: 2.2rem;
      color: var(--gold-bright);
      text-align: center;
      font-weight: 800;
      letter-spacing: 0.24em;
      margin-bottom: 6px;
    }

    .omikuji-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 10px;
      margin: 14px 0;
    }

    .omikuji-item {
      background: rgba(4, 13, 29, 0.78);
      border: 1px solid var(--border);
      border-radius: 13px;
      padding: 11px 13px;
      font-size: 0.9rem;
    }

    .omikuji-item strong {
      color: var(--cyan);
      display: block;
      font-size: 0.76rem;
      margin-bottom: 2px;
    }

    .omikuji-oracle {
      margin-top: 12px;
      padding: 14px 16px;
      border-radius: 14px;
      border: 1px dashed var(--gold-soft);
      background: rgba(242, 218, 146, 0.08);
      color: var(--gold-bright);
      font-size: 0.92rem;
      text-align: center;
    }

    .omikuji-actions {
      margin-top: 14px;
      display: flex;
      justify-content: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .norito-box {
      border: 1px solid var(--gold-soft);
      border-radius: 20px;
      padding: 30px 22px;
      background: linear-gradient(180deg, rgba(6, 18, 39, 0.88), rgba(3, 10, 23, 0.92));
      text-align: center;
      white-space: pre-line;
      font-size: 0.97rem;
      box-shadow: inset 0 0 36px rgba(242, 218, 146, 0.06);
    }

    .menu-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(265px, 1fr));
      gap: 14px;
    }

    .menu-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 19px;
      white-space: pre-line;
      font-size: 0.9rem;
    }

    .menu-card h3 {
      color: var(--gold);
      font-size: 1.02rem;
      margin-bottom: 9px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 6px;
    }

    .schedule-list {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(215px, 1fr));
      gap: 11px;
      margin-bottom: 20px;
    }

    .schedule-item {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 15px;
      padding: 13px 15px;
      font-size: 0.9rem;
    }

    .schedule-item strong {
      color: var(--gold);
      display: block;
      margin-bottom: 2px;
    }

    .kirakome-heading {
      text-align: center;
      color: var(--cyan);
      font-size: 0.95rem;
      letter-spacing: 0.14em;
      margin-bottom: 12px;
    }

    .kirakome-list {
      display: grid;
      gap: 10px;
    }

    .kirakome-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 13px;
      padding: 11px 15px;
      font-size: 0.92rem;
    }

    .copy-btn {
      background: rgba(242, 218, 146, 0.16);
      color: var(--gold);
      border: 1px solid var(--gold-soft);
      border-radius: 999px;
      padding: 6px 14px;
      font-family: inherit;
      font-size: 0.78rem;
      cursor: pointer;
      white-space: nowrap;
      transition: 0.2s ease;
    }

    .copy-btn:hover {
      background: rgba(242, 218, 146, 0.28);
    }

    .rules-list {
      display: grid;
      gap: 10px;
      font-size: 0.92rem;
    }

    .rule-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 15px;
      padding: 14px 18px;
    }

    .rule-card strong {
      color: var(--gold);
    }

    .copyright {
      margin-top: 24px;
      color: var(--text-muted);
      font-size: 0.8rem;
      letter-spacing: 0.12em;
    }
  </style>
</head>
<body>
  <canvas id="bg-canvas"></canvas>

  <header class="topbar">
    <div class="brand-mini">
      <span class="mini-sub">深海</span>
      <span>ミコチ神社⛩️</span>
    </div>
    <nav class="nav-links" aria-label="ページ内ナビゲーション">
      <a href="#lore">御由緒</a>
      <a href="#worship">参拝</a>
      <a href="#omikuji">おみくじ</a>
      <a href="#norito">祝詞</a>
      <a href="#tarot">占い</a>
      <a href="#schedule">営業時間</a>
      <a href="#rules">参拝ルール</a>
    </nav>
    <div class="audio-controls">
      <button id="bgm-toggle" class="pill-btn" type="button">祭事BGM：OFF</button>
      <button id="sfx-toggle" class="pill-btn active" type="button">効果音：ON</button>
    </div>
  </header>

  <main>
    <section class="hero-card">
      <p class="shrine-eyebrow">VIRTUAL SHRINE ・ NEO BRIGHT / PALMU</p>
      <h1 class="shrine-title">
        <span class="title-sub">深海</span>
        <span class="title-main">ミコチ神社⛩️</span>
      </h1>
      <div class="nameplate">神主：宝月 御瑚都（たからづき みこと）</div>
      <div class="hero-tags">
        <span class="hero-tag">🌸 自由参拝・初見様大歓迎</span>
        <span class="hero-tag">🐉 タロット・オラクルカード占い</span>
        <span class="hero-tag">🎐 お歌・朗読・自由雑談</span>
        <span class="hero-tag">🎊 祭事・特別企画</span>
        <span class="hero-tag">⛩️ おみくじ・御守り企画</span>
      </div>
      <p class="hero-copy">
        ようこそ、深海の御神域へ。ここは、深海の織姫が守る小さな神社。<br />
        水龍と銀河に見守られながら、人と人とのご縁を結び、笑顔と癒やしを届ける場所。<br />
        参拝はいつでも自由。どうぞお気軽にお立ち寄りください。
      </p>
      <div class="sns-stack">
        <a class="sns-btn x-btn" href="https://x.com/tukuyomitsumugi" target="_blank" rel="noopener noreferrer">X（公式アカウント）</a>
        <a class="sns-btn palmu-btn" href="https://app.palmu.jp/users/9b3f8c753f9e4fb886f6" target="_blank" rel="noopener noreferrer">Palmu（配信ルーム）</a>
      </div>
    </section>

    <section id="lore" class="panel">
      <h2 class="section-title">🌊 御由緒・世界観</h2>
      <p class="lore-lead">創設者・神主：宝月 御瑚都（ミコチ）

何かを頑張りたい日も、
ちょっと疲れてしまった日も、
ただ誰かとお話ししたい日も。

あなたとのご縁に感謝を込めて。</p>
      <div class="lore-grid">
        <div class="lore-chip"><small>守護龍</small><strong>蒼銀龍</strong></div>
        <div class="lore-chip"><small>御神宝</small><strong>蒼銀の宝珠</strong></div>
        <div class="lore-chip"><small>神社の世界観</small><strong>深海 × 水龍 × 銀河</strong></div>
      </div>
    </section>

    <section id="worship" class="panel">
      <h2 class="section-title">⛩️ デジタル参拝</h2>
      <div class="worship-box">
        <div class="bell-stage">
          <div id="suzu-icon" class="suzu-icon" aria-hidden="true">🔔</div>
          <div class="ritual-steps" id="ritual-steps">
            <span class="ritual-pill" data-step="0">一礼</span>
            <span class="ritual-pill" data-step="1">二礼</span>
            <span class="ritual-pill" data-step="2">二拍手</span>
            <span class="ritual-pill" data-step="3">祈願</span>
            <span class="ritual-pill" data-step="4">一礼</span>
          </div>
        </div>
        <p style="color:var(--text-muted);">お賽銭を選び、願い事を込めて「二礼二拍手一礼」をお奉げください。</p>
        <div class="offering-row" id="offering-row">
          <button class="offering-btn selected" data-amount="5円（ご縁）" type="button">5円（ご縁）</button>
          <button class="offering-btn" data-amount="50円（五重の縁）" type="button">50円（五重の縁）</button>
          <button class="offering-btn" data-amount="500円（大願）" type="button">500円（大願）</button>
          <button class="offering-btn" data-amount="蒼銀の宝珠（無償奉納）" type="button">宝珠奉納</button>
        </div>
        <textarea id="wish-input" class="wish-input" placeholder="願い事やご挨拶をお書きください（任意）"></textarea>
        <button id="pray-btn" class="gold-btn" type="button">鈴を鳴らして参拝する</button>
        <div id="pray-status" class="status-note">深海の静寂の中、いつでも参拝をお待ちしております。</div>
      </div>
    </section>

    <section id="omikuji" class="panel">
      <h2 class="section-title">🎴 デジタルおみくじ（全項目）</h2>
      <div class="worship-box">
        <button id="draw-omikuji-btn" class="gold-btn" type="button">御神籤を引く</button>
        <div id="omikuji-result" class="omikuji-result">
          <div id="omikuji-rank" class="omikuji-rank">大吉</div>
          <p id="omikuji-poem" style="text-align:center; color:var(--text-muted); margin-bottom:12px;"></p>
          <div id="omikuji-grid" class="omikuji-grid"></div>
          <div id="omikuji-oracle" class="omikuji-oracle"></div>
          <div class="omikuji-actions">
            <button id="download-omamori-btn" class="pill-btn active" type="button">お守り画像（PNG）を保存</button>
          </div>
        </div>
      </div>
    </section>

    <section id="norito" class="panel">
      <h2 class="section-title">📜 大祓・開運招福祈願祝詞</h2>
      <div class="norito-box">掛けまくも、畏き。

深海なる、ミコチ神社に集いし、
すべての参拝者と、
縁ある人々のために、
ここに祈りを捧げ奉る。

今日までに積もりし、
諸々の悩み、悲しみ、迷い、
心に抱きし穢れを、
祓い清め給い、
清き心へと導き給え。

災いを遠ざけ、
病なく、健やかに、
日々穏やかに過ごせますように。

良き縁に恵まれ、
人と人との繋がりが、
温かく、末永く続きますように。

願いある者には、願いの道を。
夢追う者には、進む力を。
挑む者には、成就への導きを。

そして、ここに集うすべての者に、
笑顔と幸と、
明日への希望を授け給え。

深き海の如く、
広き心を持ち、
星の如く輝き、
互いを思いやる縁が、
この場所に満ち溢れんことを。

祓い給え。
清め給え。
守り給え。
幸え給え。

恐み、恐みも、白す。</div>
    </section>

    <section id="tarot" class="panel">
      <h2 class="section-title">🔮 タロット・オラクル占いメニュー</h2>
      <div class="menu-grid">
        <div class="menu-card">
          <h3>① しろふわくんオラクルカード占い</h3>
          ・1枚引き（5分）300c
          ・3枚引き（10分）800c
        </div>
        <div class="menu-card">
          <h3>② 𝒌𝒆𝒊𝒌𝒐´s Moonオラクルカード占い</h3>
          ・1枚引き（5分）500c
        </div>
        <div class="menu-card">
          <h3>③ 光の龍神オラクルカード占い</h3>
          ・1枚引き（5分）1000c
        </div>
        <div class="menu-card">
          <h3>④ 大アルカナデッキカードタロット占い</h3>
          ※オラクルカード無し
          ・1枚引き（5分）200c
          ・3枚引き（10分）500c
          ・補足1枚 100c
          ・オラクル1枚 300c〜1000c
        </div>
        <div class="menu-card">
          <h3>⑤ フルデッキタロットカード占い</h3>
          ※オラクルカード無し
          ・1枚引き（5分）500c
          ・3枚引き（10分）1,000c
          ・補足1枚 200c
          ・オラクル1枚 300c〜1000c
        </div>
        <div class="menu-card">
          <h3>⑥ じっくり深掘り鑑定パック</h3>
          ※フルデッキタロットカード使用
          ※全パック根掘り葉掘り補足付き
          【オラクルカード1枚込み】
          ・30分パック 3,000c / 1時間パック 5,000c
          【オラクルカード3枚込み】
          ・30分パック 5,000c / 1時間パック 10,000c
          🎁 30分〜1時間パック特典：ミコチ神社のお守り画像プレゼント♡
        </div>
      </div>
      <div class="menu-grid" style="margin-top:14px;">
        <div class="menu-card">
          <h3>🏃‍♀🌟✨ 枠周り道中・無料占い</h3>
          貴方の枠で突然占っても良いですか😎
          無料で貴方の配信枠にて占いさせて頂きます🃏
          気軽にお声掛け下さい❣️
          📍受付：Palmu配信内のみ
        </div>
        <div class="menu-card">
          <h3>⚠️ 占えない、出来ない事</h3>
          生死、医療に当てはまる事
          宝くじ含めたギャンブル予測
          霊視含めた特殊占いetc…
          ※当たるも八卦当たらぬも八卦
          可能性、サポートアドバイス、お守りとして受け取って下さい👏
        </div>
      </div>
    </section>

    <section id="schedule" class="panel">
      <h2 class="section-title">⛩️ 営業時間・キラコメ集</h2>
      <div class="schedule-list">
        <div class="schedule-item"><strong>月曜日</strong>昼12時〜15時 / 夜18時〜21時</div>
        <div class="schedule-item"><strong>火曜日</strong>昼12時〜15時 / 夜19時〜22時</div>
        <div class="schedule-item"><strong>水曜日 ☆頑張る日☆</strong>昼12時〜日跨ぎ0時</div>
        <div class="schedule-item"><strong>木曜日</strong>昼12時〜13時 / 夜休み</div>
        <div class="schedule-item"><strong>金曜日</strong>昼休み / 夜18時〜日跨ぎ0時</div>
        <div class="schedule-item"><strong>土曜日 ☆頑張る日☆</strong>昼12時〜日跨ぎ0時</div>
        <div class="schedule-item"><strong>日曜日</strong>昼12時〜夜18時</div>
        <div class="schedule-item"><strong>備考</strong>不定期休み有・各曜日時ゲリラ配信有</div>
      </div>
      <p class="kirakome-heading">⬇ 運気爆上げ❣️キラコメ✨ ⬇</p>
      <div class="kirakome-list" id="kirakome-list"></div>
    </section>

    <section id="rules" class="panel">
      <h2 class="section-title">🌸 神社の決まり・参拝ルール</h2>
      <div class="rules-list">
        <div class="rule-card"><strong>【第一条】自由参拝</strong>：参拝はいつでも自由！ご挨拶だけでも、お話だけでも大歓迎です。</div>
        <div class="rule-card"><strong>【第二条】みんな平等</strong>：初見様・常連様を問わず、すべての参拝者を大切にします。誰もが気軽に立ち寄れる神社を目指します。</div>
        <div class="rule-card"><strong>【第三条】奉納について</strong>：ギフト・応援はすべて任意です。無理な課金やギフトの強要は禁止！お気持ちだけでも十分嬉しい奉納です。</div>
        <div class="rule-card"><strong>【第四条】迷惑行為の禁止</strong>：誹謗中傷・暴言・荒らし・過度な干渉は禁止です。他の参拝者への迷惑行為もご遠慮ください。</div>
        <div class="rule-card"><strong>【第五条】ご縁を大切に</strong>：他の配信者様や参拝者様への敬意と思いやりを忘れずに。楽しく温かい交流をお願いいたします。</div>
        <div class="rule-card"><strong>【第六条】占いについて</strong>：タロット・オラクルカードは、楽しみや気づきを得るためのものです。占いの結果を絶対的なものとせず、最後はご自身の判断を大切にしてください。</div>
        <div class="rule-card"><strong>【第七条】神社の平穏</strong>：神社の雰囲気を乱す行為や、他の方が不快になる言動はお控えください。必要に応じて神主ミコチより注意・対応を行います。</div>
      </div>
    </section>

    <footer class="footer-card">
      <p class="shrine-eyebrow">DEEP SEA SANCTUARY</p>
      <div class="shrine-title">
        <span class="title-sub">深海</span>
        <span class="title-main">ミコチ神社⛩️</span>
      </div>
      <div class="nameplate">神主：宝月 御瑚都（たからづき みこと）</div>
      <div class="sns-stack">
        <a class="sns-btn x-btn" href="https://x.com/tukuyomitsumugi" target="_blank" rel="noopener noreferrer">X（公式アカウント）</a>
        <a class="sns-btn palmu-btn" href="https://app.palmu.jp/users/9b3f8c753f9e4fb886f6" target="_blank" rel="noopener noreferrer">Palmu（配信ルーム）</a>
      </div>
      <p class="copyright">© 深海 / ミコチ神社⛩️ — 宝月 御瑚都</p>
    </footer>
  </main>

  <script>
    const kirakomeItems = [
      "⛩️🌊 深海の織姫・宝月御瑚都 🌊⛩️",
      "🐉✨ 七福招来！龍神招福！ ✨🐉",
      "🚢💎 宝船出航！万福満載！ 💎🚢",
      "🌸💕 良縁成就！心願成就！ 💕🌸",
      "💰🎊 金運財運！大吉招来！ 🎊💰",
      "🌈✨ あなたに幸運の大波到来！ ✨🌈"
    ];
    const kList = document.getElementById("kirakome-list");
    kirakomeItems.forEach((text) => {
      const row = document.createElement("div");
      row.className = "kirakome-row";
      const span = document.createElement("span");
      span.textContent = text;
      const btn = document.createElement("button");
      btn.type = "button";
      btn.className = "copy-btn";
      btn.textContent = "コピー";
      btn.addEventListener("click", async () => {
        try {
          await navigator.clipboard.writeText(text);
          btn.textContent = "完了✨";
          setTimeout(() => (btn.textContent = "コピー"), 1500);
        } catch {
          btn.textContent = "選択可";
        }
      });
      row.append(span, btn);
      kList.appendChild(row);
    });

    let audioCtx = null;
    let sfxEnabled = true;
    let bgmEnabled = false;
    let bgmTimer = null;
    let stepIndex = 0;

    function ensureAudio() {
      if (!audioCtx) {
        const Ctx = window.AudioContext || window.webkitAudioContext;
        if (Ctx) audioCtx = new Ctx();
      }
      if (audioCtx && audioCtx.state === "suspended") audioCtx.resume();
      return audioCtx;
    }

    function playBell(freq = 1760, duration = 1.25, gainVal = 0.085, force = false) {
      if (!sfxEnabled && !force) return;
      const ctx = ensureAudio();
      if (!ctx) return;
      const now = ctx.currentTime;
      [1, 1.48, 2.13, 2.76].forEach((mult, idx) => {
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = "sine";
        osc.frequency.setValueAtTime(freq * mult, now);
        gain.gain.setValueAtTime(gainVal / (idx + 1), now);
        gain.gain.exponentialRampToValueAtTime(0.0001, now + duration / (idx * 0.42 + 1));
        osc.connect(gain).connect(ctx.destination);
        osc.start(now);
        osc.stop(now + duration);
      });
    }

    function playClap(timeOffset = 0) {
      if (!sfxEnabled) return;
      const ctx = ensureAudio();
      if (!ctx) return;
      const now = ctx.currentTime + timeOffset;
      const buf = ctx.createBuffer(1, ctx.sampleRate * 0.09, ctx.sampleRate);
      const data = buf.getChannelData(0);
      for (let i = 0; i < data.length; i++) {
        data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (ctx.sampleRate * 0.02));
      }
      const src = ctx.createBufferSource();
      src.buffer = buf;
      const filter = ctx.createBiquadFilter();
      filter.type = "bandpass";
      filter.frequency.setValueAtTime(1600, now);
      const gain = ctx.createGain();
      gain.gain.setValueAtTime(0.16, now);
      src.connect(filter).connect(gain).connect(ctx.destination);
      src.start(now);
    }

    function playTaiko(timeOffset = 0, strength = 0.24) {
      const ctx = ensureAudio();
      if (!ctx) return;
      const now = ctx.currentTime + timeOffset;
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = "triangle";
      osc.frequency.setValueAtTime(116, now);
      osc.frequency.exponentialRampToValueAtTime(40, now + 0.48);
      gain.gain.setValueAtTime(strength, now);
      gain.gain.exponentialRampToValueAtTime(0.0008, now + 0.58);
      osc.connect(gain).connect(ctx.destination);
      osc.start(now);
      osc.stop(now + 0.62);
    }

    function playFlute(freq, duration = 1.65, gainVal = 0.045) {
      const ctx = ensureAudio();
      if (!ctx) return;
      const now = ctx.currentTime;
      const osc = ctx.createOscillator();
      const lfo = ctx.createOscillator();
      const lfoGain = ctx.createGain();
      const gain = ctx.createGain();
      osc.type = "sine";
      osc.frequency.setValueAtTime(freq, now);
      lfo.frequency.setValueAtTime(4.8, now);
      lfoGain.gain.setValueAtTime(3.2, now);
      lfo.connect(lfoGain).connect(osc.frequency);
      gain.gain.setValueAtTime(0.0001, now);
      gain.gain.linearRampToValueAtTime(gainVal, now + 0.18);
      gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);
      osc.connect(gain).connect(ctx.destination);
      osc.start(now);
      lfo.start(now);
      osc.stop(now + duration + 0.05);
      lfo.stop(now + duration + 0.05);
    }

    const scaleFreqs = [587.33, 659.25, 783.99, 880.0, 1046.5, 880.0, 783.99, 659.25];
    function startBgm() {
      stopBgm();
      ensureAudio();
      bgmEnabled = true;
      const btn = document.getElementById("bgm-toggle");
      btn.textContent = "祭事BGM：ON";
      btn.classList.add("active");
      const tick = () => {
        if (!bgmEnabled) return;
        const note = scaleFreqs[stepIndex % scaleFreqs.length];
        playFlute(note, 1.7, 0.042);
        if (stepIndex % 4 === 0) playTaiko(0, 0.16);
        if (stepIndex % 4 === 2) playTaiko(0, 0.09);
        if (stepIndex % 8 === 6) playBell(2093, 0.75, 0.03, true);
        stepIndex++;
        bgmTimer = setTimeout(tick, 680);
      };
      tick();
    }

    function stopBgm() {
      bgmEnabled = false;
      clearTimeout(bgmTimer);
      const btn = document.getElementById("bgm-toggle");
      btn.textContent = "祭事BGM：OFF";
      btn.classList.remove("active");
    }

    document.getElementById("bgm-toggle").addEventListener("click", () => {
      if (bgmEnabled) stopBgm();
      else startBgm();
    });

    document.getElementById("sfx-toggle").addEventListener("click", (e) => {
      sfxEnabled = !sfxEnabled;
      e.currentTarget.textContent = `効果音：${sfxEnabled ? "ON" : "OFF"}`;
      e.currentTarget.classList.toggle("active", sfxEnabled);
      if (sfxEnabled) playBell(1760, 0.7, 0.07);
    });

    let selectedOffering = "5円（ご縁）";
    document.querySelectorAll(".offering-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".offering-btn").forEach((b) => b.classList.remove("selected"));
        btn.classList.add("selected");
        selectedOffering = btn.dataset.amount;
        playBell(1567.98, 0.55, 0.055);
      });
    });

    const ritualPills = [...document.querySelectorAll(".ritual-pill")];
    const suzuIcon = document.getElementById("suzu-icon");
    document.getElementById("pray-btn").addEventListener("click", () => {
      suzuIcon.classList.remove("ringing");
      void suzuIcon.offsetWidth;
      suzuIcon.classList.add("ringing");

      playBell(1975.53, 1.35, 0.095);
      playClap(0.55);
      playClap(0.88);
      playTaiko(1.25, 0.16);

      ritualPills.forEach((p, idx) => {
        p.classList.remove("active");
        setTimeout(() => {
          ritualPills.forEach((x) => x.classList.remove("active"));
          p.classList.add("active");
        }, idx * 340);
      });

      const wish = document.getElementById("wish-input").value.trim();
      const status = document.getElementById("pray-status");
      status.textContent = wish
        ? `「${selectedOffering}」を奉納いたしました。願い「${wish}」が蒼銀龍に届きました✨`
        : `「${selectedOffering}」を奉納いたしました。二礼二拍手一礼、良きご縁が巡りますように⛩️`;
    });

    const weightedRanks = [
      "大吉", "大吉", "大吉",
      "中吉", "中吉", "中吉",
      "小吉", "小吉",
      "吉", "吉",
      "末吉",
      "凶"
    ];
    const poems = [
      "深海の潮が満ち、蒼銀の宝珠が静かに輝きを増す時。",
      "水龍の尾びれが星屑を払い、新しい扉が開かれる。",
      "焦らずともよし。波のリズムに身を委ねれば道は拓ける。"
    ];
    const fortunes = {
      全体運: ["最高潮の追い風", "穏やかな上昇気流", "着実な前進", "整える好機", "小さな幸の積み重ね", "慎重さが吉を呼ぶ"],
      恋愛運: ["運命的な共鳴", "優しい気配りが鍵", "素直な言葉で距離縮まる", "自然体で魅力発揮", "焦らず見守る時期", "境界線を大切に"],
      金運: ["巡り合わせ良好", "必要なものが集まる", "計画的な投資が吉", "お守り効果あり", "無駄を省いて貯蓄", "今は守りを固める時"],
      縁結び: ["良縁の波が到来", "紹介や再会に暗示", "温かい絆が深まる", "ご縁の整理で調和", "誠実さが信頼に", "無理な追及は控えて"],
      魔除け: ["蒼銀の結界が守護", "強い浄化作用あり", "距離感の調整で安泰", "睡眠と休息で回復", "言葉遣いが盾になる", "深呼吸で心を鎮めて"],
      配信運: ["新規・常連ともに好調", "企画や占いが好評", "心地よい空気感", "マイペースで伸びる", "ゲリラ枠にツキ", "無理せず体調優先で"],
      健康運: ["気力充実", "温活と水分補給が吉", "肩の力を抜いて", "規則正しいリズム", "目の疲れを癒やす", "早めの休息を"],
      ラッキーアイテム: ["蒼銀の勾玉", "真珠のチャーム", "深海ブルーのハンカチ", "星形の栞", "温かい白湯", "水晶のさざれ石"]
    };
    const oracles = [
      "神主ミコチより：深呼吸をひとつ。あなたの味方は必ずそばにいます。",
      "蒼銀龍のお告げ：今は無理に急がず、光が差す方へ舵を切ってください。",
      "宝珠のささやき：小さな感謝が、やがて大きな福を運びます。"
    ];

    let lastOmikuji = { rank: "大吉", luckyItem: "蒼銀の勾玉", oracle: oracles[0] };

    document.getElementById("draw-omikuji-btn").addEventListener("click", () => {
      playBell(2093, 1.15, 0.085);
      const rank = weightedRanks[Math.floor(Math.random() * weightedRanks.length)];
      const poem = poems[Math.floor(Math.random() * poems.length)];
      const grid = document.getElementById("omikuji-grid");
      grid.innerHTML = "";
      let luckyItem = "蒼銀の勾玉";
      Object.entries(fortunes).forEach(([label, list]) => {
        const card = document.createElement("div");
        card.className = "omikuji-item";
        const val = list[Math.floor(Math.random() * list.length)];
        if (label === "ラッキーアイテム") luckyItem = val;
        card.innerHTML = `<strong>${label}</strong>${val}`;
        grid.appendChild(card);
      });
      const oracle = oracles[Math.floor(Math.random() * oracles.length)];
      lastOmikuji = { rank, luckyItem, oracle };
      document.getElementById("omikuji-rank").textContent = rank;
      document.getElementById("omikuji-poem").textContent = poem;
      document.getElementById("omikuji-oracle").textContent = oracle;
      document.getElementById("omikuji-result").classList.add("show");
    });

    document.getElementById("download-omamori-btn").addEventListener("click", () => {
      const c = document.createElement("canvas");
      c.width = 640;
      c.height = 960;
      const g = c.getContext("2d");
      const grad = g.createLinearGradient(0, 0, 0, c.height);
      grad.addColorStop(0, "#0b2852");
      grad.addColorStop(0.55, "#05142c");
      grad.addColorStop(1, "#020814");
      g.fillStyle = grad;
      g.fillRect(0, 0, c.width, c.height);

      g.strokeStyle = "#f2da92";
      g.lineWidth = 6;
      g.strokeRect(26, 26, c.width - 52, c.height - 52);

      g.fillStyle = "#8ce8ff";
      g.font = "600 30px 'Shippori Mincho', serif";
      g.textAlign = "center";
      g.fillText("深 海", c.width / 2, 130);

      g.fillStyle = "#fff0bd";
      g.font = "800 54px 'Shippori Mincho', serif";
      g.fillText("ミコチ神社⛩️", c.width / 2, 205);

      g.fillStyle = "#f2da92";
      g.font = "800 96px 'Shippori Mincho', serif";
      g.fillText(lastOmikuji.rank, c.width / 2, 390);

      g.fillStyle = "#e8f4ff";
      g.font = "500 30px 'Shippori Mincho', serif";
      g.fillText(`授与品：${lastOmikuji.luckyItem}`, c.width / 2, 510);

      g.fillStyle = "#b7cee8";
      g.font = "400 24px 'Shippori Mincho', serif";
      g.fillText("神主：宝月 御瑚都", c.width / 2, 820);

      const link = document.createElement("a");
      link.download = `mikochi-omamori-${lastOmikuji.rank}.png`;
      link.href = c.toDataURL("image/png");
      link.click();
    });

    const canvas = document.getElementById("bg-canvas");
    const ctx = canvas.getContext("2d");
    let width = 0, height = 0, dpr = 1;

    function resize() {
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      width = window.innerWidth;
      height = window.innerHeight;
      canvas.width = width * dpr;
      canvas.height = height * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }
    window.addEventListener("resize", resize);
    resize();

    const stars = Array.from({ length: 165 }, () => ({
      x: Math.random(),
      y: Math.random(),
      r: Math.random() * 1.7 + 0.4,
      tw: Math.random() * Math.PI * 2,
      sp: 0.7 + Math.random() * 1.6
    }));

    const bubbles = Array.from({ length: 40 }, () => ({
      x: Math.random(),
      y: Math.random(),
      r: Math.random() * 4.2 + 1.2,
      speed: 0.022 + Math.random() * 0.045,
      drift: Math.random() * Math.PI * 2
    }));

    const ripples = Array.from({ length: 6 }, (_, i) => ({
      x: 0.16 + i * 0.14,
      y: 0.2 + (i % 3) * 0.26,
      radius: i * 42,
      maxRadius: 260
    }));

    const shootingStars = [];
    let shootingTimer = 3.2;

    const NODE_COUNT = 112;
    const spine = Array.from({ length: NODE_COUNT }, (_, i) => ({
      x: width * 0.5 - i * 8,
      y: height * 0.46
    }));

    let lastTime = performance.now();
    let elapsed = 0;

    function drawLeg(anchor, angle, scale, side) {
      ctx.save();
      ctx.translate(anchor.x, anchor.y);
      ctx.rotate(angle + side * 0.75);
      ctx.strokeStyle = "rgba(215, 244, 255, 0.34)";
      ctx.lineWidth = Math.max(2, 5.5 * scale);
      ctx.lineCap = "round";
      ctx.beginPath();
      ctx.moveTo(0, 0);
      ctx.quadraticCurveTo(18 * scale, 10 * scale, 34 * scale, 4 * scale);
      ctx.stroke();

      ctx.strokeStyle = "rgba(242, 218, 146, 0.65)";
      ctx.lineWidth = Math.max(1.2, 2 * scale);
      [-0.28, 0, 0.28].forEach((spread) => {
        ctx.beginPath();
        ctx.moveTo(33 * scale, 4 * scale);
        ctx.lineTo(44 * scale, (4 + spread * 24) * scale);
        ctx.stroke();
      });
      ctx.restore();
    }

    function drawBackground(now) {
      const dt = Math.min(0.05, (now - lastTime) / 1000);
      lastTime = now;
      elapsed += dt;

      ctx.clearRect(0, 0, width, height);

      for (let b = 0; b < 2; b++) {
        const grad = ctx.createLinearGradient(0, 0, width, height * 0.75);
        grad.addColorStop(0, b === 0 ? "rgba(32, 138, 198, 0.14)" : "rgba(115, 224, 255, 0.08)");
        grad.addColorStop(0.55, "rgba(75, 165, 235, 0.07)");
        grad.addColorStop(1, "rgba(242, 218, 146, 0.05)");
        ctx.fillStyle = grad;
        ctx.beginPath();
        ctx.moveTo(0, height * (0.18 + b * 0.14));
        for (let x = 0; x <= width + 60; x += 60) {
          const y = height * (0.18 + b * 0.14) + Math.sin(x * 0.004 + elapsed * (0.85 + b * 0.35)) * 68;
          ctx.lineTo(x, y);
        }
        ctx.lineTo(width, height * 0.65);
        ctx.lineTo(0, height * 0.6);
        ctx.closePath();
        ctx.fill();
      }

      const mwGrad = ctx.createLinearGradient(0, height * 0.85, width, height * 0.12);
      mwGrad.addColorStop(0, "rgba(20, 52, 102, 0)");
      mwGrad.addColorStop(0.5, "rgba(128, 195, 255, 0.07)");
      mwGrad.addColorStop(1, "rgba(242, 218, 146, 0)");
      ctx.fillStyle = mwGrad;
      ctx.fillRect(0, 0, width, height);

      stars.forEach((s) => {
        s.tw += dt * s.sp;
        const alpha = 0.22 + 0.6 * (0.5 + 0.5 * Math.sin(s.tw));
        ctx.fillStyle = `rgba(225, 246, 255, ${alpha})`;
        ctx.beginPath();
        ctx.arc(s.x * width, s.y * height, s.r, 0, Math.PI * 2);
        ctx.fill();
      });

      shootingTimer -= dt;
      if (shootingTimer <= 0) {
        shootingStars.push({
          x: Math.random() * width * 0.75,
          y: Math.random() * height * 0.35,
          vx: 260 + Math.random() * 140,
          vy: 110 + Math.random() * 70,
          life: 0.9
        });
        shootingTimer = 4.5 + Math.random() * 4.5;
      }
      for (let i = shootingStars.length - 1; i >= 0; i--) {
        const st = shootingStars[i];
        st.x += st.vx * dt;
        st.y += st.vy * dt;
        st.life -= dt;
        if (st.life <= 0) { shootingStars.splice(i, 1); continue; }
        ctx.strokeStyle = `rgba(255, 244, 206, ${st.life * 0.75})`;
        ctx.lineWidth = 1.6;
        ctx.beginPath();
        ctx.moveTo(st.x, st.y);
        ctx.lineTo(st.x - st.vx * 0.12, st.y - st.vy * 0.12);
        ctx.stroke();
      }

      ripples.forEach((rp) => {
        rp.radius += dt * 28;
        if (rp.radius > rp.maxRadius) {
          rp.radius = 8;
          rp.x = 0.14 + Math.random() * 0.72;
          rp.y = 0.16 + Math.random() * 0.68;
        }
        const alpha = (1 - rp.radius / rp.maxRadius) * 0.18;
        ctx.strokeStyle = `rgba(140, 232, 255, ${alpha})`;
        ctx.lineWidth = 1.2;
        ctx.beginPath();
        ctx.arc(rp.x * width, rp.y * height, rp.radius, 0, Math.PI * 2);
        ctx.stroke();
      });

      bubbles.forEach((b) => {
        b.y -= b.speed * dt;
        b.drift += dt * 1.4;
        if (b.y < -0.05) { b.y = 1.05; b.x = Math.random(); }
        ctx.strokeStyle = "rgba(190, 244, 255, 0.28)";
        ctx.lineWidth = 1;
        ctx.beginPath();
        ctx.arc(b.x * width + Math.sin(b.drift) * 11, b.y * height, b.r, 0, Math.PI * 2);
        ctx.stroke();
      });

      const headTargetX = width * 0.5 + Math.cos(elapsed * 0.55) * (width * 0.37);
      const headTargetY = height * 0.46 + Math.sin(elapsed * 0.92) * (height * 0.25);
      const lerp = 1 - Math.exp(-dt * 6.5);
      spine[0].x += (headTargetX - spine[0].x) * lerp;
      spine[0].y += (headTargetY - spine[0].y) * lerp;

      const spacing = Math.max(6.8, Math.min(13.5, width / 108));
      for (let i = 1; i < NODE_COUNT; i++) {
        const prev = spine[i - 1];
        const curr = spine[i];
        const dx = curr.x - prev.x;
        const dy = curr.y - prev.y;
        const dist = Math.hypot(dx, dy) || 1;
        const wave = Math.sin(elapsed * 2.35 - i * 0.13) * 1.25;
        curr.x = prev.x + (dx / dist) * spacing;
        curr.y = prev.y + (dy / dist) * spacing + wave * 0.32;
      }

      const frontAnchor = spine[22];
      const frontAngle = Math.atan2(frontAnchor.y - spine[20].y, frontAnchor.x - spine[20].x);
      drawLeg(frontAnchor, frontAngle, 1.0, -1);
      drawLeg(frontAnchor, frontAngle, 0.92, 1);

      const backAnchor = spine[68];
      const backAngle = Math.atan2(backAnchor.y - spine[66].y, backAnchor.x - spine[66].x);
      drawLeg(backAnchor, backAngle, 0.78, -1);
      drawLeg(backAnchor, backAngle, 0.72, 1);

      ctx.save();
      ctx.lineCap = "round";
      ctx.lineJoin = "round";

      for (let i = 0; i < NODE_COUNT - 1; i++) {
        const p1 = spine[i];
        const p2 = spine[i + 1];
        const ratio = 1 - i / NODE_COUNT;
        const thickness = Math.max(2.2, ratio * 30);

        ctx.strokeStyle = `rgba(140, 232, 255, ${0.06 + ratio * 0.19})`;
        ctx.lineWidth = thickness;
        ctx.beginPath();
        ctx.moveTo(p1.x, p1.y);
        ctx.lineTo(p2.x, p2.y);
        ctx.stroke();

        if (i % 2 === 0) {
          ctx.strokeStyle = `rgba(220, 248, 255, ${0.05 + ratio * 0.18})`;
          ctx.lineWidth = Math.max(1, ratio * 6);
          ctx.beginPath();
          ctx.arc(p1.x, p1.y, thickness * 0.25, 0, Math.PI * 2);
          ctx.stroke();
        }

        if (i % 3 === 0) {
          ctx.strokeStyle = `rgba(242, 218, 146, ${0.08 + ratio * 0.24})`;
          ctx.lineWidth = Math.max(1.2, ratio * 8.5);
          ctx.beginPath();
          ctx.moveTo(p1.x, p1.y - thickness * 0.45);
          ctx.lineTo(p1.x - 11 * ratio, p1.y - thickness * 1.24);
          ctx.stroke();
        }
      }

      const tail = spine[NODE_COUNT - 1];
      const preTail = spine[NODE_COUNT - 4];
      const tailAngle = Math.atan2(tail.y - preTail.y, tail.x - preTail.x);
      ctx.save();
      ctx.translate(tail.x, tail.y);
      ctx.rotate(tailAngle);
      ctx.strokeStyle = "rgba(242, 218, 146, 0.42)";
      ctx.lineWidth = 2.1;
      [-1, 0, 1].forEach((dir) => {
        ctx.beginPath();
        ctx.moveTo(0, 0);
        ctx.quadraticCurveTo(18, dir * 15, 42, dir * 9);
        ctx.stroke();
      });
      ctx.restore();

      const head = spine[0];
      const neck = spine[2];
      const angle = Math.atan2(head.y - neck.y, head.x - neck.x);
      ctx.translate(head.x, head.y);
      ctx.rotate(angle);

      ctx.fillStyle = "rgba(235, 248, 255, 0.44)";
      ctx.beginPath();
      ctx.ellipse(0, 0, 31, 13.5, 0, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#fff0bd";
      ctx.beginPath();
      ctx.arc(10, -4, 3.2, 0, Math.PI * 2);
      ctx.fill();

      ctx.strokeStyle = "rgba(242, 218, 146, 0.75)";
      ctx.lineWidth = 2.5;
      [-1, 1].forEach((side) => {
        ctx.beginPath();
        ctx.moveTo(4, side * 5);
        ctx.quadraticCurveTo(-26, side * 26, -62, side * 16);
        ctx.stroke();

        ctx.strokeStyle = "rgba(175, 238, 255, 0.52)";
        ctx.lineWidth = 1.5;
        ctx.beginPath();
        ctx.moveTo(16, side * 6);
        ctx.quadraticCurveTo(2, side * 36, -28, side * 46);
        ctx.stroke();
        ctx.strokeStyle = "rgba(242, 218, 146, 0.75)";
        ctx.lineWidth = 2.5;
      });

      ctx.restore();
      requestAnimationFrame(drawBackground);
    }
    requestAnimationFrame(drawBackground);
  </script>
</body>
</html>
