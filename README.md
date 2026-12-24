
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>AI Tools Hub</title>

  <!-- Telegram WebApp SDK -->
  <script src="https://telegram.org/js/telegram-web-app.js"></script>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
            mono: ['JetBrains Mono', 'ui-monospace', 'SFMono-Regular', 'monospace'],
          },
          colors: {
            cyber: {
              bg: '#070B14',
              surface: '#0D1322',
              card: '#111827',
              cyan: '#00E5FF',
              violet: '#A855F7',
              tg: '#2AABEE',
            },
          },
        },
      },
    };
  </script>

  <style>
    /* Hide scrollbars cleanly while keeping smooth scrolling */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Ambient animated cyber-neural background */
    @keyframes ambientPulse {
      0%, 100% {
        opacity: 0.72;
        transform: scale(1) translateY(0);
      }
      50% {
        opacity: 1;
        transform: scale(1.06) translateY(6px);
      }
    }

    .ambient-glow {
      animation: ambientPulse 9s ease-in-out infinite;
    }

    html, body {
      background-color: #070B14;
      color: #F1F5F9;
      min-height: 100vh;
      max-width: 100%;
      overflow-x: hidden;
      -webkit-tap-highlight-color: transparent;
    }

    /* Horizontal swipe carousel track with momentum & snap */
    .swipe-track {
      display: flex;
      gap: 0.875rem;
      overflow-x: auto;
      scroll-snap-type: x mandatory;
      scroll-behavior: smooth;
      -webkit-overflow-scrolling: touch;
      padding-bottom: 0.5rem;
    }

    .swipe-slide {
      flex: 0 0 86%;
      max-width: 86%;
      scroll-snap-align: start;
      scroll-snap-stop: always;
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.25s ease;
    }

    @media (min-width: 640px) {
      .swipe-slide {
        flex: 0 0 64%;
        max-width: 64%;
      }
    }

    @media (min-width: 768px) {
      .swipe-slide {
        flex: 0 0 54%;
        max-width: 54%;
      }
    }

    /* Cyber glass card with subtle gradient border */
    .cyber-card {
      position: relative;
      background: linear-gradient(160deg, rgba(17, 24, 39, 0.94) 0%, rgba(11, 16, 29, 0.98) 100%);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(148, 163, 184, 0.16);
      transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.22s ease, box-shadow 0.22s ease;
    }

    .cyber-card:hover {
      border-color: rgba(0, 229, 255, 0.45);
      box-shadow: 0 12px 30px -10px rgba(0, 229, 255, 0.18), 0 6px 18px -6px rgba(168, 85, 247, 0.24);
    }

    .cyber-card:active {
      transform: scale(0.985);
    }

    /* Featured spotlight gradient border */
    .spotlight-box {
      background:
        linear-gradient(145deg, rgba(13, 19, 34, 0.97), rgba(9, 13, 24, 0.99)) padding-box,
        linear-gradient(125deg, rgba(0, 229, 255, 0.7), rgba(168, 85, 247, 0.72), rgba(0, 229, 255, 0.28)) border-box;
      border: 1px solid transparent;
      box-shadow: 0 14px 34px -12px rgba(0, 229, 255, 0.22);
    }

    /* Primary cyber gradient button */
    .btn-cyber-primary {
      background: linear-gradient(135deg, #00E5FF 0%, #3B82F6 48%, #A855F7 100%);
      box-shadow: 0 6px 22px -6px rgba(168, 85, 247, 0.58);
      transition: filter 0.18s ease, transform 0.16s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .btn-cyber-primary:hover {
      filter: brightness(1.08);
    }

    .btn-cyber-primary:active {
      transform: scale(0.96);
    }

    /* Copy pulse feedback */
    @keyframes copyPulse {
      0% { transform: scale(1); }
      45% { transform: scale(0.94); box-shadow: 0 0 0 6px rgba(0, 229, 255, 0.22); }
      100% { transform: scale(1); }
    }

    .copy-pulse {
      animation: copyPulse 0.34s cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* Modal entrance animation */
    @keyframes modalSlideUp {
      from {
        transform: translateY(24px);
        opacity: 0;
      }
      to {
        transform: translateY(0);
        opacity: 1;
      }
    }

    .modal-animate {
      animation: modalSlideUp 0.24s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* Toast animation */
    @keyframes toastPop {
      from {
        transform: translate(-50%, 14px) scale(0.94);
        opacity: 0;
      }
      to {
        transform: translate(-50%, 0) scale(1);
        opacity: 1;
      }
    }

    .toast-animate {
      animation: toastPop 0.22s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }
  </style>
</head>
<body class="font-sans antialiased selection:bg-cyan-400/25 selection:text-white">

  <!-- Ambient Top Cyber-Neural Glow -->
  <div class="pointer-events-none fixed inset-x-0 top-0 h-80 overflow-hidden z-0">
    <div class="ambient-glow absolute -top-24 left-1/4 w-72 h-72 rounded-full bg-[#00E5FF]/15 blur-[95px]"></div>
    <div class="ambient-glow absolute -top-20 right-1/5 w-72 h-72 rounded-full bg-[#A855F7]/20 blur-[95px]" style="animation-delay: -4s;"></div>
  </div>

  <!-- Main App Wrapper -->
  <div class="relative z-10 w-full max-w-2xl mx-auto px-4 pt-4 pb-28 overflow-x-hidden">

    <!-- Header -->
    <header class="mb-4 flex items-center justify-between gap-2.5">
      <div class="flex items-center gap-3 min-w-0 flex-1">
        <!-- Custom Geometric Neural Node Emblem -->
        <div class="relative w-12 h-12 rounded-2xl bg-[#0D1322] border border-[#00E5FF]/45 flex items-center justify-center shadow-[0_0_24px_-4px_rgba(0,229,255,0.45)] shrink-0">
          <svg class="w-7 h-7" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <linearGradient id="neuralGrad" x1="8" y1="8" x2="56" y2="56" gradientUnits="userSpaceOnUse">
                <stop offset="0%" stop-color="#00E5FF" />
                <stop offset="52%" stop-color="#3B82F6" />
                <stop offset="100%" stop-color="#A855F7" />
              </linearGradient>
            </defs>
            <polygon points="32,6 54,19 54,45 32,58 10,45 10,19" stroke="url(#neuralGrad)" stroke-width="2.2" fill="none" />
            <line x1="32" y1="6" x2="32" y2="58" stroke="url(#neuralGrad)" stroke-width="1.4" opacity="0.7" />
            <line x1="10" y1="19" x2="54" y2="45" stroke="url(#neuralGrad)" stroke-width="1.4" opacity="0.7" />
            <line x1="54" y1="19" x2="10" y2="45" stroke="url(#neuralGrad)" stroke-width="1.4" opacity="0.7" />
            <polygon points="32,17 44,25 44,39 32,47 20,39 20,25" stroke="url(#neuralGrad)" stroke-width="1.5" fill="none" opacity="0.85" />
            <circle cx="32" cy="6" r="3.2" fill="#00E5FF" />
            <circle cx="54" cy="19" r="3" fill="#38BDF8" />
            <circle cx="54" cy="45" r="3.2" fill="#A855F7" />
            <circle cx="32" cy="58" r="3.2" fill="#9333EA" />
            <circle cx="10" cy="45" r="3" fill="#00E5FF" />
            <circle cx="10" cy="19" r="3.2" fill="#00E5FF" />
            <circle cx="32" cy="32" r="4" fill="url(#neuralGrad)" />
          </svg>
        </div>

        <div class="min-w-0 flex-1">
          <div class="flex items-center gap-2 flex-wrap">
            <h1 class="text-[17px] sm:text-xl font-extrabold tracking-tight text-white leading-tight whitespace-nowrap shrink-0">
              AI Tools Hub
            </h1>
            <span id="toolsCountBadge" class="text-[10px] font-semibold px-2 py-0.5 rounded-full bg-[#00E5FF]/10 border border-[#00E5FF]/35 text-[#00E5FF] whitespace-nowrap shrink-0">
              12 tools
            </span>
          </div>
          <p class="text-[11px] sm:text-xs text-slate-400 leading-snug mt-0.5">
            Swipe models, compare strengths &amp; copy prompts
          </p>
        </div>
      </div>

      <!-- Quick Join Channel Pill -->
      <a
        id="headerChannelBtn"
        href="https://t.me/AI_Tools_Stack"
        target="_blank"
        rel="noopener noreferrer"
        class="shrink-0 inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-[#0D1322]/95 hover:bg-slate-800 border border-[#00E5FF]/35 text-xs font-semibold text-white shadow-sm transition-colors whitespace-nowrap"
      >
        <svg class="w-3.5 h-3.5 text-[#2AABEE] shrink-0" fill="currentColor" viewBox="0 0 24 24">
          <path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z" />
        </svg>
        <span>Channel</span>
      </a>
    </header>

    <!-- Featured "Trending from Latest Short" Spotlight Card -->
    <section id="spotlightSection" class="mb-4">
      <!-- Rendered dynamically from featured tool -->
    </section>

    <!-- Sticky Search, View Mode & Filter Bar -->
    <div class="sticky top-0 z-30 -mx-4 px-4 pt-2 pb-2.5 bg-[#070B14]/92 backdrop-blur-xl border-b border-slate-800/70 mb-4">
      <!-- Single-Row Search Input + Free Only Toggle Switch -->
      <div class="flex items-center gap-2 mb-2 min-w-0">
        <div class="relative flex-1 min-w-0">
          <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none text-slate-400">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
          </div>
          <input
            id="searchInput"
            type="text"
            placeholder="Search AI tool, model, strength..."
            class="w-full min-w-0 pl-9 pr-8 py-2.5 rounded-xl bg-[#0D1322] border border-slate-700/80 text-xs sm:text-sm text-white placeholder-slate-400 focus:outline-none focus:border-[#00E5FF] focus:ring-2 focus:ring-[#00E5FF]/20 transition-all"
          />
          <button
            id="clearSearchBtn"
            type="button"
            aria-label="Clear search"
            class="hidden absolute inset-y-0 right-0 pr-2.5 flex items-center text-slate-400 hover:text-white transition-colors"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>

        <!-- Free Only Sliding Toggle Switch -->
        <button
          id="freeOnlyToggle"
          type="button"
          role="switch"
          aria-checked="false"
          class="shrink-0 inline-flex items-center gap-2 px-3 py-2.5 rounded-xl text-xs font-semibold border transition-all bg-[#0D1322] text-slate-200 border-slate-700/80 hover:border-[#00E5FF]/40 whitespace-nowrap"
        >
          <span>Free Only</span>
          <span id="freeOnlyTrack" class="relative inline-flex h-4 w-7 items-center rounded-full bg-slate-700 transition-colors shrink-0">
            <span id="freeOnlyThumb" class="inline-block h-3 w-3 transform rounded-full bg-white transition-transform translate-x-0.5"></span>
          </span>
        </button>
      </div>

      <!-- View Mode Switcher (Swipe Deck vs Grid) + Quick Swipe Tip -->
      <div class="flex items-center justify-between gap-2 mb-2 min-w-0">
        <div class="inline-flex items-center p-0.5 rounded-xl bg-[#0D1322] border border-slate-800">
          <button
            id="viewDeckBtn"
            type="button"
            class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-[11px] font-bold transition-all bg-gradient-to-r from-[#00E5FF]/25 to-[#A855F7]/25 text-white border border-[#00E5FF]/45"
          >
            <span>↔</span>
            <span>Swipe Deck</span>
          </button>
          <button
            id="viewGridBtn"
            type="button"
            class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-[11px] font-semibold transition-all text-slate-400 hover:text-slate-200 border border-transparent"
          >
            <span>⊞</span>
            <span>All Grid</span>
          </button>
        </div>

        <span id="swipeHintLabel" class="text-[11px] text-slate-400 truncate">
          Swipe left/right → compare variants
        </span>
      </div>

      <!-- Horizontally Scrollable Category Pills with Live Counts -->
      <div id="categoryFilters" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-0.5">
        <!-- Category pills rendered by JS -->
      </div>
    </div>

    <!-- Tools Container (Horizontal Swipe Decks by default, or Grid mode) -->
    <main id="toolsContainer" class="space-y-5 min-w-0">
      <!-- Rendered immediately by JS -->
    </main>

    <!-- Empty State -->
    <div id="emptyState" class="hidden text-center py-14 px-4 rounded-3xl bg-[#0D1322]/75 border border-slate-800/80 mt-2">
      <div class="w-14 h-14 mx-auto mb-3 rounded-2xl bg-slate-800/90 border border-slate-700/70 flex items-center justify-center text-2xl">
        🛸
      </div>
      <h3 class="text-base font-bold text-white mb-1">No tools match your filter</h3>
      <p class="text-xs sm:text-sm text-slate-400 mb-4 max-w-xs mx-auto">
        Try clearing your search query or switching back to all categories.
      </p>
      <button
        id="resetFiltersBtn"
        type="button"
        class="px-5 py-2.5 rounded-xl btn-cyber-primary text-white text-xs font-semibold"
      >
        Reset All Filters
      </button>
    </div>
  </div>

  <!-- Fixed Bottom Telegram Channel Bar -->
  <div class="fixed inset-x-0 bottom-0 z-40 bg-[#0A0F1C]/95 backdrop-blur-xl border-t border-slate-800/90 px-3.5 py-2.5">
    <div class="max-w-2xl mx-auto flex items-center justify-between gap-2.5 min-w-0">
      <div class="flex items-center gap-2.5 min-w-0">
        <div class="w-9 h-9 rounded-full bg-[#2AABEE]/15 border border-[#2AABEE]/35 flex items-center justify-center shrink-0">
          <svg class="w-5 h-5 text-[#2AABEE]" fill="currentColor" viewBox="0 0 24 24">
            <path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z" />
          </svg>
        </div>
        <div class="min-w-0">
          <p class="text-xs font-bold text-white leading-tight truncate">Join Telegram Channel</p>
          <p class="text-[10px] text-slate-400 truncate">https://t.me/AI_Tools_Stack</p>
        </div>
      </div>

      <a
        id="footerChannelBtn"
        href="https://t.me/AI_Tools_Stack"
        target="_blank"
        rel="noopener noreferrer"
        class="shrink-0 inline-flex items-center gap-1 px-3.5 py-2 rounded-xl btn-cyber-primary text-white text-[11px] sm:text-xs font-bold whitespace-nowrap"
      >
        <span>Join Channel for Daily Prompts</span>
        <span>↗</span>
      </a>
    </div>
  </div>

  <!-- Tool Details, Strengths & Full English Prompt Modal -->
  <div id="promptModal" class="hidden fixed inset-0 z-50 flex items-end sm:items-center justify-center p-0 sm:p-4" role="dialog" aria-modal="true">
    <div id="modalBackdrop" class="fixed inset-0 bg-black/75 backdrop-blur-sm transition-opacity"></div>

    <div class="modal-animate relative z-10 w-full max-w-lg max-h-[88vh] overflow-y-auto rounded-t-3xl sm:rounded-3xl bg-[#0D1322] border border-slate-700/80 p-5 shadow-2xl">
      <!-- Modal Header -->
      <div class="flex items-start justify-between gap-3 mb-3.5">
        <div class="flex items-center gap-3 min-w-0">
          <div id="modalIcon" class="w-12 h-12 rounded-xl bg-slate-800/90 border border-slate-700/80 flex items-center justify-center text-2xl shrink-0">
            ✂️
          </div>
          <div class="min-w-0">
            <h3 id="modalTitle" class="text-lg font-extrabold text-white leading-tight truncate">Tool Name</h3>
            <div class="flex items-center gap-1.5 flex-wrap mt-1">
              <span id="modalPricing" class="text-[11px] font-semibold px-2 py-0.5 rounded-full">Freemium</span>
              <span id="modalViralTag" class="hidden text-[11px] font-semibold px-2 py-0.5 rounded-full bg-[#A855F7]/15 text-purple-300 border border-[#A855F7]/35"></span>
            </div>
          </div>
        </div>

        <div class="flex items-center gap-1.5 shrink-0">
          <button
            id="modalBookmarkBtn"
            type="button"
            aria-label="Bookmark tool"
            class="p-2 rounded-xl bg-slate-800/80 hover:bg-slate-700 border border-slate-700/70 text-slate-400 transition-colors"
          >
            ★
          </button>
          <button
            id="closeModalBtn"
            type="button"
            aria-label="Close modal"
            class="p-2 rounded-xl bg-slate-800/80 hover:bg-slate-700 border border-slate-700/70 text-slate-300 transition-colors"
          >
            ✕
          </button>
        </div>
      </div>

      <!-- Description -->
      <p id="modalDescription" class="text-xs sm:text-sm text-slate-300 leading-relaxed mb-3.5"></p>

      <!-- Qualities / Strengths List -->
      <div class="rounded-2xl bg-[#111827] border border-slate-800 p-3.5 mb-3.5">
        <p class="text-[11px] font-bold uppercase tracking-wider text-[#A855F7] mb-2">Qualities &amp; Strengths (Плюсы модели)</p>
        <ul id="modalQualitiesList" class="space-y-1.5 text-xs text-slate-200"></ul>
      </div>

      <!-- Pro Tip -->
      <div class="rounded-2xl bg-[#00E5FF]/8 border border-[#00E5FF]/25 p-3 mb-4">
        <p class="text-[11px] font-bold uppercase tracking-wider text-[#00E5FF] mb-1">Creator Workflow Tip</p>
        <p id="modalProTip" class="text-xs text-slate-200 leading-relaxed"></p>
      </div>

      <!-- Full English Prompt Box -->
      <div class="mb-4">
        <div class="flex items-center justify-between gap-2 mb-1.5">
          <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Ready-to-Use Prompt</span>
          <button
            id="quickCopyBtn"
            type="button"
            class="text-xs font-semibold text-[#00E5FF] hover:underline"
          >
            Quick Copy
          </button>
        </div>
        <pre id="modalPrompt" class="font-mono text-xs text-slate-100 bg-[#070B14] border border-slate-800 rounded-2xl p-3.5 whitespace-pre-wrap break-words leading-relaxed select-all"></pre>
      </div>

      <!-- Modal Action Row -->
      <div class="grid grid-cols-2 gap-2.5">
        <button
          id="modalCopyBtn"
          type="button"
          class="flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600/80 text-white text-xs sm:text-sm font-semibold transition-colors"
        >
          <span>Copy Prompt</span>
        </button>
        <a
          id="modalOpenLink"
          href="#"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl btn-cyber-primary text-white text-xs sm:text-sm font-bold"
        >
          <span>Open Tool</span>
          <span>↗</span>
        </a>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div
    id="toast"
    class="hidden fixed bottom-20 left-1/2 -translate-x-1/2 z-[60] px-4 py-2.5 rounded-full bg-gradient-to-r from-[#00E5FF] to-emerald-400 text-slate-950 font-bold text-xs sm:text-sm shadow-xl shadow-cyan-500/25 flex items-center gap-2 whitespace-nowrap"
  >
    <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.6" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
    </svg>
    <span id="toastMessage">Prompt copied to clipboard!</span>
  </div>

  <script>
    /* =========================================================================
     * 1. CONFIGURATION & RICH AI TOOLS CATALOG (12 TOOLS & VARIANTS)
     * ========================================================================= */
    const TELEGRAM_CHANNEL_URL = 'https://t.me/AI_Tools_Stack';

    const CATEGORIES = [
      { id: 'All', label: 'All', icon: '' },
      { id: 'Trending', label: 'Trending', icon: '🔥' },
      { id: 'Images', label: 'Images & Design', icon: '🎨' },
      { id: 'Writing', label: 'GPT & Assistants', icon: '🧠' },
      { id: 'Code', label: 'Code & Agents', icon: '💻' },
      { id: 'Video', label: 'Video', icon: '🎬' },
      { id: 'Audio', label: 'Audio', icon: '🎙️' },
      { id: 'Automation', label: 'Automation', icon: '⚡' },
      { id: 'Saved', label: 'Saved', icon: '★' },
    ];

    const DECK_ORDER = ['Images', 'Writing', 'Code', 'Video', 'Audio', 'Automation'];

    const TOOLS_DATA = [
      {
        id: 'opusclip',
        name: 'OpusClip',
        icon: '✂️',
        pricing: 'Freemium',
        isFree: true,
        trending: true,
        featured: true,
        viralTag: 'Viral Shorts #1',
        categories: ['Video', 'Trending'],
        tags: ['shorts', 'repurpose', 'captions', 'viral score'],
        description: 'Turn 1 long YouTube video or podcast into 10 viral Shorts with auto-captions & AI viral score.',
        qualities: [
          'Instant Viral Score ranking for retention hooks',
          'Smart speaker reframing for 9:16 vertical screens',
          'High-contrast animated captions in 1 click',
        ],
        proTip: 'Filter clips with a Viral Score above 85, set caption layout to 1–3 words per line, and trim the first 1.5s of silence.',
        prompt: `Act as a viral YouTube Shorts editor. Analyze the video transcript below and extract the 5 highest-retention 30-second segments.

For each clip provide:
1. Hook Line (first 3 seconds that stop the scroll)
2. On-Screen Title (max 5 words, high curiosity)
3. Cut Trigger (exact sentence where the clip should end so viewers replay)`,
        affiliateUrl: 'https://www.opus.pro/?ref=YOUR_AFFILIATE_ID',
      },
      {
        id: 'midjourney',
        name: 'Midjourney',
        icon: '🎨',
        pricing: 'Paid',
        isFree: false,
        trending: true,
        featured: false,
        viralTag: 'Artistic King',
        categories: ['Images', 'Trending'],
        tags: ['midjourney', 'design', 'thumbnails', 'aesthetic', 'style'],
        description: 'Signature aesthetic lighting, rich textures, and expressive art direction for thumbnails & concept art.',
        qualities: [
          'Unmatched mood, color harmony & artistic polish',
          'Style reference (--sref) & character consistency',
          'Great for dramatic concepts & eye-catching covers',
        ],
        proTip: 'Use --ar 9:16 for vertical Shorts b-roll or --ar 16:9 for YouTube thumbnails, and pair --stylize 250 with crisp lighting cues.',
        prompt: `Ultra-clean dark futuristic desk setup, glowing cyan and violet holographic AI dashboard floating in mid-air, dramatic rim lighting, shallow depth of field, shot on 35mm f/1.4 lens, hyper-detailed commercial photography, no text --ar 9:16 --v 6.1`,
        affiliateUrl: 'https://www.midjourney.com/?ref=YOUR_AFFILIATE_ID',
      },
      {
        id: 'nano-banana-3',
        name: 'Nano Banana 3',
        icon: '🍌',
        pricing: 'Freemium',
        isFree: true,
        trending: true,
        featured: false,
        viralTag: 'Fast & Sharp',
        categories: ['Images', 'Trending'],
        tags: ['nano banana 3', 'image edit', 'fast gen', 'design', 'mockup'],
        description: 'Rapid visual generation & precision edits—great alternative to Midjourney when speed and clean edits matter.',
        qualities: [
          'Near-instant generation speed for rapid A/B testing',
          'Clean UI mockups, product shots & targeted edits',
          'Easy iterative tweaks without losing composition',
        ],
        proTip: 'Generate 4 fast variations with Nano Banana 3 first to test layout and contrast, then lock in the winning composition.',
        prompt: `Create a sleek mobile app UI mockup floating on a deep midnight #070B14 background with subtle cyan (#00E5FF) and violet (#A855F7) edge glow, crisp typography hierarchy, clean card shadows, studio product render, ultra-sharp detail.`,
        affiliateUrl: 'https://nanobanana.ai/?ref=YOUR_AFFILIATE_ID',
      },
      {
        id: 'flux-studio',
        name: 'Flux Studio',
        icon: '✨',
        pricing: 'Freemium',
        isFree: true,
        trending: false,
        featured: false,
        viralTag: 'Photorealism',
        categories: ['Images'],
        tags: ['flux', 'photorealistic', 'text rendering', 'realism'],
        description: 'High-realism image model with natural skin/fabric textures and accurate short text inside visuals.',
        qualities: [
          'Natural photorealism without plastic sheen',
          'Reliable short text & signage rendering inside scenes',
          'Strong prompt adherence for complex multi-object scenes',
        ],
        proTip: 'Describe real-world camera focal lengths, natural shadows, and exact short labels rather than buzzword stacks.',
        prompt: `Editorial studio photograph of a minimalist hardware AI badge resting on dark slate stone, subtle cyan rim light, crisp macro texture, natural depth of field, realistic shadows, 50mm lens, clean composition.`,
        affiliateUrl: 'https://blackforestlabs.ai/?ref=YOUR_AFFILIATE_ID',
      },
      {
        id: 'gpt-astra',
        name: 'GPT Astra',
        icon: '🌌',
        pricing: 'Freemium',
        isFree: true,
        trending: true,
        featured: false,
        viralTag: 'Multimodal Live',
        categories: ['Writing', 'Trending'],
        tags: ['gpt astra', 'astra', 'multimodal', 'vision', 'voice', 'reasoning'],
        description: 'Next-gen multimodal assistant combining real-time visual understanding, fast voice flow, and structured reasoning.',
        qualities: [
          'Seamlessly combines screen/camera vision with instant answers',
          'Natural conversational flow for brainstorming & walkthroughs',
          'Strong multi-step synthesis across text, steps & ideas',
        ],
        proTip: 'Show GPT Astra what is on your screen or desk and ask for step-by-step micro-fixes instead of a generic essay.',
        prompt: `Act as GPT Astra, a sharp multimodal creative director. Review my workflow below, spot friction points, and give me a tight 5-step execution plan with exact wording I can use right now:

[PASTE WORKFLOW OR SCREEN NOTES]`,
        affiliateUrl: 'https://chat.openai.com/?ref=YOUR_AFFILIATE_ID',
      },
      {
        id: 'claude-chatgpt',
        name: 'Claude / ChatGPT',
        icon: '✍️',
        pricing: 'Free',
        isFree: true,
        trending: false,
        featured: false,
        viralTag: 'Scripts & Copy',
        categories: ['Writing'],
        tags: ['claude', 'chatgpt', 'hooks', 'scriptwriter', 'copywriting'],
        description: 'Write scroll-stopping 3-second hooks, tight 40-second Shorts scripts, and crisp copy variations.',
        qualities: [
          'High-retention hook generation & pacing control',
          'Great tone adaptation from punchy Shorts to deep guides',
          'Fast rewrites, formatting & prompt refinement',
        ],
        proTip: 'Generate 10 hooks first, pick the sharpest curiosity gap, and enforce a strict word budget for 35–45 second delivery.',
        prompt: `You are an elite YouTube Shorts strategist in the AI & tech niche.
Write 5 scroll-stopping 3-second hooks for a 40-second Short about [INSERT AI TOOL & RESULT].

Strict Rules:
- Under 12 words per hook
- Open with a bold contrast, time saved, or hidden mistake
- Zero fluff or "In this video..." intros.`,
        affiliateUrl: 'https://claude.ai/?ref=YOUR_AFFILIATE_ID',
      },
      {
        id: 'perplexity',
        name: 'Perplexity AI',
        icon: '🔎',
        pricing: 'Free',
        isFree: true,
        trending: false,
        featured: false,
        viralTag: '10x Research',
        categories: ['Writing', 'Automation'],
        tags: ['research', 'citations', 'fact-check', 'search', 'trends'],
        description: 'Deep web research with real-time cited sources—find trends and verify facts fast.',
        qualities: [
          'Verifiable source links to avoid hallucinated claims',
          'Fast trend & comparison synthesis across recent updates',
          'Great for fact-checking scripts before publishing',
        ],
        proTip: 'Ask Perplexity for primary sources and side-by-side comparisons before scripting a tool breakdown.',
        prompt: `Research the top 5 workflows people are using [INSERT AI TOOL] for right now.
Give me:
1. One-sentence summary of each workflow
2. Real time or cost advantage
3. Direct source links so I can verify every claim.`,
        affiliateUrl: 'https://www.perplexity.ai/?ref=YOUR_AFFILIATE_ID',
      },
      {
        id: 'cursor-claude-code',
        name: 'Cursor / Claude Code',
        icon: '💻',
        pricing: 'Freemium',
        isFree: true,
        trending: true,
        featured: false,
        viralTag: 'Vibe Coding',
        categories: ['Code', 'Trending'],
        tags: ['cursor', 'claude code', 'code', 'coding', 'debugging', 'frontend'],
        description: 'AI code editor & terminal agent for building Mini Apps, fixing bugs fast, and refactoring clean single-file code.',
        qualities: [
          'Context-aware multi-line edits & instant bug diagnosis',
          'Rapid UI prototyping and responsive layout fixes',
          'Explains root causes clearly instead of guessing blindly',
        ],
        proTip: 'Describe the exact visual or functional bug, paste the relevant block, and ask for minimal, self-contained changes.',
        prompt: `Act as a senior frontend engineer. Diagnose why this UI element overflows or clips on mobile screens (360px–430px width) and provide a clean, self-contained fix without breaking desktop layout:

[PASTE CODE OR LAYOUT ISSUE]`,
        affiliateUrl: 'https://www.cursor.com/?ref=YOUR_AFFILIATE_ID',
      },
      {
        id: 'make-automation',
        name: 'Make.com',
        icon: '⚡',
        pricing: 'Freemium',
        isFree: true,
        trending: false,
        featured: false,
        viralTag: 'No-Code Auto',
        categories: ['Automation', 'Code'],
        tags: ['make', 'workflows', 'no-code', 'telegram bot', 'webhooks'],
        description: 'Visual automation builder connecting AI APIs, sheets, webhooks, and Telegram without heavy backend code.',
        qualities: [
          'Visual drag-and-drop scenarios & clear execution logs',
          'Easy Telegram Bot & webhook integrations',
          'Automates repetitive publishing & lead capture flows',
        ],
        proTip: 'Test each module with sample data first and add error/fallback paths before turning on scheduled runs.',
        prompt: `Build a 4-step Make.com automation blueprint:
1. Trigger: Watch new rows in Google Sheets (Tool Name, URL, Short Note)
2. AI Module: Format a punchy 2-line Telegram post + 3 bullet strengths
3. Router: Keep formatting clean with CTA link
4. Telegram Bot Module: Publish to channel & mark row "Published".`,
        affiliateUrl: 'https://www.make.com/en/register?pc=YOUR_AFFILIATE_ID',
      },
      {
        id: 'capcut-ai',
        name: 'CapCut AI Studio',
        icon: '🎬',
        pricing: 'Free',
        isFree: true,
        trending: false,
        featured: false,
        viralTag: '1-Click Edit',
        categories: ['Video'],
        tags: ['capcut', 'auto-captions', 'background removal', 'reframing'],
        description: 'Auto-captions, instant background removal, and smart auto-reframing for fast vertical editing.',
        qualities: [
          'Fast mobile & desktop timeline editing for Shorts',
          'Built-in auto-captions, cutouts & motion presets',
          'Quick export settings tailored for mobile feeds',
        ],
        proTip: 'Keep captions centered in the safe zone away from bottom/right UI overlays and trim dead air tightly.',
        prompt: `CapCut High-Retention Shorts Checklist:
1. Auto-Cut: Trim silences longer than 0.2s
2. Captions: Max 2–3 words per line, bold font, safe-zone placement
3. Pacing: Subtle 105% zoom punch-in every 3.5 seconds
4. Audio Mix: Voice clear at 0dB, background beat ducked low.`,
        affiliateUrl: 'https://www.capcut.com/?ref=YOUR_AFFILIATE_ID',
      },
      {
        id: 'elevenlabs',
        name: 'ElevenLabs',
        icon: '🎙️',
        pricing: 'Freemium',
        isFree: true,
        trending: false,
        featured: false,
        viralTag: 'Natural Voice',
        categories: ['Audio'],
        tags: ['voiceover', 'voice cloning', 'faceless', 'tts', 'narration'],
        description: 'Expressive AI voiceovers & voice cloning for faceless YouTube Shorts, reels, and narration.',
        qualities: [
          'Natural intonation, pacing & emotional nuance',
          'Clean voice cloning for consistent brand narration',
          'Crisp audio export ready for video timelines',
        ],
        proTip: 'Use short sentences and punctuation cues so the voice cadence sounds energetic and natural.',
        prompt: `[Delivery: Crisp, engaging creator narration — clear pacing]

"Here is how to turn one idea into a repeatable system without wasting hours on manual busywork."

(0.3s pause)

"Pick the right model for the job, copy a proven prompt, and ship faster."`,
        affiliateUrl: 'https://elevenlabs.io/?from=YOUR_AFFILIATE_ID',
      },
      {
        id: 'suno-ai',
        name: 'Suno AI',
        icon: '🎵',
        pricing: 'Freemium',
        isFree: true,
        trending: false,
        featured: false,
        viralTag: 'Custom Beats',
        categories: ['Audio'],
        tags: ['suno', 'music', 'background beat', 'instrumental', 'audio'],
        description: 'Generate custom instrumental beats and background tracks from a text prompt in seconds.',
        qualities: [
          'Instant custom tracks tailored to mood & tempo',
          'Instrumental mode ideal behind voiceovers',
          'Great for unique background loops in Shorts',
        ],
        proTip: 'Enable Instrumental mode when making background beds so vocals do not compete with your voiceover.',
        prompt: `Instrumental only. Clean futuristic tech synth-lofi beat, warm sub bass, crisp minimal percussion, 96 BPM, focused modern creator vibe, smooth loopable background track.`,
        affiliateUrl: 'https://suno.com/?ref=YOUR_AFFILIATE_ID',
      },
    ];

    /* =========================================================================
     * 2. TELEGRAM WEBAPP SDK & SAFE HELPERS
     * ========================================================================= */
    const tg = window.Telegram?.WebApp;
    try {
      if (tg) {
        tg.ready();
        tg.expand();
        tg.setHeaderColor?.('#070B14');
        tg.setBackgroundColor?.('#070B14');
      }
    } catch (err) {
      console.warn('Telegram WebApp SDK init fallback:', err);
    }

    function haptic(type = 'light') {
      try {
        if (!tg?.HapticFeedback) return;
        if (type === 'success') tg.HapticFeedback.notificationOccurred('success');
        else tg.HapticFeedback.impactOccurred(type);
      } catch (_) {}
    }

    function openExternalUrl(url) {
      if (!url) return;
      haptic('light');
      try {
        if (tg?.openLink) {
          tg.openLink(url);
          return;
        }
      } catch (_) {}
      window.open(url, '_blank', 'noopener,noreferrer');
    }

    function openTelegramChannel(e) {
      if (tg?.openTelegramLink && TELEGRAM_CHANNEL_URL.startsWith('https://t.me/')) {
        e.preventDefault();
        haptic('light');
        tg.openTelegramLink(TELEGRAM_CHANNEL_URL);
        return;
      }
      if (tg?.openLink) {
        e.preventDefault();
        openExternalUrl(TELEGRAM_CHANNEL_URL);
      }
    }

    /* =========================================================================
     * 3. STATE & BOOKMARKS
     * ========================================================================= */
    const SAVED_STORAGE_KEY = 'ai_tools_hub_saved_v1';
    let savedIds = new Set();

    try {
      const raw = localStorage.getItem(SAVED_STORAGE_KEY);
      if (raw) savedIds = new Set(JSON.parse(raw));
    } catch (_) {}

    function persistSaved() {
      try {
        localStorage.setItem(SAVED_STORAGE_KEY, JSON.stringify([...savedIds]));
      } catch (_) {}
    }

    function toggleSaveTool(id) {
      haptic('medium');
      if (savedIds.has(id)) {
        savedIds.delete(id);
        showToast('Removed from Saved');
      } else {
        savedIds.add(id);
        showToast('Saved to bookmarks ★');
      }
      persistSaved();
      renderCategories();
      renderToolsView();
      if (activeModalTool && activeModalTool.id === id) {
        updateModalBookmarkButton(id);
      }
    }

    let activeCategory = 'All';
    let freeOnly = false;
    let searchQuery = '';
    let viewMode = 'deck'; // 'deck' (horizontal swipeable decks) | 'grid' (full grid)
    let activeModalTool = null;
    let toastTimeout = null;

    /* =========================================================================
     * 4. SAFE DOM REFERENCES
     * ========================================================================= */
    const el = {
      toolsCountBadge: document.getElementById('toolsCountBadge'),
      headerChannelBtn: document.getElementById('headerChannelBtn'),
      footerChannelBtn: document.getElementById('footerChannelBtn'),
      spotlightSection: document.getElementById('spotlightSection'),
      searchInput: document.getElementById('searchInput'),
      clearSearchBtn: document.getElementById('clearSearchBtn'),
      freeOnlyToggle: document.getElementById('freeOnlyToggle'),
      freeOnlyTrack: document.getElementById('freeOnlyTrack'),
      freeOnlyThumb: document.getElementById('freeOnlyThumb'),
      viewDeckBtn: document.getElementById('viewDeckBtn'),
      viewGridBtn: document.getElementById('viewGridBtn'),
      swipeHintLabel: document.getElementById('swipeHintLabel'),
      categoryFilters: document.getElementById('categoryFilters'),
      toolsContainer: document.getElementById('toolsContainer'),
      emptyState: document.getElementById('emptyState'),
      resetFiltersBtn: document.getElementById('resetFiltersBtn'),
      promptModal: document.getElementById('promptModal'),
      modalBackdrop: document.getElementById('modalBackdrop'),
      closeModalBtn: document.getElementById('closeModalBtn'),
      modalBookmarkBtn: document.getElementById('modalBookmarkBtn'),
      modalIcon: document.getElementById('modalIcon'),
      modalTitle: document.getElementById('modalTitle'),
      modalPricing: document.getElementById('modalPricing'),
      modalViralTag: document.getElementById('modalViralTag'),
      modalDescription: document.getElementById('modalDescription'),
      modalQualitiesList: document.getElementById('modalQualitiesList'),
      modalProTip: document.getElementById('modalProTip'),
      modalPrompt: document.getElementById('modalPrompt'),
      quickCopyBtn: document.getElementById('quickCopyBtn'),
      modalCopyBtn: document.getElementById('modalCopyBtn'),
      modalOpenLink: document.getElementById('modalOpenLink'),
      toast: document.getElementById('toast'),
      toastMessage: document.getElementById('toastMessage'),
    };

    if (el.headerChannelBtn) {
      el.headerChannelBtn.href = TELEGRAM_CHANNEL_URL;
      el.headerChannelBtn.addEventListener('click', openTelegramChannel);
    }
    if (el.footerChannelBtn) {
      el.footerChannelBtn.href = TELEGRAM_CHANNEL_URL;
      el.footerChannelBtn.addEventListener('click', openTelegramChannel);
    }

    /* =========================================================================
     * 5. RENDERING FUNCTIONS
     * ========================================================================= */
    function getPricingBadgeStyle(pricing) {
      if (pricing === 'Free') {
        return 'bg-emerald-500/15 text-emerald-300 border border-emerald-400/35';
      }
      if (pricing === 'Freemium') {
        return 'bg-[#00E5FF]/15 text-[#00E5FF] border border-[#00E5FF]/35';
      }
      return 'bg-[#A855F7]/15 text-purple-300 border border-[#A855F7]/35';
    }

    function getCategoryCount(catId) {
      return TOOLS_DATA.filter((tool) => {
        if (freeOnly && !tool.isFree) return false;
        if (catId === 'All') return true;
        if (catId === 'Trending') return Boolean(tool.trending);
        if (catId === 'Saved') return savedIds.has(tool.id);
        return tool.categories.includes(catId);
      }).length;
    }

    function renderSpotlight() {
      if (!el.spotlightSection) return;
      const featured = TOOLS_DATA.find((t) => t.featured) || TOOLS_DATA[0];
      if (!featured) {
        el.spotlightSection.innerHTML = '';
        return;
      }

      el.spotlightSection.innerHTML = `
        <div class="spotlight-box rounded-2xl p-4">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="inline-flex items-center gap-2 text-[11px] font-extrabold uppercase tracking-wider text-[#00E5FF]">
              <span class="w-2 h-2 rounded-full bg-[#00E5FF] shadow-[0_0_8px_#00E5FF] animate-pulse"></span>
              Trending from Latest Short
            </span>
            <span class="text-[11px] font-semibold px-2.5 py-0.5 rounded-full ${getPricingBadgeStyle(featured.pricing)} shrink-0">
              ${featured.pricing}
            </span>
          </div>

          <div class="flex items-center gap-3.5 mb-3.5">
            <div class="w-12 h-12 rounded-xl bg-slate-800/90 border border-slate-700/80 flex items-center justify-center text-2xl shrink-0">
              ${featured.icon}
            </div>
            <div class="min-w-0 flex-1">
              <h2 class="text-base sm:text-lg font-extrabold text-white leading-tight">${featured.name}</h2>
              <p class="text-xs text-slate-300 leading-relaxed mt-0.5">${featured.description}</p>
            </div>
          </div>

          <div class="grid grid-cols-2 gap-2.5">
            <button
              type="button"
              data-spotlight-copy="${featured.id}"
              class="flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl bg-[#0D1526] hover:bg-slate-800 border border-slate-700/90 text-white text-xs sm:text-sm font-semibold transition-colors"
            >
              <svg class="w-4 h-4 text-slate-300 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
              </svg>
              <span>Copy Prompt</span>
            </button>
            <a
              href="${featured.affiliateUrl}"
              data-open-url="${featured.affiliateUrl}"
              target="_blank"
              rel="noopener noreferrer"
              class="spotlight-open-link flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl btn-cyber-primary text-white text-xs sm:text-sm font-bold"
            >
              <span>Open</span>
              <span>↗</span>
            </a>
          </div>
        </div>
      `;

      el.spotlightSection.querySelector('[data-spotlight-copy]')?.addEventListener('click', (e) => {
        copyPromptText(featured.prompt, e.currentTarget);
      });

      el.spotlightSection.querySelector('.spotlight-open-link')?.addEventListener('click', (e) => {
        if (tg?.openLink) {
          e.preventDefault();
          openExternalUrl(featured.affiliateUrl);
        } else {
          haptic('light');
        }
      });
    }

    function renderCategories() {
      if (!el.categoryFilters) return;
      el.categoryFilters.innerHTML = CATEGORIES.map((cat) => {
        const isActive = cat.id === activeCategory;
        const count = getCategoryCount(cat.id);
        const activeClasses =
          'bg-gradient-to-r from-[#00E5FF]/25 to-[#A855F7]/25 text-white border-[#00E5FF]/65 shadow-sm shadow-cyan-500/15';
        const inactiveClasses =
          'bg-[#0D1322] text-slate-400 border-slate-800 hover:border-slate-700 hover:text-slate-200';

        return `
          <button
            type="button"
            data-cat="${cat.id}"
            class="cat-pill shrink-0 inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold border transition-all whitespace-nowrap ${
              isActive ? activeClasses : inactiveClasses
            }"
          >
            ${cat.icon ? `<span>${cat.icon}</span>` : ''}
            <span>${cat.label}</span>
            <span class="text-[10px] px-1.5 py-0.5 rounded-full ${
              isActive ? 'bg-[#00E5FF]/20 text-cyan-200' : 'bg-slate-800 text-slate-400'
            }">${count}</span>
          </button>
        `;
      }).join('');

      el.categoryFilters.querySelectorAll('.cat-pill').forEach((btn) => {
        btn.addEventListener('click', () => {
          haptic('light');
          activeCategory = btn.getAttribute('data-cat') || 'All';
          renderCategories();
          renderToolsView();
        });
      });
    }

    function getFilteredTools() {
      const q = searchQuery.trim().toLowerCase();
      return TOOLS_DATA.filter((tool) => {
        if (freeOnly && !tool.isFree) return false;

        if (activeCategory === 'Trending' && !tool.trending) return false;
        if (activeCategory === 'Saved' && !savedIds.has(tool.id)) return false;
        if (
          activeCategory !== 'All' &&
          activeCategory !== 'Trending' &&
          activeCategory !== 'Saved' &&
          !tool.categories.includes(activeCategory)
        ) {
          return false;
        }

        if (!q) return true;

        const searchable = [
          tool.name,
          tool.description,
          tool.pricing,
          tool.viralTag || '',
          ...(tool.qualities || []),
          ...tool.categories,
          ...tool.tags,
        ]
          .join(' ')
          .toLowerCase();

        return searchable.includes(q);
      });
    }

    function renderToolCard(tool, isSlide = false) {
      const isSaved = savedIds.has(tool.id);
      const primaryCategory = tool.categories.find((c) => c !== 'Trending') || tool.categories[0];
      const qualities = (tool.qualities || []).slice(0, 3);

      return `
        <article class="${isSlide ? 'swipe-slide' : ''} cyber-card rounded-2xl p-4 flex flex-col justify-between min-w-0">
          <div>
            <!-- Top Badges & Bookmark Star -->
            <div class="flex items-start justify-between gap-2 mb-3">
              <div class="flex items-center gap-1.5 flex-wrap min-w-0">
                <span class="text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-slate-800/90 text-slate-300 border border-slate-700/75">
                  ${primaryCategory}
                </span>
                <span class="text-[11px] font-semibold px-2.5 py-0.5 rounded-full ${getPricingBadgeStyle(tool.pricing)}">
                  ${tool.pricing}
                </span>
                ${
                  tool.viralTag
                    ? `<span class="text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-[#A855F7]/15 text-purple-300 border border-[#A855F7]/35">${tool.viralTag}</span>`
                    : ''
                }
              </div>

              <button
                type="button"
                data-save-id="${tool.id}"
                aria-label="Bookmark ${tool.name}"
                class="save-btn w-7 h-7 rounded-lg flex items-center justify-center text-sm border transition-colors shrink-0 ${
                  isSaved
                    ? 'bg-amber-400/15 border-amber-400/45 text-amber-300'
                    : 'bg-slate-800/70 border-slate-700/70 text-slate-400 hover:text-white'
                }"
              >
                ★
              </button>
            </div>

            <!-- Icon, Title & Description -->
            <div class="cursor-pointer card-body-trigger mb-3" data-details-id="${tool.id}">
              <div class="flex items-start gap-3 mb-2.5">
                <div class="w-11 h-11 rounded-xl bg-slate-800/90 border border-slate-700/80 flex items-center justify-center text-2xl shrink-0">
                  ${tool.icon}
                </div>
                <div class="min-w-0 flex-1">
                  <h3 class="text-base sm:text-lg font-extrabold text-white tracking-tight leading-tight">${tool.name}</h3>
                  <p class="text-xs text-slate-300 leading-relaxed mt-0.5 break-words">
                    ${tool.description}
                  </p>
                </div>
              </div>

              <!-- Qualities / Strengths -->
              <ul class="space-y-1 rounded-xl bg-[#090E1A]/85 border border-slate-800/80 p-2.5">
                ${qualities
                  .map(
                    (q) => `
                  <li class="flex items-start gap-1.5 text-[11px] text-slate-200 leading-snug">
                    <span class="text-[#00E5FF] font-bold shrink-0">•</span>
                    <span>${q}</span>
                  </li>
                `
                  )
                  .join('')}
              </ul>
            </div>
          </div>

          <!-- Card Action Row: Details/Prompt & Open Tool -->
          <div class="space-y-2 mt-auto pt-1">
            <div class="grid grid-cols-2 gap-2">
              <button
                type="button"
                data-instant-copy="${tool.id}"
                class="instant-copy-btn flex items-center justify-center gap-1.5 py-2.5 px-2.5 rounded-xl bg-[#0D1526] hover:bg-slate-800 border border-slate-700/90 text-white text-xs font-semibold transition-colors whitespace-nowrap"
              >
                <svg class="w-3.5 h-3.5 text-[#00E5FF] shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
                </svg>
                <span>Copy Prompt</span>
              </button>

              <a
                href="${tool.affiliateUrl}"
                data-open-url="${tool.affiliateUrl}"
                target="_blank"
                rel="noopener noreferrer"
                class="open-tool-link flex items-center justify-center gap-1.5 py-2.5 px-2.5 rounded-xl btn-cyber-primary text-white text-xs font-bold whitespace-nowrap"
              >
                <span>Open Tool</span>
                <span>↗</span>
              </a>
            </div>
            <button
              type="button"
              data-details-id="${tool.id}"
              class="card-body-trigger w-full py-1.5 rounded-lg text-[11px] font-medium text-slate-400 hover:text-[#00E5FF] transition-colors"
            >
              View full prompt &amp; workflow tip →
            </button>
          </div>
        </article>
      `;
    }

    function renderSwipeDeckSection(title, subtitle, toolsList, deckKey) {
      if (!toolsList.length) return '';
      const slidesHtml = toolsList.map((t) => renderToolCard(t, true)).join('');
      const dotsHtml = toolsList
        .map(
          (_, idx) => `
        <button
          type="button"
          data-dot-deck="${deckKey}"
          data-dot-index="${idx}"
          aria-label="Go to card ${idx + 1}"
          class="deck-dot h-1.5 rounded-full transition-all duration-200 ${
            idx === 0 ? 'w-5 bg-[#00E5FF]' : 'w-1.5 bg-slate-700 hover:bg-slate-500'
          }"
        ></button>
      `
        )
        .join('');

      return `
        <section class="min-w-0">
          <div class="flex items-center justify-between gap-2 mb-2.5">
            <div class="min-w-0">
              <div class="flex items-center gap-2">
                <h2 class="text-sm sm:text-base font-extrabold text-white tracking-tight truncate">${title}</h2>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-[#A855F7]/15 text-purple-300 border border-[#A855F7]/30 shrink-0">
                  ${toolsList.length} options
                </span>
              </div>
              <p class="text-[11px] text-slate-400 truncate">${subtitle}</p>
            </div>

            <div class="flex items-center gap-1 shrink-0">
              <button
                type="button"
                data-deck-nav="${deckKey}"
                data-dir="-1"
                aria-label="Previous card"
                class="deck-nav-btn w-7 h-7 rounded-lg bg-[#0D1322] hover:bg-slate-800 border border-slate-800 text-slate-300 flex items-center justify-center text-xs transition-colors"
              >
                ‹
              </button>
              <button
                type="button"
                data-deck-nav="${deckKey}"
                data-dir="1"
                aria-label="Next card"
                class="deck-nav-btn w-7 h-7 rounded-lg bg-[#0D1322] hover:bg-slate-800 border border-slate-800 text-slate-300 flex items-center justify-center text-xs transition-colors"
              >
                ›
              </button>
            </div>
          </div>

          <div id="track-${deckKey}" class="swipe-track no-scrollbar">
            ${slidesHtml}
          </div>

          <div id="dots-${deckKey}" class="flex items-center justify-center gap-1.5 mt-1.5">
            ${dotsHtml}
          </div>
        </section>
      `;
    }

    function bindDeckCarouselControls() {
      el.toolsContainer.querySelectorAll('.swipe-track').forEach((track) => {
        const deckKey = track.id.replace('track-', '');
        const dotsWrap = document.getElementById(`dots-${deckKey}`);
        const dots = dotsWrap ? [...dotsWrap.querySelectorAll('.deck-dot')] : [];

        const syncDots = () => {
          const slides = [...track.querySelectorAll('.swipe-slide')];
          if (!slides.length || !dots.length) return;
          const trackLeft = track.scrollLeft;
          let closestIdx = 0;
          let minDist = Infinity;
          slides.forEach((slide, idx) => {
            const dist = Math.abs(slide.offsetLeft - trackLeft);
            if (dist < minDist) {
              minDist = dist;
              closestIdx = idx;
            }
          });
          dots.forEach((dot, idx) => {
            dot.className =
              idx === closestIdx
                ? 'deck-dot h-1.5 w-5 rounded-full bg-[#00E5FF] transition-all duration-200'
                : 'deck-dot h-1.5 w-1.5 rounded-full bg-slate-700 hover:bg-slate-500 transition-all duration-200';
          });
        };

        track.addEventListener('scroll', syncDots, { passive: true });

        dots.forEach((dot) => {
          dot.addEventListener('click', () => {
            const idx = Number(dot.getAttribute('data-dot-index') || 0);
            const slides = [...track.querySelectorAll('.swipe-slide')];
            if (slides[idx]) {
              haptic('light');
              track.scrollTo({ left: slides[idx].offsetLeft, behavior: 'smooth' });
            }
          });
        });
      });

      el.toolsContainer.querySelectorAll('.deck-nav-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          const deckKey = btn.getAttribute('data-deck-nav');
          const dir = Number(btn.getAttribute('data-dir') || 1);
          const track = document.getElementById(`track-${deckKey}`);
          if (!track) return;
          const slides = [...track.querySelectorAll('.swipe-slide')];
          if (!slides.length) return;

          let currentIdx = 0;
          let minDist = Infinity;
          slides.forEach((slide, idx) => {
            const dist = Math.abs(slide.offsetLeft - track.scrollLeft);
            if (dist < minDist) {
              minDist = dist;
              currentIdx = idx;
            }
          });

          const nextIdx = (currentIdx + dir + slides.length) % slides.length;
          haptic('light');
          track.scrollTo({ left: slides[nextIdx].offsetLeft, behavior: 'smooth' });
        });
      });
    }

    function renderToolsView() {
      if (!el.toolsContainer) return;
      const filtered = getFilteredTools();
      if (el.toolsCountBadge) {
        el.toolsCountBadge.textContent = `${filtered.length} ${filtered.length === 1 ? 'tool' : 'tools'}`;
      }

      if (filtered.length === 0) {
        el.toolsContainer.innerHTML = '';
        el.emptyState?.classList.remove('hidden');
        return;
      }

      el.emptyState?.classList.add('hidden');

      const useSwipeDeck = viewMode === 'deck' && !searchQuery.trim() && activeCategory === 'All';

      if (useSwipeDeck) {
        const deckMeta = {
          Images: { title: '🎨 Images & Design Variants', sub: 'Swipe: Midjourney • Nano Banana 3 • Flux Studio' },
          Writing: { title: '🧠 GPT, Astra & Writing', sub: 'Swipe: GPT Astra • Claude/ChatGPT • Perplexity' },
          Code: { title: '💻 Code & AI Agents', sub: 'Swipe: Cursor / Claude Code • Make.com' },
          Video: { title: '🎬 Video & Shorts Editing', sub: 'Swipe: OpusClip • CapCut AI Studio' },
          Audio: { title: '🎙️ Voice & Custom Audio', sub: 'Swipe: ElevenLabs • Suno AI' },
          Automation: { title: '⚡ Workflows & Automation', sub: 'Swipe: Make.com • Perplexity AI' },
        };

        const sectionsHtml = DECK_ORDER.map((catId) => {
          const groupTools = filtered.filter((t) => t.categories.includes(catId));
          const meta = deckMeta[catId] || { title: catId, sub: 'Swipe cards left/right' };
          return renderSwipeDeckSection(meta.title, meta.sub, groupTools, catId.toLowerCase());
        }).join('');

        el.toolsContainer.innerHTML = sectionsHtml;
        bindDeckCarouselControls();
      } else if (viewMode === 'deck' && filtered.length > 1) {
        const catLabel = CATEGORIES.find((c) => c.id === activeCategory)?.label || 'Filtered Tools';
        el.toolsContainer.innerHTML = renderSwipeDeckSection(
          `↔ ${catLabel}`,
          'Swipe cards left/right to compare options',
          filtered,
          'filtered'
        );
        bindDeckCarouselControls();
      } else {
        el.toolsContainer.innerHTML = `
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3.5">
            ${filtered.map((t) => renderToolCard(t, false)).join('')}
          </div>
        `;
      }

      attachCardListeners();
    }

    function attachCardListeners() {
      el.toolsContainer.querySelectorAll('.save-btn').forEach((btn) => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          toggleSaveTool(btn.getAttribute('data-save-id'));
        });
      });

      el.toolsContainer.querySelectorAll('.instant-copy-btn').forEach((btn) => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          const tool = TOOLS_DATA.find((t) => t.id === btn.getAttribute('data-instant-copy'));
          if (tool) copyPromptText(tool.prompt, btn);
        });
      });

      el.toolsContainer.querySelectorAll('.card-body-trigger').forEach((area) => {
        area.addEventListener('click', (e) => {
          e.stopPropagation();
          const tool = TOOLS_DATA.find((t) => t.id === area.getAttribute('data-details-id'));
          if (tool) openToolModal(tool);
        });
      });

      el.toolsContainer.querySelectorAll('.open-tool-link').forEach((link) => {
        link.addEventListener('click', (e) => {
          if (tg?.openLink) {
            e.preventDefault();
            openExternalUrl(link.getAttribute('data-open-url'));
          } else {
            haptic('light');
          }
        });
      });
    }

    /* =========================================================================
     * 6. MODAL & CLIPBOARD ACTIONS
     * ========================================================================= */
    function updateModalBookmarkButton(toolId) {
      if (!el.modalBookmarkBtn) return;
      const isSaved = savedIds.has(toolId);
      el.modalBookmarkBtn.className = isSaved
        ? 'p-2 rounded-xl bg-amber-400/15 border border-amber-400/45 text-amber-300 transition-colors'
        : 'p-2 rounded-xl bg-slate-800/80 hover:bg-slate-700 border border-slate-700/70 text-slate-400 transition-colors';
    }

    function openToolModal(tool) {
      if (!el.promptModal || !tool) return;
      haptic('light');
      activeModalTool = tool;
      if (el.modalIcon) el.modalIcon.textContent = tool.icon;
      if (el.modalTitle) el.modalTitle.textContent = tool.name;
      if (el.modalPricing) {
        el.modalPricing.textContent = tool.pricing;
        el.modalPricing.className = `text-[11px] font-semibold px-2 py-0.5 rounded-full ${getPricingBadgeStyle(tool.pricing)}`;
      }

      if (el.modalViralTag) {
        if (tool.viralTag) {
          el.modalViralTag.textContent = tool.viralTag;
          el.modalViralTag.classList.remove('hidden');
        } else {
          el.modalViralTag.classList.add('hidden');
        }
      }

      if (el.modalDescription) el.modalDescription.textContent = tool.description;

      if (el.modalQualitiesList) {
        el.modalQualitiesList.innerHTML = (tool.qualities || [])
          .map(
            (q) => `
          <li class="flex items-start gap-2">
            <span class="text-[#00E5FF] font-bold">✓</span>
            <span>${q}</span>
          </li>
        `
          )
          .join('');
      }

      if (el.modalProTip) el.modalProTip.textContent = tool.proTip;
      if (el.modalPrompt) el.modalPrompt.textContent = tool.prompt;
      if (el.modalOpenLink) el.modalOpenLink.href = tool.affiliateUrl;
      updateModalBookmarkButton(tool.id);

      el.promptModal.classList.remove('hidden');
      document.body.style.overflow = 'hidden';
    }

    function closeToolModal() {
      if (!el.promptModal) return;
      el.promptModal.classList.add('hidden');
      document.body.style.overflow = '';
      activeModalTool = null;
    }

    function showToast(msg = 'Prompt copied to clipboard!') {
      if (!el.toast || !el.toastMessage) return;
      clearTimeout(toastTimeout);
      el.toastMessage.textContent = msg;
      el.toast.classList.remove('hidden');
      el.toast.classList.remove('toast-animate');
      void el.toast.offsetWidth;
      el.toast.classList.add('toast-animate');
      toastTimeout = setTimeout(() => {
        el.toast.classList.add('hidden');
        el.toast.classList.remove('toast-animate');
      }, 2100);
    }

    function triggerPulse(targetEl) {
      if (!targetEl) return;
      targetEl.classList.remove('copy-pulse');
      void targetEl.offsetWidth;
      targetEl.classList.add('copy-pulse');
    }

    function copyPromptText(text, pulseTarget = null) {
      if (!text) return;
      triggerPulse(pulseTarget);
      try {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.focus();
        ta.select();
        const ok = document.execCommand('copy');
        document.body.removeChild(ta);
        if (ok) {
          haptic('success');
          showToast('Prompt copied to clipboard!');
          return;
        }
      } catch (_) {}

      if (navigator.clipboard?.writeText) {
        navigator.clipboard
          .writeText(text)
          .then(() => {
            haptic('success');
            showToast('Prompt copied to clipboard!');
          })
          .catch(() => showToast('Tap & hold prompt to copy'));
      }
    }

    /* =========================================================================
     * 7. EVENT LISTENERS & IMMEDIATE STARTUP RENDER
     * ========================================================================= */
    function syncFreeOnlyUI() {
      if (!el.freeOnlyToggle || !el.freeOnlyTrack || !el.freeOnlyThumb) return;
      el.freeOnlyToggle.setAttribute('aria-checked', String(freeOnly));
      el.freeOnlyToggle.className = freeOnly
        ? 'shrink-0 inline-flex items-center gap-2 px-3 py-2.5 rounded-xl text-xs font-bold border transition-all bg-emerald-500/15 text-emerald-300 border-emerald-400/50 shadow-sm shadow-emerald-500/15 whitespace-nowrap'
        : 'shrink-0 inline-flex items-center gap-2 px-3 py-2.5 rounded-xl text-xs font-semibold border transition-all bg-[#0D1322] text-slate-200 border-slate-700/80 hover:border-[#00E5FF]/40 whitespace-nowrap';
      el.freeOnlyTrack.className = freeOnly
        ? 'relative inline-flex h-4 w-7 items-center rounded-full bg-emerald-400 transition-colors shrink-0'
        : 'relative inline-flex h-4 w-7 items-center rounded-full bg-slate-700 transition-colors shrink-0';
      el.freeOnlyThumb.className = freeOnly
        ? 'inline-block h-3 w-3 transform rounded-full bg-slate-950 transition-transform translate-x-3.5'
        : 'inline-block h-3 w-3 transform rounded-full bg-white transition-transform translate-x-0.5';
    }

    function syncViewModeUI() {
      const isDeck = viewMode === 'deck';
      if (el.viewDeckBtn) {
        el.viewDeckBtn.className = isDeck
          ? 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-[11px] font-bold transition-all bg-gradient-to-r from-[#00E5FF]/25 to-[#A855F7]/25 text-white border border-[#00E5FF]/45'
          : 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-[11px] font-semibold transition-all text-slate-400 hover:text-slate-200 border border-transparent';
      }
      if (el.viewGridBtn) {
        el.viewGridBtn.className = !isDeck
          ? 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-[11px] font-bold transition-all bg-gradient-to-r from-[#00E5FF]/25 to-[#A855F7]/25 text-white border border-[#00E5FF]/45'
          : 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-[11px] font-semibold transition-all text-slate-400 hover:text-slate-200 border border-transparent';
      }
      if (el.swipeHintLabel) {
        el.swipeHintLabel.textContent = isDeck
          ? 'Swipe left/right → compare variants'
          : 'Grid mode • tap card for prompt';
      }
    }

    el.viewDeckBtn?.addEventListener('click', () => {
      haptic('light');
      viewMode = 'deck';
      syncViewModeUI();
      renderToolsView();
    });

    el.viewGridBtn?.addEventListener('click', () => {
      haptic('light');
      viewMode = 'grid';
      syncViewModeUI();
      renderToolsView();
    });

    el.searchInput?.addEventListener('input', (e) => {
      searchQuery = e.target.value || '';
      el.clearSearchBtn?.classList.toggle('hidden', !searchQuery);
      renderToolsView();
    });

    el.clearSearchBtn?.addEventListener('click', () => {
      searchQuery = '';
      if (el.searchInput) el.searchInput.value = '';
      el.clearSearchBtn.classList.add('hidden');
      renderToolsView();
      el.searchInput?.focus();
    });

    el.freeOnlyToggle?.addEventListener('click', () => {
      haptic('light');
      freeOnly = !freeOnly;
      syncFreeOnlyUI();
      renderCategories();
      renderToolsView();
    });

    el.resetFiltersBtn?.addEventListener('click', () => {
      haptic('light');
      activeCategory = 'All';
      freeOnly = false;
      searchQuery = '';
      if (el.searchInput) el.searchInput.value = '';
      el.clearSearchBtn?.classList.add('hidden');
      syncFreeOnlyUI();
      renderCategories();
      renderToolsView();
    });

    el.closeModalBtn?.addEventListener('click', closeToolModal);
    el.modalBackdrop?.addEventListener('click', closeToolModal);

    el.modalBookmarkBtn?.addEventListener('click', () => {
      if (activeModalTool) toggleSaveTool(activeModalTool.id);
    });

    el.quickCopyBtn?.addEventListener('click', () => {
      if (activeModalTool) copyPromptText(activeModalTool.prompt, el.quickCopyBtn);
    });

    el.modalCopyBtn?.addEventListener('click', () => {
      if (activeModalTool) copyPromptText(activeModalTool.prompt, el.modalCopyBtn);
    });

    el.modalOpenLink?.addEventListener('click', (e) => {
      if (activeModalTool && tg?.openLink) {
        e.preventDefault();
        openExternalUrl(activeModalTool.affiliateUrl);
      }
    });

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && el.promptModal && !el.promptModal.classList.contains('hidden')) {
        closeToolModal();
      }
    });

    // Render immediately on page load so all tools and swipe decks appear right away
    function initApp() {
      syncFreeOnlyUI();
      syncViewModeUI();
      renderSpotlight();
      renderCategories();
      renderToolsView();
    }

    initApp();
  </script>
</body>
</html>
