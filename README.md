<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>深海 ミコチ神社⛩️ | バーチャル神社</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+JP:wght@400;600;700&family=Shippori+Mincho:wght@500;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-deep: #020816;
      --bg-mid: #051630;
      --card-bg: rgba(7, 22, 48, 0.72);
      --card-border: rgba(155, 215, 255, 0.25);
      --gold: #f5d88e;
      --gold-deep: #c99e46;
      --silver-blue: #b8e3ff;
      --text-main: #f2f7ff;
      --text-sub: #b4cbe4;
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
      font-family: "Shippori Mincho", "Noto Serif JP", serif;
      background: radial-gradient(circle at 50% 0%, #0b264e 0%, var(--bg-mid) 40%, var(--bg-deep) 100%);
      color: var(--text-main);
      line-height: 1.85;
      overflow-x: hidden;
      min-height: 100vh;
    }

    /* 背景キャンバス */
    #bgCanvas {
      position: fixed;
      top: 0;
      left: 0;
      width: 100vw;
      height: 100vh;
      z-index: 0;
      pointer-events: none;
    }

    /* コンテンツレイヤー */
    .wrapper {
      position: relative;
      z-index: 1;
      max-width: 820px;
      margin: 0 auto;
      padding: 0 18px 60px;
    }

    /* 右上BGMボタン */
    .bgm-btn {
      position: fixed;
      top: 14px;
      right: 14px;
      z-index: 100;
      background: rgba(6, 22, 48, 0.85);
      color: var(--gold);
      border: 1px solid rgba(245, 216, 142, 0.5);
      border-radius: 999px;
      padding: 8px 16px;
      font-size: 0.85rem;
      font-family: inherit;
      letter-spacing: 0.08em;
      cursor: pointer;
      backdrop-filter: blur(8px);
      box-shadow: 0 0 18px rgba(100, 190, 255, 0.25);
      transition: all 0.25s ease;
    }

    .bgm-btn:hover {
      background: rgba(18, 46, 92, 0.92);
      transform: translateY(-1px);
    }

    .bgm-btn.playing {
      border-color: var(--silver-blue);
      color: #fff;
      box-shadow: 0 0 22px rgba(120, 215, 255, 0.55);
    }

    /* ヒーロー＆フッター共通タイトルデザイン */
    .hero,
    .footer-shrine {
      text-align: center;
      padding: 84px 16px 48px;
    }

    .hero-sub {
      font-size: 0.85rem;
      letter-spacing: 0.28em;
      color: var(--silver-blue);
      margin-bottom: 14px;
      opacity: 0.9;
    }

    .shrine-title {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 4px;
      margin-bottom: 18px;
    }

    .shrine-title .line-top {
      font-size: 1.55rem;
      letter-spacing: 0.45em;
      color: var(--silver-blue);
      text-indent: 0.45em;
      text-shadow: 0 0 18px rgba(140, 220, 255, 0.65);
    }

    .shrine-title .line-bottom {
      font-size: clamp(2.1rem, 7vw, 3.1rem);
      font-weight: 700;
      letter-spacing: 0.12em;
      color: var(--gold);
      text-shadow: 0 0 26px rgba(245, 216, 142, 0.55), 0 2px 12px rgba(0, 0, 0, 0.8);
    }

    .hero-role {
      font-size: 0.95rem;
      color: var(--text-sub);
      letter-spacing: 0.14em;
      margin-bottom: 28px;
    }

    /* X（上）→ Palmu（下）縦並び統一ボタン */
    .social-stack {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
      width: 100%;
      max-width: 280px;
      margin: 0 auto;
    }

    .social-btn {
      display: block;
      width: 100%;
      text-align: center;
      text-decoration: none;
      padding: 13px 20px;
      border-radius: 999px;
      font-size: 0.95rem;
      font-weight: 600;
      letter-spacing: 0.1em;
      transition: all 0.25s ease;
      backdrop-filter: blur(6px);
    }

    .social-btn.x-btn {
      background: rgba(15, 28, 54, 0.82);
      color: #ffffff;
      border: 1px solid rgba(184, 227, 255, 0.55);
      box-shadow: 0 4px 18px rgba(0, 0, 0, 0.35);
    }

    .social-btn.palmu-btn {
      background: linear-gradient(135deg, rgba(245, 216, 142, 0.92), rgba(201, 158, 70, 0.92));
      color: #0b1930;
      border: 1px solid var(--gold);
      box-shadow: 0 4px 20px rgba(245, 216, 142, 0.3);
    }

    .social-btn:hover {
      transform: translateY(-2px);
      filter: brightness(1.08);
    }

    /* セクションカード */
    section.card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 18px;
      padding: 28px 22px;
      margin-bottom: 26px;
      backdrop-filter: blur(10px);
      box-shadow: 0 12px 34px rgba(0, 0, 0, 0.38);
    }

    .sec-title {
      text-align: center;
      font-size: 1.35rem;
      color: var(--gold);
      letter-spacing: 0.16em;
      margin-bottom: 18px;
      padding-bottom: 10px;
      border-bottom: 1px solid rgba(245, 216, 142, 0.28);
    }

    .sec-text {
      font-size: 0.96rem;
      color: var(--text-main);
    }

    .sec-text p + p {
      margin-top: 12px;
    }

    /* デジタル参拝 */
    .worship-box {
      text-align: center;
    }

    .worship-step-text {
      font-size: 1.05rem;
      color: var(--silver-blue);
      min-height: 2.2em;
      margin: 14px 0 18px;
      letter-spacing: 0.08em;
    }

    .action-btn {
      background: linear-gradient(135deg, #1b4d89, #0e2e5c);
      color: var(--gold);
      border: 1px solid rgba(245, 216, 142, 0.65);
      border-radius: 999px;
      padding: 13px 28px;
      font-size: 1rem;
      font-family: inherit;
      letter-spacing: 0.12em;
      cursor: pointer;
      transition: all 0.25s ease;
      box-shadow: 0 0 20px rgba(100, 190, 255, 0.28);
    }

    .action-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 0 26px rgba(160, 225, 255, 0.45);
    }

    .worship-btns {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
    }

    /* おみくじ */
    .omikuji-result {
      display: none;
      margin-top: 22px;
      padding: 22px 18px;
      border-radius: 14px;
      background: rgba(3, 14, 34, 0.85);
      border: 1px solid rgba(245, 216, 142, 0.45);
      text-align: left;
    }

    .omikuji-rank {
      text-align: center;
      font-size: 1.9rem;
      font-weight: 700;
      color: var(--gold);
      letter-spacing: 0.25em;
      margin-bottom: 10px;
    }

    .omikuji-poem {
      text-align: center;
      font-size: 0.94rem;
      color: var(--silver-blue);
      margin-bottom: 16px;
      padding-bottom: 12px;
      border-bottom: 1px dashed rgba(184, 227, 255, 0.3);
    }

    .omikuji-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 10px 18px;
      font-size: 0.92rem;
    }

    .omikuji-item strong {
      color: var(--gold);
    }

    /* 祝詞 */
    .norito-box {
      background: rgba(3, 14, 34, 0.55);
      border-left: 3px solid var(--gold);
      padding: 18px;
      border-radius: 8px;
      font-size: 0.94rem;
      line-height: 2;
      color: #eaf3ff;
    }

    /* 占いメニュー */
    .menu-grid {
      display: grid;
      gap: 14px;
      margin-top: 14px;
    }

    .menu-item {
      background: rgba(4, 18, 42, 0.65);
      border: 1px solid rgba(184, 227, 255, 0.2);
      border-radius: 12px;
      padding: 14px 16px;
    }

    .menu-item h3 {
      color: var(--gold);
      font-size: 1.02rem;
      margin-bottom: 4px;
    }

    /* スケジュール */
    .schedule-list {
      list-style: none;
      display: grid;
      gap: 8px;
    }

    .schedule-list li {
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      padding: 8px 12px;
      border-bottom: 1px dashed rgba(184, 227, 255, 0.2);
      font-size: 0.94rem;
    }

    .schedule-list .day {
      color: var(--gold);
      font-weight: 600;
    }

    /* キラコメ */
    .kirakome-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: rgba(4, 18, 42, 0.65);
      border: 1px solid rgba(184, 227, 255, 0.2);
      border-radius: 10px;
      padding: 10px 14px;
      margin-top: 10px;
    }

    .kirakome-text {
      font-size: 0.88rem;
      word-break: break-all;
      color: #f4f9ff;
    }

    .copy-btn {
      flex-shrink: 0;
      background: rgba(245, 216, 142, 0.16);
      color: var(--gold);
      border: 1px solid rgba(245, 216, 142, 0.45);
      border-radius: 6px;
      padding: 6px 12px;
      font-size: 0.8rem;
      font-family: inherit;
      cursor: pointer;
    }

    .copy-btn:hover {
      background: rgba(245, 216, 142, 0.3);
    }

    /* ルール */
    .rules-list {
      list-style: none;
      display: grid;
      gap: 10px;
      font-size: 0.93rem;
    }

    .rules-list li strong {
      color: var(--gold);
    }

    .note {
      font-size: 0.84rem;
      color: var(--text-sub);
      margin-top: 10px;
    }

    .copyright {
      margin-top: 26px;
      font-size: 0.82rem;
      color: var(--text-sub);
      letter-spacing: 0.1em;
    }

    .toast {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(12, 36, 74, 0.95);
      color: var(--gold);
      border: 1px solid rgba(245, 216, 142, 0.5);
      padding: 10px 22px;
      border-radius: 999px;
      font-size: 0.88rem;
      z-index: 200;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease;
    }

    .toast.show {
      opacity: 1;
    }
  </style>
</head>
<body>
  <canvas id="bgCanvas"></canvas>

  <button id="bgmToggle" class="bgm-btn" type="button">🎵 BGM OFF</button>

  <div class="wrapper">
    <!-- ヒーローセクション -->
    <header class="hero">
      <p class="hero-sub">VIRTUAL SHRINE</p>
      <h1 class="shrine-title">
        <span class="line-top">深海</span>
        <span class="line-bottom">ミコチ神社⛩️</span>
      </h1>
      <p class="hero-role">深海の織姫・宝月御瑚都（神主） / NeoBright所属</p>
      <div class="social-stack">
        <a class="social-btn x-btn" href="https://x.com/" target="_blank" rel="noopener noreferrer">X（旧Twitter）</a>
        <a class="social-btn palmu-btn" href="https://palmu.jp/" target="_blank" rel="noopener noreferrer">Palmu 配信枠へ</a>
      </div>
    </header>

    <!-- 御由緒・世界観 -->
    <section class="card">
      <h2 class="sec-title">御由緒・世界観</h2>
      <div class="sec-text">
        <p>
          遥か蒼く静かな深海と、星々が巡る銀河が交わる境目に鎮座する<strong>「深海 ミコチ神社⛩️」</strong>。
        </p>
        <p>
          御祭神の使いである雄大な<strong>蒼銀龍（そうぎんりゅう）</strong>が、願いを込めた<strong>蒼銀の宝珠</strong>を守護しながら、訪れる皆様のご縁と運気を優しく照らします。
        </p>
        <p>
          日々の疲れを癒やし、心を整え、明日へ踏み出す小さな光を受け取るためのバーチャル御神域でございます。
        </p>
      </div>
    </section>

    <!-- デジタル参拝 -->
    <section class="card worship-box">
      <h2 class="sec-title">デジタル参拝</h2>
      <p class="sec-text">心を静め、順番にボタンを押してお参りください（効果音が鳴ります）。</p>
      <p id="worshipStatus" class="worship-step-text">まずはお賽銭をお納めください。</p>
      <div class="worship-btns">
        <button class="action-btn" type="button" onclick="doWorship('saisen')">① お賽銭</button>
        <button class="action-btn" type="button" onclick="doWorship('suzu')">② 鈴を鳴らす</button>
        <button class="action-btn" type="button" onclick="doWorship('hakushu')">③ 二礼二拍手一礼</button>
      </div>
    </section>

    <!-- デジタルおみくじ -->
    <section class="card worship-box">
      <h2 class="sec-title">デジタルおみくじ</h2>
      <p class="sec-text">深海の蒼銀龍が、今のあなたに必要な御神託をお届けします。</p>
      <div style="margin-top: 16px;">
        <button class="action-btn" type="button" onclick="drawOmikuji()">おみくじを引く</button>
      </div>
      <div id="omikujiResult" class="omikuji-result">
        <div id="omikujiRank" class="omikuji-rank"></div>
        <div id="omikujiPoem" class="omikuji-poem"></div>
        <div id="omikujiGrid" class="omikuji-grid"></div>
      </div>
    </section>

    <!-- 祝詞 -->
    <section class="card">
      <h2 class="sec-title">大祓・開運招福祈願祝詞</h2>
      <div class="norito-box">
        掛けまくも畏き　深海ミコチ神社の大前に　恐み恐みも白さく<br />
        蒼銀龍の清らかなる導きと　蒼銀の宝珠の御光を賜りて<br />
        参拝せる人々の心の曇りを祓ひ給ひ清め給ひ<br />
        良きご縁と健やかなる日々　豊かなる実りを授け給へと<br />
        恐み恐みも白す
      </div>
    </section>

    <!-- タロット・オラクル占いメニュー -->
    <section class="card">
      <h2 class="sec-title">タロット・オラクル占いメニュー</h2>
      <div class="sec-text">
        <p>※鑑定は<strong>Palmu配信内のみ</strong>での受付となります。</p>
        <div class="menu-grid">
          <div class="menu-item">
            <h3>🌙 簡易1枚引き（ワンオラクル）</h3>
            <p>今日の運勢やちょっとした迷いに。一言メッセージをお届けします。</p>
          </div>
          <div class="menu-item">
            <h3>✨ しっかり鑑定（3枚引き＋補足）</h3>
            <p>恋愛・人間関係・お仕事・これからの流れを丁寧に紐解きます。</p>
          </div>
          <div class="menu-item">
            <h3>🎁 特典・無料枠周り占い</h3>
            <p>配信内の企画や条件達成時など、特別なタイミングでご案内しております。</p>
          </div>
        </div>
        <p class="note">※生死・ギャンブル・医療や法務の専門判断に関する内容は占えませんのでご了承ください。</p>
      </div>
    </section>

    <!-- 営業時間・スケジュール -->
    <section class="card">
      <h2 class="sec-title">営業時間・スケジュール</h2>
      <ul class="schedule-list">
        <li><span class="day">月曜日</span><span>12:00〜15:00 / 18:00〜21:00</span></li>
        <li><span class="day">火曜日</span><span>12:00〜15:00 / 19:00〜22:00</span></li>
        <li><span class="day">水曜日 ☆頑張る日☆</span><span>12:00〜24:00</span></li>
        <li><span class="day">木曜日</span><span>12:00〜13:00</span></li>
        <li><span class="day">金曜日</span><span>18:00〜24:00</span></li>
        <li><span class="day">土曜日 ☆頑張る日☆</span><span>12:00〜24:00</span></li>
        <li><span class="day">日曜日</span><span>12:00〜18:00</span></li>
      </ul>
      <p class="note">※不定休・ゲリラ配信あり。最新情報はXをご確認ください。</p>
    </section>

    <!-- キラコメ集 -->
    <section class="card">
      <h2 class="sec-title">キラコメ集（ワンクリックコピー）</h2>
      <p class="sec-text">配信を一緒に盛り上げてくださる時に、ぜひお使いください✨</p>

      <div class="kirakome-item">
        <span class="kirakome-text">°˖✧ 🫧 🐉 深海ミコチ神社 ⛩️ ✨ 宝珠に願いを ✧˖°</span>
        <button class="copy-btn" type="button" onclick="copyText(this)">コピー</button>
      </div>
      <div class="kirakome-item">
        <span class="kirakome-text">🌊 ☆°˖ 蒼銀龍 ✧ 開運招福 ✧ 御瑚都様 ˖°☆ 💎</span>
        <button class="copy-btn" type="button" onclick="copyText(this)">コピー</button>
      </div>
      <div class="kirakome-item">
        <span class="kirakome-text">⋆⸜ ⛩️ ⸝⋆ 運気上昇 ✧ 宝船 ✧ ミコチ神社 ⋆⸜ 🌊 ⸝⋆</span>
        <button class="copy-btn" type="button" onclick="copyText(this)">コピー</button>
      </div>
    </section>

    <!-- 神社の決まり・参拝ルール -->
    <section class="card">
      <h2 class="sec-title">神社の決まり・参拝ルール</h2>
      <ul class="rules-list">
        <li><strong>第一条：</strong>皆様が穏やかに過ごせるよう、思いやりのある言葉でお過ごしください。</li>
        <li><strong>第二条：</strong>他のリスナー様への攻撃・マウント・過度な詮索はお控えください。</li>
        <li><strong>第三条：</strong>配信の雰囲気を乱すコメントや荒らし行為はご遠慮ください。</li>
        <li><strong>第四条：</strong>個人情報やプライバシーに関わる発言は禁止といたします。</li>
        <li><strong>第五条：</strong>他枠様の宣伝や過度な話題の独占はお控えください。</li>
        <li><strong>第六条：</strong>占い結果の受け止め方はご自身の心を大切になさってください。</li>
        <li><strong>第七条：</strong>深海ミコチ神社のひとときを、どうぞ楽しくご参拝ください。</li>
      </ul>
    </section>

    <!-- フッター（トップと完全統一デザイン） -->
    <footer class="footer-shrine">
      <div class="shrine-title">
        <span class="line-top">深海</span>
        <span class="line-bottom">ミコチ神社⛩️</span>
      </div>
      <div class="social-stack" style="margin-top: 22px;">
        <a class="social-btn x-btn" href="https://x.com/" target="_blank" rel="noopener noreferrer">X（旧Twitter）</a>
        <a class="social-btn palmu-btn" href="https://palmu.jp/" target="_blank" rel="noopener noreferrer">Palmu 配信枠へ</a>
      </div>
      <p class="copyright">&copy; 深海 ミコチ神社⛩️ / 宝月御瑚都</p>
    </footer>
  </div>

  <div id="toast" class="toast">コピーしました✨</div>

  <script>
    /* ========================
       1. Web Audio 祭事BGM & 効果音
    ======================== */
    let audioCtx = null;
    let bgmPlaying = false;
    let bgmTimer = null;
    let bgmStep = 0;

    function ensureAudio() {
      if (!audioCtx) {
        audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      }
      if (audioCtx.state === "suspended") {
        audioCtx.resume();
      }
    }

    // 笛（篠笛・龍笛風）
    function playFlute(freq, duration = 0.85, vol = 0.06) {
      ensureAudio();
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const vib = audioCtx.createOscillator();
      const vibGain = audioCtx.createGain();
      const gain = audioCtx.createGain();

      osc.type = "triangle";
      osc.frequency.setValueAtTime(freq, now);

      vib.frequency.setValueAtTime(5.2, now);
      vibGain.gain.setValueAtTime(freq * 0.012, now);
      vib.connect(vibGain);
      vibGain.connect(osc.frequency);

      gain.gain.setValueAtTime(0.0001, now);
      gain.gain.linearRampToValueAtTime(vol, now + 0.08);
      gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);

      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start(now);
      vib.start(now);
      osc.stop(now + duration + 0.05);
      vib.stop(now + duration + 0.05);
    }

    // 和太鼓
    function playTaiko(vol = 0.16) {
      ensureAudio();
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = "sine";
      osc.frequency.setValueAtTime(118, now);
      osc.frequency.exponentialRampToValueAtTime(42, now + 0.28);

      gain.gain.setValueAtTime(vol, now);
      gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.42);

      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start(now);
      osc.stop(now + 0.45);
    }

    // 神楽鈴
    function playBell(vol = 0.045) {
      ensureAudio();
      const now = audioCtx.currentTime;
      [2120, 2860, 3420].forEach((f, i) => {
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = "sine";
        osc.frequency.setValueAtTime(f, now + i * 0.018);
        gain.gain.setValueAtTime(vol, now + i * 0.018);
        gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.45 + i * 0.05);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start(now + i * 0.018);
        osc.stop(now + 0.55 + i * 0.05);
      });
    }

    // 拍手
    function playClap() {
      ensureAudio();
      const now = audioCtx.currentTime;
      const bufferSize = audioCtx.sampleRate * 0.12;
      const buffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
      const data = buffer.getChannelData(0);
      for (let i = 0; i < bufferSize; i++) {
        data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (bufferSize * 0.22));
      }
      const noise = audioCtx.createBufferSource();
      noise.buffer = buffer;
      const filter = audioCtx.createBiquadFilter();
      filter.type = "bandpass";
      filter.frequency.value = 1100;
      const gain = audioCtx.createGain();
      gain.gain.setValueAtTime(0.28, now);
      noise.connect(filter);
      filter.connect(gain);
      gain.connect(audioCtx.destination);
      noise.start(now);
    }

    // 都節・和風メロディ
    const melody = [
      587.33, 622.25, 0, 783.99,
      880.0, 0, 783.99, 622.25,
      587.33, 0, 523.25, 587.33,
      622.25, 0, 0, 0
    ];

    function bgmTick() {
      if (!bgmPlaying) return;
      const note = melody[bgmStep % melody.length];
      if (note > 0) playFlute(note, 0.9, 0.05);
      if (bgmStep % 4 === 0) playTaiko(0.14);
      if (bgmStep % 8 === 4) playBell(0.035);
      bgmStep++;
    }

    document.getElementById("bgmToggle").addEventListener("click", () => {
      ensureAudio();
      const btn = document.getElementById("bgmToggle");
      bgmPlaying = !bgmPlaying;
      if (bgmPlaying) {
        btn.textContent = "🔊 BGM ON";
        btn.classList.add("playing");
        bgmTick();
        bgmTimer = setInterval(bgmTick, 620);
      } else {
        btn.textContent = "🎵 BGM OFF";
        btn.classList.remove("playing");
        clearInterval(bgmTimer);
      }
    });

    /* ========================
       2. デジタル参拝
    ======================== */
    function doWorship(type) {
      const status = document.getElementById("worshipStatus");
      if (type === "saisen") {
        playBell(0.03);
        status.textContent = "お賽銭を納めました。次は「② 鈴を鳴らす」を押してください。";
      } else if (type === "suzu") {
        playBell(0.08);
        setTimeout(() => playBell(0.06), 180);
        status.textContent = "清らかな鈴の音が深海に響きました。次は「③ 二礼二拍手一礼」です。";
      } else if (type === "hakushu") {
        playClap();
        setTimeout(playClap, 260);
        status.textContent = "二礼二拍手一礼、ご参拝ありがとうございました✨ 願いが蒼銀龍に届きました。";
      }
    }

    /* ========================
       3. デジタルおみくじ
    ======================== */
    const omikujiData = [
      {
        rank: "大吉",
        poem: "深き海より昇る蒼銀の龍、天の川を渡りて大いなる福をもたらす。",
        items: {
          "願事": "思いがけぬ良き助けがあり、大きく叶います。",
          "恋愛": "素直な想いが相手に深く届く時。誠実さが鍵。",
          "待人": "近いうちに嬉しい知らせと共に訪れます。",
          "仕事": "これまでの努力が華やかに実を結びます。",
          "金運": "流れが上向き、豊かな巡りが訪れます。",
          "健康": "心身ともに健やか。休息も大切に。",
          "学業": "集中力が増し、目標に近づけます。"
        }
      },
      {
        rank: "中吉",
        poem: "静かな水面に月影映り、焦らず歩めば道は自然と開ける。",
        items: {
          "願事": "順序を守り丁寧に取り組めば叶います。",
          "恋愛": "穏やかな距離感で信頼が深まります。",
          "待人": "少し遅れますが、確かに向かっています。",
          "仕事": "周囲との協力で良い結果が生まれます。",
          "金運": "計画的な使い方が福を呼び込みます。",
          "健康": "睡眠をしっかりとれば安定します。",
          "学業": "基礎を見返すことで力がつきます。"
        }
      },
      {
        rank: "小吉",
        poem: "星屑の瞬きひとつ、小さな幸せを見逃さずに拾い集めよ。",
        items: {
          "願事": "すぐには叶わずとも、着実に近づいています。",
          "恋愛": "何気ない一言が心を近づけるきっかけに。",
          "待人": "連絡を待つより自分から声をかけてみて。",
          "仕事": "コツコツ続ける姿勢が信頼に繋がります。",
          "金運": "大きな出費は控え、守りを固める時。",
          "健康": "冷えに気をつけ、温かい飲み物を。",
          "学業": "短時間でも毎日続けると吉。"
        }
      },
      {
        rank: "吉",
        poem: "深海の波紋はやがて岸へ届き、新しき縁を運ぶ。",
        items: {
          "願事": "心を落ち着けて願えば道が見えてきます。",
          "恋愛": "焦らず自然体でいることが一番の魅力に。",
          "待人": "思いがけない場所で良い出会いあり。",
          "仕事": "新しい工夫を試すのに良い日です。",
          "金運": "小さな臨時収入や得があるかも。",
          "健康": "軽いストレッチで気分もすっきり。",
          "学業": "得意分野から取り組むと波に乗れます。"
        }
      },
      {
        rank: "末吉",
        poem: "今はまだ夜明け前、深き静寂の中で力を蓄える時なり。",
        items: {
          "願事": "時期を待てば良い方向へ転じます。",
          "恋愛": "相手の本心を急がず見守ると吉。",
          "待人": "今は来ずとも、忘れられてはいません。",
          "仕事": "確認作業を丁寧にすれば失敗を防げます。",
          "金運": "衝動買いに注意すれば安定します。",
          "健康": "無理をせず早めに休むことが大切です。",
          "学業": "わからない所は素直に聞くと進みます。"
        }
      },
      {
        rank: "凶",
        poem: "嵐は過ぎ去るために来る。心を整え、身軽になれば運は再び開く。",
        items: {
          "願事": "今は控え、まず足元を整えましょう。",
          "恋愛": "言葉の行き違いに注意。落ち着いた対話を。",
          "待人": "今日は訪れにくい日。気長に待ちましょう。",
          "仕事": "大きな決断は先延ばしにするのが賢明。",
          "金運": "節約と慎重な判断で難を逃れます。",
          "健康": "疲れが溜まりやすい時。十分な休養を。",
          "学業": "復習に徹することで次の飛躍に備えて。"
        }
      }
    ];

    function drawOmikuji() {
      playBell(0.06);
      const res = omikujiData[Math.floor(Math.random() * omikujiData.length)];
      document.getElementById("omikujiRank").textContent = res.rank;
      document.getElementById("omikujiPoem").textContent = res.poem;
      const grid = document.getElementById("omikujiGrid");
      grid.innerHTML = "";
      Object.entries(res.items).forEach(([k, v]) => {
        const div = document.createElement("div");
        div.className = "omikuji-item";
        div.innerHTML = `<strong>【${k}】</strong> ${v}`;
        grid.appendChild(div);
      });
      document.getElementById("omikujiResult").style.display = "block";
    }

    /* ========================
       4. コピー機能
    ======================== */
    function copyText(btn) {
      const text = btn.previousElementSibling.textContent;
      navigator.clipboard.writeText(text).then(() => {
        const toast = document.getElementById("toast");
        toast.classList.add("show");
        setTimeout(() => toast.classList.remove("show"), 1800);
      });
    }

    /* ========================
       5. 背景Canvas：深海×オーロラ×波紋×銀河×雄大な蒼銀龍
    ======================== */
    const canvas = document.getElementById("bgCanvas");
    const ctx = canvas.getContext("2d");
    let w = 0, h = 0;

    const stars = Array.from({ length: 130 }, () => ({
      x: Math.random(),
      y: Math.random(),
      r: Math.random() * 1.6 + 0.3,
      p: Math.random() * Math.PI * 2
    }));

    const bubbles = Array.from({ length: 28 }, () => ({
      x: Math.random(),
      y: Math.random(),
      r: Math.random() * 2.8 + 0.8,
      s: Math.random() * 0.0004 + 0.00018
    }));

    const ripples = [];
    setInterval(() => {
      if (ripples.length < 4) {
        ripples.push({
          x: Math.random() * w,
          y: Math.random() * h,
          r: 8,
          maxR: 120 + Math.random() * 140,
          alpha: 0.35
        });
      }
    }, 2400);

    // 112節の蒼銀龍
    const NODES = 112;
    const dragon = Array.from({ length: NODES }, () => ({ x: 0, y: 0 }));

    function resize() {
      w = canvas.width = window.innerWidth;
      h = canvas.height = window.innerHeight;
      for (let i = 0; i < NODES; i++) {
        dragon[i].x = w * 0.5 - i * 8;
        dragon[i].y = h * 0.4;
      }
    }
    window.addEventListener("resize", resize);
    resize();

    let t = 0;
    function draw() {
      t += 0.012;
      ctx.clearRect(0, 0, w, h);

      // 1. 深海×銀河オーロラ
      const aur = ctx.createLinearGradient(0, 0, w, h * 0.7);
      aur.addColorStop(0, "rgba(25, 95, 165, 0.22)");
      aur.addColorStop(0.5, "rgba(95, 195, 255, 0.10)");
      aur.addColorStop(1, "rgba(245, 216, 142, 0.06)");
      ctx.fillStyle = aur;
      ctx.fillRect(0, 0, w, h);

      // 2. 瞬く星々
      stars.forEach(st => {
        const a = 0.25 + 0.55 * (0.5 + 0.5 * Math.sin(t * 2 + st.p));
        ctx.fillStyle = `rgba(215, 240, 255, ${a})`;
        ctx.beginPath();
        ctx.arc(st.x * w, st.y * h, st.r, 0, Math.PI * 2);
        ctx.fill();
      });

      // 3. 波紋
      for (let i = ripples.length - 1; i >= 0; i--) {
        const rp = ripples[i];
        rp.r += 0.65;
        rp.alpha -= 0.0012;
        if (rp.alpha <= 0 || rp.r > rp.maxR) {
          ripples.splice(i, 1);
          continue;
        }
        ctx.strokeStyle = `rgba(170, 225, 255, ${rp.alpha})`;
        ctx.lineWidth = 1.2;
        ctx.beginPath();
        ctx.arc(rp.x, rp.y, rp.r, 0, Math.PI * 2);
        ctx.stroke();
      }

      // 4. 気泡
      bubbles.forEach(b => {
        b.y -= b.s;
        if (b.y < -0.02) {
          b.y = 1.02;
          b.x = Math.random();
        }
        ctx.strokeStyle = "rgba(180, 230, 255, 0.25)";
        ctx.lineWidth = 0.8;
        ctx.beginPath();
        ctx.arc(b.x * w + Math.sin(t * 2 + b.x * 10) * 6, b.y * h, b.r, 0, Math.PI * 2);
        ctx.stroke();
      });

      // 5. 雄大な蒼銀龍
      const hx = w * 0.5 + Math.cos(t * 0.42) * w * 0.36;
      const hy = h * 0.45 + Math.sin(t * 0.84) * h * 0.24;
      dragon[0].x += (hx - dragon[0].x) * 0.08;
      dragon[0].y += (hy - dragon[0].y) * 0.08;

      const segLen = Math.min(w, h) * 0.012 + 4.5;
      for (let i = 1; i < NODES; i++) {
        const dx = dragon[i - 1].x - dragon[i].x;
        const dy = dragon[i - 1].y - dragon[i].y;
        const dist = Math.hypot(dx, dy) || 1;
        dragon[i].x = dragon[i - 1].x - (dx / dist) * segLen;
        dragon[i].y = dragon[i - 1].y - (dy / dist) * segLen;
      }

      // 胴体（光の筆致）
      ctx.save();
      ctx.lineCap = "round";
      for (let i = NODES - 1; i > 0; i--) {
        const ratio = 1 - i / NODES;
        const radius = 2 + Math.sin(ratio * Math.PI) * 18;
        ctx.strokeStyle = `rgba(145, 220, 255, ${0.06 + ratio * 0.22})`;
        ctx.lineWidth = radius * 1.4;
        ctx.beginPath();
        ctx.moveTo(dragon[i].x, dragon[i].y);
        ctx.lineTo(dragon[i - 1].x, dragon[i - 1].y);
        ctx.stroke();

        // 銀白の芯
        ctx.strokeStyle = `rgba(235, 248, 255, ${0.04 + ratio * 0.16})`;
        ctx.lineWidth = radius * 0.55;
        ctx.beginPath();
        ctx.moveTo(dragon[i].x, dragon[i].y);
        ctx.lineTo(dragon[i - 1].x, dragon[i - 1].y);
        ctx.stroke();
      }

      // 頭部・角・髭
      const head = dragon[0];
      const neck = dragon[3];
      const ang = Math.atan2(head.y - neck.y, head.x - neck.x);
      ctx.translate(head.x, head.y);
      ctx.rotate(ang);

      // 蒼銀の宝珠オーラ
      const hg = ctx.createRadialGradient(0, 0, 2, 0, 0, 34);
      hg.addColorStop(0, "rgba(235, 250, 255, 0.5)");
      hg.addColorStop(1, "rgba(100, 190, 255, 0)");
      ctx.fillStyle = hg;
      ctx.beginPath();
      ctx.arc(0, 0, 34, 0, Math.PI * 2);
      ctx.fill();

      // 黄金の角
      ctx.strokeStyle = "rgba(245, 216, 142, 0.65)";
      ctx.lineWidth = 2.2;
      ctx.beginPath();
      ctx.moveTo(-4, -5);
      ctx.quadraticCurveTo(-24, -22, -40, -14);
      ctx.moveTo(-4, 5);
      ctx.quadraticCurveTo(-24, 22, -40, 14);
      ctx.stroke();

      // たなびく銀髭
      ctx.strokeStyle = "rgba(215, 242, 255, 0.55)";
      ctx.lineWidth = 1.4;
      ctx.beginPath();
      ctx.moveTo(10, -4);
      ctx.quadraticCurveTo(-10, -18 + Math.sin(t * 4) * 6, -34, -26 + Math.sin(t * 4) * 10);
      ctx.moveTo(10, 4);
      ctx.quadraticCurveTo(-10, 18 - Math.sin(t * 4) * 6, -34, 26 - Math.sin(t * 4) * 10);
      ctx.stroke();

      // 光る瞳
      ctx.fillStyle = "rgba(245, 216, 142, 0.9)";
      ctx.beginPath();
      ctx.arc(4, -5, 2.2, 0, Math.PI * 2);
      ctx.arc(4, 5, 2.2, 0, Math.PI * 2);
      ctx.fill();

      ctx.restore();
      requestAnimationFrame(draw);
    }
    draw();
  </script>
</body>
</html>
