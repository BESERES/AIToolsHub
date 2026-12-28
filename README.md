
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
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'BlinkMacSystemFont', 'sans-serif'],
            mono: ['JetBrains Mono', 'ui-monospace', 'SFMono-Regular', 'monospace'],
          },
          colors: {
            obsidian: {
              bg: '#09090B',
              surface: '#0C0C0E',
              card: '#111114',
              elevated: '#18181B',
            },
          },
        },
      },
    };
  </script>

  <style>
    /* Clean scrollbars */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    html, body {
      background-color: #09090B;
      color: #FAFAFA;
      min-height: 100vh;
      max-width: 100%;
      overflow-x: hidden;
      -webkit-tap-highlight-color: transparent;
      font-feature-settings: "cv02", "cv03", "cv04", "cv11";
    }

    /* Horizontal swipe carousel track with momentum & snap */
    .swipe-track {
      display: flex;
      gap: 0.75rem;
      overflow-x: auto;
      scroll-snap-type: x mandatory;
      scroll-behavior: smooth;
      -webkit-overflow-scrolling: touch;
      padding-bottom: 0.375rem;
    }

    .swipe-slide {
      flex: 0 0 86%;
      max-width: 86%;
      scroll-snap-align: start;
      scroll-snap-stop: always;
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

    /* Refined minimal card surface (Linear / Raycast style) */
    .editorial-card {
      background-color: #111114;
      border: 1px solid rgba(255, 255, 255, 0.08);
      transition: border-color 0.16s ease, background-color 0.16s ease, transform 0.14s ease;
    }

    .editorial-card:hover {
      border-color: rgba(255, 255, 255, 0.16);
      background-color: #141418;
    }

    .editorial-card:active {
      transform: scale(0.99);
    }

    /* Spotlight container with subtle crisp border */
    .spotlight-card {
      background: linear-gradient(180deg, #141418 0%, #0F0F12 100%);
      border: 1px solid rgba(255, 255, 255, 0.12);
    }

    /* High-contrast minimal primary button */
    .btn-primary {
      background-color: #FAFAFA;
      color: #09090B;
      transition: background-color 0.14s ease, transform 0.12s ease;
    }

    .btn-primary:hover {
      background-color: #E4E4E7;
    }

    .btn-primary:active {
      transform: scale(0.97);
    }

    /* Secondary ghost button */
    .btn-secondary {
      background-color: rgba(255, 255, 255, 0.04);
      color: #FAFAFA;
      border: 1px solid rgba(255, 255, 255, 0.1);
      transition: background-color 0.14s ease, border-color 0.14s ease, transform 0.12s ease;
    }

    .btn-secondary:hover {
      background-color: rgba(255, 255, 255, 0.08);
      border-color: rgba(255, 255, 255, 0.18);
    }

    .btn-secondary:active {
      transform: scale(0.97);
    }

    /* Copy pulse feedback */
    @keyframes copyPulse {
      0% { transform: scale(1); }
      45% { transform: scale(0.95); }
      100% { transform: scale(1); }
    }

    .copy-pulse {
      animation: copyPulse 0.24s cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* Modal entrance animation */
    @keyframes modalSlideUp {
      from {
        transform: translateY(18px);
        opacity: 0;
      }
      to {
        transform: translateY(0);
        opacity: 1;
      }
    }

    .modal-animate {
      animation: modalSlideUp 0.2s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* Toast animation */
    @keyframes toastPop {
      from {
        transform: translate(-50%, 10px) scale(0.96);
        opacity: 0;
      }
      to {
        transform: translate(-50%, 0) scale(1);
        opacity: 1;
      }
    }

    .toast-animate {
      animation: toastPop 0.18s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }
  </style>
</head>
<body class="font-sans antialiased selection:bg-zinc-700 selection:text-white">

  <!-- Main App Wrapper (Starts cleanly with zero redundant top title/line) -->
  <div class="relative w-full max-w-2xl mx-auto px-4 pt-3 pb-24 overflow-x-hidden">

    <!-- Minimal Header -->
    <header class="mb-4 flex items-center justify-between gap-2">
      <div class="flex items-center gap-2.5 min-w-0 flex-1">
        <!-- Clean Minimal Geometric Mark -->
        <div class="w-9 h-9 rounded-xl bg-zinc-900 border border-white/10 flex items-center justify-center shrink-0">
          <svg class="w-5 h-5 text-zinc-100" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
            <path d="M12 3l8 4.5v9L12 21l-8-4.5v-9L12 3z" />
            <path d="M12 12l8-4.5" />
            <path d="M12 12v9" />
            <path d="M12 12L4 7.5" />
          </svg>
        </div>

        <div class="min-w-0 flex-1">
          <div class="flex items-center gap-2">
            <h1 class="text-[16px] sm:text-lg font-semibold tracking-tight text-zinc-50 leading-none truncate">
              AI Tools Hub
            </h1>
            <span id="toolsCountBadge" class="text-[10px] font-medium px-1.5 py-0.5 rounded-md bg-zinc-900 border border-zinc-800 text-zinc-400 whitespace-nowrap shrink-0">
              12
            </span>
          </div>
          <p id="headerSubtitle" class="text-[11px] text-zinc-500 leading-tight mt-1 truncate">
            Compare models &amp; copy prompts
          </p>
        </div>
      </div>

      <!-- Right Controls: Compact RU | EN Switcher + Channel Link -->
      <div class="flex items-center gap-1.5 shrink-0">
        <div class="inline-flex items-center p-0.5 rounded-lg bg-zinc-900 border border-white/10 text-[10px] font-semibold">
          <button
            id="langRuBtn"
            type="button"
            class="px-2 py-1 rounded-md transition-colors"
            aria-label="Switch language to Russian"
          >
            RU
          </button>
          <button
            id="langEnBtn"
            type="button"
            class="px-2 py-1 rounded-md transition-colors"
            aria-label="Switch language to English"
          >
            EN
          </button>
        </div>

        <a
          id="headerChannelBtn"
          href="https://t.me/AI_Tools_Stack"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-zinc-900 hover:bg-zinc-800 border border-white/10 text-xs font-medium text-zinc-100 transition-colors whitespace-nowrap"
        >
          <svg class="w-3.5 h-3.5 text-zinc-300 shrink-0" fill="currentColor" viewBox="0 0 24 24">
            <path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z" />
          </svg>
          <span id="headerChannelLabel" class="hidden xs:inline">Channel</span>
        </a>
      </div>
    </header>

    <!-- Featured Spotlight Card -->
    <section id="spotlightSection" class="mb-4">
      <!-- Rendered dynamically -->
    </section>

    <!-- Sticky Search, View Mode & Filter Bar -->
    <div class="sticky top-0 z-30 -mx-4 px-4 pt-2 pb-2.5 bg-[#09090B]/92 backdrop-blur-md border-b border-white/[0.06] mb-4">
      <!-- Single-Row Search Input + Free Only Toggle Switch -->
      <div class="flex items-center gap-2 mb-2 min-w-0">
        <div class="relative flex-1 min-w-0">
          <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none text-zinc-500">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
          </div>
          <input
            id="searchInput"
            type="text"
            placeholder="Search tool, model, strength..."
            class="w-full min-w-0 pl-9 pr-8 py-2 rounded-xl bg-zinc-900/90 border border-white/[0.08] text-xs sm:text-sm text-zinc-100 placeholder-zinc-500 focus:outline-none focus:border-zinc-500 transition-colors"
          />
          <button
            id="clearSearchBtn"
            type="button"
            aria-label="Clear search"
            class="hidden absolute inset-y-0 right-0 pr-2.5 flex items-center text-zinc-500 hover:text-zinc-200 transition-colors"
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
          class="shrink-0 inline-flex items-center gap-2 px-2.5 py-2 rounded-xl text-xs font-medium border transition-colors whitespace-nowrap"
        >
          <span id="freeOnlyLabel">Free Only</span>
          <span id="freeOnlyTrack" class="relative inline-flex h-4 w-7 items-center rounded-full bg-zinc-700 transition-colors shrink-0">
            <span id="freeOnlyThumb" class="inline-block h-3 w-3 transform rounded-full bg-white transition-transform translate-x-0.5"></span>
          </span>
        </button>
      </div>

      <!-- View Mode Switcher (Swipe Deck vs Grid) + Quick Swipe Tip -->
      <div class="flex items-center justify-between gap-2 mb-2 min-w-0">
        <div class="inline-flex items-center p-0.5 rounded-lg bg-zinc-900 border border-white/[0.08]">
          <button
            id="viewDeckBtn"
            type="button"
            class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md text-[11px] font-medium transition-colors"
          >
            <span>↔</span>
            <span id="viewDeckLabel">Deck</span>
          </button>
          <button
            id="viewGridBtn"
            type="button"
            class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md text-[11px] font-medium transition-colors"
          >
            <span>⊞</span>
            <span id="viewGridLabel">Grid</span>
          </button>
        </div>

        <span id="swipeHintLabel" class="text-[11px] text-zinc-500 truncate">
          Swipe to compare models
        </span>
      </div>

      <!-- Horizontally Scrollable Category Pills -->
      <div id="categoryFilters" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-0.5">
        <!-- Rendered by JS -->
      </div>
    </div>

    <!-- Tools Container -->
    <main id="toolsContainer" class="space-y-6 min-w-0">
      <!-- Rendered immediately by JS -->
    </main>

    <!-- Empty State -->
    <div id="emptyState" class="hidden text-center py-12 px-4 rounded-2xl bg-zinc-900/50 border border-white/[0.06] mt-2">
      <div class="w-11 h-11 mx-auto mb-3 rounded-xl bg-zinc-800/80 border border-white/10 flex items-center justify-center text-lg">
        ⌕
      </div>
      <h3 id="emptyTitle" class="text-sm font-semibold text-zinc-100 mb-1">No tools match your filter</h3>
      <p id="emptySubtitle" class="text-xs text-zinc-500 mb-4 max-w-xs mx-auto">
        Try clearing your search query or switching back to all categories.
      </p>
      <button
        id="resetFiltersBtn"
        type="button"
        class="px-4 py-2 rounded-lg btn-primary text-xs font-semibold"
      >
        Reset Filters
      </button>
    </div>
  </div>

  <!-- Fixed Bottom Telegram Channel Bar -->
  <div class="fixed inset-x-0 bottom-0 z-40 bg-[#09090B]/95 backdrop-blur-md border-t border-white/[0.08] px-3.5 py-2.5">
    <div class="max-w-2xl mx-auto flex items-center justify-between gap-2.5 min-w-0">
      <div class="flex items-center gap-2.5 min-w-0">
        <div class="w-8 h-8 rounded-lg bg-zinc-900 border border-white/10 flex items-center justify-center shrink-0">
          <svg class="w-4 h-4 text-zinc-200" fill="currentColor" viewBox="0 0 24 24">
            <path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z" />
          </svg>
        </div>
        <div class="min-w-0">
          <p id="footerBarTitle" class="text-xs font-medium text-zinc-100 leading-tight truncate">Telegram Channel</p>
          <p class="text-[10px] text-zinc-500 truncate">t.me/AI_Tools_Stack</p>
        </div>
      </div>

      <a
        id="footerChannelBtn"
        href="https://t.me/AI_Tools_Stack"
        target="_blank"
        rel="noopener noreferrer"
        class="shrink-0 inline-flex items-center gap-1 px-3.5 py-2 rounded-lg btn-primary text-[11px] sm:text-xs font-semibold whitespace-nowrap"
      >
        <span id="footerCtaText">Daily Prompts</span>
        <span>↗</span>
      </a>
    </div>
  </div>

  <!-- Tool Details & Prompt Modal -->
  <div id="promptModal" class="hidden fixed inset-0 z-50 flex items-end sm:items-center justify-center p-0 sm:p-4" role="dialog" aria-modal="true">
    <div id="modalBackdrop" class="fixed inset-0 bg-black/75 backdrop-blur-sm transition-opacity"></div>

    <div class="modal-animate relative z-10 w-full max-w-lg max-h-[88vh] overflow-y-auto rounded-t-2xl sm:rounded-2xl bg-[#111114] border border-white/10 p-5 shadow-2xl">
      <!-- Modal Header -->
      <div class="flex items-start justify-between gap-3 mb-3.5">
        <div class="flex items-center gap-3 min-w-0">
          <div id="modalIcon" class="w-11 h-11 rounded-xl bg-zinc-900 border border-white/10 flex items-center justify-center text-xl shrink-0">
            ✂️
          </div>
          <div class="min-w-0">
            <h3 id="modalTitle" class="text-base sm:text-lg font-semibold text-zinc-50 leading-tight truncate">Tool Name</h3>
            <div class="flex items-center gap-1.5 flex-wrap mt-1">
              <span id="modalPricing" class="text-[10px] font-medium px-2 py-0.5 rounded-md">Freemium</span>
              <span id="modalViralTag" class="hidden text-[10px] font-medium px-2 py-0.5 rounded-md bg-zinc-800 text-zinc-300 border border-white/[0.08]"></span>
            </div>
          </div>
        </div>

        <div class="flex items-center gap-1.5 shrink-0">
          <button
            id="modalBookmarkBtn"
            type="button"
            aria-label="Bookmark tool"
            class="w-8 h-8 rounded-lg bg-zinc-900 hover:bg-zinc-800 border border-white/10 text-zinc-400 flex items-center justify-center transition-colors"
          >
            ★
          </button>
          <button
            id="closeModalBtn"
            type="button"
            aria-label="Close modal"
            class="w-8 h-8 rounded-lg bg-zinc-900 hover:bg-zinc-800 border border-white/10 text-zinc-300 flex items-center justify-center transition-colors"
          >
            ✕
          </button>
        </div>
      </div>

      <!-- Description -->
      <p id="modalDescription" class="text-xs sm:text-sm text-zinc-300 leading-relaxed mb-3.5"></p>

      <!-- Qualities / Strengths List -->
      <div class="rounded-xl bg-zinc-900/70 border border-white/[0.06] p-3.5 mb-3">
        <p id="modalQualitiesLabel" class="text-[10px] font-semibold uppercase tracking-wider text-zinc-400 mb-2">Strengths</p>
        <ul id="modalQualitiesList" class="space-y-1.5 text-xs text-zinc-200"></ul>
      </div>

      <!-- Pro Tip -->
      <div class="rounded-xl bg-zinc-900/40 border border-white/[0.06] p-3 mb-4">
        <p id="modalProTipLabel" class="text-[10px] font-semibold uppercase tracking-wider text-zinc-400 mb-1">Workflow Tip</p>
        <p id="modalProTip" class="text-xs text-zinc-300 leading-relaxed"></p>
      </div>

      <!-- Full Prompt Box -->
      <div class="mb-4">
        <div class="flex items-center justify-between gap-2 mb-1.5">
          <span id="modalPromptLabel" class="text-[10px] font-semibold uppercase tracking-wider text-zinc-400">Ready-to-Use Prompt</span>
          <button
            id="quickCopyBtn"
            type="button"
            class="text-xs font-medium text-zinc-200 hover:text-white underline underline-offset-2"
          >
            Copy
          </button>
        </div>
        <pre id="modalPrompt" class="font-mono text-[11px] sm:text-xs text-zinc-200 bg-[#09090B] border border-white/[0.08] rounded-xl p-3.5 whitespace-pre-wrap break-words leading-relaxed select-all"></pre>
      </div>

      <!-- Modal Action Row -->
      <div class="grid grid-cols-2 gap-2">
        <button
          id="modalCopyBtn"
          type="button"
          class="flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-lg btn-secondary text-xs sm:text-sm font-medium"
        >
          <span id="modalCopyBtnLabel">Copy Prompt</span>
        </button>
        <a
          id="modalOpenLink"
          href="#"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-lg btn-primary text-xs sm:text-sm font-semibold"
        >
          <span id="modalOpenBtnLabel">Open Tool</span>
          <span>↗</span>
        </a>
      </div>
    </div>
  </div>

  <!-- Minimal Toast Notification -->
  <div
    id="toast"
    class="hidden fixed bottom-20 left-1/2 -translate-x-1/2 z-[60] px-4 py-2 rounded-full bg-zinc-100 text-zinc-950 font-medium text-xs shadow-lg flex items-center gap-2 whitespace-nowrap"
  >
    <svg class="w-3.5 h-3.5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
    </svg>
    <span id="toastMessage">Copied to clipboard</span>
  </div>

  <script>
    /* =========================================================================
     * 1. LANGUAGE DETECTION & I18N DICTIONARY (RU / EN)
     * ========================================================================= */
    const TELEGRAM_CHANNEL_URL = 'https://t.me/AI_Tools_Stack';
    const LANG_STORAGE_KEY = 'ai_tools_hub_lang_v1';
    const SAVED_STORAGE_KEY = 'ai_tools_hub_saved_v1';

    function detectInitialLanguage() {
      try {
        const stored = localStorage.getItem(LANG_STORAGE_KEY);
        if (stored === 'ru' || stored === 'en') return stored;
      } catch (_) {}

      const rawLang = (
        window.Telegram?.WebApp?.initDataUnsafe?.user?.language_code ||
        navigator.language ||
        navigator.userLanguage ||
        'en'
      ).toLowerCase();

      if (rawLang.startsWith('ru') || rawLang.startsWith('uk') || rawLang.startsWith('be')) {
        return 'ru';
      }
      return 'en';
    }

    let currentLang = detectInitialLanguage();

    const I18N = {
      en: {
        headerSubtitle: 'Compare models & copy prompts',
        channel: 'Channel',
        toolsSingular: 'tool',
        toolsPlural: 'tools',
        spotlightLabel: 'Featured Pick',
        searchPlaceholder: 'Search tool, model, strength...',
        freeOnly: 'Free Only',
        viewDeck: 'Deck',
        viewGrid: 'Grid',
        swipeHint: 'Swipe to compare models',
        gridHint: 'Tap card for full prompt',
        copyPrompt: 'Copy Prompt',
        open: 'Open',
        openTool: 'Open Tool',
        viewDetails: 'View prompt & tip →',
        optionsCount: (n) => `${n} ${n === 1 ? 'model' : 'models'}`,
        emptyTitle: 'No tools match your filter',
        emptySubtitle: 'Try clearing your search query or switching back to all categories.',
        resetFilters: 'Reset Filters',
        footerTitle: 'Telegram Channel',
        footerCta: 'Daily Prompts',
        modalQualities: 'Strengths',
        modalProTip: 'Workflow Tip',
        modalPrompt: 'Ready-to-Use Prompt',
        quickCopy: 'Copy',
        toastCopied: 'Prompt copied to clipboard',
        toastSaved: 'Added to Saved',
        toastRemoved: 'Removed from Saved',
        toastCopyFallback: 'Tap & hold prompt to copy',
        pricing: { Free: 'Free', Freemium: 'Freemium', Paid: 'Paid' },
        categories: {
          All: 'All',
          Trending: 'Trending',
          Images: 'Images',
          Writing: 'GPT & Text',
          Code: 'Code',
          Video: 'Video',
          Audio: 'Audio',
          Automation: 'Automation',
          Saved: 'Saved',
        },
        deckMeta: {
          Images: { title: 'Images & Design', sub: 'Midjourney · Nano Banana 3 · Flux Studio' },
          Writing: { title: 'GPT, Astra & Writing', sub: 'GPT Astra · Claude/ChatGPT · Perplexity' },
          Code: { title: 'Code & Agents', sub: 'Cursor / Claude Code · Make.com' },
          Video: { title: 'Video & Shorts', sub: 'OpusClip · CapCut AI Studio' },
          Audio: { title: 'Voice & Audio', sub: 'ElevenLabs · Suno AI' },
          Automation: { title: 'Automation', sub: 'Make.com · Perplexity AI' },
        },
      },
      ru: {
        headerSubtitle: 'Сравнение моделей и промпты',
        channel: 'Канал',
        toolsSingular: 'сервис',
        toolsPlural: 'сервисов',
        spotlightLabel: 'Выбор редакции',
        searchPlaceholder: 'Поиск нейросети, задачи, плюсов...',
        freeOnly: 'Бесплатные',
        viewDeck: 'Свайп',
        viewGrid: 'Сетка',
        swipeHint: 'Листайте вбок для сравнения',
        gridHint: 'Нажмите на карточку для промпта',
        copyPrompt: 'Промпт',
        open: 'Открыть',
        openTool: 'Открыть',
        viewDetails: 'Промпт и совет →',
        optionsCount: (n) => `${n} вар.`,
        emptyTitle: 'Ничего не найдено',
        emptySubtitle: 'Попробуйте очистить поиск или переключиться на все категории.',
        resetFilters: 'Сбросить фильтры',
        footerTitle: 'Telegram-канал',
        footerCta: 'Промпты дня',
        modalQualities: 'Сильные стороны',
        modalProTip: 'Совет по работе',
        modalPrompt: 'Готовый промпт',
        quickCopy: 'Копировать',
        toastCopied: 'Промпт скопирован',
        toastSaved: 'Добавлено в сохранённые',
        toastRemoved: 'Убрано из сохранённых',
        toastCopyFallback: 'Зажмите текст промпта для копирования',
        pricing: { Free: 'Free', Freemium: 'Freemium', Paid: 'Paid' },
        categories: {
          All: 'Все',
          Trending: 'Тренды',
          Images: 'Дизайн',
          Writing: 'GPT и текст',
          Code: 'Код',
          Video: 'Видео',
          Audio: 'Аудио',
          Automation: 'Автоматизация',
          Saved: 'Сохранённые',
        },
        deckMeta: {
          Images: { title: 'Дизайн и графика', sub: 'Midjourney · Nano Banana 3 · Flux Studio' },
          Writing: { title: 'GPT, Astra и текст', sub: 'GPT Astra · Claude/ChatGPT · Perplexity' },
          Code: { title: 'Код и агенты', sub: 'Cursor / Claude Code · Make.com' },
          Video: { title: 'Видео и Shorts', sub: 'OpusClip · CapCut AI Studio' },
          Audio: { title: 'Голос и аудио', sub: 'ElevenLabs · Suno AI' },
          Automation: { title: 'Автоматизация', sub: 'Make.com · Perplexity AI' },
        },
      },
    };

    function t(key) {
      return I18N[currentLang][key];
    }

    const CATEGORIES = [
      { id: 'All', icon: '' },
      { id: 'Trending', icon: '🔥' },
      { id: 'Images', icon: '🎨' },
      { id: 'Writing', icon: '🧠' },
      { id: 'Code', icon: '💻' },
      { id: 'Video', icon: '🎬' },
      { id: 'Audio', icon: '🎙️' },
      { id: 'Automation', icon: '⚡' },
      { id: 'Saved', icon: '★' },
    ];

    const DECK_ORDER = ['Images', 'Writing', 'Code', 'Video', 'Audio', 'Automation'];

    /* =========================================================================
     * 2. BILINGUAL AI TOOLS CATALOG (12 TOOLS)
     * ========================================================================= */
    const TOOLS_DATA = [
      {
        id: 'opusclip',
        name: 'OpusClip',
        icon: '✂️',
        pricing: 'Freemium',
        isFree: true,
        trending: true,
        featured: true,
        categories: ['Video', 'Trending'],
        tags: ['shorts', 'repurpose', 'captions', 'viral score', 'видео', 'шортс', 'нарезка'],
        affiliateUrl: 'https://www.opus.pro/?ref=YOUR_AFFILIATE_ID',
        en: {
          viralTag: 'Shorts #1',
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
        },
        ru: {
          viralTag: 'Shorts #1',
          description: 'Превращает 1 длинное видео или подкаст в 10 коротких роликов с авто-субтитрами и оценкой виральности.',
          qualities: [
            'Оценка Viral Score для отбора лучших фрагментов',
            'Умное кадрирование спикера под формат 9:16',
            'Контрастные анимированные субтитры в 1 клик',
          ],
          proTip: 'Берите клипы с оценкой выше 85, ставьте 1–3 слова в строке субтитров и обрезайте первые 1.5 сек паузы.',
          prompt: `Выступи как опытный монтажёр YouTube Shorts. Проанализируй транскрипт ниже и выдели 5 самых цепляющих 30-секундных отрезков.

Для каждого клипа дай:
1. Хук (первые 3 секунды, чтобы зритель остановился)
2. Заголовок на экране (до 5 слов)
3. Точку обрезки (точная фраза конца клипа для досмотра)`,
        },
      },
      {
        id: 'midjourney',
        name: 'Midjourney',
        icon: '🎨',
        pricing: 'Paid',
        isFree: false,
        trending: true,
        featured: false,
        categories: ['Images', 'Trending'],
        tags: ['midjourney', 'design', 'thumbnails', 'aesthetic', 'style', 'дизайн', 'обложки', 'картинки'],
        affiliateUrl: 'https://www.midjourney.com/?ref=YOUR_AFFILIATE_ID',
        en: {
          viralTag: 'Art Direction',
          description: 'Signature aesthetic lighting, rich textures, and expressive art direction for thumbnails & concept art.',
          qualities: [
            'Unmatched mood, color harmony & artistic polish',
            'Style reference (--sref) & character consistency',
            'Great for dramatic concepts & eye-catching covers',
          ],
          proTip: 'Use --ar 9:16 for vertical Shorts b-roll or --ar 16:9 for YouTube thumbnails, and pair --stylize 250 with crisp lighting cues.',
          prompt: `Ultra-clean dark minimalist studio desk setup, matte obsidian laptop and tablet, soft directional key light, shallow depth of field, shot on 35mm f/1.4 lens, editorial product photography, no text --ar 9:16 --v 6.1`,
        },
        ru: {
          viralTag: 'Арт-дирекшн',
          description: 'Эталонный свет, фактуры и художественная подача для обложек, превью и концепт-артов.',
          qualities: [
            'Лучшая цветопередача, атмосфера и композиция',
            'Сохранение стиля (--sref) и единого персонажа',
            'Отлично подходит для обложек и визуального бренда',
          ],
          proTip: 'Используйте --ar 9:16 для вертикальных фонов или --ar 16:9 для превью YouTube и добавляйте описание света.',
          prompt: `Минималистичное тёмное рабочее место, матовый чёрный ноутбук и планшет, мягкий направленный свет, малая глубина резкости, съёмка на 35mm f/1.4, предметная редакционная фотография, без текста --ar 9:16 --v 6.1`,
        },
      },
      {
        id: 'nano-banana-3',
        name: 'Nano Banana 3',
        icon: '🍌',
        pricing: 'Freemium',
        isFree: true,
        trending: true,
        featured: false,
        categories: ['Images', 'Trending'],
        tags: ['nano banana 3', 'image edit', 'fast gen', 'design', 'mockup', 'нано банана', 'дизайн'],
        affiliateUrl: 'https://nanobanana.ai/?ref=YOUR_AFFILIATE_ID',
        en: {
          viralTag: 'Fast & Sharp',
          description: 'Rapid visual generation & precision edits—great alternative to Midjourney when speed and clean edits matter.',
          qualities: [
            'Near-instant generation speed for rapid A/B testing',
            'Clean UI mockups, product shots & targeted edits',
            'Easy iterative tweaks without losing composition',
          ],
          proTip: 'Generate 4 fast variations with Nano Banana 3 first to test layout and contrast, then lock in the winning composition.',
          prompt: `Create a clean minimal mobile app UI mockup on a matte dark #09090B surface, subtle soft rim lighting, crisp typography hierarchy, restrained card borders, studio product render, ultra-sharp detail.`,
        },
        ru: {
          viralTag: 'Скорость и точность',
          description: 'Быстрая генерация и точечное редактирование графики — отличная альтернатива Midjourney для рабочих макетов.',
          qualities: [
            'Мгновенная скорость для быстрого A/B-тестирования',
            'Чистые UI-мокапы, предметка и аккуратные правки',
            'Удобные итерации без потери исходной композиции',
          ],
          proTip: 'Сначала сгенерируйте 4 быстрых варианта для проверки контраста и композиции, а затем доведите лучший.',
          prompt: `Создай минималистичный мокап мобильного приложения на матовом тёмном фоне #09090B, мягкий контровой свет, чёткая иерархия типографики, аккуратные рамки карточек, студийный рендер, высокая резкость.`,
        },
      },
      {
        id: 'flux-studio',
        name: 'Flux Studio',
        icon: '✨',
        pricing: 'Freemium',
        isFree: true,
        trending: false,
        featured: false,
        categories: ['Images'],
        tags: ['flux', 'photorealistic', 'text rendering', 'realism', 'фотореализм'],
        affiliateUrl: 'https://blackforestlabs.ai/?ref=YOUR_AFFILIATE_ID',
        en: {
          viralTag: 'Photorealism',
          description: 'High-realism image model with natural skin/fabric textures and accurate short text inside visuals.',
          qualities: [
            'Natural photorealism without plastic sheen',
            'Reliable short text & signage rendering inside scenes',
            'Strong prompt adherence for complex multi-object scenes',
          ],
          proTip: 'Describe real-world camera focal lengths, natural shadows, and exact short labels rather than buzzword stacks.',
          prompt: `Editorial studio photograph of a minimalist anodized aluminum desk badge resting on dark slate stone, soft directional key light, crisp macro texture, natural depth of field, 50mm lens, clean composition.`,
        },
        ru: {
          viralTag: 'Фотореализм',
          description: 'Модель с естественными текстурами кожи, ткани и точным рендерингом короткого текста на изображениях.',
          qualities: [
            'Живой фотореализм без «пластикового» эффекта',
            'Точная отрисовка коротких надписей и вывесок',
            'Хорошо держит сложные сцены с множеством объектов',
          ],
          proTip: 'Описывайте фокусное расстояние, реальные тени и точный короткий текст вместо набора абстрактных эпитетов.',
          prompt: `Студийное редакционное фото минималистичного алюминиевого значка на тёмном сланце, мягкий боковой свет, чёткая макротекстура, естественная глубина резкости, объектив 50mm, чистая композиция.`,
        },
      },
      {
        id: 'gpt-astra',
        name: 'GPT Astra',
        icon: '🌌',
        pricing: 'Freemium',
        isFree: true,
        trending: true,
        featured: false,
        categories: ['Writing', 'Trending'],
        tags: ['gpt astra', 'astra', 'multimodal', 'vision', 'voice', 'reasoning', 'гпт астра'],
        affiliateUrl: 'https://chat.openai.com/?ref=YOUR_AFFILIATE_ID',
        en: {
          viralTag: 'Multimodal',
          description: 'Next-gen multimodal assistant combining real-time visual understanding, fast voice flow, and structured reasoning.',
          qualities: [
            'Seamlessly combines screen/camera vision with instant answers',
            'Natural conversational flow for brainstorming & walkthroughs',
            'Strong multi-step synthesis across text, steps & ideas',
          ],
          proTip: 'Show GPT Astra what is on your screen or desk and ask for step-by-step micro-fixes instead of a generic essay.',
          prompt: `Act as GPT Astra, a sharp multimodal creative director. Review my workflow below, spot friction points, and give me a tight 5-step execution plan with exact wording I can use right now:

[PASTE WORKFLOW OR SCREEN NOTES]`,
        },
        ru: {
          viralTag: 'Мультимодальность',
          description: 'Мультимодальный ассистент нового поколения: зрение, голос и структурное мышление в реальном времени.',
          qualities: [
            'Понимает экран и камеру с мгновенными ответами',
            'Естественный диалог для мозговых штурмов и разборов',
            'Сильный многошаговый синтез идей и задач',
          ],
          proTip: 'Покажите GPT Astra экран или черновик и попросите конкретные микро-правки по шагам вместо общих советов.',
          prompt: `Выступи как GPT Astra — сильный продакт- и контент-директор. Разбери мой процесс ниже, найди узкие места и дай чёткий план из 5 шагов с готовыми формулировками:

[ВСТАВЬ ОПИСАНИЕ ПРОЦЕССА ИЛИ ЗАМЕТКИ]`,
        },
      },
      {
        id: 'claude-chatgpt',
        name: 'Claude / ChatGPT',
        icon: '✍️',
        pricing: 'Free',
        isFree: true,
        trending: false,
        featured: false,
        categories: ['Writing'],
        tags: ['claude', 'chatgpt', 'hooks', 'scriptwriter', 'copywriting', 'текст', 'сценарии'],
        affiliateUrl: 'https://claude.ai/?ref=YOUR_AFFILIATE_ID',
        en: {
          viralTag: 'Scripts & Copy',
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
        },
        ru: {
          viralTag: 'Сценарии и текст',
          description: 'Сильные 3-секундные хуки, плотные сценарии для Shorts на 40 секунд и точная редактура текстов.',
          qualities: [
            'Генерация цепляющих хуков и контроль темпа речи',
            'Гибкий тон: от коротких постов до глубоких гайдов',
            'Быстрый рерайт, структура и улучшение промптов',
          ],
          proTip: 'Сначала попросите 10 хуков, выберите самый острый контраст и ограничьте объём под 35–45 секунд озвучки.',
          prompt: `Ты — сильный сценарист YouTube Shorts в нише AI и технологий.
Напиши 5 цепляющих хуков на первые 3 секунды для ролика про [ИНСТРУМЕНТ И РЕЗУЛЬТАТ].

Правила:
- До 12 слов в каждом хуке
- Начинай с контраста, экономии времени или частой ошибки
- Без воды и вступлений вроде «В этом видео...».`,
        },
      },
      {
        id: 'perplexity',
        name: 'Perplexity AI',
        icon: '🔎',
        pricing: 'Free',
        isFree: true,
        trending: false,
        featured: false,
        categories: ['Writing', 'Automation'],
        tags: ['research', 'citations', 'fact-check', 'search', 'trends', 'поиск', 'ресерч'],
        affiliateUrl: 'https://www.perplexity.ai/?ref=YOUR_AFFILIATE_ID',
        en: {
          viralTag: 'Cited Search',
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
        },
        ru: {
          viralTag: 'Поиск с источниками',
          description: 'Глубокий веб-поиск со ссылками на источники — быстрый поиск трендов и фактчекинг без выдумок.',
          qualities: [
            'Прямые ссылки на первоисточники для проверки фактов',
            'Быстрый сбор сравнений и свежих обновлений моделей',
            'Идеально для подготовки сценариев и постов',
          ],
          proTip: 'Перед записью обзора попросите Perplexity собрать первоисточники и сравнить плюсы с конкурентами.',
          prompt: `Найди 5 самых популярных сценариев использования [НАЗВАНИЕ НЕЙРОСЕТИ] прямо сейчас.
Дай по каждому:
1. Суть в одном предложении
2. Реальную экономию времени или бюджета
3. Прямые ссылки на источники для проверки.`,
        },
      },
      {
        id: 'cursor-claude-code',
        name: 'Cursor / Claude Code',
        icon: '💻',
        pricing: 'Freemium',
        isFree: true,
        trending: true,
        featured: false,
        categories: ['Code', 'Trending'],
        tags: ['cursor', 'claude code', 'code', 'coding', 'debugging', 'frontend', 'код', 'курсор'],
        affiliateUrl: 'https://www.cursor.com/?ref=YOUR_AFFILIATE_ID',
        en: {
          viralTag: 'Coding Agent',
          description: 'AI code editor & terminal agent for building Mini Apps, fixing bugs fast, and refactoring clean single-file code.',
          qualities: [
            'Context-aware multi-line edits & instant bug diagnosis',
            'Rapid UI prototyping and responsive layout fixes',
            'Explains root causes clearly instead of guessing blindly',
          ],
          proTip: 'Describe the exact visual or functional bug, paste the relevant block, and ask for minimal, self-contained changes.',
          prompt: `Act as a senior frontend engineer. Diagnose why this UI element overflows or clips on mobile screens (360px–430px width) and provide a clean, self-contained fix without breaking desktop layout:

[PASTE CODE OR LAYOUT ISSUE]`,
        },
        ru: {
          viralTag: 'Код и агенты',
          description: 'Редактор кода и терминальный агент для сборки Mini App, быстрого поиска багов и чистого рефакторинга.',
          qualities: [
            'Понимает контекст проекта и правит сразу несколько файлов',
            'Мгновенно чинит вёрстку и адаптивность под телефоны',
            'Чётко объясняет причину ошибки, а не гадает вслепую',
          ],
          proTip: 'Описывайте конкретный баг, вставляйте нужный фрагмент кода и просите минимальную точечную правку.',
          prompt: `Выступи как senior frontend-разработчик. Найди, почему этот блок обрезается или ломается на экранах 360px–430px, и предложи чистое минимальное исправление без поломки десктопа:

[ВСТАВЬ КОД ИЛИ ОПИСАНИЕ ОШИБКИ]`,
        },
      },
      {
        id: 'make-automation',
        name: 'Make.com',
        icon: '⚡',
        pricing: 'Freemium',
        isFree: true,
        trending: false,
        featured: false,
        categories: ['Automation', 'Code'],
        tags: ['make', 'workflows', 'no-code', 'telegram bot', 'webhooks', 'автоматизация', 'бот'],
        affiliateUrl: 'https://www.make.com/en/register?pc=YOUR_AFFILIATE_ID',
        en: {
          viralTag: 'No-Code Auto',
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
        },
        ru: {
          viralTag: 'No-Code связки',
          description: 'Визуальный конструктор связок: соединяет AI API, таблицы, вебхуки и Telegram без сложного бэкенда.',
          qualities: [
            'Наглядная сборка сценариев и понятные логи запусков',
            'Простая интеграция с Telegram-ботами и вебхуками',
            'Убирает рутину в публикациях и сборе заявок',
          ],
          proTip: 'Сначала проверяйте каждый модуль на тестовых данных и добавляйте обработку ошибок до включения расписания.',
          prompt: `Составь схему сценария Make.com из 4 шагов:
1. Триггер: новая строка в Google Sheets (Название, Ссылка, Заметка)
2. AI-модуль: оформить короткий пост на 2 строки + 3 плюса
3. Роутер: проверить чистоту форматирования и ссылку
4. Telegram Bot: опубликовать в канал и поставить статус «Готово».`,
        },
      },
      {
        id: 'capcut-ai',
        name: 'CapCut AI Studio',
        icon: '🎬',
        pricing: 'Free',
        isFree: true,
        trending: false,
        featured: false,
        categories: ['Video'],
        tags: ['capcut', 'auto-captions', 'background removal', 'reframing', 'монтаж', 'субтитры'],
        affiliateUrl: 'https://www.capcut.com/?ref=YOUR_AFFILIATE_ID',
        en: {
          viralTag: '1-Click Edit',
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
        },
        ru: {
          viralTag: 'Быстрый монтаж',
          description: 'Авто-субтитры, удаление фона и умное кадрирование для быстрого монтажа вертикальных роликов.',
          qualities: [
            'Удобный таймлайн на телефоне и компьютере для Shorts',
            'Встроенные авто-субтитры, вырезка и пресеты движения',
            'Быстрый экспорт под мобильные ленты',
          ],
          proTip: 'Держите субтитры в безопасной зоне ближе к центру, чтобы их не перекрывали кнопки интерфейса Shorts.',
          prompt: `Чек-лист монтажа Shorts в CapCut:
1. Авто-нарезка: убрать паузы длиннее 0.2 сек
2. Субтитры: 2–3 слова в строке, жирный шрифт, безопасная зона
3. Динамика: лёгкий зум 105% каждые 3.5 секунды
4. Звук: голос чётко на 0dB, фоновый бит тихо под ним.`,
        },
      },
      {
        id: 'elevenlabs',
        name: 'ElevenLabs',
        icon: '🎙️',
        pricing: 'Freemium',
        isFree: true,
        trending: false,
        featured: false,
        categories: ['Audio'],
        tags: ['voiceover', 'voice cloning', 'faceless', 'tts', 'narration', 'озвучка', 'голос'],
        affiliateUrl: 'https://elevenlabs.io/?from=YOUR_AFFILIATE_ID',
        en: {
          viralTag: 'Natural Voice',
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
        },
        ru: {
          viralTag: 'Живой голос',
          description: 'Реалистичная озвучка и клонирование голоса для faceless Shorts, роликов и закадрового текста.',
          qualities: [
            'Естественные интонации, паузы и живой темп речи',
            'Чистое клонирование голоса под постоянный бренд',
            'Готовый экспорт звука сразу под видеомонтаж',
          ],
          proTip: 'Пишите короткими предложениями и ставьте паузы через пунктуацию — подача будет звучать живее.',
          prompt: `[Подача: бодрая, чёткая, без лишнего пафоса]

«Вот как превратить одну идею в понятную систему и не тратить часы на рутину.»

(пауза 0.3 сек)

«Выбирай нужную модель под задачу, копируй проверенный промпт и запускай быстрее.»`,
        },
      },
      {
        id: 'suno-ai',
        name: 'Suno AI',
        icon: '🎵',
        pricing: 'Freemium',
        isFree: true,
        trending: false,
        featured: false,
        categories: ['Audio'],
        tags: ['suno', 'music', 'background beat', 'instrumental', 'audio', 'музыка', 'бит'],
        affiliateUrl: 'https://suno.com/?ref=YOUR_AFFILIATE_ID',
        en: {
          viralTag: 'Custom Beats',
          description: 'Generate custom instrumental beats and background tracks from a text prompt in seconds.',
          qualities: [
            'Instant custom tracks tailored to mood & tempo',
            'Instrumental mode ideal behind voiceovers',
            'Great for unique background loops in Shorts',
          ],
          proTip: 'Enable Instrumental mode when making background beds so vocals do not compete with your voiceover.',
          prompt: `Instrumental only. Clean modern minimalist electronic beat, warm sub bass, crisp subtle percussion, 96 BPM, focused studio vibe, smooth loopable background track.`,
        },
        ru: {
          viralTag: 'Своя музыка',
          description: 'Генерация фоновых битов и инструментальных треков по текстовому описанию за секунды.',
          qualities: [
            'Уникальные треки под нужное настроение и темп',
            'Инструментальный режим идеален под озвучку',
            'Отлично подходит для фоновых петель в Shorts',
          ],
          proTip: 'Для фона всегда включайте режим Instrumental, чтобы вокал не мешал воспринимать голос диктора.',
          prompt: `Instrumental only. Чистый минималистичный электронный бит, тёплый саб-бас, аккуратная перкуссия, 96 BPM, спокойный сфокусированный фоновый трек с плавной петлёй.`,
        },
      },
    ];

    /* =========================================================================
     * 3. TELEGRAM WEBAPP SDK & HELPERS
     * ========================================================================= */
    const tg = window.Telegram?.WebApp;
    try {
      if (tg) {
        tg.ready();
        tg.expand();
        tg.setHeaderColor?.('#09090B');
        tg.setBackgroundColor?.('#09090B');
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
     * 4. STATE & BOOKMARKS
     * ========================================================================= */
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
        showToast(t('toastRemoved'));
      } else {
        savedIds.add(id);
        showToast(t('toastSaved'));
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
    let viewMode = 'deck';
    let activeModalTool = null;
    let toastTimeout = null;

    /* =========================================================================
     * 5. DOM REFERENCES
     * ========================================================================= */
    const el = {
      toolsCountBadge: document.getElementById('toolsCountBadge'),
      headerSubtitle: document.getElementById('headerSubtitle'),
      headerChannelBtn: document.getElementById('headerChannelBtn'),
      headerChannelLabel: document.getElementById('headerChannelLabel'),
      langRuBtn: document.getElementById('langRuBtn'),
      langEnBtn: document.getElementById('langEnBtn'),
      footerChannelBtn: document.getElementById('footerChannelBtn'),
      footerBarTitle: document.getElementById('footerBarTitle'),
      footerCtaText: document.getElementById('footerCtaText'),
      spotlightSection: document.getElementById('spotlightSection'),
      searchInput: document.getElementById('searchInput'),
      clearSearchBtn: document.getElementById('clearSearchBtn'),
      freeOnlyToggle: document.getElementById('freeOnlyToggle'),
      freeOnlyLabel: document.getElementById('freeOnlyLabel'),
      freeOnlyTrack: document.getElementById('freeOnlyTrack'),
      freeOnlyThumb: document.getElementById('freeOnlyThumb'),
      viewDeckBtn: document.getElementById('viewDeckBtn'),
      viewGridBtn: document.getElementById('viewGridBtn'),
      viewDeckLabel: document.getElementById('viewDeckLabel'),
      viewGridLabel: document.getElementById('viewGridLabel'),
      swipeHintLabel: document.getElementById('swipeHintLabel'),
      categoryFilters: document.getElementById('categoryFilters'),
      toolsContainer: document.getElementById('toolsContainer'),
      emptyState: document.getElementById('emptyState'),
      emptyTitle: document.getElementById('emptyTitle'),
      emptySubtitle: document.getElementById('emptySubtitle'),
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
      modalQualitiesLabel: document.getElementById('modalQualitiesLabel'),
      modalQualitiesList: document.getElementById('modalQualitiesList'),
      modalProTipLabel: document.getElementById('modalProTipLabel'),
      modalProTip: document.getElementById('modalProTip'),
      modalPromptLabel: document.getElementById('modalPromptLabel'),
      modalPrompt: document.getElementById('modalPrompt'),
      quickCopyBtn: document.getElementById('quickCopyBtn'),
      modalCopyBtn: document.getElementById('modalCopyBtn'),
      modalCopyBtnLabel: document.getElementById('modalCopyBtnLabel'),
      modalOpenLink: document.getElementById('modalOpenLink'),
      modalOpenBtnLabel: document.getElementById('modalOpenBtnLabel'),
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
     * 6. RENDERING FUNCTIONS
     * ========================================================================= */
    function getLocalizedTool(tool) {
      const loc = tool[currentLang] || tool.en;
      return { ...tool, ...loc };
    }

    function getPricingBadgeStyle(pricing) {
      if (pricing === 'Free') {
        return 'bg-emerald-500/10 text-emerald-400 border border-emerald-500/25';
      }
      if (pricing === 'Freemium') {
        return 'bg-zinc-800/90 text-zinc-200 border border-white/10';
      }
      return 'bg-amber-500/10 text-amber-300 border border-amber-500/25';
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

    function syncStaticTexts() {
      document.documentElement.lang = currentLang;
      if (el.headerSubtitle) el.headerSubtitle.textContent = t('headerSubtitle');
      if (el.headerChannelLabel) el.headerChannelLabel.textContent = t('channel');
      if (el.searchInput) el.searchInput.placeholder = t('searchPlaceholder');
      if (el.freeOnlyLabel) el.freeOnlyLabel.textContent = t('freeOnly');
      if (el.viewDeckLabel) el.viewDeckLabel.textContent = t('viewDeck');
      if (el.viewGridLabel) el.viewGridLabel.textContent = t('viewGrid');
      if (el.emptyTitle) el.emptyTitle.textContent = t('emptyTitle');
      if (el.emptySubtitle) el.emptySubtitle.textContent = t('emptySubtitle');
      if (el.resetFiltersBtn) el.resetFiltersBtn.textContent = t('resetFilters');
      if (el.footerBarTitle) el.footerBarTitle.textContent = t('footerTitle');
      if (el.footerCtaText) el.footerCtaText.textContent = t('footerCta');
      if (el.modalQualitiesLabel) el.modalQualitiesLabel.textContent = t('modalQualities');
      if (el.modalProTipLabel) el.modalProTipLabel.textContent = t('modalProTip');
      if (el.modalPromptLabel) el.modalPromptLabel.textContent = t('modalPrompt');
      if (el.quickCopyBtn) el.quickCopyBtn.textContent = t('quickCopy');
      if (el.modalCopyBtnLabel) el.modalCopyBtnLabel.textContent = t('copyPrompt');
      if (el.modalOpenBtnLabel) el.modalOpenBtnLabel.textContent = t('openTool');

      const activeLangClass = 'bg-zinc-100 text-zinc-950';
      const inactiveLangClass = 'text-zinc-400 hover:text-zinc-100';
      if (el.langRuBtn) {
        el.langRuBtn.className = `px-2 py-1 rounded-md transition-colors ${currentLang === 'ru' ? activeLangClass : inactiveLangClass}`;
      }
      if (el.langEnBtn) {
        el.langEnBtn.className = `px-2 py-1 rounded-md transition-colors ${currentLang === 'en' ? activeLangClass : inactiveLangClass}`;
      }
    }

    function setLanguage(lang) {
      if (lang !== 'ru' && lang !== 'en') return;
      haptic('light');
      currentLang = lang;
      try {
        localStorage.setItem(LANG_STORAGE_KEY, lang);
      } catch (_) {}
      syncStaticTexts();
      syncViewModeUI();
      renderSpotlight();
      renderCategories();
      renderToolsView();
      if (activeModalTool) {
        openToolModal(activeModalTool, true);
      }
    }

    function renderSpotlight() {
      if (!el.spotlightSection) return;
      const base = TOOLS_DATA.find((item) => item.featured) || TOOLS_DATA[0];
      if (!base) {
        el.spotlightSection.innerHTML = '';
        return;
      }
      const featured = getLocalizedTool(base);

      el.spotlightSection.innerHTML = `
        <div class="spotlight-card rounded-2xl p-4">
          <div class="flex items-center justify-between gap-2 mb-3">
            <span class="inline-flex items-center gap-1.5 text-[10px] font-semibold uppercase tracking-wider text-zinc-400">
              <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
              ${t('spotlightLabel')}
            </span>
            <span class="text-[10px] font-medium px-2 py-0.5 rounded-md ${getPricingBadgeStyle(featured.pricing)} shrink-0">
              ${featured.pricing}
            </span>
          </div>

          <div class="flex items-center gap-3 mb-3.5">
            <div class="w-11 h-11 rounded-xl bg-zinc-900 border border-white/10 flex items-center justify-center text-xl shrink-0">
              ${featured.icon}
            </div>
            <div class="min-w-0 flex-1">
              <h2 class="text-sm sm:text-base font-semibold text-zinc-50 leading-tight">${featured.name}</h2>
              <p class="text-xs text-zinc-400 leading-relaxed mt-0.5">${featured.description}</p>
            </div>
          </div>

          <div class="grid grid-cols-2 gap-2">
            <button
              type="button"
              data-spotlight-copy="${featured.id}"
              class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg btn-secondary text-xs font-medium"
            >
              <svg class="w-3.5 h-3.5 text-zinc-400 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
              </svg>
              <span>${t('copyPrompt')}</span>
            </button>
            <a
              href="${featured.affiliateUrl}"
              data-open-url="${featured.affiliateUrl}"
              target="_blank"
              rel="noopener noreferrer"
              class="spotlight-open-link flex items-center justify-center gap-1 py-2 px-3 rounded-lg btn-primary text-xs font-semibold"
            >
              <span>${t('open')}</span>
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
      const catNames = I18N[currentLang].categories;
      el.categoryFilters.innerHTML = CATEGORIES.map((cat) => {
        const isActive = cat.id === activeCategory;
        const count = getCategoryCount(cat.id);
        const activeClasses = 'bg-zinc-100 text-zinc-950 border-zinc-100';
        const inactiveClasses = 'bg-zinc-900/90 text-zinc-400 border-white/[0.08] hover:border-white/15 hover:text-zinc-200';

        return `
          <button
            type="button"
            data-cat="${cat.id}"
            class="cat-pill shrink-0 inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg text-xs font-medium border transition-colors whitespace-nowrap ${
              isActive ? activeClasses : inactiveClasses
            }"
          >
            ${cat.icon ? `<span class="text-[11px]">${cat.icon}</span>` : ''}
            <span>${catNames[cat.id] || cat.id}</span>
            <span class="text-[10px] px-1 py-0.25 rounded ${
              isActive ? 'bg-zinc-950/15 text-zinc-900' : 'bg-zinc-800 text-zinc-500'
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
          tool.pricing,
          tool.en.description,
          tool.ru.description,
          tool.en.viralTag || '',
          tool.ru.viralTag || '',
          ...(tool.en.qualities || []),
          ...(tool.ru.qualities || []),
          ...tool.categories,
          ...tool.tags,
        ]
          .join(' ')
          .toLowerCase();

        return searchable.includes(q);
      });
    }

    function renderToolCard(baseTool, isSlide = false) {
      const tool = getLocalizedTool(baseTool);
      const isSaved = savedIds.has(tool.id);
      const primaryCatId = tool.categories.find((c) => c !== 'Trending') || tool.categories[0];
      const primaryCategoryLabel = I18N[currentLang].categories[primaryCatId] || primaryCatId;
      const qualities = (tool.qualities || []).slice(0, 3);

      return `
        <article class="${isSlide ? 'swipe-slide' : ''} editorial-card rounded-2xl p-4 flex flex-col justify-between min-w-0">
          <div>
            <!-- Top Badges & Bookmark -->
            <div class="flex items-start justify-between gap-2 mb-3">
              <div class="flex items-center gap-1.5 flex-wrap min-w-0">
                <span class="text-[10px] font-medium px-2 py-0.5 rounded-md bg-zinc-900 text-zinc-400 border border-white/[0.06]">
                  ${primaryCategoryLabel}
                </span>
                <span class="text-[10px] font-medium px-2 py-0.5 rounded-md ${getPricingBadgeStyle(tool.pricing)}">
                  ${tool.pricing}
                </span>
                ${
                  tool.viralTag
                    ? `<span class="text-[10px] font-medium px-2 py-0.5 rounded-md bg-zinc-800/80 text-zinc-300 border border-white/[0.06]">${tool.viralTag}</span>`
                    : ''
                }
              </div>

              <button
                type="button"
                data-save-id="${tool.id}"
                aria-label="Bookmark ${tool.name}"
                class="save-btn w-7 h-7 rounded-lg flex items-center justify-center text-xs border transition-colors shrink-0 ${
                  isSaved
                    ? 'bg-amber-500/15 border-amber-500/35 text-amber-300'
                    : 'bg-zinc-900 border-white/[0.08] text-zinc-500 hover:text-zinc-200'
                }"
              >
                ★
              </button>
            </div>

            <!-- Icon, Title & Description -->
            <div class="cursor-pointer card-body-trigger mb-3" data-details-id="${tool.id}">
              <div class="flex items-start gap-3 mb-2.5">
                <div class="w-10 h-10 rounded-xl bg-zinc-900 border border-white/[0.08] flex items-center justify-center text-xl shrink-0">
                  ${tool.icon}
                </div>
                <div class="min-w-0 flex-1">
                  <h3 class="text-[15px] font-semibold text-zinc-50 tracking-tight leading-tight">${tool.name}</h3>
                  <p class="text-xs text-zinc-400 leading-relaxed mt-0.5 break-words">
                    ${tool.description}
                  </p>
                </div>
              </div>

              <!-- Strengths -->
              <ul class="space-y-1.5 rounded-xl bg-[#09090B]/70 border border-white/[0.05] p-2.5">
                ${qualities
                  .map(
                    (q) => `
                  <li class="flex items-start gap-2 text-[11px] text-zinc-300 leading-snug">
                    <span class="text-zinc-500 font-medium shrink-0">—</span>
                    <span>${q}</span>
                  </li>
                `
                  )
                  .join('')}
              </ul>
            </div>
          </div>

          <!-- Action Row -->
          <div class="space-y-1.5 mt-auto pt-1">
            <div class="grid grid-cols-2 gap-2">
              <button
                type="button"
                data-instant-copy="${tool.id}"
                class="instant-copy-btn flex items-center justify-center gap-1.5 py-2 px-2.5 rounded-lg btn-secondary text-xs font-medium whitespace-nowrap"
              >
                <svg class="w-3.5 h-3.5 text-zinc-400 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
                </svg>
                <span>${t('copyPrompt')}</span>
              </button>

              <a
                href="${tool.affiliateUrl}"
                data-open-url="${tool.affiliateUrl}"
                target="_blank"
                rel="noopener noreferrer"
                class="open-tool-link flex items-center justify-center gap-1 py-2 px-2.5 rounded-lg btn-primary text-xs font-semibold whitespace-nowrap"
              >
                <span>${t('openTool')}</span>
                <span>↗</span>
              </a>
            </div>
            <button
              type="button"
              data-details-id="${tool.id}"
              class="card-body-trigger w-full py-1 text-[11px] font-medium text-zinc-500 hover:text-zinc-200 transition-colors"
            >
              ${t('viewDetails')}
            </button>
          </div>
        </article>
      `;
    }

    function renderSwipeDeckSection(title, subtitle, toolsList, deckKey) {
      if (!toolsList.length) return '';
      const slidesHtml = toolsList.map((item) => renderToolCard(item, true)).join('');
      const dotsHtml = toolsList
        .map(
          (_, idx) => `
        <button
          type="button"
          data-dot-deck="${deckKey}"
          data-dot-index="${idx}"
          aria-label="Go to card ${idx + 1}"
          class="deck-dot h-1 rounded-full transition-all duration-200 ${
            idx === 0 ? 'w-5 bg-zinc-200' : 'w-1.5 bg-zinc-800 hover:bg-zinc-600'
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
                <h2 class="text-sm font-semibold text-zinc-100 tracking-tight truncate">${title}</h2>
                <span class="text-[10px] font-medium px-1.5 py-0.5 rounded-md bg-zinc-900 text-zinc-400 border border-white/[0.06] shrink-0">
                  ${I18N[currentLang].optionsCount(toolsList.length)}
                </span>
              </div>
              <p class="text-[11px] text-zinc-500 truncate mt-0.5">${subtitle}</p>
            </div>

            <div class="flex items-center gap-1 shrink-0">
              <button
                type="button"
                data-deck-nav="${deckKey}"
                data-dir="-1"
                aria-label="Previous card"
                class="deck-nav-btn w-7 h-7 rounded-lg bg-zinc-900 hover:bg-zinc-800 border border-white/[0.08] text-zinc-400 flex items-center justify-center text-sm transition-colors"
              >
                ‹
              </button>
              <button
                type="button"
                data-deck-nav="${deckKey}"
                data-dir="1"
                aria-label="Next card"
                class="deck-nav-btn w-7 h-7 rounded-lg bg-zinc-900 hover:bg-zinc-800 border border-white/[0.08] text-zinc-400 flex items-center justify-center text-sm transition-colors"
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
                ? 'deck-dot h-1 w-5 rounded-full bg-zinc-200 transition-all duration-200'
                : 'deck-dot h-1 w-1.5 rounded-full bg-zinc-800 hover:bg-zinc-600 transition-all duration-200';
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
        el.toolsCountBadge.textContent = `${filtered.length}`;
      }

      if (filtered.length === 0) {
        el.toolsContainer.innerHTML = '';
        el.emptyState?.classList.remove('hidden');
        return;
      }

      el.emptyState?.classList.add('hidden');

      const useSwipeDeck = viewMode === 'deck' && !searchQuery.trim() && activeCategory === 'All';

      if (useSwipeDeck) {
        const deckMeta = I18N[currentLang].deckMeta;
        const sectionsHtml = DECK_ORDER.map((catId) => {
          const groupTools = filtered.filter((item) => item.categories.includes(catId));
          const meta = deckMeta[catId] || { title: catId, sub: '' };
          return renderSwipeDeckSection(meta.title, meta.sub, groupTools, catId.toLowerCase());
        }).join('');

        el.toolsContainer.innerHTML = sectionsHtml;
        bindDeckCarouselControls();
      } else if (viewMode === 'deck' && filtered.length > 1) {
        const catLabel = I18N[currentLang].categories[activeCategory] || activeCategory;
        el.toolsContainer.innerHTML = renderSwipeDeckSection(
          catLabel,
          t('swipeHint'),
          filtered,
          'filtered'
        );
        bindDeckCarouselControls();
      } else {
        el.toolsContainer.innerHTML = `
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
            ${filtered.map((item) => renderToolCard(item, false)).join('')}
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
          const tool = TOOLS_DATA.find((item) => item.id === btn.getAttribute('data-instant-copy'));
          if (tool) copyPromptText(getLocalizedTool(tool).prompt, btn);
        });
      });

      el.toolsContainer.querySelectorAll('.card-body-trigger').forEach((area) => {
        area.addEventListener('click', (e) => {
          e.stopPropagation();
          const tool = TOOLS_DATA.find((item) => item.id === area.getAttribute('data-details-id'));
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
     * 7. MODAL & CLIPBOARD ACTIONS
     * ========================================================================= */
    function updateModalBookmarkButton(toolId) {
      if (!el.modalBookmarkBtn) return;
      const isSaved = savedIds.has(toolId);
      el.modalBookmarkBtn.className = isSaved
        ? 'w-8 h-8 rounded-lg bg-amber-500/15 border border-amber-500/35 text-amber-300 flex items-center justify-center transition-colors'
        : 'w-8 h-8 rounded-lg bg-zinc-900 hover:bg-zinc-800 border border-white/10 text-zinc-400 flex items-center justify-center transition-colors';
    }

    function openToolModal(baseTool, skipHaptic = false) {
      if (!el.promptModal || !baseTool) return;
      if (!skipHaptic) haptic('light');
      activeModalTool = baseTool;
      const tool = getLocalizedTool(baseTool);

      if (el.modalIcon) el.modalIcon.textContent = tool.icon;
      if (el.modalTitle) el.modalTitle.textContent = tool.name;
      if (el.modalPricing) {
        el.modalPricing.textContent = tool.pricing;
        el.modalPricing.className = `text-[10px] font-medium px-2 py-0.5 rounded-md ${getPricingBadgeStyle(tool.pricing)}`;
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
            <span class="text-zinc-500 font-medium">—</span>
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

    function showToast(msg) {
      if (!el.toast || !el.toastMessage) return;
      clearTimeout(toastTimeout);
      el.toastMessage.textContent = msg || t('toastCopied');
      el.toast.classList.remove('hidden', 'toast-animate');
      void el.toast.offsetWidth;
      el.toast.classList.add('toast-animate');
      toastTimeout = setTimeout(() => {
        el.toast.classList.add('hidden');
        el.toast.classList.remove('toast-animate');
      }, 2000);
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
          showToast(t('toastCopied'));
          return;
        }
      } catch (_) {}

      if (navigator.clipboard?.writeText) {
        navigator.clipboard
          .writeText(text)
          .then(() => {
            haptic('success');
            showToast(t('toastCopied'));
          })
          .catch(() => showToast(t('toastCopyFallback')));
      }
    }

    /* =========================================================================
     * 8. UI SYNC, EVENTS & STARTUP
     * ========================================================================= */
    function syncFreeOnlyUI() {
      if (!el.freeOnlyToggle || !el.freeOnlyTrack || !el.freeOnlyThumb) return;
      el.freeOnlyToggle.setAttribute('aria-checked', String(freeOnly));
      el.freeOnlyToggle.className = freeOnly
        ? 'shrink-0 inline-flex items-center gap-2 px-2.5 py-2 rounded-xl text-xs font-medium border transition-colors bg-emerald-500/10 text-emerald-300 border-emerald-500/30 whitespace-nowrap'
        : 'shrink-0 inline-flex items-center gap-2 px-2.5 py-2 rounded-xl text-xs font-medium border transition-colors bg-zinc-900/90 text-zinc-300 border-white/[0.08] hover:border-white/15 whitespace-nowrap';
      el.freeOnlyTrack.className = freeOnly
        ? 'relative inline-flex h-4 w-7 items-center rounded-full bg-emerald-400 transition-colors shrink-0'
        : 'relative inline-flex h-4 w-7 items-center rounded-full bg-zinc-700 transition-colors shrink-0';
      el.freeOnlyThumb.className = freeOnly
        ? 'inline-block h-3 w-3 transform rounded-full bg-zinc-950 transition-transform translate-x-3.5'
        : 'inline-block h-3 w-3 transform rounded-full bg-white transition-transform translate-x-0.5';
    }

    function syncViewModeUI() {
      const isDeck = viewMode === 'deck';
      if (el.viewDeckBtn) {
        el.viewDeckBtn.className = isDeck
          ? 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md text-[11px] font-medium transition-colors bg-zinc-100 text-zinc-950'
          : 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md text-[11px] font-medium transition-colors text-zinc-400 hover:text-zinc-200';
      }
      if (el.viewGridBtn) {
        el.viewGridBtn.className = !isDeck
          ? 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md text-[11px] font-medium transition-colors bg-zinc-100 text-zinc-950'
          : 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-md text-[11px] font-medium transition-colors text-zinc-400 hover:text-zinc-200';
      }
      if (el.swipeHintLabel) {
        el.swipeHintLabel.textContent = isDeck ? t('swipeHint') : t('gridHint');
      }
    }

    el.langRuBtn?.addEventListener('click', () => setLanguage('ru'));
    el.langEnBtn?.addEventListener('click', () => setLanguage('en'));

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
      if (activeModalTool) copyPromptText(getLocalizedTool(activeModalTool).prompt, el.quickCopyBtn);
    });

    el.modalCopyBtn?.addEventListener('click', () => {
      if (activeModalTool) copyPromptText(getLocalizedTool(activeModalTool).prompt, el.modalCopyBtn);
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

    // Immediate startup render
    function initApp() {
      syncStaticTexts();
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
