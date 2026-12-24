```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>深海 ミコチ神社⛩️ | 宝月 御瑚都</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Shippori Mincho -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Shippori+Mincho:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            abyss: {
              950: '#030816',
              900: '#07142b',
              800: '#0b1e3d',
              700: '#122c56',
            },
            shrinegold: {
              100: '#fdf6dd',
              200: '#f3e5ab',
              300: '#d4af37',
              400: '#b38b22',
            },
            dragoncyan: {
              100: '#e0f2fe',
              200: '#bae6fd',
              300: '#7dd3fc',
              400: '#38bdf8',
            }
          },
          fontFamily: {
            serif: ['"Shippori Mincho"', 'serif'],
          }
        }
      }
    };
  </script>

  <style>
    html {
      scroll-behavior: smooth;
    }

    body {
      background: linear-gradient(180deg, #07142b 0%, #050e20 45%, #030816 100%);
      color: #f8fafc;
      font-family: 'Shippori Mincho', serif;
      overflow-x: hidden;
      min-height: 100vh;
    }

    /* High-DPI Fixed Background Canvas */
    #sanctuaryCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 0;
    }

    /* Sacred shimmering gold text */
    .text-sacred-gold {
      background: linear-gradient(100deg, #d4af37 0%, #f3e5ab 38%, #e0f2fe 58%, #d4af37 100%);
      background-size: 220% auto;
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      animation: sacredShimmer 8s linear infinite;
    }
    @keyframes sacredShimmer {
      to { background-position: 220% center; }
    }

    /* Glassmorphic shrine cards */
    .shrine-card {
      background: linear-gradient(155deg, rgba(11, 30, 61, 0.56) 0%, rgba(3, 8, 22, 0.74) 100%);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(212, 175, 55, 0.28);
      box-shadow: 0 18px 46px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(224, 242, 254, 0.08);
    }

    /* Norito scroll container */
    .norito-scroll {
      background:
        radial-gradient(circle at 50% 0%, rgba(212, 175, 55, 0.14) 0%, transparent 55%),
        radial-gradient(circle at 50% 100%, rgba(125, 211, 252, 0.1) 0%, transparent 55%),
        rgba(3, 8, 22, 0.8);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid rgba(243, 229, 171, 0.38);
      box-shadow: 0 0 48px rgba(125, 211, 252, 0.08), inset 0 0 38px rgba(212, 175, 55, 0.05);
    }

    /* Gold CTA button */
    .btn-gold {
      background: linear-gradient(135deg, #f3e5ab 0%, #d4af37 60%, #b38b22 100%);
      color: #030816;
      box-shadow: 0 6px 22px rgba(212, 175, 55, 0.3);
      transition: transform 0.22s ease, box-shadow 0.22s ease, filter 0.22s ease;
    }
    .btn-gold:hover:not(:disabled) {
      transform: translateY(-2px);
      box-shadow: 0 10px 28px rgba(212, 175, 55, 0.48);
      filter: brightness(1.06);
    }
    .btn-gold:disabled {
      opacity: 0.42;
      cursor: not-allowed;
    }

    /* Hairline gold divider */
    .hairline-gold {
      height: 1px;
      background: linear-gradient(90deg, transparent 0%, rgba(212, 175, 55, 0.55) 50%, transparent 100%);
    }

    /* Interactive Worship & Omikuji Animations */
    @keyframes coinToss {
      0% { transform: translateY(0) scale(1) rotateY(0deg); opacity: 1; }
      45% { transform: translateY(-84px) scale(1.2) rotateY(360deg); opacity: 1; }
      100% { transform: translateY(18px) scale(0.42) rotateY(720deg); opacity: 0; }
    }
    .animate-coin {
      animation: coinToss 0.85s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    @keyframes bellSwing {
      0% { transform: rotate(0deg); }
      18% { transform: rotate(17deg); }
      36% { transform: rotate(-15deg); }
      54% { transform: rotate(10deg); }
      72% { transform: rotate(-6deg); }
      100% { transform: rotate(0deg); }
    }
    .animate-bell {
      transform-origin: top center;
      animation: bellSwing 1.1s ease-in-out;
    }

    @keyframes shakeCylinder {
      0%, 100% { transform: rotate(0deg) translateY(0); }
      15% { transform: rotate(-11deg) translateY(-6px); }
      30% { transform: rotate(11deg) translateY(-10px); }
      45% { transform: rotate(-9deg) translateY(-5px); }
      60% { transform: rotate(9deg) translateY(-9px); }
      75% { transform: rotate(-5deg) translateY(-3px); }
    }
    .animate-shake {
      animation: shakeCylinder 0.95s ease-in-out;
    }

    @keyframes wishRise {
      0% { transform: translate(-50%, 0) scale(0.8); opacity: 0; }
      20% { opacity: 1; transform: translate(-50%, -28px) scale(1); }
      82% { opacity: 0.9; transform: translate(-50%, -185px) scale(1.04); }
      100% { transform: translate(-50%, -255px) scale(0.6); opacity: 0; }
    }
    .wish-orb {
      animation: wishRise 3.2s ease-out forwards;
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(12px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .fade-up {
      animation: fadeUp 0.5s ease-out forwards;
    }
  </style>
</head>
<body class="antialiased selection:bg-dragoncyan-300/30 selection:text-white">

  <!-- Unified High-DPI Artistic Background Canvas -->
  <canvas id="sanctuaryCanvas" aria-hidden="true"></canvas>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 translate-y-3 transition-all duration-300">
    <div class="bg-abyss-950/95 border border-shrinegold-200/60 text-white px-5 py-2.5 rounded-full shadow-2xl flex items-center gap-2 text-sm font-medium whitespace-nowrap">
      <span id="toastIcon">✨</span>
      <span id="toastMsg">コピーしました！</span>
    </div>
  </div>

  <!-- 1. Header & Mobile Nav -->
  <header class="sticky top-0 z-40 bg-abyss-950/75 backdrop-blur-md border-b border-shrinegold-300/20">
    <div class="max-w-6xl mx-auto px-3 sm:px-4 h-16 flex items-center justify-between gap-2">
      <a href="#top" class="flex items-center gap-2 shrink-0 group">
        <span class="w-9 h-9 rounded-full border border-shrinegold-200/45 bg-abyss-800/80 flex items-center justify-center text-base shadow-inner group-hover:border-dragoncyan-300/70 transition">
          ⛩️
        </span>
        <div class="leading-tight">
          <div class="font-bold text-sm sm:text-base text-sacred-gold tracking-wider">深海 ミコチ神社⛩️</div>
          <div class="text-[10px] text-dragoncyan-200/75 tracking-widest">宝月 御瑚都</div>
        </div>
      </a>

      <nav class="hidden lg:flex items-center gap-1 text-xs font-medium">
        <a href="#about" class="px-2.5 py-1.5 rounded-full text-slate-200/90 hover:text-shrinegold-200 hover:bg-white/5 transition">御由緒</a>
        <a href="#worship" class="px-2.5 py-1.5 rounded-full text-slate-200/90 hover:text-shrinegold-200 hover:bg-white/5 transition">参拝</a>
        <a href="#omikuji" class="px-2.5 py-1.5 rounded-full text-slate-200/90 hover:text-shrinegold-200 hover:bg-white/5 transition">おみくじ</a>
        <a href="#norito" class="px-2.5 py-1.5 rounded-full text-slate-200/90 hover:text-shrinegold-200 hover:bg-white/5 transition">祝詞</a>
        <a href="#tarot" class="px-2.5 py-1.5 rounded-full text-slate-200/90 hover:text-shrinegold-200 hover:bg-white/5 transition">占い</a>
        <a href="#schedule" class="px-2.5 py-1.5 rounded-full text-slate-200/90 hover:text-shrinegold-200 hover:bg-white/5 transition">営業時間</a>
        <a href="#kirakome" class="px-2.5 py-1.5 rounded-full text-slate-200/90 hover:text-shrinegold-200 hover:bg-white/5 transition">キラコメ</a>
        <a href="#rules" class="px-2.5 py-1.5 rounded-full text-slate-200/90 hover:text-shrinegold-200 hover:bg-white/5 transition">ルール</a>
      </nav>

      <!-- Top-Right Controls: BGM + SFX + Mobile Menu -->
      <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
        <button id="bgmToggle" type="button" class="flex items-center gap-1 px-2.5 sm:px-3 py-1.5 rounded-full border border-shrinegold-200/40 bg-abyss-800/80 hover:bg-abyss-700/90 text-[11px] sm:text-xs text-shrinegold-100 transition" aria-label="祭事BGMの切り替え">
          <span id="bgmIcon">🎶</span>
          <span id="bgmLabel">BGM OFF</span>
        </button>

        <button id="sfxToggle" type="button" class="flex items-center gap-1 px-2.5 sm:px-3 py-1.5 rounded-full border border-dragoncyan-300/35 bg-abyss-800/80 hover:bg-abyss-700/90 text-[11px] sm:text-xs text-dragoncyan-100 transition" aria-label="効果音の切り替え">
          <span id="sfxIcon">🔊</span>
          <span id="sfxLabel" class="hidden sm:inline">効果音 ON</span>
        </button>

        <button id="mobileMenuBtn" type="button" class="lg:hidden w-9 h-9 rounded-full border border-shrinegold-200/35 bg-abyss-800/80 text-shrinegold-100 flex items-center justify-center transition" aria-label="メニューを開く" aria-expanded="false">
          <svg id="menuIconOpen" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
          </svg>
          <svg id="menuIconClose" class="w-5 h-5 hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Navigation Drawer -->
    <div id="mobileMenu" class="hidden lg:hidden border-t border-shrinegold-300/20 bg-abyss-950/95 backdrop-blur-lg">
      <nav class="max-w-5xl mx-auto px-4 py-3 grid grid-cols-2 gap-2 text-sm">
        <a href="#about" class="mobile-nav-link px-3 py-2.5 rounded-xl bg-abyss-800/60 border border-shrinegold-200/20 text-slate-100 text-center">🌊 御由緒</a>
        <a href="#worship" class="mobile-nav-link px-3 py-2.5 rounded-xl bg-abyss-800/60 border border-shrinegold-200/20 text-slate-100 text-center">🙏 参拝</a>
        <a href="#omikuji" class="mobile-nav-link px-3 py-2.5 rounded-xl bg-abyss-800/60 border border-shrinegold-200/20 text-slate-100 text-center">🎋 おみくじ</a>
        <a href="#norito" class="mobile-nav-link px-3 py-2.5 rounded-xl bg-abyss-800/60 border border-shrinegold-200/20 text-slate-100 text-center">📜 祝詞</a>
        <a href="#tarot" class="mobile-nav-link px-3 py-2.5 rounded-xl bg-abyss-800/60 border border-shrinegold-200/20 text-slate-100 text-center">🔮 占い</a>
        <a href="#schedule" class="mobile-nav-link px-3 py-2.5 rounded-xl bg-abyss-800/60 border border-shrinegold-200/20 text-slate-100 text-center">⛩️ 営業時間</a>
        <a href="#kirakome" class="mobile-nav-link px-3 py-2.5 rounded-xl bg-abyss-800/60 border border-shrinegold-200/20 text-slate-100 text-center">✨ キラコメ</a>
        <a href="#rules" class="mobile-nav-link px-3 py-2.5 rounded-xl bg-abyss-800/60 border border-shrinegold-200/20 text-slate-100 text-center">🌸 ルール</a>
      </nav>
    </div>
  </header>

  <main class="relative z-10 max-w-5xl mx-auto px-4 pb-20">

    <!-- 2. Hero Section -->
    <section id="top" class="pt-14 pb-16 sm:pt-24 sm:pb-24 text-center flex flex-col items-center">
      <!-- Sacred Torii Crest -->
      <div class="relative mb-8">
        <div class="absolute inset-0 rounded-full bg-dragoncyan-300/20 blur-3xl scale-150 pointer-events-none"></div>
        <div class="relative w-28 h-28 sm:w-36 sm:h-36 rounded-full border border-shrinegold-200/50 bg-gradient-to-b from-abyss-800/75 to-abyss-950/90 flex items-center justify-center shadow-[0_0_50px_rgba(125,211,252,0.2)]">
          <svg viewBox="0 0 120 120" class="w-20 h-20 sm:w-24 sm:h-24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="深海 ミコチ神社⛩️の紋章">
            <defs>
              <linearGradient id="crestGold" x1="0" y1="0" x2="120" y2="120" gradientUnits="userSpaceOnUse">
                <stop stop-color="#f3e5ab"/>
                <stop offset="0.55" stop-color="#d4af37"/>
                <stop offset="1" stop-color="#9e7418"/>
              </linearGradient>
            </defs>
            <circle cx="60" cy="56" r="42" stroke="rgba(224,242,254,0.28)" stroke-width="1.2" stroke-dasharray="3 4"/>
            <path d="M20 36 Q60 27 100 36 L96 42 Q60 35 24 42 Z" fill="url(#crestGold)"/>
            <rect x="29" y="48" width="62" height="5" rx="2.5" fill="url(#crestGold)"/>
            <rect x="38" y="42" width="5.5" height="44" rx="2" fill="#f8fafc"/>
            <rect x="76.5" y="42" width="5.5" height="44" rx="2" fill="#f8fafc"/>
            <rect x="54.5" y="39" width="11" height="12" rx="1.5" fill="#030816" stroke="#f3e5ab" stroke-width="1.4"/>
            <path d="M16 86 Q34 78 50 86 T84 86 T104 86" stroke="#7dd3fc" stroke-width="2" stroke-linecap="round"/>
            <path d="M24 95 Q42 89 60 95 T96 95" stroke="rgba(212,175,55,0.75)" stroke-width="1.6" stroke-linecap="round"/>
          </svg>
        </div>
      </div>

      <p class="text-xs sm:text-sm tracking-[0.36em] text-shrinegold-200/90 mb-3">バーチャル神社</p>
      <h1 class="text-center mb-7 drop-shadow-md">
        <span class="block text-xl sm:text-2xl md:text-3xl font-medium tracking-[0.45em] text-dragoncyan-100/95 mb-1.5 pl-[0.45em]">深海</span>
        <span class="block font-bold text-4xl sm:text-5xl md:text-6xl tracking-wider text-sacred-gold">ミコチ神社⛩️</span>
      </h1>

      <!-- Shrine Master Plate -->
      <div class="inline-flex flex-col sm:flex-row sm:items-center gap-1.5 sm:gap-3 px-6 py-3.5 rounded-2xl bg-abyss-900/70 border border-shrinegold-200/35 shadow-xl mb-8 backdrop-blur-md">
        <span class="text-xs sm:text-sm text-dragoncyan-200/90 tracking-wider">NeoBright所属 / Palmuライバー</span>
        <span class="hidden sm:inline text-shrinegold-300/50">|</span>
        <span class="font-semibold text-base sm:text-lg text-white tracking-wide">
          神主：宝月 御瑚都<span class="text-xs sm:text-sm font-normal text-shrinegold-200/85 ml-1">（たからづき みこと）</span>
        </span>
      </div>

      <!-- Stacked Vertical Links (X -> Palmu) -->
      <div class="flex flex-col items-center gap-3 w-full max-w-xs mx-auto mb-9">
        <a href="https://x.com/tukuyomitsumugi" target="_blank" rel="noopener noreferrer" class="group w-full px-5 py-3 rounded-full border border-white/25 bg-white/10 hover:bg-white/20 text-white text-sm font-medium transition flex items-center justify-center gap-2.5 shadow-lg backdrop-blur-sm">
          <svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>
          </svg>
          <span>X（旧Twitter）</span>
          <span class="opacity-60 group-hover:translate-x-0.5 transition-transform">↗</span>
        </a>
        <a href="https://app.palmu.jp/users/9b3f8c753f9e4fb886f6" target="_blank" rel="noopener noreferrer" class="group w-full px-5 py-3 rounded-full border border-dragoncyan-300/45 bg-dragoncyan-400/15 hover:bg-dragoncyan-400/25 text-dragoncyan-100 text-sm font-medium transition flex items-center justify-center gap-2.5 shadow-lg backdrop-blur-sm">
          <span>📡</span>
          <span>Palmu公式プロフィール</span>
          <span class="opacity-60 group-hover:translate-x-0.5 transition-transform">↗</span>
        </a>
      </div>

      <!-- Quick Action Links -->
      <div class="flex flex-wrap items-center justify-center gap-3">
        <a href="#worship" class="btn-gold px-6 py-2.5 rounded-full font-bold text-sm tracking-wider flex items-center gap-2">
          <span>🙏</span> デジタル参拝をする
        </a>
        <a href="#omikuji" class="px-6 py-2.5 rounded-full border border-shrinegold-200/45 bg-abyss-800/75 hover:bg-abyss-700/90 text-shrinegold-100 font-semibold text-sm tracking-wider transition flex items-center gap-2">
          <span>🎋</span> おみくじを引く
        </a>
      </div>
    </section>

    <!-- 3. 御由緒・ご挨拶 & 世界観 -->
    <section id="about" class="scroll-mt-24 mb-20 sm:mb-28">
      <div class="text-center mb-8">
        <div class="text-[11px] tracking-[0.35em] text-dragoncyan-300/85 mb-1">ABOUT &amp; LORE</div>
        <h2 class="font-bold text-2xl sm:text-3xl text-white">❖ 御由緒・世界観 ❖</h2>
      </div>

      <div class="shrine-card rounded-3xl p-6 sm:p-10">
        <div class="max-w-2xl mx-auto text-center">
          <p class="text-lg sm:text-xl text-shrinegold-200 font-semibold leading-relaxed mb-4">
            ようこそ、深海の御神域へ。
          </p>
          <p class="text-sm sm:text-base text-slate-100/95 leading-loose mb-7">
            ここは、深海の織姫が守る小さな神社。<br/>
            水龍と銀河に見守られながら、<br/>
            人と人とのご縁を結び、笑顔と癒やしを届ける場所。
          </p>

          <div class="flex flex-wrap items-center justify-center gap-2.5 mb-8">
            <span class="px-3.5 py-1.5 rounded-full bg-abyss-950/70 border border-shrinegold-200/25 text-xs sm:text-sm text-slate-100">🌸 自由参拝・初見様大歓迎</span>
            <span class="px-3.5 py-1.5 rounded-full bg-abyss-950/70 border border-shrinegold-200/25 text-xs sm:text-sm text-slate-100">🐉 タロット・オラクルカード占い</span>
            <span class="px-3.5 py-1.5 rounded-full bg-abyss-950/70 border border-shrinegold-200/25 text-xs sm:text-sm text-slate-100">🎐 お歌・朗読・自由雑談</span>
            <span class="px-3.5 py-1.5 rounded-full bg-abyss-950/70 border border-shrinegold-200/25 text-xs sm:text-sm text-slate-100">🎊 祭事・特別企画</span>
            <span class="px-3.5 py-1.5 rounded-full bg-abyss-950/70 border border-shrinegold-200/25 text-xs sm:text-sm text-slate-100">⛩️ おみくじ・御守り企画</span>
          </div>

          <p class="text-sm sm:text-base text-dragoncyan-100/90 leading-loose mb-5">
            参拝はいつでも自由。<br/>
            何かを頑張りたい日も、<br/>
            ちょっと疲れてしまった日も、<br/>
            ただ誰かとお話ししたい日も。<br/>
            どうぞお気軽にお立ち寄りください。
          </p>
          <p class="text-sm sm:text-base text-shrinegold-200 leading-relaxed">
            あなたとのご縁に感謝を込めて。<br/>
            <span class="text-white font-semibold">深海〜ミコチ神社〜 in Palmu</span><br/>
            <span class="text-xs sm:text-sm text-dragoncyan-200/90">神主：宝月 御瑚都(たからづき みこと)</span>
          </p>
        </div>

        <div class="hairline-gold my-8"></div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5">
          <div class="rounded-2xl bg-abyss-950/60 border border-shrinegold-200/25 p-4 text-center">
            <div class="text-[11px] text-shrinegold-200/80 tracking-widest mb-1">創設者・神主</div>
            <div class="font-bold text-base text-white">宝月 御瑚都（ミコチ）</div>
          </div>
          <div class="rounded-2xl bg-abyss-950/60 border border-shrinegold-200/25 p-4 text-center">
            <div class="text-[11px] text-shrinegold-200/80 tracking-widest mb-1">守護龍</div>
            <div class="font-bold text-base text-dragoncyan-200">蒼銀龍</div>
          </div>
          <div class="rounded-2xl bg-abyss-950/60 border border-shrinegold-200/25 p-4 text-center">
            <div class="text-[11px] text-shrinegold-200/80 tracking-widest mb-1">御神宝</div>
            <div class="font-bold text-base text-dragoncyan-100">蒼銀の宝珠</div>
          </div>
          <div class="rounded-2xl bg-abyss-950/60 border border-shrinegold-200/25 p-4 text-center">
            <div class="text-[11px] text-shrinegold-200/80 tracking-widest mb-1">神社の世界観</div>
            <div class="font-bold text-base text-shrinegold-200">深海 × 水龍 × 銀河</div>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. デジタル参拝 -->
    <section id="worship" class="scroll-mt-24 mb-20 sm:mb-28">
      <div class="text-center mb-8">
        <div class="text-[11px] tracking-[0.35em] text-dragoncyan-300/85 mb-1">DIGITAL WORSHIP</div>
        <h2 class="font-bold text-2xl sm:text-3xl text-white">❖ デジタル参拝 ❖</h2>
        <p class="text-xs sm:text-sm text-dragoncyan-200/80 mt-2">お賽銭 → 鈴 → 二礼 → 二拍手 → お願い事奉納 → 一礼 の順でご参拝ください。</p>
      </div>

      <div class="shrine-card rounded-3xl p-5 sm:p-9 relative overflow-hidden">
        <div id="wishSky" class="pointer-events-none absolute inset-0 overflow-hidden z-20"></div>

        <!-- Step Indicators -->
        <div class="flex items-center justify-between max-w-2xl mx-auto mb-8 relative overflow-x-auto pb-1">
          <div class="absolute top-4 left-4 right-4 h-0.5 bg-abyss-700 z-0"></div>
          <div id="worshipProgressLine" class="absolute top-4 left-4 h-0.5 bg-shrinegold-300 z-0 transition-all duration-500" style="width: 0%;"></div>

          <div class="step-dot relative z-10 flex flex-col items-center gap-1 shrink-0" data-step="1">
            <div class="w-8 h-8 rounded-full border-2 border-shrinegold-300 bg-abyss-900 flex items-center justify-center text-xs font-bold text-shrinegold-200">1</div>
            <span class="text-[10px] sm:text-[11px] text-white">お賽銭</span>
          </div>
          <div class="step-dot relative z-10 flex flex-col items-center gap-1 shrink-0" data-step="2">
            <div class="w-8 h-8 rounded-full border-2 border-abyss-700 bg-abyss-900 flex items-center justify-center text-xs font-bold text-slate-400">2</div>
            <span class="text-[10px] sm:text-[11px] text-slate-400">鈴</span>
          </div>
          <div class="step-dot relative z-10 flex flex-col items-center gap-1 shrink-0" data-step="3">
            <div class="w-8 h-8 rounded-full border-2 border-abyss-700 bg-abyss-900 flex items-center justify-center text-xs font-bold text-slate-400">3</div>
            <span class="text-[10px] sm:text-[11px] text-slate-400">二礼</span>
          </div>
          <div class="step-dot relative z-10 flex flex-col items-center gap-1 shrink-0" data-step="4">
            <div class="w-8 h-8 rounded-full border-2 border-abyss-700 bg-abyss-900 flex items-center justify-center text-xs font-bold text-slate-400">4</div>
            <span class="text-[10px] sm:text-[11px] text-slate-400">二拍手</span>
          </div>
          <div class="step-dot relative z-10 flex flex-col items-center gap-1 shrink-0" data-step="5">
            <div class="w-8 h-8 rounded-full border-2 border-abyss-700 bg-abyss-900 flex items-center justify-center text-xs font-bold text-slate-400">5</div>
            <span class="text-[10px] sm:text-[11px] text-slate-400">お願い事</span>
          </div>
          <div class="step-dot relative z-10 flex flex-col items-center gap-1 shrink-0" data-step="6">
            <div class="w-8 h-8 rounded-full border-2 border-abyss-700 bg-abyss-900 flex items-center justify-center text-xs font-bold text-slate-400">6</div>
            <span class="text-[10px] sm:text-[11px] text-slate-400">一礼</span>
          </div>
        </div>

        <!-- Bell & Offering Box Stage -->
        <div class="flex flex-col items-center justify-center py-2 mb-6">
          <button id="suzuBellBtn" type="button" class="group focus:outline-none mb-2 cursor-pointer" title="鈴を鳴らす">
            <div id="suzuBell" class="flex flex-col items-center">
              <div class="w-2.5 h-6 bg-gradient-to-b from-rose-900 to-rose-600 rounded-t-sm"></div>
              <svg viewBox="0 0 80 80" class="w-20 h-20 sm:w-24 sm:h-24 drop-shadow-[0_0_24px_rgba(212,175,55,0.42)] group-hover:scale-105 transition">
                <defs>
                  <radialGradient id="bellGrad" cx="35%" cy="30%" r="70%">
                    <stop offset="0%" stop-color="#fdf6dd"/>
                    <stop offset="50%" stop-color="#d4af37"/>
                    <stop offset="100%" stop-color="#7f5d0f"/>
                  </radialGradient>
                </defs>
                <circle cx="40" cy="40" r="30" fill="url(#bellGrad)"/>
                <path d="M18 44 Q40 54 62 44" stroke="#4a3504" stroke-width="3.5" fill="none" stroke-linecap="round"/>
                <circle cx="40" cy="52" r="5" fill="#4a3504"/>
                <path d="M26 24 Q34 18 44 20" stroke="rgba(255,255,255,0.75)" stroke-width="2.5" fill="none" stroke-linecap="round"/>
              </svg>
            </div>
            <span class="block text-[11px] text-shrinegold-200/80 mt-1">タップして鈴を鳴らす</span>
          </button>

          <div class="relative h-10 w-full flex items-center justify-center pointer-events-none">
            <div id="flyingCoin" class="hidden w-9 h-9 rounded-full border-2 border-shrinegold-100 bg-gradient-to-br from-shrinegold-100 to-shrinegold-400 text-abyss-950 font-bold text-[10px] flex items-center justify-center shadow-lg">
              5円
            </div>
          </div>

          <div class="w-48 sm:w-64 h-16 rounded-xl border border-shrinegold-200/45 bg-gradient-to-b from-[#2b1e14] to-[#140e09] relative flex flex-col items-center justify-center shadow-xl">
            <div class="w-[88%] flex flex-col gap-1.5">
              <div class="h-1 bg-shrinegold-200/35 rounded"></div>
              <div class="h-1 bg-shrinegold-200/35 rounded"></div>
              <div class="h-1 bg-shrinegold-200/35 rounded"></div>
            </div>
            <span class="absolute -bottom-2.5 bg-abyss-950 border border-shrinegold-200/45 px-3 py-0.5 rounded-full text-[10px] text-shrinegold-200 tracking-widest">賽銭箱</span>
          </div>
        </div>

        <!-- Step Panels -->
        <div class="max-w-xl mx-auto">
          <div id="step1Panel" class="text-center fade-up">
            <h3 class="font-bold text-lg text-shrinegold-200 mb-2">【第一歩】お賽銭を入れる</h3>
            <p class="text-xs text-dragoncyan-200/80 mb-4">お気持ちの金額を選んで、賽銭箱へ納めましょう。</p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
              <button type="button" data-coin="5" class="coin-btn px-3 py-3 rounded-2xl border border-shrinegold-200/35 bg-abyss-800/75 hover:bg-shrinegold-300/15 text-shrinegold-100 font-bold transition">
                <div class="text-base">5円</div>
                <div class="text-[10px] text-dragoncyan-200/75">ご縁を願う</div>
              </button>
              <button type="button" data-coin="55" class="coin-btn px-3 py-3 rounded-2xl border border-shrinegold-200/35 bg-abyss-800/75 hover:bg-shrinegold-300/15 text-shrinegold-100 font-bold transition">
                <div class="text-base">55円</div>
                <div class="text-[10px] text-dragoncyan-200/75">五重のご縁</div>
              </button>
              <button type="button" data-coin="500" class="coin-btn px-3 py-3 rounded-2xl border border-shrinegold-200/35 bg-abyss-800/75 hover:bg-shrinegold-300/15 text-shrinegold-100 font-bold transition">
                <div class="text-base">500円</div>
                <div class="text-[10px] text-dragoncyan-200/75">これ以上の縁</div>
              </button>
              <button type="button" data-coin="1000" class="coin-btn px-3 py-3 rounded-2xl border border-shrinegold-200/35 bg-abyss-800/75 hover:bg-shrinegold-300/15 text-shrinegold-100 font-bold transition">
                <div class="text-base">1,000円</div>
                <div class="text-[10px] text-dragoncyan-200/75">大願成就</div>
              </button>
            </div>
          </div>

          <div id="step2Panel" class="hidden text-center fade-up">
            <h3 class="font-bold text-lg text-shrinegold-200 mb-2">【第二歩】鈴を鳴らす</h3>
            <p class="text-xs text-dragoncyan-200/80 mb-4">清らかな鈴の音で、深海の御神域に心を整えましょう。</p>
            <button id="ringBellActionBtn" type="button" class="btn-gold px-8 py-3 rounded-full font-bold text-sm tracking-wider">🔔 鈴を鳴らす</button>
          </div>

          <div id="step3Panel" class="hidden text-center fade-up">
            <h3 class="font-bold text-lg text-shrinegold-200 mb-2">【第三歩】二礼</h3>
            <p id="twoBowText" class="text-sm text-white mb-4">深く頭を下げて、<span class="text-shrinegold-200 font-bold">一礼目</span>を行いましょう（0 / 2）</p>
            <button id="twoBowBtn" type="button" class="btn-gold px-8 py-3 rounded-full font-bold text-sm tracking-wider">🙇 礼をする</button>
          </div>

          <div id="step4Panel" class="hidden text-center fade-up">
            <h3 class="font-bold text-lg text-shrinegold-200 mb-2">【第四歩】二拍手</h3>
            <p id="twoClapText" class="text-sm text-white mb-4">両手を合わせて、<span class="text-shrinegold-200 font-bold">一拍手目</span>を打ちましょう（0 / 2）</p>
            <button id="twoClapBtn" type="button" class="btn-gold px-8 py-3 rounded-full font-bold text-sm tracking-wider">👏 拍手をする</button>
          </div>

          <div id="step5Panel" class="hidden text-center fade-up">
            <h3 class="font-bold text-lg text-shrinegold-200 mb-2">【第五歩】お願い事奉納</h3>
            <p class="text-xs text-dragoncyan-200/80 mb-4">願い事を入力して、深海の銀河へ浮かべましょう（空欄でも奉納できます）。</p>
            <div class="flex flex-col sm:flex-row gap-2.5">
              <input id="wishInput" type="text" maxlength="60" placeholder="例：素敵なご縁に恵まれますように！" class="flex-1 rounded-2xl bg-abyss-950/80 border border-shrinegold-200/35 px-4 py-3 text-sm text-white placeholder:text-slate-400 focus:outline-none focus:border-dragoncyan-300" />
              <button id="submitWishBtn" type="button" class="btn-gold px-6 py-3 rounded-2xl font-bold text-sm shrink-0">🙏 奉納する</button>
            </div>
          </div>

          <div id="step6Panel" class="hidden text-center fade-up">
            <h3 class="font-bold text-lg text-shrinegold-200 mb-2">【第六歩】一礼</h3>
            <p class="text-sm text-white mb-4">最後に感謝を込めて、深く <span class="text-shrinegold-200 font-bold">一礼</span> をいたしましょう。</p>
            <button id="finalBowBtn" type="button" class="btn-gold px-8 py-3 rounded-full font-bold text-sm tracking-wider">🙇 最後の一礼をする</button>
          </div>

          <div id="worshipCompletePanel" class="hidden text-center fade-up py-3">
            <div class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-shrinegold-300/15 border border-shrinegold-200/60 text-3xl mb-3 shadow-[0_0_30px_rgba(125,211,252,0.28)]">🐉</div>
            <h3 class="font-bold text-xl text-sacred-gold mb-2">ご参拝、誠にありがとうございます</h3>
            <p id="blessedWishDisplay" class="text-sm text-dragoncyan-200 mb-4 hidden"></p>
            <div class="bg-abyss-950/70 border border-shrinegold-200/30 rounded-2xl p-4 text-sm text-slate-100 leading-relaxed mb-5 max-w-md mx-auto">
              「あなたの清らかな祈り、確かに深海の御神域へ届きました。<br/>蒼銀龍のご加護と、幸運の大波があなたに訪れますように✨」
              <span class="block text-right text-xs text-shrinegold-200 mt-2">―― 神主：宝月 御瑚都</span>
            </div>
            <button id="resetWorshipBtn" type="button" class="px-6 py-2.5 rounded-full border border-shrinegold-200/45 text-shrinegold-100 hover:bg-white/5 text-xs transition">もう一度参拝する</button>
          </div>
        </div>
      </div>
    </section>

    <!-- 5. デジタルおみくじ -->
    <section id="omikuji" class="scroll-mt-24 mb-20 sm:mb-28">
      <div class="text-center mb-8">
        <div class="text-[11px] tracking-[0.35em] text-dragoncyan-300/85 mb-1">DIGITAL OMIKUJI</div>
        <h2 class="font-bold text-2xl sm:text-3xl text-white">❖ デジタルおみくじ ❖</h2>
        <p class="text-xs sm:text-sm text-dragoncyan-200/80 mt-2">大吉・中吉・小吉・吉・末吉・凶（全項目入り）</p>
      </div>

      <div class="shrine-card rounded-3xl p-5 sm:p-9 text-center">
        <div id="omikujiStartArea" class="py-4">
          <div id="omikujiCylinder" class="mx-auto w-28 h-40 mb-6 flex items-center justify-center">
            <svg viewBox="0 0 100 150" class="w-full h-full drop-shadow-[0_14px_26px_rgba(0,0,0,0.65)]">
              <defs>
                <linearGradient id="boxGrad" x1="0" y1="0" x2="100" y2="150">
                  <stop offset="0%" stop-color="#0b1e3d"/>
                  <stop offset="100%" stop-color="#030816"/>
                </linearGradient>
              </defs>
              <rect x="46" y="4" width="8" height="32" rx="2" fill="#f3e5ab"/>
              <polygon points="50,24 88,38 88,46 50,60 12,46 12,38" fill="#d4af37"/>
              <polygon points="12,46 50,60 50,142 12,126" fill="url(#boxGrad)" stroke="#d4af37" stroke-width="1.4"/>
              <polygon points="50,60 88,46 88,126 50,142" fill="#07142b" stroke="#d4af37" stroke-width="1.4"/>
              <rect x="38" y="68" width="24" height="52" rx="3" fill="#fdf6dd" stroke="#9e7418" stroke-width="1.4"/>
              <text x="50" y="92" text-anchor="middle" fill="#030816" font-family="Shippori Mincho, serif" font-weight="700" font-size="14">御</text>
              <text x="50" y="109" text-anchor="middle" fill="#030816" font-family="Shippori Mincho, serif" font-weight="700" font-size="14">神籤</text>
            </svg>
          </div>
          <button id="drawOmikujiBtn" type="button" class="btn-gold px-9 py-3.5 rounded-full font-bold text-base tracking-widest">
            🎋 おみくじを引く
          </button>
        </div>

        <div id="omikujiResultArea" class="hidden fade-up max-w-2xl mx-auto">
          <div class="rounded-2xl bg-gradient-to-b from-[#fcfaf2] to-[#f2ebdb] text-abyss-950 border-4 border-double border-shrinegold-300 p-5 sm:p-8 shadow-2xl text-left">
            <div class="text-center border-b-2 border-shrinegold-300/40 pb-4 mb-5">
              <div class="text-xs text-shrinegold-400 tracking-[0.25em] mb-1">深海 ミコチ神社⛩️ 御神籤</div>
              <div class="inline-flex items-center gap-3">
                <span class="h-px w-8 bg-shrinegold-300/60"></span>
                <span id="omikujiRank" class="font-bold text-4xl sm:text-5xl text-rose-700 tracking-widest">大吉</span>
                <span class="h-px w-8 bg-shrinegold-300/60"></span>
              </div>
              <p id="omikujiCatch" class="text-xs sm:text-sm text-abyss-800 mt-2"></p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 mb-4 text-sm">
              <div class="bg-white/85 rounded-xl p-3 border border-shrinegold-300/30 sm:col-span-2">
                <div class="font-bold text-amber-800 text-xs mb-0.5">✨ 総合運</div>
                <p id="omikujiOverall" class="text-abyss-900 leading-relaxed"></p>
              </div>
              <div class="bg-white/85 rounded-xl p-3 border border-shrinegold-300/30">
                <div class="font-bold text-pink-700 text-xs mb-0.5">💕 恋愛運</div>
                <p id="omikujiLove" class="text-abyss-900 leading-relaxed"></p>
              </div>
              <div class="bg-white/85 rounded-xl p-3 border border-shrinegold-300/30">
                <div class="font-bold text-amber-700 text-xs mb-0.5">💰 金運</div>
                <p id="omikujiMoney" class="text-abyss-900 leading-relaxed"></p>
              </div>
              <div class="bg-white/85 rounded-xl p-3 border border-shrinegold-300/30">
                <div class="font-bold text-rose-600 text-xs mb-0.5">🌸 縁結び</div>
                <p id="omikujiBond" class="text-abyss-900 leading-relaxed"></p>
              </div>
              <div class="bg-white/85 rounded-xl p-3 border border-shrinegold-300/30">
                <div class="font-bold text-indigo-800 text-xs mb-0.5">🛡️ 魔除け</div>
                <p id="omikujiWard" class="text-abyss-900 leading-relaxed"></p>
              </div>
              <div class="bg-white/85 rounded-xl p-3 border border-shrinegold-300/30 sm:col-span-2">
                <div class="font-bold text-sky-700 text-xs mb-0.5">📡 配信運</div>
                <p id="omikujiStream" class="text-abyss-900 leading-relaxed"></p>
              </div>
            </div>

            <div class="bg-abyss-900/5 rounded-xl p-3 text-center border border-shrinegold-300/30 mb-4">
              <div class="text-[11px] text-abyss-800 font-bold mb-0.5">🎁 ラッキーアイテム</div>
              <div id="omikujiItem" class="font-bold text-sm text-abyss-950"></div>
            </div>

            <div class="bg-abyss-900 text-white rounded-xl p-4 border border-shrinegold-200/45">
              <div class="text-xs text-shrinegold-200 font-bold mb-1">🐉 神主からの御言葉</div>
              <p id="omikujiMessage" class="text-sm leading-relaxed"></p>
            </div>
          </div>

          <div class="flex flex-wrap items-center justify-center gap-3 mt-6">
            <button id="copyOmikujiBtn" type="button" class="btn-gold px-6 py-2.5 rounded-full font-bold text-sm">📋 結果をコピー</button>
            <button id="redrawOmikujiBtn" type="button" class="px-6 py-2.5 rounded-full border border-shrinegold-200/45 bg-abyss-800/80 hover:bg-abyss-700 text-shrinegold-100 font-semibold text-sm transition">🔄 引き直す</button>
          </div>
        </div>
      </div>
    </section>

    <!-- 6. 大祓・開運招福祈願祝詞 -->
    <section id="norito" class="scroll-mt-24 mb-20 sm:mb-28">
      <div class="text-center mb-8">
        <div class="text-[11px] tracking-[0.35em] text-dragoncyan-300/85 mb-1">SACRED PRAYER</div>
        <h2 class="font-bold text-2xl sm:text-3xl text-white">❖ 大祓・開運招福祈願祝詞 ❖</h2>
      </div>

      <div class="norito-scroll rounded-3xl p-7 sm:p-12 max-w-3xl mx-auto text-center relative overflow-hidden">
        <div class="absolute top-0 left-8 right-8 h-px bg-gradient-to-r from-transparent via-shrinegold-200/70 to-transparent"></div>
        <div class="absolute bottom-0 left-8 right-8 h-px bg-gradient-to-r from-transparent via-shrinegold-200/70 to-transparent"></div>

        <p class="text-xs sm:text-sm tracking-[0.28em] text-shrinegold-200/85 mb-2">深海〜ミコチ神社〜</p>
        <h3 class="font-bold text-lg sm:text-2xl text-sacred-gold mb-8">大祓・開運招福祈願祝詞</h3>

        <div class="text-sm sm:text-base md:text-lg text-slate-100/95 leading-[2.2] space-y-6 tracking-wide">
          <p class="text-shrinegold-200 font-semibold">掛けまくも、畏き。</p>

          <p>
            深海なる、ミコチ神社に集いし、<br/>
            すべての参拝者と、縁ある人々のために、<br/>
            ここに祈りを捧げ奉る。
          </p>

          <p>
            今日までに積もりし、<br/>
            諸々の悩み、悲しみ、迷い、<br/>
            心に抱きし穢れを、<br/>
            祓い清め給い、清き心へと導き給え。
          </p>

          <p>
            災いを遠ざけ、病なく、健やかに、<br/>
            日々穏やかに過ごせますように。
          </p>

          <p>
            良き縁に恵まれ、人と人との繋がりが、<br/>
            温かく、末永く続きますように。
          </p>

          <p>
            願いある者には、願いの道を。<br/>
            夢追う者には、進む力を。<br/>
            挑む者には、成就への導きを。
          </p>

          <p>
            そして、ここに集うすべての者に、<br/>
            笑顔と幸と、明日への希望を授け給え。
          </p>

          <p>
            深き海の如く、広き心を持ち、<br/>
            星の如く輝き、互いを思いやる縁が、<br/>
            この場所に満ち溢れんことを。
          </p>

          <p class="text-shrinegold-200 font-semibold tracking-widest">
            祓い給え。清め給え。<br/>
            守り給え。幸え給え。
          </p>

          <p class="text-white font-bold tracking-[0.22em]">恐み、恐みも、白す。</p>
        </div>
      </div>
    </section>

    <!-- 7. 🔮タロット・オラクル占いメニュー -->
    <section id="tarot" class="scroll-mt-24 mb-20 sm:mb-28">
      <div class="text-center mb-8">
        <div class="text-[11px] tracking-[0.35em] text-dragoncyan-300/85 mb-1">TAROT &amp; ORACLE MENU</div>
        <h2 class="font-bold text-2xl sm:text-3xl text-white">🔮タロット・オラクル占いメニュー</h2>
        <div class="inline-flex items-center gap-1.5 mt-3 px-4 py-1.5 rounded-full bg-shrinegold-300/15 border border-shrinegold-200/45 text-shrinegold-100 text-xs sm:text-sm font-medium">
          📍受付：Palmu配信内のみ
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-5">
        <div class="shrine-card rounded-2xl p-5">
          <div class="flex items-start gap-2.5 mb-3">
            <span class="w-7 h-7 rounded-full bg-shrinegold-300/15 border border-shrinegold-200/45 text-shrinegold-200 font-bold text-sm flex items-center justify-center shrink-0">①</span>
            <h3 class="font-bold text-base sm:text-lg text-white">しろふわくんオラクルカード占い</h3>
          </div>
          <ul class="space-y-1.5 text-sm text-dragoncyan-100/95 pl-9">
            <li class="flex justify-between gap-2 border-b border-shrinegold-200/15 pb-1"><span>1枚引き（5分）</span><span class="font-bold text-shrinegold-200">300c</span></li>
            <li class="flex justify-between gap-2"><span>3枚引き（10分）</span><span class="font-bold text-shrinegold-200">800c</span></li>
          </ul>
        </div>

        <div class="shrine-card rounded-2xl p-5">
          <div class="flex items-start gap-2.5 mb-3">
            <span class="w-7 h-7 rounded-full bg-shrinegold-300/15 border border-shrinegold-200/45 text-shrinegold-200 font-bold text-sm flex items-center justify-center shrink-0">②</span>
            <h3 class="font-bold text-base sm:text-lg text-white">𝒌𝒆𝒊𝒌𝒐´s Moonオラクルカード占い</h3>
          </div>
          <ul class="space-y-1.5 text-sm text-dragoncyan-100/95 pl-9">
            <li class="flex justify-between gap-2"><span>1枚引き（5分）</span><span class="font-bold text-shrinegold-200">500c</span></li>
          </ul>
        </div>

        <div class="shrine-card rounded-2xl p-5">
          <div class="flex items-start gap-2.5 mb-3">
            <span class="w-7 h-7 rounded-full bg-shrinegold-300/15 border border-shrinegold-200/45 text-shrinegold-200 font-bold text-sm flex items-center justify-center shrink-0">③</span>
            <h3 class="font-bold text-base sm:text-lg text-white">光の龍神オラクルカード占い</h3>
          </div>
          <ul class="space-y-1.5 text-sm text-dragoncyan-100/95 pl-9">
            <li class="flex justify-between gap-2"><span>1枚引き（5分）</span><span class="font-bold text-shrinegold-200">1000c</span></li>
          </ul>
        </div>

        <div class="shrine-card rounded-2xl p-5">
          <div class="flex items-start gap-2.5 mb-3">
            <span class="w-7 h-7 rounded-full bg-shrinegold-300/15 border border-shrinegold-200/45 text-shrinegold-200 font-bold text-sm flex items-center justify-center shrink-0">④</span>
            <div>
              <h3 class="font-bold text-base sm:text-lg text-white">大アルカナデッキカードタロット占い</h3>
              <p class="text-[11px] text-dragoncyan-200/70">（※オラクルカード無し）</p>
            </div>
          </div>
          <ul class="space-y-1.5 text-sm text-dragoncyan-100/95 pl-9">
            <li class="flex justify-between gap-2 border-b border-shrinegold-200/15 pb-1"><span>1枚引き（5分）</span><span class="font-bold text-shrinegold-200">200c</span></li>
            <li class="flex justify-between gap-2 border-b border-shrinegold-200/15 pb-1"><span>3枚引き（10分）</span><span class="font-bold text-shrinegold-200">500c</span></li>
            <li class="flex justify-between gap-2 border-b border-shrinegold-200/15 pb-1"><span>補足1枚</span><span class="font-bold text-shrinegold-200">100c</span></li>
            <li class="flex justify-between gap-2"><span>オラクル1枚</span><span class="font-bold text-shrinegold-200">300c〜1000c</span></li>
          </ul>
        </div>

        <div class="shrine-card rounded-2xl p-5">
          <div class="flex items-start gap-2.5 mb-3">
            <span class="w-7 h-7 rounded-full bg-shrinegold-300/15 border border-shrinegold-200/45 text-shrinegold-200 font-bold text-sm flex items-center justify-center shrink-0">⑤</span>
            <div>
              <h3 class="font-bold text-base sm:text-lg text-white">フルデッキタロットカード占い</h3>
              <p class="text-[11px] text-dragoncyan-200/70">（※オラクルカード無し）</p>
            </div>
          </div>
          <ul class="space-y-1.5 text-sm text-dragoncyan-100/95 pl-9">
            <li class="flex justify-between gap-2 border-b border-shrinegold-200/15 pb-1"><span>1枚引き（5分）</span><span class="font-bold text-shrinegold-200">500c</span></li>
            <li class="flex justify-between gap-2 border-b border-shrinegold-200/15 pb-1"><span>3枚引き（10分）</span><span class="font-bold text-shrinegold-200">1,000c</span></li>
            <li class="flex justify-between gap-2 border-b border-shrinegold-200/15 pb-1"><span>補足1枚</span><span class="font-bold text-shrinegold-200">200c</span></li>
            <li class="flex justify-between gap-2"><span>オラクル1枚</span><span class="font-bold text-shrinegold-200">300c〜1000c</span></li>
          </ul>
        </div>

        <div class="rounded-2xl p-5 sm:p-6 bg-gradient-to-br from-shrinegold-300/15 via-abyss-800/80 to-abyss-950/90 border border-shrinegold-200/45 shadow-[0_0_32px_rgba(212,175,55,0.12)] backdrop-blur-md">
          <div class="flex items-start gap-2.5 mb-3">
            <span class="w-7 h-7 rounded-full bg-shrinegold-200 text-abyss-950 font-bold text-sm flex items-center justify-center shrink-0">⑥</span>
            <div>
              <h3 class="font-bold text-base sm:text-lg text-shrinegold-200">じっくり深掘り鑑定パック</h3>
              <p class="text-[11px] text-dragoncyan-200/80">（※フルデッキ使用・全パック根掘り葉掘り補足付き）</p>
            </div>
          </div>
          <div class="space-y-3 text-sm pl-9">
            <div>
              <div class="text-xs font-bold text-dragoncyan-200 mb-1">【オラクルカード1枚込み】</div>
              <div class="flex justify-between gap-2 border-b border-shrinegold-200/15 pb-1"><span>30分パック</span><span class="font-bold text-shrinegold-200">3,000c</span></div>
              <div class="flex justify-between gap-2 pt-1"><span>1時間パック</span><span class="font-bold text-shrinegold-200">5,000c</span></div>
            </div>
            <div>
              <div class="text-xs font-bold text-dragoncyan-200 mb-1">【オラクルカード3枚込み】</div>
              <div class="flex justify-between gap-2 border-b border-shrinegold-200/15 pb-1"><span>30分パック</span><span class="font-bold text-shrinegold-200">5,000c</span></div>
              <div class="flex justify-between gap-2 pt-1"><span>1時間パック</span><span class="font-bold text-shrinegold-200">10,000c</span></div>
            </div>
          </div>
          <div class="mt-4 rounded-xl bg-abyss-950/75 border border-shrinegold-200/35 px-3.5 py-2.5 text-xs text-shrinegold-100 text-center">
            🎁 30分〜1時間パック特典：ミコチ神社のお守り画像プレゼント♡
          </div>
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div class="rounded-2xl bg-dragoncyan-400/10 border border-dragoncyan-300/35 p-5 backdrop-blur-sm">
          <div class="font-bold text-dragoncyan-100 text-sm mb-2">その他〜 枠周り無料占い</div>
          <p class="text-sm text-slate-100/95 leading-relaxed">
            その他〜 貴方の枠で突然占っても良いですか😎<br/>
            枠周り道中🏃‍♀🌟✨<br/>
            無料で貴方の配信枠にて占いさせて頂きます🃏<br/>
            気軽にお声掛け下さい❣️
          </p>
        </div>

        <div class="rounded-2xl bg-rose-950/35 border border-rose-300/35 p-5 backdrop-blur-sm">
          <div class="font-bold text-rose-200 text-sm mb-2">⚠️占えない、出来ない事⚠️</div>
          <p class="text-sm text-slate-100/90 leading-relaxed mb-2">
            生死、医療に当てはまる事 / 宝くじ含めたギャンブル予測 / 霊視含めた特殊占いetc…
          </p>
          <p class="text-xs text-shrinegold-200/90 leading-relaxed">
            ※当たるも八卦当たらぬも八卦 可能性、サポートアドバイス お守りとして受け取って下さい👏
          </p>
        </div>
      </div>
    </section>

    <!-- 8. ⛩️営業時間 & キラコメ集 -->
    <section id="schedule" class="scroll-mt-24 mb-20 sm:mb-28">
      <div class="text-center mb-8">
        <div class="text-[11px] tracking-[0.35em] text-dragoncyan-300/85 mb-1">OPENING HOURS</div>
        <h2 class="font-bold text-2xl sm:text-3xl text-white">⛩️営業時間⛩️</h2>
      </div>

      <div class="shrine-card rounded-3xl p-5 sm:p-8">
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3 mb-5">
          <div class="rounded-2xl bg-abyss-950/60 border border-shrinegold-200/20 p-4 flex items-center gap-3">
            <div class="w-11 h-11 rounded-xl bg-abyss-800 border border-shrinegold-200/35 flex items-center justify-center font-bold text-lg text-shrinegold-200 shrink-0">月</div>
            <div class="text-sm">昼12時〜15時 / 夜18時〜21時</div>
          </div>
          <div class="rounded-2xl bg-abyss-950/60 border border-shrinegold-200/20 p-4 flex items-center gap-3">
            <div class="w-11 h-11 rounded-xl bg-abyss-800 border border-shrinegold-200/35 flex items-center justify-center font-bold text-lg text-shrinegold-200 shrink-0">火</div>
            <div class="text-sm">昼12時〜15時 / 夜19時〜22時</div>
          </div>
          <div class="rounded-2xl bg-gradient-to-br from-shrinegold-300/20 to-abyss-900/90 border border-shrinegold-200/50 p-4 flex items-center gap-3">
            <div class="w-11 h-11 rounded-xl bg-shrinegold-200 text-abyss-950 flex items-center justify-center font-bold text-lg shrink-0">水</div>
            <div class="text-sm leading-snug">
              <div class="text-xs text-shrinegold-200 font-bold">☆頑張る日☆</div>
              <div class="font-bold text-white">昼12時〜日跨ぎ0時</div>
            </div>
          </div>
          <div class="rounded-2xl bg-abyss-950/60 border border-shrinegold-200/20 p-4 flex items-center gap-3">
            <div class="w-11 h-11 rounded-xl bg-abyss-800 border border-shrinegold-200/35 flex items-center justify-center font-bold text-lg text-shrinegold-200 shrink-0">木</div>
            <div class="text-sm">昼12時〜13時 / 夜休み</div>
          </div>
          <div class="rounded-2xl bg-abyss-950/60 border border-shrinegold-200/20 p-4 flex items-center gap-3">
            <div class="w-11 h-11 rounded-xl bg-abyss-800 border border-shrinegold-200/35 flex items-center justify-center font-bold text-lg text-shrinegold-200 shrink-0">金</div>
            <div class="text-sm">昼休み / 夜18時〜日跨ぎ0時</div>
          </div>
          <div class="rounded-2xl bg-gradient-to-br from-shrinegold-300/20 to-abyss-900/90 border border-shrinegold-200/50 p-4 flex items-center gap-3">
            <div class="w-11 h-11 rounded-xl bg-shrinegold-200 text-abyss-950 flex items-center justify-center font-bold text-lg shrink-0">土</div>
            <div class="text-sm leading-snug">
              <div class="text-xs text-shrinegold-200 font-bold">☆頑張る日☆</div>
              <div class="font-bold text-white">昼12時〜日跨ぎ0時</div>
            </div>
          </div>
          <div class="rounded-2xl bg-abyss-950/60 border border-shrinegold-200/20 p-4 flex items-center gap-3 sm:col-span-2 lg:col-span-3 justify-center">
            <div class="w-11 h-11 rounded-xl bg-abyss-800 border border-shrinegold-200/35 flex items-center justify-center font-bold text-lg text-rose-300 shrink-0">日</div>
            <div class="text-sm sm:text-base font-medium text-white">昼12時〜夜18時</div>
          </div>
        </div>
        <div class="text-center text-xs text-shrinegold-200/90 bg-abyss-950/55 rounded-2xl py-2.5 px-4 border border-shrinegold-200/20">
          不定期休み有 / 各曜日時ゲリラ配信有
        </div>
      </div>
    </section>

    <!-- Kirakome Section -->
    <section id="kirakome" class="scroll-mt-24 mb-20 sm:mb-28">
      <div class="text-center mb-8">
        <div class="text-[11px] tracking-[0.35em] text-dragoncyan-300/85 mb-1">CHEER TEMPLATES</div>
        <h2 class="font-bold text-2xl sm:text-3xl text-white">⬇運気爆上げ❣️キラコメ✨⬇</h2>
        <p class="text-xs sm:text-sm text-dragoncyan-200/80 mt-2">タップでワンクリックコピーできます</p>
      </div>

      <div class="shrine-card rounded-3xl p-5 sm:p-8">
        <div id="kirakomeList" class="space-y-2.5 mb-5"></div>
        <div class="text-center">
          <button id="copyAllKirakomeBtn" type="button" class="btn-gold px-7 py-2.5 rounded-full font-bold text-sm inline-flex items-center gap-2">
            <span>📋</span> すべてまとめてコピー
          </button>
        </div>
      </div>
    </section>

    <!-- 9. 🌸神社の決まり・参拝ルール -->
    <section id="rules" class="scroll-mt-24">
      <div class="text-center mb-8">
        <div class="text-[11px] tracking-[0.35em] text-dragoncyan-300/85 mb-1">SHRINE RULES</div>
        <h2 class="font-bold text-2xl sm:text-3xl text-white">🌸神社の決まり・参拝ルール🌸</h2>
        <p class="text-xs sm:text-sm text-dragoncyan-200/80 mt-2">皆様が楽しく、安心して過ごせる神社にするため、以下のお約束をお守りください。</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-3.5">
        <div class="shrine-card rounded-2xl p-5">
          <div class="font-bold text-shrinegold-200 text-sm mb-1.5">【第一条】自由参拝</div>
          <p class="text-sm text-slate-100/90 leading-relaxed">参拝はいつでも自由！ご挨拶だけでも、お話だけでも大歓迎です。</p>
        </div>
        <div class="shrine-card rounded-2xl p-5">
          <div class="font-bold text-shrinegold-200 text-sm mb-1.5">【第二条】みんな平等</div>
          <p class="text-sm text-slate-100/90 leading-relaxed">初見様・常連様を問わず、すべての参拝者を大切にします。誰もが気軽に立ち寄れる神社を目指します。</p>
        </div>
        <div class="shrine-card rounded-2xl p-5">
          <div class="font-bold text-shrinegold-200 text-sm mb-1.5">【第三条】奉納について</div>
          <p class="text-sm text-slate-100/90 leading-relaxed">ギフト・応援はすべて任意です。無理な課金やギフトの強要は禁止！お気持ちだけでも十分嬉しい奉納です。</p>
        </div>
        <div class="shrine-card rounded-2xl p-5">
          <div class="font-bold text-shrinegold-200 text-sm mb-1.5">【第四条】迷惑行為の禁止</div>
          <p class="text-sm text-slate-100/90 leading-relaxed">誹謗中傷・暴言・荒らし・過度な干渉は禁止です。他の参拝者への迷惑行為もご遠慮ください。</p>
        </div>
        <div class="shrine-card rounded-2xl p-5">
          <div class="font-bold text-shrinegold-200 text-sm mb-1.5">【第五条】ご縁を大切に</div>
          <p class="text-sm text-slate-100/90 leading-relaxed">他の配信者様や参拝者様への敬意と思いやりを忘れずに。楽しく温かい交流をお願いいたします。</p>
        </div>
        <div class="shrine-card rounded-2xl p-5">
          <div class="font-bold text-shrinegold-200 text-sm mb-1.5">【第六条】占いについて</div>
          <p class="text-sm text-slate-100/90 leading-relaxed">タロット・オラクルカードは、楽しみや気づきを得るためのものです。占いの結果を絶対的なものとせず、最後はご自身の判断を大切にしてください。</p>
        </div>
        <div class="shrine-card rounded-2xl p-5 md:col-span-2">
          <div class="font-bold text-shrinegold-200 text-sm mb-1.5">【第七条】神社の平穏</div>
          <p class="text-sm text-slate-100/90 leading-relaxed">神社の雰囲気を乱す行為や、他の方が不快になる言動はお控えください。必要に応じて神主ミコチより注意・対応を行います。</p>
        </div>
      </div>
    </section>

  </main>

  <!-- 10. Footer (Exact Hero Symmetry & Stacked X -> Palmu Buttons) -->
  <footer class="relative z-10 border-t border-shrinegold-300/20 bg-abyss-950/75 backdrop-blur-md py-16 sm:py-20 px-4 text-center flex flex-col items-center">
    <p class="text-xs sm:text-sm tracking-[0.36em] text-shrinegold-200/90 mb-3">バーチャル神社</p>
    <div class="text-center mb-7">
      <span class="block text-xl sm:text-2xl md:text-3xl font-medium tracking-[0.45em] text-dragoncyan-100/95 mb-1.5 pl-[0.45em]">深海</span>
      <span class="block font-bold text-4xl sm:text-5xl md:text-6xl tracking-wider text-sacred-gold">ミコチ神社⛩️</span>
    </div>

    <div class="inline-flex flex-col sm:flex-row sm:items-center gap-1.5 sm:gap-3 px-6 py-3.5 rounded-2xl bg-abyss-900/70 border border-shrinegold-200/35 shadow-xl mb-8">
      <span class="text-xs sm:text-sm text-dragoncyan-200/90 tracking-wider">NeoBright所属 / Palmuライバー</span>
      <span class="hidden sm:inline text-shrinegold-300/50">|</span>
      <span class="font-semibold text-base sm:text-lg text-white tracking-wide">
        神主：宝月 御瑚都<span class="text-xs sm:text-sm font-normal text-shrinegold-200/85 ml-1">（たからづき みこと）</span>
      </span>
    </div>

    <div class="flex flex-col items-center gap-3 w-full max-w-xs mx-auto mb-10">
      <a href="https://x.com/tukuyomitsumugi" target="_blank" rel="noopener noreferrer" class="group w-full px-5 py-3 rounded-full border border-white/25 bg-white/10 hover:bg-white/20 text-white text-sm font-medium transition flex items-center justify-center gap-2.5 shadow-lg">
        <svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24" aria-hidden="true">
          <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>
        </svg>
        <span>X（旧Twitter）</span>
        <span class="opacity-60 group-hover:translate-x-0.5 transition-transform">↗</span>
      </a>
      <a href="https://app.palmu.jp/users/9b3f8c753f9e4fb886f6" target="_blank" rel="noopener noreferrer" class="group w-full px-5 py-3 rounded-full border border-dragoncyan-300/45 bg-dragoncyan-400/15 hover:bg-dragoncyan-400/25 text-dragoncyan-100 text-sm font-medium transition flex items-center justify-center gap-2.5 shadow-lg">
        <span>📡</span>
        <span>Palmu公式プロフィール</span>
        <span class="opacity-60 group-hover:translate-x-0.5 transition-transform">↗</span>
      </a>
    </div>

    <p class="text-xs text-dragoncyan-200/60 tracking-wider">© 2026 深海 ミコチ神社⛩️ / 宝月 御瑚都</p>
  </footer>

  <script>
    // =========================================
    // 1. High-DPI Unified Artistic Canvas (112-node 蒼銀龍)
    // =========================================
    (function initSanctuaryCanvas() {
      const canvas = document.getElementById('sanctuaryCanvas');
      const ctx = canvas.getContext('2d');

      let width = 0, height = 0, dpr = 1;
      let time = 0, lastTs = null;
      let stars = [], shootingStars = [], bubbles = [], ripples = [], dragonTrail = [];

      const RIBBON_NODES = 112;
      const spine = [];

      function resize() {
        dpr = Math.min(window.devicePixelRatio || 1, 2);
        width = window.innerWidth;
        height = window.innerHeight;
        canvas.width = Math.floor(width * dpr);
        canvas.height = Math.floor(height * dpr);
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        initStars();
        initBubbles();
      }

      function initStars() {
        const count = Math.min(Math.floor((width * height) / 9000), 140);
        stars = Array.from({ length: count }, () => ({
          x: Math.random() * width,
          y: Math.random() * height,
          r: Math.random() * 1.6 + 0.4,
          phase: Math.random() * Math.PI * 2,
          speed: 0.7 + Math.random() * 1.4,
          color: Math.random() > 0.78 ? '#d4af37' : (Math.random() > 0.4 ? '#bae6fd' : '#f8fafc')
        }));
      }

      function initBubbles() {
        const count = Math.min(Math.floor(width / 32), 36);
        bubbles = Array.from({ length: count }, () => ({
          x: Math.random() * width,
          y: Math.random() * height,
          r: Math.random() * 3.4 + 1.0,
          vy: 14 + Math.random() * 24,
          sway: Math.random() * Math.PI * 2,
          alpha: 0.12 + Math.random() * 0.25
        }));
      }

      function initSpine() {
        spine.length = 0;
        const startX = width * 0.25;
        const startY = height * 0.42;
        const segLen = Math.min(Math.max(width / 112, 7.5), 11.8);
        for (let i = 0; i < RIBBON_NODES; i++) {
          spine.push({ x: startX - i * segLen, y: startY, angle: 0 });
        }
      }

      function drawGalaxy(dt) {
        ctx.save();
        ctx.translate(width * 0.5, height * 0.38);
        ctx.rotate(-0.34);
        const mwGrad = ctx.createLinearGradient(0, -height * 0.28, 0, height * 0.28);
        mwGrad.addColorStop(0, 'rgba(125, 211, 252, 0)');
        mwGrad.addColorStop(0.35, 'rgba(56, 189, 248, 0.06)');
        mwGrad.addColorStop(0.5, 'rgba(212, 175, 55, 0.055)');
        mwGrad.addColorStop(0.68, 'rgba(125, 211, 252, 0.05)');
        mwGrad.addColorStop(1, 'rgba(125, 211, 252, 0)');
        ctx.fillStyle = mwGrad;
        ctx.fillRect(-width, -height * 0.3, width * 2, height * 0.6);
        ctx.restore();

        for (const s of stars) {
          const twinkle = 0.35 + 0.65 * (0.5 + 0.5 * Math.sin(time * s.speed + s.phase));
          ctx.globalAlpha = twinkle * 0.68;
          ctx.fillStyle = s.color;
          ctx.beginPath();
          ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
          ctx.fill();
        }
        ctx.globalAlpha = 1;

        if (Math.random() < dt * 0.18 && shootingStars.length < 2) {
          shootingStars.push({
            x: Math.random() * width * 0.8 + width * 0.1,
            y: Math.random() * height * 0.35,
            vx: -260 - Math.random() * 140,
            vy: 130 + Math.random() * 80,
            life: 1
          });
        }
        for (let i = shootingStars.length - 1; i >= 0; i--) {
          const st = shootingStars[i];
          st.x += st.vx * dt;
          st.y += st.vy * dt;
          st.life -= dt * 0.9;
          if (st.life <= 0) { shootingStars.splice(i, 1); continue; }
          const grad = ctx.createLinearGradient(st.x, st.y, st.x - st.vx * 0.18, st.y - st.vy * 0.18);
          grad.addColorStop(0, `rgba(243, 229, 171, ${st.life * 0.7})`);
          grad.addColorStop(1, 'rgba(125, 211, 252, 0)');
          ctx.strokeStyle = grad;
          ctx.lineWidth = 1.6;
          ctx.beginPath();
          ctx.moveTo(st.x, st.y);
          ctx.lineTo(st.x - st.vx * 0.18, st.y - st.vy * 0.18);
          ctx.stroke();
        }
      }

      function drawCausticsAndAurora() {
        ctx.save();
        for (let i = 0; i < 4; i++) {
          const xBase = width * (0.12 + i * 0.26) + Math.sin(time * 0.25 + i * 1.7) * 55;
          const beamW = width * (0.09 + (i % 2) * 0.04);
          const beamGrad = ctx.createLinearGradient(xBase, 0, xBase + 140, height * 0.82);
          beamGrad.addColorStop(0, 'rgba(186, 230, 253, 0.07)');
          beamGrad.addColorStop(0.5, 'rgba(125, 211, 252, 0.025)');
          beamGrad.addColorStop(1, 'rgba(3, 8, 22, 0)');
          ctx.fillStyle = beamGrad;
          ctx.beginPath();
          ctx.moveTo(xBase - beamW * 0.4, 0);
          ctx.lineTo(xBase + beamW * 0.6, 0);
          ctx.lineTo(xBase + beamW * 1.8 + 120, height * 0.86);
          ctx.lineTo(xBase - beamW * 0.3 + 60, height * 0.86);
          ctx.closePath();
          ctx.fill();
        }

        for (let r = 0; r < 2; r++) {
          ctx.beginPath();
          const baseY = height * (0.14 + r * 0.11);
          ctx.moveTo(0, baseY);
          for (let x = 0; x <= width; x += 36) {
            const y = baseY + Math.sin(x * 0.004 + time * (0.35 + r * 0.12) + r * 2) * 32;
            ctx.lineTo(x, y);
          }
          const aGrad = ctx.createLinearGradient(0, 0, width, 0);
          aGrad.addColorStop(0, 'rgba(56, 189, 248, 0)');
          aGrad.addColorStop(0.3, r === 0 ? 'rgba(125, 211, 252, 0.08)' : 'rgba(212, 175, 55, 0.06)');
          aGrad.addColorStop(0.7, r === 0 ? 'rgba(186, 230, 253, 0.06)' : 'rgba(56, 189, 248, 0.075)');
          aGrad.addColorStop(1, 'rgba(56, 189, 248, 0)');
          ctx.strokeStyle = aGrad;
          ctx.lineWidth = r === 0 ? 54 : 38;
          ctx.lineCap = 'round';
          ctx.stroke();
        }
        ctx.restore();
      }

      function drawRipplesAndBubbles(dt) {
        if (Math.random() < dt * 0.45 && ripples.length < 4) {
          ripples.push({
            x: width * (0.15 + Math.random() * 0.7),
            y: height * (0.2 + Math.random() * 0.65),
            r: 8,
            maxR: 120 + Math.random() * 140,
            alpha: 0.22
          });
        }
        ctx.save();
        for (let i = ripples.length - 1; i >= 0; i--) {
          const rp = ripples[i];
          rp.r += dt * 36;
          rp.alpha = 0.22 * (1 - rp.r / rp.maxR);
          if (rp.r >= rp.maxR) { ripples.splice(i, 1); continue; }
          ctx.strokeStyle = `rgba(186, 230, 253, ${rp.alpha.toFixed(3)})`;
          ctx.lineWidth = 1.2;
          ctx.beginPath();
          ctx.ellipse(rp.x, rp.y, rp.r, rp.r * 0.62, 0, 0, Math.PI * 2);
          ctx.stroke();
        }
        ctx.restore();

        for (const b of bubbles) {
          b.y -= b.vy * dt;
          b.sway += dt * 1.1;
          const drawX = b.x + Math.sin(b.sway) * 8;
          if (b.y < -12) { b.y = height + 12; b.x = Math.random() * width; }
          ctx.save();
          ctx.globalAlpha = b.alpha;
          ctx.strokeStyle = '#bae6fd';
          ctx.lineWidth = 0.9;
          ctx.beginPath();
          ctx.arc(drawX, b.y, b.r, 0, Math.PI * 2);
          ctx.stroke();
          ctx.fillStyle = 'rgba(224, 242, 254, 0.35)';
          ctx.beginPath();
          ctx.arc(drawX - b.r * 0.3, b.y - b.r * 0.3, b.r * 0.28, 0, Math.PI * 2);
          ctx.fill();
          ctx.restore();
        }
      }

      function drawEtherealDragon(dt) {
        if (spine.length === 0) initSpine();

        const t = time * 0.19;
        const targetX = width * 0.5 + Math.sin(t) * width * 0.44;
        const targetY = height * 0.44 + Math.sin(t * 2.0) * Math.min(height * 0.26, 210);

        const ease = 1 - Math.exp(-dt * 2.4);
        spine[0].x += (targetX - spine[0].x) * ease;
        spine[0].y += (targetY - spine[0].y) * ease;

        const segLen = Math.min(Math.max(width / 112, 7.5), 11.8);
        for (let i = 1; i < RIBBON_NODES; i++) {
          const prev = spine[i - 1];
          const curr = spine[i];
          const angle = Math.atan2(prev.y - curr.y, prev.x - curr.x);
          const wave = Math.sin(time * 2.1 - i * 0.15) * 0.028;
          const a = angle + wave;
          curr.x = prev.x - Math.cos(a) * segLen;
          curr.y = prev.y - Math.sin(a) * segLen;
          curr.angle = angle;
        }
        spine[0].angle = spine[1].angle;

        if (Math.random() < dt * 42) {
          const n = spine[Math.floor(Math.random() * 62)];
          dragonTrail.push({
            x: n.x + (Math.random() - 0.5) * 24,
            y: n.y + (Math.random() - 0.5) * 24,
            vx: (Math.random() - 0.5) * 20,
            vy: -12 - Math.random() * 18,
            r: Math.random() * 2.4 + 0.8,
            life: 1,
            gold: Math.random() > 0.68
          });
        }
        for (let i = dragonTrail.length - 1; i >= 0; i--) {
          const p = dragonTrail[i];
          p.x += p.vx * dt;
          p.y += p.vy * dt;
          p.life -= dt * 0.55;
          if (p.life <= 0) { dragonTrail.splice(i, 1); continue; }
          ctx.save();
          ctx.globalAlpha = p.life * 0.45;
          ctx.fillStyle = p.gold ? '#f3e5ab' : '#e0f2fe';
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
          ctx.fill();
          ctx.restore();
        }

        ctx.save();
        ctx.globalAlpha = 0.44;
        ctx.lineCap = 'round';
        ctx.lineJoin = 'round';

        const layers = [
          { width: 42, color: 'rgba(56, 189, 248, 0.2)', blur: 32 },
          { width: 20, color: 'rgba(186, 230, 253, 0.44)', blur: 16 },
          { width: 6.5, color: 'rgba(248, 250, 252, 0.8)', blur: 8 }
        ];
        for (const layer of layers) {
          ctx.shadowColor = 'rgba(125, 211, 252, 0.72)';
          ctx.shadowBlur = layer.blur;
          for (let i = 0; i < RIBBON_NODES - 1; i++) {
            const p = i / RIBBON_NODES;
            const taper = Math.pow(Math.sin(Math.pow(1 - p, 0.65) * Math.PI * 0.5), 0.85);
            const neckFlare = p < 0.08 ? 1 - (0.08 - p) * 2.5 : 1;
            ctx.strokeStyle = layer.color;
            ctx.lineWidth = Math.max(1.2, layer.width * taper * Math.max(0.65, neckFlare));
            ctx.beginPath();
            ctx.moveTo(spine[i].x, spine[i].y);
            ctx.lineTo(spine[i + 1].x, spine[i + 1].y);
            ctx.stroke();
          }
        }

        // Dorsal mane
        ctx.shadowBlur = 14;
        for (let i = 2; i < RIBBON_NODES - 16; i += 2) {
          const n = spine[i];
          const p = i / RIBBON_NODES;
          const len = (1 - p * 0.72) * 52 + (i < 18 ? 14 : 0);
          const normal = n.angle - Math.PI * 0.5 - 0.62 + Math.sin(time * 2.8 - i * 0.22) * 0.24;
          ctx.strokeStyle = i < 28 ? 'rgba(243, 229, 171, 0.52)' : 'rgba(224, 242, 254, 0.38)';
          ctx.lineWidth = i < 22 ? 2.1 : 1.4;
          ctx.beginPath();
          ctx.moveTo(n.x, n.y);
          ctx.quadraticCurveTo(
            n.x + Math.cos(normal) * len * 0.55,
            n.y + Math.sin(normal) * len * 0.55,
            n.x + Math.cos(normal - 0.35) * len,
            n.y + Math.sin(normal - 0.35) * len
          );
          ctx.stroke();
        }

        // Tail plume
        const tailBase = spine[RIBBON_NODES - 10];
        const tailAngle = tailBase.angle + Math.PI;
        for (let s = -2; s <= 2; s++) {
          const spread = s * 0.14;
          const tLen = 70 + (2 - Math.abs(s)) * 22;
          const sway = Math.sin(time * 2.6 + s * 0.7) * 0.22;
          const a1 = tailAngle + spread + sway * 0.5;
          const a2 = tailAngle + spread * 1.4 + sway;
          ctx.strokeStyle = s === 0 ? 'rgba(243, 229, 171, 0.6)' : 'rgba(186, 230, 253, 0.42)';
          ctx.lineWidth = s === 0 ? 3.2 : 1.8;
          ctx.beginPath();
          ctx.moveTo(tailBase.x, tailBase.y);
          ctx.quadraticCurveTo(
            tailBase.x + Math.cos(a1) * tLen * 0.55,
            tailBase.y + Math.sin(a1) * tLen * 0.55,
            tailBase.x + Math.cos(a2) * tLen,
            tailBase.y + Math.sin(a2) * tLen
          );
          ctx.stroke();
        }

        // Dragon Head with golden antlers & silver whiskers
        const head = spine[0];
        ctx.save();
        ctx.translate(head.x, head.y);
        ctx.rotate(head.angle);

        ctx.shadowColor = 'rgba(212, 175, 55, 0.78)';
        ctx.shadowBlur = 14;
        ctx.strokeStyle = 'rgba(243, 229, 171, 0.88)';
        ctx.lineWidth = 3.0;
        ctx.beginPath();
        ctx.moveTo(-6, -9);
        ctx.quadraticCurveTo(-38, -36, -78, -24);
        ctx.moveTo(-34, -24);
        ctx.lineTo(-48, -46);
        ctx.moveTo(-54, -28);
        ctx.lineTo(-68, -42);
        ctx.stroke();

        ctx.shadowColor = 'rgba(186, 230, 253, 0.72)';
        ctx.shadowBlur = 10;
        ctx.strokeStyle = 'rgba(224, 242, 254, 0.78)';
        ctx.lineWidth = 1.9;
        const wA = Math.sin(time * 2.8) * 16;
        const wB = Math.cos(time * 2.5) * 14;
        ctx.beginPath();
        ctx.moveTo(32, 4);
        ctx.quadraticCurveTo(-10, 32 + wA * 0.4, -76, 28 + wA);
        ctx.moveTo(30, -4);
        ctx.quadraticCurveTo(-8, -28 + wB * 0.4, -68, -24 + wB);
        ctx.stroke();

        ctx.fillStyle = 'rgba(240, 249, 255, 0.9)';
        ctx.shadowColor = 'rgba(125, 211, 252, 0.82)';
        ctx.shadowBlur = 18;
        ctx.beginPath();
        ctx.moveTo(-18, -10);
        ctx.quadraticCurveTo(4, -20, 24, -10);
        ctx.quadraticCurveTo(38, -6, 46, -2);
        ctx.quadraticCurveTo(34, 6, 18, 8);
        ctx.lineTo(-14, 9);
        ctx.closePath();
        ctx.fill();

        ctx.fillStyle = '#fdf6dd';
        ctx.shadowColor = '#d4af37';
        ctx.shadowBlur = 14;
        ctx.beginPath();
        ctx.ellipse(10, -4.5, 3.6, 2.1, -0.15, 0, Math.PI * 2);
        ctx.fill();

        ctx.restore();
        ctx.restore();
      }

      function render(ts) {
        if (lastTs === null) lastTs = ts;
        const dt = Math.min((ts - lastTs) / 1000, 0.05);
        lastTs = ts;
        time += dt;

        ctx.clearRect(0, 0, width, height);
        drawGalaxy(dt);
        drawCausticsAndAurora();
        drawRipplesAndBubbles(dt);
        drawEtherealDragon(dt);

        requestAnimationFrame(render);
      }

      window.addEventListener('resize', resize);
      window.addEventListener('load', () => {
        resize();
        initSpine();
        requestAnimationFrame(render);
      });
    })();

    // =========================================
    // 2. Mobile Menu & Toast
    // =========================================
    const mobileMenuBtn = document.getElementById('mobileMenuBtn');
    const mobileMenu = document.getElementById('mobileMenu');
    const menuIconOpen = document.getElementById('menuIconOpen');
    const menuIconClose = document.getElementById('menuIconClose');

    function setMobileMenu(open) {
      mobileMenu.classList.toggle('hidden', !open);
      menuIconOpen.classList.toggle('hidden', open);
      menuIconClose.classList.toggle('hidden', !open);
      mobileMenuBtn.setAttribute('aria-expanded', String(open));
    }
    mobileMenuBtn.addEventListener('click', () => setMobileMenu(mobileMenu.classList.contains('hidden')));
    document.querySelectorAll('.mobile-nav-link').forEach(a => a.addEventListener('click', () => setMobileMenu(false)));

    let toastTimer = null;
    function showToast(msg, icon = '✨') {
      const toast = document.getElementById('toast');
      document.getElementById('toastMsg').textContent = msg;
      document.getElementById('toastIcon').textContent = icon;
      toast.classList.remove('opacity-0', 'translate-y-3');
      toast.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.remove('opacity-100', 'translate-y-0');
        toast.classList.add('opacity-0', 'translate-y-3');
      }, 2400);
    }

    function copyText(text, msg = 'コピーしました！') {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand('copy');
        showToast(msg, '📋');
      } catch (e) {
        showToast('コピーに失敗しました', '⚠️');
      }
      document.body.removeChild(ta);
    }

    // =========================================
    // 3. Web Audio Festival BGM & SFX
    // =========================================
    let audioCtx = null;
    let sfxEnabled = true;
    let bgmPlaying = false;
    let bgmTimer = null;
    let bgmStep = 0;

    function getAudioCtx() {
      if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      if (audioCtx.state === 'suspended') audioCtx.resume();
      return audioCtx;
    }

    const fluteMelody = [
      587.33, 0, 659.25, 0, 783.99, 0, 880.00, 0,
      783.99, 659.25, 587.33, 0, 440.00, 0, 0, 0,
      587.33, 0, 783.99, 880.00, 1046.50, 0, 880.00, 0,
      783.99, 0, 659.25, 0, 587.33, 0, 0, 0
    ];

    function playTaiko(accent = 1) {
      try {
        const ctx = getAudioCtx(), now = ctx.currentTime;
        const osc = ctx.createOscillator(), gain = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(112, now);
        osc.frequency.exponentialRampToValueAtTime(48, now + 0.38);
        gain.gain.setValueAtTime(0.22 * accent, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.65);
        osc.connect(gain).connect(ctx.destination);
        osc.start(now); osc.stop(now + 0.68);
      } catch (e) {}
    }

    function playKaguraSuzu() {
      try {
        const ctx = getAudioCtx(), now = ctx.currentTime;
        [2093, 2793.8, 3520, 4186].forEach((freq, i) => {
          const osc = ctx.createOscillator(), gain = ctx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(freq, now + i * 0.015);
          gain.gain.setValueAtTime(0.025 / (i + 1), now + i * 0.015);
          gain.gain.exponentialRampToValueAtTime(0.0005, now + 0.9);
          osc.connect(gain).connect(ctx.destination);
          osc.start(now + i * 0.015); osc.stop(now + 0.95);
        });
      } catch (e) {}
    }

    function playFluteNote(freq, dur = 0.72) {
      if (!freq) return;
      try {
        const ctx = getAudioCtx(), now = ctx.currentTime;
        const osc = ctx.createOscillator(), lfo = ctx.createOscillator(), lfoGain = ctx.createGain();
        const filter = ctx.createBiquadFilter(), gain = ctx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(freq, now);
        lfo.frequency.value = 5.2;
        lfoGain.gain.value = freq * 0.012;
        lfo.connect(lfoGain).connect(osc.frequency);
        filter.type = 'lowpass';
        filter.frequency.value = 1800;
        gain.gain.setValueAtTime(0.001, now);
        gain.gain.linearRampToValueAtTime(0.055, now + 0.14);
        gain.gain.exponentialRampToValueAtTime(0.001, now + dur);
        osc.connect(filter).connect(gain).connect(ctx.destination);
        osc.start(now); lfo.start(now);
        osc.stop(now + dur + 0.05); lfo.stop(now + dur + 0.05);
      } catch (e) {}
    }

    function tickBGM() {
      if (!bgmPlaying) return;
      const step = bgmStep % fluteMelody.length;
      if (fluteMelody[step] > 0) playFluteNote(fluteMelody[step], step % 4 === 0 ? 0.95 : 0.62);
      if (step % 8 === 0) playTaiko(1.0);
      else if (step % 8 === 4) playTaiko(0.65);
      else if (step % 8 === 6) playTaiko(0.5);
      if (step % 8 === 2 || step % 16 === 14) playKaguraSuzu();
      bgmStep++;
    }

    document.getElementById('bgmToggle').addEventListener('click', () => {
      bgmPlaying = !bgmPlaying;
      if (bgmPlaying) {
        getAudioCtx();
        bgmStep = 0;
        tickBGM();
        bgmTimer = setInterval(tickBGM, 460);
        document.getElementById('bgmLabel').textContent = 'BGM ON';
        document.getElementById('bgmIcon').textContent = '🎵';
        showToast('祭事BGM（笛・鈴・太鼓）を再生します', '🎵');
      } else {
        clearInterval(bgmTimer);
        bgmTimer = null;
        document.getElementById('bgmLabel').textContent = 'BGM OFF';
        document.getElementById('bgmIcon').textContent = '🎶';
        showToast('祭事BGMを停止しました', '🎶');
      }
    });

    document.getElementById('sfxToggle').addEventListener('click', () => {
      sfxEnabled = !sfxEnabled;
      document.getElementById('sfxIcon').textContent = sfxEnabled ? '🔊' : '🔇';
      document.getElementById('sfxLabel').textContent = sfxEnabled ? '効果音 ON' : '効果音 OFF';
      showToast(sfxEnabled ? '効果音をONにしました' : '効果音をOFFにしました', sfxEnabled ? '🔊' : '🔇');
    });

    function playCoinSfx() {
      if (!sfxEnabled) return;
      try {
        const ctx = getAudioCtx(), now = ctx.currentTime;
        const osc = ctx.createOscillator(), g = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(1600, now);
        osc.frequency.exponentialRampToValueAtTime(2400, now + 0.08);
        osc.frequency.exponentialRampToValueAtTime(1920, now + 0.25);
        g.gain.setValueAtTime(0.15, now);
        g.gain.exponentialRampToValueAtTime(0.001, now + 0.42);
        osc.connect(g).connect(ctx.destination);
        osc.start(now); osc.stop(now + 0.45);
      } catch (e) {}
    }

    function playBellSfx() {
      if (!sfxEnabled) return;
      try {
        const ctx = getAudioCtx(), now = ctx.currentTime;
        [1046.5, 2093, 3136].forEach((f, i) => {
          const osc = ctx.createOscillator(), g = ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(f, now);
          g.gain.setValueAtTime(0.11 / (i + 1), now);
          g.gain.exponentialRampToValueAtTime(0.0008, now + 1.2);
          osc.connect(g).connect(ctx.destination);
          osc.start(now); osc.stop(now + 1.25);
        });
      } catch (e) {}
    }

    function playClapSfx() {
      if (!sfxEnabled) return;
      try {
        const ctx = getAudioCtx(), size = ctx.sampleRate * 0.12;
        const buf = ctx.createBuffer(1, size, ctx.sampleRate), data = buf.getChannelData(0);
        for (let i = 0; i < size; i++) data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (ctx.sampleRate * 0.025));
        const src = ctx.createBufferSource(); src.buffer = buf;
        const f = ctx.createBiquadFilter(); f.type = 'bandpass'; f.frequency.value = 1150; f.Q.value = 1.2;
        const g = ctx.createGain(); g.gain.value = 0.4;
        src.connect(f).connect(g).connect(ctx.destination);
        src.start();
      } catch (e) {}
    }

    function playChimeSfx() {
      if (!sfxEnabled) return;
      try {
        const ctx = getAudioCtx(), now = ctx.currentTime;
        [523.25, 659.25, 783.99, 1046.5].forEach((f, i) => {
          const osc = ctx.createOscillator(), g = ctx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(f, now + i * 0.08);
          g.gain.setValueAtTime(0.09, now + i * 0.08);
          g.gain.exponentialRampToValueAtTime(0.001, now + i * 0.08 + 0.5);
          osc.connect(g).connect(ctx.destination);
          osc.start(now + i * 0.08); osc.stop(now + i * 0.08 + 0.55);
        });
      } catch (e) {}
    }

    // =========================================
    // 4. Digital Worship
    // =========================================
    let worshipStep = 1, bowCount = 0, clapCount = 0;

    function setWorshipStep(step) {
      worshipStep = step;
      document.getElementById('worshipProgressLine').style.width = `${Math.min((step - 1) * 19, 95)}%`;
      document.querySelectorAll('.step-dot').forEach(dot => {
        const s = Number(dot.dataset.step);
        const circle = dot.querySelector('div'), label = dot.querySelector('span');
        if (s < step) {
          circle.className = 'w-8 h-8 rounded-full border-2 border-shrinegold-300 bg-shrinegold-300 flex items-center justify-center text-xs font-bold text-abyss-950';
          circle.textContent = '✓';
          label.className = 'text-[10px] sm:text-[11px] text-shrinegold-200';
        } else if (s === step) {
          circle.className = 'w-8 h-8 rounded-full border-2 border-shrinegold-200 bg-abyss-800 flex items-center justify-center text-xs font-bold text-shrinegold-200 shadow-[0_0_12px_rgba(212,175,55,0.45)]';
          circle.textContent = s;
          label.className = 'text-[10px] sm:text-[11px] text-white font-medium';
        } else {
          circle.className = 'w-8 h-8 rounded-full border-2 border-abyss-700 bg-abyss-900 flex items-center justify-center text-xs font-bold text-slate-400';
          circle.textContent = s;
          label.className = 'text-[10px] sm:text-[11px] text-slate-400';
        }
      });

      ['step1Panel', 'step2Panel', 'step3Panel', 'step4Panel', 'step5Panel', 'step6Panel', 'worshipCompletePanel'].forEach(id => {
        document.getElementById(id).classList.add('hidden');
      });
      const map = { 1: 'step1Panel', 2: 'step2Panel', 3: 'step3Panel', 4: 'step4Panel', 5: 'step5Panel', 6: 'step6Panel', 7: 'worshipCompletePanel' };
      document.getElementById(map[step]).classList.remove('hidden');
    }

    document.querySelectorAll('.coin-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const amt = btn.dataset.coin;
        const coin = document.getElementById('flyingCoin');
        coin.textContent = `${amt}円`;
        coin.classList.remove('hidden', 'animate-coin');
        void coin.offsetWidth;
        coin.classList.add('animate-coin');
        playCoinSfx();
        showToast(`${amt}円のお賽銭を納めました`, '🪙');
        setTimeout(() => { coin.classList.add('hidden'); setWorshipStep(2); }, 780);
      });
    });

    function ringBell() {
      const bell = document.getElementById('suzuBell');
      bell.classList.remove('animate-bell');
      void bell.offsetWidth;
      bell.classList.add('animate-bell');
      playBellSfx();
      if (worshipStep === 2) {
        showToast('清らかな鈴の音が響きました', '🔔');
        setTimeout(() => setWorshipStep(3), 820);
      }
    }
    document.getElementById('suzuBellBtn').addEventListener('click', ringBell);
    document.getElementById('ringBellActionBtn').addEventListener('click', ringBell);

    document.getElementById('twoBowBtn').addEventListener('click', () => {
      bowCount++;
      showToast(`丁寧にお辞儀をしました（${bowCount} / 2）`, '🙇');
      if (bowCount < 2) {
        document.getElementById('twoBowText').innerHTML = 'もう一度深く、<span class="text-shrinegold-200 font-bold">二礼目</span>を行いましょう（1 / 2）';
      } else {
        setTimeout(() => setWorshipStep(4), 480);
      }
    });

    document.getElementById('twoClapBtn').addEventListener('click', () => {
      playClapSfx();
      clapCount++;
      showToast(`パンッ！と拍手が響きました（${clapCount} / 2）`, '👏');
      if (clapCount < 2) {
        document.getElementById('twoClapText').innerHTML = 'もう一回パンッと、<span class="text-shrinegold-200 font-bold">二拍手目</span>を打ちましょう（1 / 2）';
      } else {
        setTimeout(() => setWorshipStep(5), 480);
      }
    });

    document.getElementById('submitWishBtn').addEventListener('click', () => {
      const wish = document.getElementById('wishInput').value.trim();
      const sky = document.getElementById('wishSky');
      const orb = document.createElement('div');
      orb.className = 'wish-orb absolute bottom-20 left-1/2 px-4 py-2 rounded-full bg-shrinegold-200/20 border border-shrinegold-200/65 text-xs text-white shadow-[0_0_24px_rgba(212,175,55,0.45)] whitespace-nowrap';
      orb.textContent = wish ? `✨ ${wish}` : '✨ 心願成就';
      sky.appendChild(orb);
      setTimeout(() => orb.remove(), 3300);
      playChimeSfx();
      const disp = document.getElementById('blessedWishDisplay');
      if (wish) { disp.textContent = `奉納された願い事：「${wish}」`; disp.classList.remove('hidden'); }
      else { disp.classList.add('hidden'); }
      showToast('願い事を深海の銀河へ奉納しました', '🙏');
      setTimeout(() => setWorshipStep(6), 550);
    });

    document.getElementById('finalBowBtn').addEventListener('click', () => {
      playBellSfx();
      showToast('最後の一礼を納めました', '🙇');
      setTimeout(() => setWorshipStep(7), 450);
    });

    document.getElementById('resetWorshipBtn').addEventListener('click', () => {
      bowCount = 0; clapCount = 0;
      document.getElementById('wishInput').value = '';
      document.getElementById('twoBowText').innerHTML = '深く頭を下げて、<span class="text-shrinegold-200 font-bold">一礼目</span>を行いましょう（0 / 2）';
      document.getElementById('twoClapText').innerHTML = '両手を合わせて、<span class="text-shrinegold-200 font-bold">一拍手目</span>を打ちましょう（0 / 2）';
      setWorshipStep(1);
    });

    // =========================================
    // 5. Digital Omikuji
    // =========================================
    const omikujiData = [
      {
        rank: '大吉',
        catch: '蒼銀龍が銀河へ昇り、幸運の大波が到来します。',
        overall: 'あらゆる流れがあなたに味方する最高の大吉日。思い切って一歩踏み出せば大きな実りを手にできます。',
        love: '温かな想いがまっすぐ届く最高の吉日。笑顔のひと言が距離をぐっと縮めます。',
        money: '努力が豊かに実る上昇運。感謝を込めて巡らせるとさらに福が訪れます。',
        bond: '人生を彩る素敵なご縁が結ばれる予感。新しい出会いも大切に。',
        ward: '蒼銀龍の加護が強く働きます。迷わず前を向いて歩んで大丈夫。',
        stream: '笑顔もコメントも溢れる神回の予感！配信も推し活も最高に輝きます。',
        item: 'クリスタルガラスの小物',
        message: 'おめでとうございます！今のあなたはまさに幸運の大波の中。思い切って楽しんでくださいね✨'
      },
      {
        rank: '中吉',
        catch: '穏やかな波が、心地よい幸せと良縁を運んできます。',
        overall: '安定した良い流れに恵まれる一日。焦らず丁寧に向き合うことで確かな幸福が広がります。',
        love: '自然体の魅力が光るタイミング。気軽な会話から絆が育ちます。',
        money: '堅実な判断が吉。本当に心がときめくものに使うと満足度◎。',
        bond: '優しい人との縁が深まる日。感謝を言葉にするとさらに良好に。',
        ward: '落ち着いた心がいちばんの御守り。焦らないことが鍵です。',
        stream: 'アットホームで癒やしに満ちた時間が流れそう。のんびり交流を。',
        item: '香りの良いハンドクリーム',
        message: 'とてもバランスの良い中吉です！笑顔で過ごすことが一番の開運アクションですよ😊'
      },
      {
        rank: '小吉',
        catch: '足元に小さな真珠のような幸運がたくさん輝いています。',
        overall: 'ささやかな喜びが積み重なる優しい運勢。身近な幸せに目を向けると心が温まります。',
        love: '待つよりも、自分から「おはよう」「ありがとう」と声をかけると吉。',
        money: '身の回りの整理整頓が金運アップの鍵。空間を整えて良い流れを。',
        bond: '懐かしいご縁がふたたび温まる兆し。気軽な挨拶がきっかけに。',
        ward: '違和感を覚えたら無理をせず一歩引くことで平穏を保てます。',
        stream: 'じっくりお話しする枠と相性抜群。心に残る優しい時間になりそう。',
        item: 'お気に入りのマグカップ',
        message: '優しい光に包まれた小吉です。今日は自分をたくさん労わってあげてくださいね🌊'
      },
      {
        rank: '吉',
        catch: '静かな深海のように、心が整い良き流れが芽生えます。',
        overall: '心穏やかに過ごせる調和の運気。自分のペースを守ることで良い機会が自然と巡ってきます。',
        love: '相手の話を丁寧に聴く姿勢が信頼を育てます。誠実さが武器に。',
        money: 'コツコツと続けてきたことがじわじわと実り始める堅実運。',
        bond: '周囲のサポートに恵まれます。素直に甘えることもご縁を深める鍵。',
        ward: '規則正しい生活リズムが運気の土台を守ってくれます。',
        stream: '新しい話題や企画に挑むと、素敵な発見がありそうです。',
        item: 'お気に入りのペンとノート',
        message: '心がすっと整う素敵な「吉」です。今の歩みは間違いありませんので安心して進みましょう🌸'
      },
      {
        rank: '末吉',
        catch: 'ここから運気は右肩上がり！希望たっぷりのサインです。',
        overall: '今は準備を整える大切な時期。笑顔で過ごすうちに運気が少しずつ上昇気流へと乗っていきます。',
        love: '自分磨きが良縁を引き寄せます。好きな音楽や装いで気分を上げて。',
        money: '衝動買いはひと呼吸おいてから。本当に必要なものを見極める好機。',
        bond: '焦らずじっくり育てるご縁が長続きします。マイペースを大切に。',
        ward: '明るい言葉を選ぶことが最高の魔除け。笑顔で邪気を祓いましょう。',
        stream: 'まずは自分が一番楽しむことが大切。その笑顔が画面越しに届きます。',
        item: '甘いスイーツや飴',
        message: '末吉は「これからどんどん良くなる！」という嬉しい合図。一緒に幸運の大波を迎えにいきましょう💎'
      },
      {
        rank: '凶',
        catch: '深海で静かに力を蓄えるとき。ここからは昇るだけです。',
        overall: '無理をせず自分を労わることで厄が落ちるリセットの日。静かに過ごせば明日への光が見えてきます。',
        love: '急な決断は避け、穏やかな距離感を大切に。優しさが運を好転させます。',
        money: '守りの姿勢が吉。大きな出費は日を改めて慎重に検討しましょう。',
        bond: '言葉のすれ違いに注意。一呼吸おいて丁寧に伝えると安心です。',
        ward: '蒼銀龍があなたの周りを守っています。無理をせず静かな時間を。',
        stream: 'のんびり雑談や癒やし枠がおすすめ。力を抜いて過ごしましょう。',
        item: 'あたたかいお茶・白いハンカチ',
        message: '凶を引いても大丈夫！深海の神域が穢れを祓い、ここから運気が大きく上向く合図ですわ。今日はゆっくり休んでくださいね🛡️'
      }
    ];

    let currentOmikuji = null;

    function drawOmikuji() {
      const start = document.getElementById('omikujiStartArea');
      const result = document.getElementById('omikujiResultArea');
      const cyl = document.getElementById('omikujiCylinder');
      start.classList.remove('hidden');
      result.classList.add('hidden');
      cyl.classList.remove('animate-shake');
      void cyl.offsetWidth;
      cyl.classList.add('animate-shake');
      playBellSfx();

      setTimeout(() => {
        const d = omikujiData[Math.floor(Math.random() * omikujiData.length)];
        currentOmikuji = d;
        document.getElementById('omikujiRank').textContent = d.rank;
        document.getElementById('omikujiCatch').textContent = d.catch;
        document.getElementById('omikujiOverall').textContent = d.overall;
        document.getElementById('omikujiLove').textContent = d.love;
        document.getElementById('omikujiMoney').textContent = d.money;
        document.getElementById('omikujiBond').textContent = d.bond;
        document.getElementById('omikujiWard').textContent = d.ward;
        document.getElementById('omikujiStream').textContent = d.stream;
        document.getElementById('omikujiItem').textContent = d.item;
        document.getElementById('omikujiMessage').textContent = d.message;
        playChimeSfx();
        start.classList.add('hidden');
        result.classList.remove('hidden');
      }, 950);
    }

    document.getElementById('drawOmikujiBtn').addEventListener('click', drawOmikuji);
    document.getElementById('redrawOmikujiBtn').addEventListener('click', drawOmikuji);
    document.getElementById('copyOmikujiBtn').addEventListener('click', () => {
      if (!currentOmikuji) return;
      const d = currentOmikuji;
      const txt = [
        `⛩️ 深海 ミコチ神社⛩️ 御神籤結果`,
        `【運勢】${d.rank}`,
        `${d.catch}`,
        `✨ 総合運：${d.overall}`,
        `💕 恋愛運：${d.love}`,
        `💰 金運：${d.money}`,
        `🌸 縁結び：${d.bond}`,
        `🛡️ 魔除け：${d.ward}`,
        `📡 配信運：${d.stream}`,
        `🎁 ラッキーアイテム：${d.item}`,
        `🐉 神主からの御言葉：${d.message}`
      ].join('\n');
      copyText(txt, 'おみくじ結果をコピーしました！');
    });

    // =========================================
    // 6. One-Click Copy Kirakome List
    // =========================================
    const kirakomeLines = [
      '⛩️🌊 深海の織姫・宝月御瑚都 🌊⛩️',
      '🐉✨ 七福招来！龍神招福！ ✨🐉',
      '🚢💎 宝船出航！万福満載！ 💎🚢',
      '🌸💕 良縁成就！心願成就！ 💕🌸',
      '💰🎊 金運財運！大吉招来！ 🎊💰',
      '🌈✨ あなたに幸運の大波到来！ ✨🌈'
    ];

    function initKirakome() {
      const list = document.getElementById('kirakomeList');
      kirakomeLines.forEach(line => {
        const row = document.createElement('div');
        row.className = 'flex items-center justify-between gap-3 bg-abyss-950/60 border border-shrinegold-200/20 rounded-2xl px-4 py-3 hover:border-shrinegold-200/45 transition';
        const span = document.createElement('span');
        span.className = 'text-sm sm:text-base text-white font-medium break-all';
        span.textContent = line;
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'shrink-0 px-3.5 py-1.5 rounded-full bg-shrinegold-300/15 hover:bg-shrinegold-200 text-shrinegold-100 hover:text-abyss-950 border border-shrinegold-200/45 text-xs font-bold transition';
        btn.textContent = 'コピー';
        btn.addEventListener('click', () => copyText(line, 'コピーしました！'));
        row.appendChild(span);
        row.appendChild(btn);
        list.appendChild(row);
      });
    }

    document.getElementById('copyAllKirakomeBtn').addEventListener('click', () => {
      copyText(kirakomeLines.join('\n'), 'コピーしました！');
    });

    window.addEventListener('DOMContentLoaded', () => {
      initKirakome();
      setWorshipStep(1);
    });
  </script>
</body>
</html>
```
