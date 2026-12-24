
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
              violet: '#8B5CF6',
              tg: '#2AABEE',
            },
          },
        },
      },
    };
  </script>

  <style>
    /* Hide scrollbars on horizontal filter rails */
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
        opacity: 0.75;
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

    /* Cyber glass card with subtle gradient border */
    .cyber-card {
      position: relative;
      background: linear-gradient(160deg, rgba(17, 24, 39, 0.9) 0%, rgba(11, 16, 29, 0.96) 100%);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(148, 163, 184, 0.14);
      transition: transform 0.18s ease, border-color 0.22s ease, box-shadow 0.22s ease;
    }

    .cyber-card:hover {
      border-color: rgba(0, 229, 255, 0.4);
      box-shadow: 0 10px 30px -10px rgba(0, 229, 255, 0.18), 0 4px 16px -6px rgba(139, 92, 246, 0.22);
    }

    .cyber-card:active {
      transform: scale(0.992);
    }

    /* Featured spotlight gradient border */
    .spotlight-box {
      background:
        linear-gradient(145deg, rgba(13, 19, 34, 0.97), rgba(9, 13, 24, 0.99)) padding-box,
        linear-gradient(125deg, rgba(0, 229, 255, 0.65), rgba(139, 92, 246, 0.65), rgba(0, 229, 255, 0.25)) border-box;
      border: 1px solid transparent;
      box-shadow: 0 12px 32px -12px rgba(0, 229, 255, 0.22);
    }

    /* Primary cyber gradient button */
    .btn-cyber-primary {
      background: linear-gradient(135deg, #00E5FF 0%, #3B82F6 48%, #8B5CF6 100%);
      box-shadow: 0 6px 20px -6px rgba(139, 92, 246, 0.55);
      transition: filter 0.18s ease, transform 0.15s ease;
    }

    .btn-cyber-primary:hover {
      filter: brightness(1.08);
    }

    .btn-cyber-primary:active {
      transform: scale(0.97);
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
        transform: translate(-50%, 14px) scale(0.95);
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
    <div class="ambient-glow absolute -top-20 right-1/5 w-72 h-72 rounded-full bg-[#8B5CF6]/18 blur-[95px]" style="animation-delay: -4s;"></div>
  </div>

  <!-- Main App Wrapper -->
  <div class="relative z-10 w-full max-w-2xl mx-auto px-4 pt-4 pb-28 overflow-x-hidden">

    <!-- Header -->
    <header class="mb-4 flex items-center justify-between gap-2.5">
      <div class="flex items-center gap-3 min-w-0 flex-1">
        <!-- Custom Geometric Neural Node Emblem -->
        <div class="relative w-12 h-12 rounded-2xl bg-[#0D1322] border border-[#00E5FF]/40 flex items-center justify-center shadow-[0_0_22px_-4px_rgba(0,229,255,0.4)] shrink-0">
          <svg class="w-7 h-7" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <linearGradient id="neuralGrad" x1="8" y1="8" x2="56" y2="56" gradientUnits="userSpaceOnUse">
                <stop offset="0%" stop-color="#00E5FF" />
                <stop offset="55%" stop-color="#3B82F6" />
                <stop offset="100%" stop-color="#8B5CF6" />
              </linearGradient>
            </defs>
            <polygon points="32,6 54,19 54,45 32,58 10,45 10,19" stroke="url(#neuralGrad)" stroke-width="2.2" fill="none" />
            <line x1="32" y1="6" x2="32" y2="58" stroke="url(#neuralGrad)" stroke-width="1.4" opacity="0.7" />
            <line x1="10" y1="19" x2="54" y2="45" stroke="url(#neuralGrad)" stroke-width="1.4" opacity="0.7" />
            <line x1="54" y1="19" x2="10" y2="45" stroke="url(#neuralGrad)" stroke-width="1.4" opacity="0.7" />
            <polygon points="32,17 44,25 44,39 32,47 20,39 20,25" stroke="url(#neuralGrad)" stroke-width="1.5" fill="none" opacity="0.85" />
            <circle cx="32" cy="6" r="3.2" fill="#00E5FF" />
            <circle cx="54" cy="19" r="3" fill="#38BDF8" />
            <circle cx="54" cy="45" r="3.2" fill="#8B5CF6" />
            <circle cx="32" cy="58" r="3.2" fill="#7C3AED" />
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
              8 tools
            </span>
          </div>
          <p class="text-[11px] sm:text-xs text-slate-400 leading-snug mt-0.5">
            Daily AI tools &amp; copy-paste Shorts prompts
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

    <!-- Sticky Search & Filter Bar -->
    <div class="sticky top-0 z-30 -mx-4 px-4 pt-2 pb-2.5 bg-[#070B14]/92 backdrop-blur-xl border-b border-slate-800/70 mb-4">
      <!-- Single-Row Search Input + Free Only Toggle Switch -->
      <div class="flex items-center gap-2 mb-2.5 min-w-0">
        <div class="relative flex-1 min-w-0">
          <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none text-slate-400">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
          </div>
          <input
            id="searchInput"
            type="text"
            placeholder="Search AI tool, prompt, or task..."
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

      <!-- Horizontally Scrollable Category Pills with Live Counts -->
      <div id="categoryFilters" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-0.5">
        <!-- Category pills rendered by JS -->
      </div>
    </div>

    <!-- Tools Grid (Single Column on Mobile) -->
    <main id="toolsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3.5">
      <!-- Tool cards rendered immediately by JS -->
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

  <!-- Tool Details & Full English Prompt Modal -->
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
              <span id="modalViralTag" class="hidden text-[11px] font-semibold px-2 py-0.5 rounded-full bg-[#8B5CF6]/15 text-purple-300 border border-[#8B5CF6]/35"></span>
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
     * 1. CONFIGURATION & STARTER TOOLS DATA (8 TOOLS)
     * ========================================================================= */
    const TELEGRAM_CHANNEL_URL = 'https://t.me/AI_Tools_Stack';

    const CATEGORIES = [
      { id: 'All', label: 'All', icon: '' },
      { id: 'Trending', label: 'Trending', icon: '🔥' },
      { id: 'Video', label: 'Video', icon: '🎬' },
      { id: 'Writing', label: 'Writing', icon: '✍️' },
      { id: 'Images', label: 'Images', icon: '🎨' },
      { id: 'Audio', label: 'Audio', icon: '🎙️' },
      { id: 'Automation', label: 'Automation', icon: '⚡' },
      { id: 'Saved', label: 'Saved', icon: '★' },
    ];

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
        proTip: 'Filter clips with a Viral Score above 85, set caption layout to 1–3 words per line, and trim the first 1.5s of silence.',
        prompt: `Act as a viral YouTube Shorts editor. Analyze the video transcript below and extract the 5 highest-retention 30-second segments.

For each clip provide:
1. Hook Line (first 3 seconds that stop the scroll)
2. On-Screen Title (max 5 words, high curiosity)
3. Cut Trigger (exact sentence where the clip should end so viewers replay)`,
        affiliateUrl: 'https://www.opus.pro/?ref=YOUR_AFFILIATE_ID',
      },
      {
        id: 'elevenlabs',
        name: 'ElevenLabs',
        icon: '🎙️',
        pricing: 'Freemium',
        isFree: true,
        trending: true,
        featured: false,
        viralTag: 'Best AI Voice',
        categories: ['Audio', 'Trending'],
        tags: ['voiceover', 'voice cloning', 'faceless', 'tts'],
        description: 'Ultra-realistic AI voiceovers & voice cloning for faceless YouTube Shorts, reels, and storytelling.',
        proTip: 'Use "Eleven Multilingual v2" or "Turbo v2.5", drop Stability to ~40%, and add short line breaks for natural breathing pauses.',
        prompt: `[Delivery: Fast-paced, confident creator tone — no robotic pauses]

"Most creators spend four hours editing a single Short. Here is how to get studio-grade voiceovers in twenty seconds using AI."

(0.3s beat)

"Paste your script, choose a natural voice preset, and export crisp audio ready for CapCut."`,
        affiliateUrl: 'https://elevenlabs.io/?from=YOUR_AFFILIATE_ID',
      },
      {
        id: 'midjourney-flux',
        name: 'Midjourney / Flux Studio',
        icon: '🎨',
        pricing: 'Freemium',
        isFree: true,
        trending: false,
        featured: false,
        viralTag: 'High-CTR Visuals',
        categories: ['Images'],
        tags: ['midjourney', 'flux', 'thumbnails', 'photorealistic'],
        description: 'Generate photorealistic thumbnails, glowing cyber visuals, and scroll-stopping b-roll in seconds.',
        proTip: 'Use --ar 9:16 for vertical Shorts b-roll or --ar 16:9 for YouTube thumbnails. Keep lighting and lens terms explicit.',
        prompt: `Ultra-clean dark futuristic desk setup, glowing cyan and violet holographic AI dashboard floating in mid-air, dramatic rim lighting, shallow depth of field, shot on 35mm f/1.4 lens, hyper-detailed commercial photography, no text --ar 9:16 --v 6.1`,
        affiliateUrl: 'https://www.midjourney.com/?ref=YOUR_AFFILIATE_ID',
      },
      {
        id: 'claude-chatgpt-hooks',
        name: 'Claude / ChatGPT Hooks',
        icon: '✍️',
        pricing: 'Free',
        isFree: true,
        trending: true,
        featured: false,
        viralTag: 'Viral Scripts',
        categories: ['Writing', 'Trending'],
        tags: ['claude', 'chatgpt', 'hooks', 'scriptwriter'],
        description: 'Write scroll-stopping 3-second hooks and tight 40-second Shorts scripts engineered for high retention.',
        proTip: 'Never ask for a full script in one prompt. Generate 10 hooks first, pick the sharpest curiosity gap, then write the body.',
        prompt: `You are an elite YouTube Shorts strategist in the AI & tech niche.
Write 5 scroll-stopping 3-second hooks for a 40-second Short about [INSERT AI TOOL & RESULT].

Strict Rules:
- Under 12 words per hook
- Open with a bold contrast, time saved, or hidden mistake
- 6th-grade reading level, zero fluff or "In this video..." intros.`,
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
        categories: ['Automation', 'Writing'],
        tags: ['research', 'citations', 'fact-check', 'search'],
        description: 'Deep web research with real-time cited sources—find trends and verify facts 10x faster than Google.',
        proTip: 'Use Pro Search with Social/Reddit focus to uncover real creator pain points you can turn into viral Shorts topics.',
        prompt: `Research the top 5 workflows people are using [INSERT AI TOOL] for right now in 2026.
Give me:
1. One-sentence summary of each workflow
2. Real time/money saved
3. Direct source links so I can verify every claim.`,
        affiliateUrl: 'https://www.perplexity.ai/?ref=YOUR_AFFILIATE_ID',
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
        description: 'Auto-captions, instant background removal, and smart auto-reframing for vertical video in 1 click.',
        proTip: 'Use bold sans-serif captions centered at eye level with cyan or yellow active-word highlights and a 2px dark outline.',
        prompt: `CapCut High-Retention Shorts Checklist:
1. Auto-Cut: Remove all pauses longer than 0.2s
2. Captions: Max 2–3 words per line, bold font, center-screen
3. Pacing: Add subtle 105% zoom punch-in every 3.5 seconds
4. Audio Mix: Voice at 0dB, background beat ducked to -24dB
5. Loop Ending: Cut final frame mid-motion into opening frame.`,
        affiliateUrl: 'https://www.capcut.com/?ref=YOUR_AFFILIATE_ID',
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
        categories: ['Automation'],
        tags: ['make', 'workflows', 'no-code', 'telegram bot'],
        description: 'Connect AI models, Google Sheets, and Telegram visually to automate repetitive content workflows without code.',
        proTip: 'Start with a 3-module scenario: Google Sheets Trigger → OpenAI/Claude Formatter → Auto-post directly to Telegram.',
        prompt: `Build a 4-step Make.com automation blueprint:
1. Trigger: Watch new rows in Google Sheets (Columns: Tool Name, URL, Short Note)
2. AI Module: Rewrite note into a punchy 2-line Telegram post + 3 bullet takeaways
3. Router: Format Markdown cleanly with CTA link
4. Telegram Bot Module: Publish to channel & mark row "Published".`,
        affiliateUrl: 'https://www.make.com/en/register?pc=YOUR_AFFILIATE_ID',
      },
      {
        id: 'suno-ai',
        name: 'Suno AI',
        icon: '🎵',
        pricing: 'Freemium',
        isFree: true,
        trending: false,
        featured: false,
        viralTag: 'Copyright-Safe',
        categories: ['Audio'],
        tags: ['suno', 'music', 'background beat', 'royalty-free'],
        description: 'Generate custom, copyright-safe background music & clean tech beats from a simple text prompt.',
        proTip: 'Always enable "Instrumental" mode when generating Shorts background tracks so vocals never clash with your narration.',
        prompt: `Instrumental only. Clean futuristic tech lo-fi beat, soft ambient synth pads, crisp minimal electronic percussion, 96 BPM, focused and modern creator vibe, smooth loopable background music for a YouTube Short tutorial.`,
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
      renderTools();
      if (activeModalTool && activeModalTool.id === id) {
        updateModalBookmarkButton(id);
      }
    }

    let activeCategory = 'All';
    let freeOnly = false;
    let searchQuery = '';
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
      categoryFilters: document.getElementById('categoryFilters'),
      toolsGrid: document.getElementById('toolsGrid'),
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
      return 'bg-[#8B5CF6]/15 text-purple-300 border border-[#8B5CF6]/35';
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
          <div class="flex items-center justify-between gap-2 mb-3.5">
            <span class="inline-flex items-center gap-2 text-[11px] font-extrabold uppercase tracking-wider text-[#00E5FF]">
              <span class="w-2 h-2 rounded-full bg-[#00E5FF] shadow-[0_0_8px_#00E5FF] animate-pulse"></span>
              Trending from Latest Short
            </span>
            <span class="text-[11px] font-semibold px-2.5 py-0.5 rounded-full ${getPricingBadgeStyle(featured.pricing)} shrink-0">
              ${featured.pricing}
            </span>
          </div>

          <div class="flex items-center gap-3.5 mb-4">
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

      const copyBtn = el.spotlightSection.querySelector('[data-spotlight-copy]');
      if (copyBtn) {
        copyBtn.addEventListener('click', () => copyPromptText(featured.prompt));
      }

      const openLink = el.spotlightSection.querySelector('.spotlight-open-link');
      if (openLink) {
        openLink.addEventListener('click', (e) => {
          if (tg?.openLink) {
            e.preventDefault();
            openExternalUrl(featured.affiliateUrl);
          } else {
            haptic('light');
          }
        });
      }
    }

    function renderCategories() {
      if (!el.categoryFilters) return;
      el.categoryFilters.innerHTML = CATEGORIES.map((cat) => {
        const isActive = cat.id === activeCategory;
        const count = getCategoryCount(cat.id);
        const activeClasses =
          'bg-gradient-to-r from-[#00E5FF]/25 to-[#8B5CF6]/25 text-white border-[#00E5FF]/65 shadow-sm shadow-cyan-500/15';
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
          renderTools();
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
          ...tool.categories,
          ...tool.tags,
        ]
          .join(' ')
          .toLowerCase();

        return searchable.includes(q);
      });
    }

    function renderTools() {
      if (!el.toolsGrid) return;
      const filtered = getFilteredTools();
      if (el.toolsCountBadge) {
        el.toolsCountBadge.textContent = `${filtered.length} ${filtered.length === 1 ? 'tool' : 'tools'}`;
      }

      if (filtered.length === 0) {
        el.toolsGrid.innerHTML = '';
        el.emptyState?.classList.remove('hidden');
        return;
      }

      el.emptyState?.classList.add('hidden');
      el.toolsGrid.innerHTML = filtered
        .map((tool) => {
          const isSaved = savedIds.has(tool.id);
          const primaryCategory = tool.categories.find((c) => c !== 'Trending') || tool.categories[0];

          return `
            <article class="cyber-card rounded-2xl p-4 flex flex-col justify-between min-w-0">
              <div class="cursor-pointer card-body-trigger" data-details-id="${tool.id}">
                <!-- Top Badges & Bookmark Star -->
                <div class="flex items-start justify-between gap-2 mb-3.5">
                  <div class="flex items-center gap-1.5 flex-wrap min-w-0">
                    <span class="text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-slate-800/90 text-slate-300 border border-slate-700/75">
                      ${primaryCategory}
                    </span>
                    <span class="text-[11px] font-semibold px-2.5 py-0.5 rounded-full ${getPricingBadgeStyle(tool.pricing)}">
                      ${tool.pricing}
                    </span>
                    ${
                      tool.viralTag
                        ? `<span class="text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-[#8B5CF6]/15 text-purple-300 border border-[#8B5CF6]/35">${tool.viralTag}</span>`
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
                <div class="flex items-start gap-3.5 mb-4">
                  <div class="w-12 h-12 rounded-xl bg-slate-800/90 border border-slate-700/80 flex items-center justify-center text-2xl shrink-0">
                    ${tool.icon}
                  </div>
                  <div class="min-w-0 flex-1">
                    <h3 class="text-base sm:text-lg font-extrabold text-white tracking-tight leading-tight">${tool.name}</h3>
                    <p class="text-xs text-slate-300 leading-relaxed mt-1 break-words">
                      ${tool.description}
                    </p>
                  </div>
                </div>
              </div>

              <!-- Card Action Row: Equal Side-by-Side Buttons -->
              <div class="grid grid-cols-2 gap-2.5 mt-auto">
                <button
                  type="button"
                  data-instant-copy="${tool.id}"
                  class="instant-copy-btn flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl bg-[#0D1526] hover:bg-slate-800 border border-slate-700/90 text-white text-xs sm:text-sm font-semibold transition-colors whitespace-nowrap"
                >
                  <svg class="w-4 h-4 text-slate-300 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
                  </svg>
                  <span>Copy Prompt</span>
                </button>

                <a
                  href="${tool.affiliateUrl}"
                  data-open-url="${tool.affiliateUrl}"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="open-tool-link flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl btn-cyber-primary text-white text-xs sm:text-sm font-bold whitespace-nowrap"
                >
                  <span>Open Tool</span>
                  <span>↗</span>
                </a>
              </div>
            </article>
          `;
        })
        .join('');

      attachCardListeners();
    }

    function attachCardListeners() {
      el.toolsGrid.querySelectorAll('.save-btn').forEach((btn) => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          toggleSaveTool(btn.getAttribute('data-save-id'));
        });
      });

      el.toolsGrid.querySelectorAll('.instant-copy-btn').forEach((btn) => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          const tool = TOOLS_DATA.find((t) => t.id === btn.getAttribute('data-instant-copy'));
          if (tool) copyPromptText(tool.prompt);
        });
      });

      el.toolsGrid.querySelectorAll('.card-body-trigger').forEach((area) => {
        area.addEventListener('click', () => {
          const tool = TOOLS_DATA.find((t) => t.id === area.getAttribute('data-details-id'));
          if (tool) openToolModal(tool);
        });
      });

      el.toolsGrid.querySelectorAll('.open-tool-link').forEach((link) => {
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
      el.toast.classList.add('toast-animate');
      toastTimeout = setTimeout(() => {
        el.toast.classList.add('hidden');
        el.toast.classList.remove('toast-animate');
      }, 2100);
    }

    function copyPromptText(text) {
      if (!text) return;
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

    el.searchInput?.addEventListener('input', (e) => {
      searchQuery = e.target.value || '';
      el.clearSearchBtn?.classList.toggle('hidden', !searchQuery);
      renderTools();
    });

    el.clearSearchBtn?.addEventListener('click', () => {
      searchQuery = '';
      if (el.searchInput) el.searchInput.value = '';
      el.clearSearchBtn.classList.add('hidden');
      renderTools();
      el.searchInput?.focus();
    });

    el.freeOnlyToggle?.addEventListener('click', () => {
      haptic('light');
      freeOnly = !freeOnly;
      syncFreeOnlyUI();
      renderCategories();
      renderTools();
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
      renderTools();
    });

    el.closeModalBtn?.addEventListener('click', closeToolModal);
    el.modalBackdrop?.addEventListener('click', closeToolModal);

    el.modalBookmarkBtn?.addEventListener('click', () => {
      if (activeModalTool) toggleSaveTool(activeModalTool.id);
    });

    el.quickCopyBtn?.addEventListener('click', () => {
      if (activeModalTool) copyPromptText(activeModalTool.prompt);
    });

    el.modalCopyBtn?.addEventListener('click', () => {
      if (activeModalTool) copyPromptText(activeModalTool.prompt);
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

    // Render immediately on page load so all 8 tools and spotlight appear right away
    function initApp() {
      syncFreeOnlyUI();
      renderSpotlight();
      renderCategories();
      renderTools();
    }

    initApp();
  </script>
</body>
</html>
