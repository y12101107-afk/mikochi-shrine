<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>深海 / ミコチ神社⛩️｜バーチャル神社</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Shippori+Mincho:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-abyss: #030916;
      --bg-deep: #071933;
      --bg-panel: rgba(8, 23, 48, 0.72);
      --gold: #f0d78c;
      --gold-soft: rgba(240, 215, 140, 0.35);
      --cyan: #8ce8ff;
      --text-main: #eef6ff;
      --text-muted: #b6cbe3;
      --border: rgba(164, 217, 255, 0.22);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: "Shippori Mincho", serif;
      background: radial-gradient(circle at 50% 0%, #0d2b57 0%, var(--bg-deep) 45%, var(--bg-abyss) 100%);
      color: var(--text-main);
      line-height: 1.9;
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
      z-index: 30;
      backdrop-filter: blur(12px);
      background: rgba(4, 13, 29, 0.72);
      border-bottom: 1px solid var(--border);
      padding: 10px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
    }

    .brand-mini {
      display: flex;
      flex-direction: column;
      line-height: 1.25;
      color: var(--gold);
      font-weight: 600;
      letter-spacing: 0.14em;
      font-size: 0.9rem;
    }

    .nav-links {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      align-items: center;
    }

    .nav-links a {
      color: var(--text-muted);
      text-decoration: none;
      font-size: 0.78rem;
      padding: 5px 10px;
      border-radius: 999px;
      border: 1px solid transparent;
      transition: 0.25s ease;
    }

    .nav-links a:hover {
      color: var(--gold);
      border-color: var(--gold-soft);
      background: rgba(240, 215, 140, 0.08);
    }

    .audio-controls {
      display: flex;
      gap: 8px;
      align-items: center;
    }

    .pill-btn {
      background: rgba(12, 34, 68, 0.85);
      color: var(--gold);
      border: 1px solid var(--gold-soft);
      border-radius: 999px;
      padding: 6px 14px;
      font-family: inherit;
      font-size: 0.8rem;
      cursor: pointer;
      transition: 0.25s ease;
    }

    .pill-btn:hover,
    .pill-btn.active {
      background: linear-gradient(135deg, rgba(240, 215, 140, 0.26), rgba(140, 232, 255, 0.18));
      box-shadow: 0 0 18px rgba(240, 215, 140, 0.28);
    }

    main {
      position: relative;
      z-index: 10;
      max-width: 920px;
      margin: 0 auto;
      padding: 24px 18px 64px;
    }

    .hero-card,
    .footer-card {
      background: linear-gradient(180deg, rgba(10, 29, 60, 0.78), rgba(4, 13, 29, 0.86));
      border: 1px solid var(--gold-soft);
      border-radius: 26px;
      padding: 46px 24px;
      text-align: center;
      box-shadow: 0 24px 70px rgba(0, 0, 0, 0.45), inset 0 0 40px rgba(140, 232, 255, 0.07);
      margin-bottom: 34px;
    }

    .shrine-eyebrow {
      color: var(--cyan);
      font-size: 0.85rem;
      letter-spacing: 0.28em;
      margin-bottom: 12px;
    }

    .shrine-title {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 6px;
      margin-bottom: 18px;
    }

    .title-sub {
      font-size: clamp(1.15rem, 3vw, 1.55rem);
      letter-spacing: 0.45em;
      color: var(--cyan);
      text-shadow: 0 0 22px rgba(140, 232, 255, 0.45);
    }

    .title-main {
      font-size: clamp(2.1rem, 6.2vw, 3.35rem);
      font-weight: 700;
      letter-spacing: 0.16em;
      color: var(--gold);
      text-shadow: 0 0 28px rgba(240, 215, 140, 0.42);
    }

    .nameplate {
      display: inline-block;
      padding: 10px 24px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: rgba(6, 19, 41, 0.72);
      color: var(--text-main);
      font-size: 0.96rem;
      letter-spacing: 0.12em;
      margin-bottom: 24px;
    }

    .hero-copy {
      max-width: 640px;
      margin: 0 auto 28px;
      color: var(--text-muted);
      font-size: 0.97rem;
    }

    .sns-stack {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
      max-width: 340px;
      margin: 0 auto;
    }

    .sns-btn {
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      text-decoration: none;
      padding: 13px 20px;
      border-radius: 14px;
      font-weight: 600;
      letter-spacing: 0.08em;
      transition: transform 0.22s ease, box-shadow 0.22s ease;
    }

    .sns-btn.x-btn {
      background: linear-gradient(135deg, rgba(240, 215, 140, 0.22), rgba(140, 232, 255, 0.16));
      border: 1px solid var(--gold);
      color: var(--gold);
    }

    .sns-btn.palmu-btn {
      background: rgba(11, 31, 63, 0.88);
      border: 1px solid var(--border);
      color: var(--cyan);
    }

    .sns-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 28px rgba(140, 232, 255, 0.2);
    }

    section.panel {
      background: var(--bg-panel);
      backdrop-filter: blur(10px);
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 32px 24px;
      margin-bottom: 28px;
      box-shadow: 0 16px 45px rgba(0, 0, 0, 0.35);
    }

    .section-title {
      text-align: center;
      font-size: 1.45rem;
      color: var(--gold);
      letter-spacing: 0.18em;
      margin-bottom: 22px;
    }

    .lore-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 12px;
      margin-top: 20px;
    }

    .lore-chip {
      background: rgba(5, 16, 36, 0.75);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px;
      text-align: center;
    }

    .lore-chip small {
      display: block;
      color: var(--cyan);
      font-size: 0.78rem;
      margin-bottom: 4px;
    }

    .worship-box {
      text-align: center;
      max-width: 620px;
      margin: 0 auto;
    }

    .offering-row {
      display: flex;
      gap: 8px;
      justify-content: center;
      flex-wrap: wrap;
      margin: 16px 0;
    }

    .offering-btn {
      background: rgba(11, 31, 63, 0.85);
      color: var(--gold);
      border: 1px solid var(--gold-soft);
      border-radius: 999px;
      padding: 8px 16px;
      font-family: inherit;
      cursor: pointer;
    }

    .offering-btn.selected {
      background: var(--gold);
      color: #061226;
      font-weight: 700;
    }

    .wish-input {
      width: 100%;
      min-height: 82px;
      border-radius: 14px;
      border: 1px solid var(--border);
      background: rgba(4, 13, 29, 0.85);
      color: var(--text-main);
      font-family: inherit;
      padding: 12px 14px;
      margin-bottom: 14px;
      resize: vertical;
    }

    .action-row {
      display: flex;
      gap: 10px;
      justify-content: center;
      flex-wrap: wrap;
    }

    .gold-btn {
      background: linear-gradient(135deg, #f3dc9b, #cfa74d);
      color: #071326;
      border: none;
      border-radius: 999px;
      padding: 12px 26px;
      font-family: inherit;
      font-weight: 700;
      letter-spacing: 0.12em;
      cursor: pointer;
      box-shadow: 0 8px 24px rgba(240, 215, 140, 0.28);
    }

    .status-note {
      margin-top: 16px;
      padding: 14px 18px;
      border-radius: 14px;
      background: rgba(240, 215, 140, 0.1);
      border: 1px solid var(--gold-soft);
      color: var(--gold);
      min-height: 52px;
    }

    .omikuji-result {
      margin-top: 20px;
      padding: 22px;
      border-radius: 18px;
      border: 1px solid var(--gold);
      background: linear-gradient(180deg, rgba(14, 37, 74, 0.9), rgba(5, 15, 33, 0.95));
      display: none;
    }

    .omikuji-result.show {
      display: block;
    }

    .omikuji-rank {
      font-size: 2rem;
      color: var(--gold);
      text-align: center;
      font-weight: 700;
      letter-spacing: 0.2em;
      margin-bottom: 8px;
    }

    .omikuji-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 10px;
      margin: 14px 0;
    }

    .omikuji-item {
      background: rgba(4, 13, 29, 0.72);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px 12px;
      font-size: 0.9rem;
    }

    .omikuji-item strong {
      color: var(--cyan);
      display: block;
      font-size: 0.78rem;
    }

    .norito-box {
      border: 1px solid var(--gold-soft);
      border-radius: 18px;
      padding: 26px 20px;
      background: rgba(4, 12, 27, 0.78);
      text-align: center;
      white-space: pre-line;
      font-size: 0.96rem;
    }

    .menu-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 14px;
    }

    .menu-card {
      background: rgba(5, 16, 36, 0.8);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 18px;
      white-space: pre-line;
      font-size: 0.9rem;
    }

    .menu-card h3 {
      color: var(--gold);
      font-size: 1.02rem;
      margin-bottom: 8px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 6px;
    }

    .schedule-list {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 10px;
      margin-bottom: 16px;
    }

    .schedule-item {
      background: rgba(5, 16, 36, 0.8);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px 14px;
      font-size: 0.9rem;
    }

    .schedule-item strong {
      color: var(--gold);
      display: block;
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
      background: rgba(5, 16, 36, 0.82);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px 14px;
      font-size: 0.9rem;
    }

    .copy-btn {
      background: rgba(240, 215, 140, 0.16);
      color: var(--gold);
      border: 1px solid var(--gold-soft);
      border-radius: 999px;
      padding: 5px 12px;
      font-family: inherit;
      font-size: 0.78rem;
      cursor: pointer;
      white-space: nowrap;
    }

    .rules-list {
      display: grid;
      gap: 10px;
      white-space: pre-line;
      font-size: 0.92rem;
    }

    .rule-card {
      background: rgba(5, 16, 36, 0.78);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px 16px;
    }

    .copyright {
      margin-top: 22px;
      color: var(--text-muted);
      font-size: 0.8rem;
      letter-spacing: 0.1em;
    }
  </style>
</head>
<body>
  <canvas id="bg-canvas"></canvas>

  <header class="topbar">
    <div class="brand-mini">
      <span>深海</span>
      <span>ミコチ神社⛩️</span>
    </div>
    <nav class="nav-links">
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
      <p class="hero-copy">
        ようこそ、深海の御神域へ。ここは、深海の織姫が守る小さな神社。<br />
        水龍と銀河に見守られながら、人と人とのご縁を結び、笑顔と癒やしを届ける場所。<br />
        🌸 自由参拝・初見様大歓迎 ／ 🐉 タロット・オラクルカード占い ／ 🎐 お歌・朗読・自由雑談 ／ 🎊 祭事・特別企画 ／ ⛩️ おみくじ・御守り企画
      </p>
      <div class="sns-stack">
        <a class="sns-btn x-btn" href="https://x.com/tukuyomitsumugi" target="_blank" rel="noopener noreferrer">X（公式アカウント）</a>
        <a class="sns-btn palmu-btn" href="https://app.palmu.jp/users/9b3f8c753f9e4fb886f6" target="_blank" rel="noopener noreferrer">Palmu（配信ルーム）</a>
      </div>
    </section>

    <section id="lore" class="panel">
      <h2 class="section-title">🌊 御由緒・世界観</h2>
      <p style="text-align:center; color:var(--text-muted); white-space:pre-line;">
        創設者・神主：宝月 御瑚都（ミコチ）
        参拝はいつでも自由。何かを頑張りたい日も、ちょっと疲れてしまった日も、ただ誰かとお話ししたい日も。
        どうぞお気軽にお立ち寄りください。あなたとのご縁に感謝を込めて。
      </p>
      <div class="lore-grid">
        <div class="lore-chip"><small>守護龍</small>蒼銀龍</div>
        <div class="lore-chip"><small>御神宝</small>蒼銀の宝珠</div>
        <div class="lore-chip"><small>世界観</small>深海 × 水龍 × 銀河</div>
      </div>
    </section>

    <section id="worship" class="panel">
      <h2 class="section-title">⛩️ デジタル参拝</h2>
      <div class="worship-box">
        <p style="color:var(--text-muted);">お賽銭を選び、願い事を込めて「二礼二拍手一礼」をお奉げください。</p>
        <div class="offering-row" id="offering-row">
          <button class="offering-btn selected" data-amount="5円（ご縁）" type="button">5円（ご縁）</button>
          <button class="offering-btn" data-amount="50円（五重の縁）" type="button">50円</button>
          <button class="offering-btn" data-amount="500円（大願）" type="button">500円</button>
          <button class="offering-btn" data-amount="蒼銀の宝珠（無償）" type="button">宝珠奉納</button>
        </div>
        <textarea id="wish-input" class="wish-input" placeholder="願い事やご挨拶をお書きください（任意）"></textarea>
        <div class="action-row">
          <button id="pray-btn" class="gold-btn" type="button">鈴を鳴らして参拝する</button>
        </div>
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
      <div class="kirakome-list" id="kirakome-list"></div>
    </section>

    <section id="rules" class="panel">
      <h2 class="section-title">🌸 神社の決まり・参拝ルール</h2>
      <div class="rules-list">
        <div class="rule-card">【第一条】自由参拝：参拝はいつでも自由！ご挨拶だけでも、お話だけでも大歓迎です。</div>
        <div class="rule-card">【第二条】みんな平等：初見様・常連様を問わず、すべての参拝者を大切にします。誰もが気軽に立ち寄れる神社を目指します。</div>
        <div class="rule-card">【第三条】奉納について：ギフト・応援はすべて任意です。無理な課金やギフトの強要は禁止！お気持ちだけでも十分嬉しい奉納です。</div>
        <div class="rule-card">【第四条】迷惑行為の禁止：誹謗中傷・暴言・荒らし・過度な干渉は禁止です。他の参拝者への迷惑行為もご遠慮ください。</div>
        <div class="rule-card">【第五条】ご縁を大切に：他の配信者様や参拝者様への敬意と思いやりを忘れずに。楽しく温かい交流をお願いいたします。</div>
        <div class="rule-card">【第六条】占いについて：タロット・オラクルカードは、楽しみや気づきを得るためのものです。占いの結果を絶対的なものとせず、最後はご自身の判断を大切にしてください。</div>
        <div class="rule-card">【第七条】神社の平穏：神社の雰囲気を乱す行為や、他の方が不快になる言動はお控えください。必要に応じて神主ミコチより注意・対応を行います。</div>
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
    // Kirakome copy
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

    // Web Audio: Flute, Kagura Bell, Taiko + SFX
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
      if (audioCtx && audioCtx.state === "suspended") {
        audioCtx.resume();
      }
      return audioCtx;
    }

    function playBell(freq = 1760, duration = 1.1, gainVal = 0.08) {
      if (!sfxEnabled) return;
      const ctx = ensureAudio();
      if (!ctx) return;
      const now = ctx.currentTime;
      [1, 1.48, 2.13].forEach((mult, idx) => {
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = "sine";
        osc.frequency.setValueAtTime(freq * mult, now);
        gain.gain.setValueAtTime(gainVal / (idx + 1), now);
        gain.gain.exponentialRampToValueAtTime(0.0001, now + duration / (idx * 0.4 + 1));
        osc.connect(gain).connect(ctx.destination);
        osc.start(now);
        osc.stop(now + duration);
      });
    }

    function playTaiko(timeOffset = 0, strength = 0.25) {
      const ctx = ensureAudio();
      if (!ctx) return;
      const now = ctx.currentTime + timeOffset;
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = "triangle";
      osc.frequency.setValueAtTime(118, now);
      osc.frequency.exponentialRampToValueAtTime(42, now + 0.45);
      gain.gain.setValueAtTime(strength, now);
      gain.gain.exponentialRampToValueAtTime(0.0008, now + 0.55);
      osc.connect(gain).connect(ctx.destination);
      osc.start(now);
      osc.stop(now + 0.6);
    }

    function playFlute(freq, duration = 1.4, gainVal = 0.045) {
      const ctx = ensureAudio();
      if (!ctx) return;
      const now = ctx.currentTime;
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = "sine";
      osc.frequency.setValueAtTime(freq, now);
      gain.gain.setValueAtTime(0.0001, now);
      gain.gain.linearRampToValueAtTime(gainVal, now + 0.14);
      gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);
      osc.connect(gain).connect(ctx.destination);
      osc.start(now);
      osc.stop(now + duration + 0.05);
    }

    const scaleFreqs = [587.33, 659.25, 783.99, 880.0, 1046.5, 880.0, 783.99, 587.33];
    function startBgm() {
      stopBgm();
      ensureAudio();
      bgmEnabled = true;
      document.getElementById("bgm-toggle").textContent = "祭事BGM：ON";
      document.getElementById("bgm-toggle").classList.add("active");
      const tick = () => {
        if (!bgmEnabled) return;
        const note = scaleFreqs[stepIndex % scaleFreqs.length];
        playFlute(note, 1.5, 0.04);
        if (stepIndex % 4 === 0) playTaiko(0, 0.14);
        if (stepIndex % 4 === 2) playTaiko(0, 0.08);
        if (stepIndex % 8 === 6) {
          const prevSfx = sfxEnabled;
          sfxEnabled = true;
          playBell(2093, 0.7, 0.03);
          sfxEnabled = prevSfx;
        }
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

    // Offering & Worship
    let selectedOffering = "5円（ご縁）";
    document.querySelectorAll(".offering-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".offering-btn").forEach((b) => b.classList.remove("selected"));
        btn.classList.add("selected");
        selectedOffering = btn.dataset.amount;
        playBell(1567.98, 0.5, 0.05);
      });
    });

    document.getElementById("pray-btn").addEventListener("click", () => {
      playBell(1975.53, 1.3, 0.09);
      playTaiko(0.35, 0.16);
      const wish = document.getElementById("wish-input").value.trim();
      const status = document.getElementById("pray-status");
      status.textContent = wish
        ? `「${selectedOffering}」を奉納いたしました。願い「${wish}」が蒼銀龍に届きました✨`
        : `「${selectedOffering}」を奉納いたしました。二礼二拍手一礼、良きご縁が巡りますように⛩️`;
    });

    // Omikuji (All categories)
    const ranks = ["大吉", "中吉", "小吉", "吉", "末吉", "凶"];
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

    document.getElementById("draw-omikuji-btn").addEventListener("click", () => {
      playBell(2093, 1.1, 0.08);
      const rankIdx = Math.floor(Math.random() * ranks.length);
      const rank = ranks[rankIdx];
      const poem = poems[Math.floor(Math.random() * poems.length)];
      const grid = document.getElementById("omikuji-grid");
      grid.innerHTML = "";
      Object.entries(fortunes).forEach(([label, list]) => {
        const card = document.createElement("div");
        card.className = "omikuji-item";
        const val = list[Math.min(list.length - 1, Math.floor(Math.random() * list.length))];
        card.innerHTML = `<strong>${label}</strong>${val}`;
        grid.appendChild(card);
      });
      document.getElementById("omikuji-rank").textContent = rank;
      document.getElementById("omikuji-poem").textContent = poem;
      document.getElementById("omikuji-result").classList.add("show");
    });

    // Background Canvas: Aurora + Ripples/Bubbles + Milky Way + 112-node Majestic Dragon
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

    const stars = Array.from({ length: 140 }, () => ({
      x: Math.random(),
      y: Math.random(),
      r: Math.random() * 1.6 + 0.4,
      tw: Math.random() * Math.PI * 2,
      sp: 0.008 + Math.random() * 0.02
    }));

    const bubbles = Array.from({ length: 34 }, () => ({
      x: Math.random(),
      y: Math.random(),
      r: Math.random() * 4 + 1.2,
      speed: 0.0004 + Math.random() * 0.0009,
      drift: Math.random() * Math.PI * 2
    }));

    const ripples = Array.from({ length: 5 }, (_, i) => ({
      x: (0.2 + i * 0.16),
      y: (0.25 + (i % 3) * 0.24),
      radius: i * 45,
      maxRadius: 240
    }));

    const NODE_COUNT = 112;
    const spine = Array.from({ length: NODE_COUNT }, (_, i) => ({
      x: width * 0.5 - i * 8,
      y: height * 0.45
    }));

    let t = 0;
    function drawBackground() {
      t += 0.008;
      ctx.clearRect(0, 0, width, height);

      // 1. Aurora & deep sea light beams
      const auroraGrad = ctx.createLinearGradient(0, 0, width, height * 0.7);
      auroraGrad.addColorStop(0, "rgba(28, 120, 175, 0.14)");
      auroraGrad.addColorStop(0.5, "rgba(110, 220, 255, 0.08)");
      auroraGrad.addColorStop(1, "rgba(240, 215, 140, 0.06)");
      ctx.fillStyle = auroraGrad;
      ctx.beginPath();
      ctx.moveTo(0, height * 0.25);
      for (let x = 0; x <= width; x += 60) {
        const y = height * 0.22 + Math.sin(x * 0.004 + t * 1.4) * 65;
        ctx.lineTo(x, y);
      }
      ctx.lineTo(width, height * 0.55);
      ctx.lineTo(0, height * 0.5);
      ctx.closePath();
      ctx.fill();

      // 3. Milky Way & stars
      stars.forEach((s) => {
        s.tw += s.sp;
        const alpha = 0.25 + 0.55 * (0.5 + 0.5 * Math.sin(s.tw));
        ctx.fillStyle = `rgba(220, 245, 255, ${alpha})`;
        ctx.beginPath();
        ctx.arc(s.x * width, s.y * height, s.r, 0, Math.PI * 2);
        ctx.fill();
      });

      // 2. Ripples & rising bubbles
      ripples.forEach((rp) => {
        rp.radius += 0.45;
        if (rp.radius > rp.maxRadius) {
          rp.radius = 8;
          rp.x = 0.15 + Math.random() * 0.7;
          rp.y = 0.15 + Math.random() * 0.7;
        }
        const alpha = (1 - rp.radius / rp.maxRadius) * 0.18;
        ctx.strokeStyle = `rgba(140, 232, 255, ${alpha})`;
        ctx.lineWidth = 1.2;
        ctx.beginPath();
        ctx.arc(rp.x * width, rp.y * height, rp.radius, 0, Math.PI * 2);
        ctx.stroke();
      });

      bubbles.forEach((b) => {
        b.y -= b.speed;
        b.drift += 0.02;
        if (b.y < -0.05) {
          b.y = 1.05;
          b.x = Math.random();
        }
        ctx.strokeStyle = "rgba(185, 242, 255, 0.28)";
        ctx.lineWidth = 1;
        ctx.beginPath();
        ctx.arc(b.x * width + Math.sin(b.drift) * 10, b.y * height, b.r, 0, Math.PI * 2);
        ctx.stroke();
      });

      // 4. Majestic 112-node 蒼銀龍
      const headTargetX = width * 0.5 + Math.cos(t * 0.85) * (width * 0.36);
      const headTargetY = height * 0.46 + Math.sin(t * 1.45) * (height * 0.24);
      spine[0].x += (headTargetX - spine[0].x) * 0.08;
      spine[0].y += (headTargetY - spine[0].y) * 0.08;

      const spacing = Math.max(6.5, Math.min(13, width / 110));
      for (let i = 1; i < NODE_COUNT; i++) {
        const prev = spine[i - 1];
        const curr = spine[i];
        const dx = curr.x - prev.x;
        const dy = curr.y - prev.y;
        const dist = Math.hypot(dx, dy) || 1;
        const wave = Math.sin(t * 3.2 - i * 0.14) * 1.1;
        curr.x = prev.x + (dx / dist) * spacing;
        curr.y = prev.y + (dy / dist) * spacing + wave * 0.35;
      }

      ctx.save();
      ctx.lineCap = "round";
      ctx.lineJoin = "round";

      for (let i = 0; i < NODE_COUNT - 1; i++) {
        const p1 = spine[i];
        const p2 = spine[i + 1];
        const ratio = 1 - i / NODE_COUNT;
        const thickness = Math.max(2, ratio * 28);
        ctx.strokeStyle = `rgba(140, 232, 255, ${0.06 + ratio * 0.18})`;
        ctx.lineWidth = thickness;
        ctx.beginPath();
        ctx.moveTo(p1.x, p1.y);
        ctx.lineTo(p2.x, p2.y);
        ctx.stroke();

        if (i % 4 === 0) {
          ctx.strokeStyle = `rgba(240, 215, 140, ${0.08 + ratio * 0.22})`;
          ctx.lineWidth = Math.max(1.2, ratio * 8);
          ctx.beginPath();
          ctx.moveTo(p1.x, p1.y - thickness * 0.45);
          ctx.lineTo(p1.x - 10 * ratio, p1.y - thickness * 1.15);
          ctx.stroke();
        }
      }

      // Head, horns, whiskers
      const head = spine[0];
      const neck = spine[2];
      const angle = Math.atan2(head.y - neck.y, head.x - neck.x);
      ctx.translate(head.x, head.y);
      ctx.rotate(angle);

      ctx.fillStyle = "rgba(235, 248, 255, 0.38)";
      ctx.beginPath();
      ctx.ellipse(0, 0, 28, 13, 0, 0, Math.PI * 2);
      ctx.fill();

      ctx.strokeStyle = "rgba(240, 215, 140, 0.65)";
      ctx.lineWidth = 2.4;
      [-1, 1].forEach((side) => {
        ctx.beginPath();
        ctx.moveTo(4, side * 5);
        ctx.quadraticCurveTo(-24, side * 24, -56, side * 16);
        ctx.stroke();

        ctx.strokeStyle = "rgba(175, 238, 255, 0.45)";
        ctx.lineWidth = 1.4;
        ctx.beginPath();
        ctx.moveTo(16, side * 6);
        ctx.quadraticCurveTo(2, side * 34, -26, side * 42);
        ctx.stroke();
        ctx.strokeStyle = "rgba(240, 215, 140, 0.65)";
        ctx.lineWidth = 2.4;
      });

      ctx.restore();
      requestAnimationFrame(drawBackground);
    }
    drawBackground();
  </script>
</body>
</html>
