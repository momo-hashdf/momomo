<!DOCTYPE html>
<html lang="ar" dir="rtl" data-theme="white">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ارتقِ — حيثُ تُطوى الصفحاتُ لتفتحَ آفاقَ الروح</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Amiri, Aref Ruqaa & Tajawal -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Aref+Ruqaa:wght@400;700&family=Tajawal:wght@300;400;500;700;800&display=swap"
    rel="stylesheet"
  />

  <style>
    /* ==========================================================================
       Theme Design Tokens: White (Classic), Parchment (Light Yellow), Night (Black)
       ========================================================================== */
    :root {
      --bg-app: #f3f0e8;
      --bg-app-accent:
        radial-gradient(circle at 18% 18%, rgba(159, 122, 45, 0.09), transparent 45%),
        radial-gradient(circle at 82% 82%, rgba(28, 68, 58, 0.07), transparent 45%);
      --paper-bg: #fffdf9;
      --paper-back: #f5efe3;
      --paper-edge: #e8e0cf;
      --cover-bg: #18342e;
      --cover-ink: #f3dfb3;
      --ink-primary: #1a1f1c;
      --ink-secondary: #4a544e;
      --ink-muted: #727c76;
      --accent: #9a7428;
      --accent-soft: rgba(154, 116, 40, 0.13);
      --border-ornament: rgba(154, 116, 40, 0.45);
      --surface-card: #ffffff;
      --surface-border: rgba(26, 31, 28, 0.1);
      --shadow-book: 0 30px 65px -18px rgba(20, 24, 21, 0.28), 0 8px 22px -10px rgba(20, 24, 21, 0.16);
      --flip-shadow: rgba(20, 22, 20, 0.24);
      --danger: #b91c1c;
      --success: #15803d;
    }

    [data-theme="parchment"] {
      --bg-app: #eadcb9;
      --bg-app-accent:
        radial-gradient(circle at 15% 25%, rgba(139, 94, 42, 0.14), transparent 50%),
        radial-gradient(circle at 85% 75%, rgba(168, 124, 58, 0.12), transparent 50%);
      --paper-bg: #fbf0cf;
      --paper-back: #efdfb3;
      --paper-edge: #e2ce9b;
      --cover-bg: #462d1a;
      --cover-ink: #f6e3b8;
      --ink-primary: #332112;
      --ink-secondary: #5c402a;
      --ink-muted: #7c5e44;
      --accent: #8a561e;
      --accent-soft: rgba(138, 86, 30, 0.15);
      --border-ornament: rgba(138, 86, 30, 0.5);
      --surface-card: #fdf5de;
      --surface-border: rgba(51, 33, 18, 0.14);
      --shadow-book: 0 30px 70px -20px rgba(51, 33, 18, 0.38), 0 8px 24px -10px rgba(51, 33, 18, 0.22);
      --flip-shadow: rgba(51, 33, 18, 0.28);
    }

    [data-theme="night"] {
      --bg-app: #0c0e10;
      --bg-app-accent:
        radial-gradient(circle at 20% 20%, rgba(201, 169, 106, 0.08), transparent 45%),
        radial-gradient(circle at 80% 80%, rgba(201, 169, 106, 0.05), transparent 45%);
      --paper-bg: #17191c;
      --paper-back: #111315;
      --paper-edge: #0d0f11;
      --cover-bg: #0f1114;
      --cover-ink: #d7b777;
      --ink-primary: #ece6d8;
      --ink-secondary: #bab2a2;
      --ink-muted: #8c8475;
      --accent: #c9a96a;
      --accent-soft: rgba(201, 169, 106, 0.16);
      --border-ornament: rgba(201, 169, 106, 0.44);
      --surface-card: #15171a;
      --surface-border: rgba(236, 230, 216, 0.12);
      --shadow-book: 0 32px 75px -15px rgba(0, 0, 0, 0.85), 0 0 0 1px rgba(201, 169, 106, 0.18);
      --flip-shadow: rgba(0, 0, 0, 0.72);
    }

    /* ==========================================================================
       Base Styles & Typography
       ========================================================================== */
    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: "Tajawal", sans-serif;
      background-color: var(--bg-app);
      background-image: var(--bg-app-accent);
      color: var(--ink-primary);
      transition: background-color 0.45s ease, color 0.45s ease;
      overflow-x: hidden;
    }

    .font-literary { font-family: "Amiri", serif; }
    .font-calligraphy { font-family: "Aref Ruqaa", serif; }

    .protected-story {
      user-select: none;
      -webkit-user-select: none;
      -moz-user-select: none;
      -ms-user-select: none;
    }

    .theme-surface {
      background-color: var(--surface-card);
      border-color: var(--surface-border);
      transition: background-color 0.45s ease, border-color 0.45s ease, color 0.45s ease;
    }

    .accent-text { color: var(--accent); }
    .accent-bg-soft { background-color: var(--accent-soft); color: var(--accent); }
    .muted-text { color: var(--ink-muted); }
    .secondary-text { color: var(--ink-secondary); }

    /* ==========================================================================
       Realistic 3D Page-Flip Book Stage (RTL)
       ========================================================================== */
    .book-stage {
      perspective: 2500px;
      position: relative;
      width: 100%;
      max-width: 920px;
      margin: 0 auto;
    }

    .book-shell {
      position: relative;
      width: 100%;
      min-height: 600px;
      border-radius: 18px;
      box-shadow: var(--shadow-book);
      background-color: var(--paper-back);
      border: 1px solid var(--border-ornament);
      transform-style: preserve-3d;
      will-change: transform, box-shadow;
      transition: transform 1.05s cubic-bezier(0.22, 1, 0.36, 1),
                  box-shadow 0.85s cubic-bezier(0.22, 1, 0.36, 1),
                  border-color 0.45s ease,
                  background-color 0.45s ease;
    }

    @media (max-width: 767px) {
      .book-shell { min-height: 760px; }
    }

    /* Spine depth crease on the right edge (RTL binding) */
    .book-shell::before {
      content: "";
      position: absolute;
      top: 0; bottom: 0; right: 0;
      width: 30px;
      background: linear-gradient(to left, rgba(0, 0, 0, 0.22), rgba(0, 0, 0, 0.05) 55%, transparent);
      border-radius: 0 18px 18px 0;
      pointer-events: none;
      z-index: 45;
    }

    /* Stacked paper edge illusion on the left side */
    .book-shell::after {
      content: "";
      position: absolute;
      top: 7px; bottom: 7px; left: -7px;
      width: 7px;
      border-radius: 6px 0 0 6px;
      background: repeating-linear-gradient(
        to left,
        var(--paper-edge) 0px,
        var(--paper-edge) 1px,
        var(--paper-bg) 1px,
        var(--paper-bg) 2.5px
      );
      box-shadow: -3px 0 9px rgba(0, 0, 0, 0.16);
      pointer-events: none;
      transition: opacity 0.4s ease;
    }

    .book-shell.is-folded {
      transform: rotateY(-12deg) rotateX(1.5deg) scale(0.955);
      box-shadow: 0 38px 75px -20px rgba(0, 0, 0, 0.42), 0 10px 26px -12px rgba(0, 0, 0, 0.24);
    }

    .book-shell.is-folded::after { opacity: 0.16; }

    /* Individual 3D Sheet */
    .book-sheet {
      position: absolute;
      inset: 0;
      transform-origin: right center;
      transform-style: preserve-3d;
      transition: transform 1.05s cubic-bezier(0.32, 0.72, 0, 1),
                  box-shadow 1.05s cubic-bezier(0.32, 0.72, 0, 1);
      border-radius: 17px;
      will-change: transform, box-shadow;
    }

    .book-sheet.is-flipped {
      transform: rotateY(180deg);
      pointer-events: none;
    }

    .book-sheet.is-flipping {
      box-shadow: -28px 0 54px -12px var(--flip-shadow);
    }

    .book-shell.is-folded::after { opacity: 0.2; }

    /* Individual 3D Sheet */
    .book-sheet {
      position: absolute;
      inset: 0;
      transform-origin: right center;
      transform-style: preserve-3d;
      transition: transform 0.95s cubic-bezier(0.645, 0.045, 0.355, 1), box-shadow 0.95s ease;
      border-radius: 17px;
      will-change: transform;
    }

    .book-sheet.is-flipped {
      transform: rotateY(180deg);
      pointer-events: none;
    }

    .book-sheet.is-flipping {
      box-shadow: -24px 0 46px -10px var(--flip-shadow);
    }

    /* Front & Back Faces */
    .sheet-face {
      position: absolute;
      inset: 0;
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
      border-radius: 17px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 1.4rem 1.15rem;
      background-color: var(--paper-bg);
      color: var(--ink-primary);
      transition: background-color 0.45s ease, color 0.45s ease;
    }

    @media (min-width: 768px) {
      .sheet-face { padding: 2.3rem 2.9rem 1.9rem; }
    }

    /* Dynamic curvature shadow during flip */
    .sheet-face::before {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(
        to left,
        rgba(0, 0, 0, 0.16) 0%,
        rgba(0, 0, 0, 0.02) 14%,
        rgba(255, 255, 255, 0.08) 48%,
        rgba(0, 0, 0, 0.07) 100%
      );
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.65s ease;
      z-index: 5;
    }

    .book-sheet.is-flipping .sheet-face::before,
    .book-sheet.is-flipped .sheet-face::before {
      opacity: 0.78;
    }

    .sheet-back {
      transform: rotateY(180deg);
      background-color: var(--paper-back);
      border-right: 1px solid var(--border-ornament);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Clickable page edge zones */
    .edge-flip-zone {
      position: absolute;
      top: 0; bottom: 0;
      width: 52px;
      z-index: 15;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      opacity: 0;
      transition: opacity 0.25s ease;
    }

    .edge-flip-zone:hover { opacity: 1; }
    .edge-flip-left {
      left: 0;
      background: linear-gradient(to right, var(--accent-soft), transparent);
      border-radius: 17px 0 0 17px;
    }
    .edge-flip-right {
      right: 0;
      background: linear-gradient(to left, var(--accent-soft), transparent);
      border-radius: 0 17px 17px 0;
    }

    /* Luxury Closed Cover Overlay */
    .book-cover-overlay {
      position: absolute;
      inset: 0;
      z-index: 60;
      background: linear-gradient(145deg, var(--cover-bg), color-mix(in srgb, var(--cover-bg) 80%, black));
      color: var(--cover-ink);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 2rem;
      text-align: center;
      transform-origin: right center;
      transform-style: preserve-3d;
      transform: rotateY(-112deg);
      opacity: 0;
      pointer-events: none;
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
      will-change: transform, opacity;
      transition: transform 1.05s cubic-bezier(0.22, 1, 0.36, 1),
                  opacity 0.65s cubic-bezier(0.22, 1, 0.36, 1);
      border-radius: 17px;
      border: 2px solid var(--border-ornament);
    }

    .book-shell.is-folded .book-cover-overlay {
      transform: rotateY(0deg);
      opacity: 1;
      pointer-events: auto;
    }

    /* Ornate Inner Frame */
    .ornate-inner-frame {
      position: relative;
      border: 1px solid var(--border-ornament);
      border-radius: 12px;
      padding: 1.35rem 1.15rem;
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    @media (min-width: 768px) {
      .ornate-inner-frame { padding: 2rem 2.25rem; }
    }

    .ornate-inner-frame::after {
      content: "";
      position: absolute;
      inset: 6px;
      border: 1px dashed var(--border-ornament);
      border-radius: 8px;
      opacity: 0.42;
      pointer-events: none;
    }

    /* Corner SVG Ornaments */
    .corner-ornament {
      position: absolute;
      width: 28px; height: 28px;
      color: var(--accent);
      opacity: 0.88;
      pointer-events: none;
    }
    .corner-tr { top: -2px; right: -2px; }
    .corner-tl { top: -2px; left: -2px; transform: scaleX(-1); }
    .corner-br { bottom: -2px; right: -2px; transform: scaleY(-1); }
    .corner-bl { bottom: -2px; left: -2px; transform: scale(-1, -1); }

    /* Minimalist Ink Sketch Container */
    .sketch-box {
      border: 1px solid var(--border-ornament);
      border-radius: 10px;
      padding: 1rem;
      background-color: color-mix(in srgb, var(--paper-bg) 94%, var(--accent) 6%);
      color: var(--ink-primary);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      transition: background-color 0.45s ease, border-color 0.45s ease, color 0.45s ease;
    }

    /* Active Pill & Tab */
    .theme-pill.active,
    .page-tab.active {
      background-color: var(--accent);
      color: #ffffff;
      border-color: var(--accent);
      box-shadow: 0 6px 16px -6px rgba(0, 0, 0, 0.32);
    }

    [data-theme="night"] .theme-pill.active,
    [data-theme="night"] .page-tab.active {
      color: #141517;
    }

    /* Toast Notification */
    #toast {
      position: fixed;
      bottom: 24px; left: 50%;
      transform: translateX(-50%) translateY(90px);
      opacity: 0;
      z-index: 120;
      transition: all 0.35s cubic-bezier(0.22, 1, 0.36, 1);
      pointer-events: none;
      max-width: 92vw;
    }
    #toast.show {
      transform: translateX(-50%) translateY(0);
      opacity: 1;
    }

    ::-webkit-scrollbar { width: 8px; }
    ::-webkit-scrollbar-track { background: var(--bg-app); }
    ::-webkit-scrollbar-thumb { background: var(--border-ornament); border-radius: 999px; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- ======================================================================
       HEADER: Brand Logo (Open Book + Quill + Star), Title & Paper Color Switcher
       ====================================================================== -->
  <header class="w-full max-w-5xl mx-auto px-4 pt-6 pb-4 sm:pt-8 sm:pb-6">
    <div class="flex flex-col md:flex-row items-center justify-between gap-5">
      <div class="flex items-center gap-4">
        <!-- Custom SVG Logo: Classic Ink Open Book + Quill + Star -->
        <div class="w-15 h-15 sm:w-16 sm:h-16 p-2 rounded-2xl border flex items-center justify-center shadow-sm theme-surface"
             style="border-color: var(--border-ornament);">
          <svg viewBox="0 0 64 64" class="w-11 h-11 accent-text" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-label="شعار ارتقِ">
            <path d="M32 5 L34 10.5 L39.5 12.5 L34 14.5 L32 20 L30 14.5 L24.5 12.5 L30 10.5 Z" stroke-width="1.4" />
            <path d="M38 30 C44 21, 50 15, 53 9 C46 13, 40 20, 38 30 Z" stroke-width="1.35" />
            <path d="M35 34 L53 9" stroke-width="1.1" />
            <path d="M32 30 C25 26, 15 26, 9 29 V51 C15 48, 25 48, 32 52" />
            <path d="M32 30 C39 26, 49 26, 55 29 V51 C49 48, 39 48, 32 52" />
            <path d="M32 30 V52" />
            <path d="M14 36 C19 34.5, 24 34.5, 27 36" stroke-width="1.2" opacity="0.65" />
            <path d="M14 42 C19 40.5, 24 40.5, 27 42" stroke-width="1.2" opacity="0.65" />
            <path d="M37 36 C40 34.5, 45 34.5, 50 36" stroke-width="1.2" opacity="0.65" />
            <path d="M37 42 C40 40.5, 45 40.5, 50 42" stroke-width="1.2" opacity="0.65" />
          </svg>
        </div>

        <div class="text-right">
          <h1 class="font-calligraphy text-4xl sm:text-5xl font-bold leading-none tracking-wide">ارتقِ</h1>
          <p class="font-literary text-base sm:text-lg secondary-text mt-1">حيثُ تُطوى الصفحاتُ لتفتحَ آفاقَ الروح</p>
        </div>
      </div>

      <!-- Paper Color Switcher & Admin Quick Access -->
      <div class="flex flex-col items-center md:items-end gap-2">
        <div class="flex items-center gap-2">
          <span id="modeBadge" class="text-[10px] px-2.5 py-0.5 rounded-full border accent-bg-soft font-medium" style="border-color: var(--border-ornament);">وضع محلي آمن</span>
          <button type="button" id="headerAdminBtn" class="text-[11px] px-3 py-1 rounded-full border theme-surface hover:opacity-85 transition-all" style="border-color: var(--border-ornament);">🛡️ المشرف</button>
        </div>
        <div class="inline-flex items-center p-1 rounded-full border theme-surface shadow-sm gap-1" role="group" aria-label="تغيير لون ورق الكتاب">
          <button type="button" data-theme-btn="white" class="theme-pill active px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-medium border border-transparent transition-all flex items-center gap-1.5">
            <span class="w-3 h-3 rounded-full bg-[#fffdf9] border border-stone-400 inline-block"></span>
            أبيض
          </button>
          <button type="button" data-theme-btn="parchment" class="theme-pill px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-medium border border-transparent transition-all flex items-center gap-1.5">
            <span class="w-3 h-3 rounded-full bg-[#f8e7ba] border border-amber-700 inline-block"></span>
            أصفر فاتح
          </button>
          <button type="button" data-theme-btn="night" class="theme-pill px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-medium border border-transparent transition-all flex items-center gap-1.5">
            <span class="w-3 h-3 rounded-full bg-[#17191c] border border-amber-300 inline-block"></span>
            أسود
          </button>
        </div>
      </div>
    </div>

    <!-- Geometric Divider -->
    <div class="mt-5 flex items-center justify-center gap-3 opacity-85">
      <div class="h-px flex-1" style="background: linear-gradient(to left, var(--border-ornament), transparent);"></div>
      <svg viewBox="0 0 40 20" class="w-10 h-5 accent-text" fill="none" stroke="currentColor" stroke-width="1.2" aria-hidden="true">
        <path d="M20 2 L24 10 L20 18 L16 10 Z" />
        <path d="M10 10 L16 7 L16 13 Z" />
        <path d="M30 10 L24 7 L24 13 Z" />
        <circle cx="20" cy="10" r="1.5" fill="currentColor" />
      </svg>
      <div class="h-px flex-1" style="background: linear-gradient(to right, var(--border-ornament), transparent);"></div>
    </div>
  </header>

  <!-- ======================================================================
       MAIN CONTENT: 3D Page-Flipping Book
       ====================================================================== -->
  <main class="flex-1 w-full max-w-5xl mx-auto px-4 pb-12">

    <!-- Controls Bar -->
    <div class="flex flex-wrap items-center justify-between gap-3 mb-5 max-w-[920px] mx-auto">
      <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full text-xs font-medium accent-bg-soft border" style="border-color: var(--border-ornament);">
        <svg viewBox="0 0 24 24" class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
          <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
        </svg>
        محتوى ثابت محمي للقراءة فقط
      </div>

      <div class="flex items-center gap-2">
        <div class="inline-flex items-center gap-1" role="tablist" aria-label="أرقام الصفحات">
          <button type="button" data-page-tab="1" class="page-tab active w-9 h-9 rounded-full border text-sm font-literary font-bold transition-all theme-surface">١</button>
          <button type="button" data-page-tab="2" class="page-tab w-9 h-9 rounded-full border text-sm font-literary font-bold transition-all theme-surface">٢</button>
          <button type="button" data-page-tab="3" class="page-tab w-9 h-9 rounded-full border text-sm font-literary font-bold transition-all theme-surface">٣</button>
        </div>

        <button id="foldToggleBtn" type="button" class="px-4 py-2 rounded-full text-xs sm:text-sm font-medium border theme-surface hover:opacity-90 transition-all inline-flex items-center gap-1.5" style="border-color: var(--border-ornament);">
          <svg viewBox="0 0 24 24" class="w-4 h-4 accent-text" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"></path>
            <path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"></path>
          </svg>
          <span id="foldToggleLabel">طيّ الكتاب</span>
        </button>
      </div>
    </div>

    <!-- 3D Book Stage -->
    <div class="book-stage">
      <div id="bookShell" class="book-shell" aria-live="polite">

        <!-- Luxury Closed Cover Overlay -->
        <div class="book-cover-overlay">
          <div class="border border-current/40 rounded-xl p-8 sm:p-12 w-full h-full flex flex-col items-center justify-center relative">
            <svg viewBox="0 0 64 64" class="w-20 h-20 mb-5 opacity-95" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
              <path d="M32 5 L34 10.5 L39.5 12.5 L34 14.5 L32 20 L30 14.5 L24.5 12.5 L30 10.5 Z" />
              <path d="M38 30 C44 21, 50 15, 53 9 C46 13, 40 20, 38 30 Z" />
              <path d="M32 30 C25 26, 15 26, 9 29 V51 C15 48, 25 48, 32 52" />
              <path d="M32 30 C39 26, 49 26, 55 29 V51 C49 48, 39 48, 32 52" />
              <path d="M32 30 V52" />
            </svg>
            <h2 class="font-calligraphy text-5xl sm:text-6xl font-bold mb-2">ارتقِ</h2>
            <p class="font-literary text-xl sm:text-2xl opacity-90 mb-2">النافذةُ التي تفتحُ على الغيوم</p>
            <p class="text-xs sm:text-sm opacity-70 mb-8">كتاب أدبي قصير من ثلاث صفحات مرقّمة</p>
            <button type="button" id="openBookCoverBtn" class="px-7 py-3 rounded-full border border-current/60 hover:bg-white/10 transition-all text-sm font-medium inline-flex items-center gap-2">
              <span>افتح الكتاب للقراءة</span>
              <span aria-hidden="true">←</span>
            </button>
          </div>
        </div>

        <!-- ==================== SHEET 1 (Page 1) ==================== -->
        <div id="sheet-1" class="book-sheet" style="z-index: 30;">
          <article class="sheet-face protected-story" oncopy="return false;" oncontextmenu="return false;">
            <div class="edge-flip-zone edge-flip-left" data-flip="next" title="اقلب للصفحة التالية">
              <span class="accent-text text-2xl font-bold">‹</span>
            </div>

            <div class="ornate-inner-frame">
              <svg class="corner-ornament corner-tr" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M2 2 H30 M2 2 V30 M6 6 H20 M6 6 V20 M10 10 H14 V14 H10 Z"/></svg>
              <svg class="corner-ornament corner-tl" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M2 2 H30 M2 2 V30 M6 6 H20 M6 6 V20 M10 10 H14 V14 H10 Z"/></svg>
              <svg class="corner-ornament corner-br" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M2 2 H30 M2 2 V30 M6 6 H20 M6 6 V20 M10 10 H14 V14 H10 Z"/></svg>
              <svg class="corner-ornament corner-bl" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M2 2 H30 M2 2 V30 M6 6 H20 M6 6 V20 M10 10 H14 V14 H10 Z"/></svg>

              <div>
                <div class="text-center mb-5">
                  <span class="text-xs font-medium tracking-widest accent-text">الفصل الأول • الصحوة</span>
                  <h2 class="font-literary text-3xl sm:text-4xl font-bold mt-1.5">النافذةُ التي تفتحُ على الغيوم</h2>
                  <div class="w-28 h-px mx-auto mt-3" style="background-color: var(--border-ornament);"></div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-12 gap-5 items-center">
                  <div class="md:col-span-7 space-y-3.5 font-literary text-xl sm:text-[1.27rem] leading-[2.05] text-justify">
                    <p>
                      في بيتٍ صغيرٍ يغفو عند أطراف الوادي، كان «يوسف» يقف كلّ صباحٍ أمام نافذةٍ خشبيةٍ ضيّقة
                      لا ترى منها سوى جبلٍ بعيدٍ تتكئ عليه الغيوم. ظنّ لسنواتٍ أنّ تلك النافذة تحجبُ عنه العالم،
                      إلى أن تعلّم يوماً أنَّ السماء لا تُقاس باتساع الإطار، بل بعمق النَّظرة التي تُطلُّ منه.
                    </p>
                    <p>
                      كان كلّما تسلّل إليه الضجر، أخذ قلمه وخطّ فوق الورق خطوطاً بسيطةً لا تكتمل؛ جبلاً بلا ظلال،
                      وسحابةً بلا لون. ثم قال لنفسه بصوتٍ خافت:
                      <span class="accent-text font-bold">«ما نتركه فارغاً في الرسم، يملؤه الخيالُ حياةً حين نصدقه».</span>
                    </p>
                  </div>

                  <!-- Minimalist Ink Sketch 1: Window overlooking clouds and distant mountain -->
                  <div class="md:col-span-5">
                    <div class="sketch-box">
                      <svg viewBox="0 0 220 200" class="w-full max-w-[220px] h-auto" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" aria-label="رسمة خطية بسيطة لنافذة تطل على غيوم وجبل بعيد">
                        <path d="M52 164 V82 A58 58 0 0 1 168 82 V164 Z" stroke-width="1.6" />
                        <path d="M62 156 V84 A48 48 0 0 1 158 84 V156" stroke-width="1" opacity="0.7" />
                        <line x1="38" y1="164" x2="182" y2="164" stroke-width="1.6" />
                        <line x1="46" y1="172" x2="174" y2="172" stroke-width="0.9" opacity="0.6" />
                        <path d="M62 138 L94 102 L120 128 L138 112 L158 138" stroke-width="1.25" />
                        <path d="M74 86 Q82 76 92 84 Q100 74 112 84" stroke-width="1" opacity="0.75" />
                        <path d="M124 72 Q132 65 142 72 Q148 68 152 74" stroke-width="0.9" opacity="0.6" />
                        <line x1="110" y1="36" x2="110" y2="156" stroke-width="0.85" stroke-dasharray="3 4" opacity="0.55" />
                        <line x1="62" y1="116" x2="158" y2="116" stroke-width="0.85" stroke-dasharray="3 4" opacity="0.55" />
                      </svg>
                      <p class="font-literary text-sm muted-text mt-2 text-center">نافذةٌ مرسومةٌ بخطّ واحد… وأنتَ تلوّنُ سماءَها</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-4 mt-4 border-t flex items-center justify-between text-sm" style="border-color: var(--border-ornament);">
                <span class="font-literary muted-text">ارتقِ • انقر على حافة الورقة للقلب</span>
                <span class="px-4 py-1 rounded-full border font-literary font-bold accent-text" style="border-color: var(--border-ornament);">صفحة ١ من ٣</span>
              </div>
            </div>
          </article>
          <div class="sheet-face sheet-back" aria-hidden="true"></div>
        </div>

        <!-- ==================== SHEET 2 (Page 2) ==================== -->
        <div id="sheet-2" class="book-sheet" style="z-index: 20;">
          <article class="sheet-face protected-story" oncopy="return false;" oncontextmenu="return false;">
            <div class="edge-flip-zone edge-flip-right" data-flip="prev" title="العودة للصفحة السابقة">
              <span class="accent-text text-2xl font-bold">›</span>
            </div>
            <div class="edge-flip-zone edge-flip-left" data-flip="next" title="اقلب للصفحة التالية">
              <span class="accent-text text-2xl font-bold">‹</span>
            </div>

            <div class="ornate-inner-frame">
              <svg class="corner-ornament corner-tr" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M2 2 H30 M2 2 V30 M6 6 H20 M6 6 V20 M10 10 H14 V14 H10 Z"/></svg>
              <svg class="corner-ornament corner-tl" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M2 2 H30 M2 2 V30 M6 6 H20 M6 6 V20 M10 10 H14 V14 H10 Z"/></svg>
              <svg class="corner-ornament corner-br" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M2 2 H30 M2 2 V30 M6 6 H20 M6 6 V20 M10 10 H14 V14 H10 Z"/></svg>
              <svg class="corner-ornament corner-bl" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M2 2 H30 M2 2 V30 M6 6 H20 M6 6 V20 M10 10 H14 V14 H10 Z"/></svg>

              <div>
                <div class="text-center mb-5">
                  <span class="text-xs font-medium tracking-widest accent-text">الفصل الثاني • المعراج</span>
                  <h2 class="font-literary text-3xl sm:text-4xl font-bold mt-1.5">السُّلّمُ الذي لا ينتهي</h2>
                  <div class="w-28 h-px mx-auto mt-3" style="background-color: var(--border-ornament);"></div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-12 gap-5 items-center">
                  <!-- Minimalist Ink Sketch 2: Wooden ladder reaching toward crescent and stars -->
                  <div class="md:col-span-5 order-2 md:order-1">
                    <div class="sketch-box">
                      <svg viewBox="0 0 220 200" class="w-full max-w-[220px] h-auto" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" aria-label="رسمة خطية بسيطة لسلم خشبي يمتد نحو هلال ونجوم">
                        <path d="M142 36 A22 22 0 1 0 166 60 A17 17 0 1 1 142 36 Z" stroke-width="1.35" />
                        <path d="M62 44 L62 52 M58 48 L66 48" stroke-width="1.1" opacity="0.7" />
                        <path d="M110 26 L110 32 M107 29 L113 29" stroke-width="1" opacity="0.65" />
                        <circle cx="176" cy="96" r="1.4" fill="currentColor" stroke="none" opacity="0.6" />
                        <circle cx="48" cy="92" r="1.2" fill="currentColor" stroke="none" opacity="0.55" />
                        <path d="M84 176 L112 52" stroke-width="1.65" />
                        <path d="M124 176 L136 58" stroke-width="1.65" />
                        <line x1="88" y1="158" x2="126" y2="158" stroke-width="1.3" />
                        <line x1="93" y1="136" x2="128" y2="136" stroke-width="1.3" />
                        <line x1="98" y1="114" x2="130" y2="114" stroke-width="1.3" />
                        <line x1="103" y1="92" x2="132" y2="92" stroke-width="1.2" opacity="0.9" />
                        <line x1="108" y1="70" x2="134" y2="70" stroke-width="1.1" opacity="0.75" />
                        <path d="M24 176 Q110 170 196 178" stroke-width="1" opacity="0.55" />
                      </svg>
                      <p class="font-literary text-sm muted-text mt-2 text-center">درجاتٌ نحيلة… ترقى بك إلى ما تتخيّل</p>
                    </div>
                  </div>

                  <div class="md:col-span-7 order-1 md:order-2 space-y-3.5 font-literary text-xl sm:text-[1.27rem] leading-[2.05] text-justify">
                    <p>
                      في ليلةٍ صافية، أدرك يوسف أنَّ كلّ فكرةٍ صادقةٍ يقرأها الإنسان هي درجةٌ جديدةٌ في سلّمٍ خفيٍّ
                      يرفعه فوق ضجيج الأمس. لم يكن الصعودُ صخباً ولا سباقاً؛ بل كان هدوءً يشبه تنفّس الأرض بعد المطر.
                    </p>
                    <p>
                      تعلّم أنَّ الشكَّ ليس جداراً يسدُّ الطريق، بل سؤالٌ يوقظ الفضول، وأنّ المعرفةَ لا تمنحنا
                      الإجابات كلّها بقدر ما تمنحنا الشجاعة لنمضي نحو الهلال البعيد بخطواتٍ واثقة،
                      متصالحين مع صغرنا أمام عظمة الكون، ومؤمنين باتساع أرواحنا.
                    </p>
                  </div>
                </div>
              </div>

              <div class="pt-4 mt-4 border-t flex items-center justify-between text-sm" style="border-color: var(--border-ornament);">
                <span class="font-literary muted-text">ارتقِ • القصة الثابتة</span>
                <span class="px-4 py-1 rounded-full border font-literary font-bold accent-text" style="border-color: var(--border-ornament);">صفحة ٢ من ٣</span>
              </div>
            </div>
          </article>
          <div class="sheet-face sheet-back" aria-hidden="true"></div>
        </div>

        <!-- ==================== SHEET 3 (Page 3) ==================== -->
        <div id="sheet-3" class="book-sheet" style="z-index: 10;">
          <article class="sheet-face protected-story" oncopy="return false;" oncontextmenu="return false;">
            <div class="edge-flip-zone edge-flip-right" data-flip="prev" title="العودة للصفحة السابقة">
              <span class="accent-text text-2xl font-bold">›</span>
            </div>

            <div class="ornate-inner-frame">
              <svg class="corner-ornament corner-tr" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M2 2 H30 M2 2 V30 M6 6 H20 M6 6 V20 M10 10 H14 V14 H10 Z"/></svg>
              <svg class="corner-ornament corner-tl" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M2 2 H30 M2 2 V30 M6 6 H20 M6 6 V20 M10 10 H14 V14 H10 Z"/></svg>
              <svg class="corner-ornament corner-br" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M2 2 H30 M2 2 V30 M6 6 H20 M6 6 V20 M10 10 H14 V14 H10 Z"/></svg>
              <svg class="corner-ornament corner-bl" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M2 2 H30 M2 2 V30 M6 6 H20 M6 6 V20 M10 10 H14 V14 H10 Z"/></svg>

              <div>
                <div class="text-center mb-5">
                  <span class="text-xs font-medium tracking-widest accent-text">الفصل الثالث • الإشراق</span>
                  <h2 class="font-literary text-3xl sm:text-4xl font-bold mt-1.5">المصباحُ الذي أضاءَ الورق</h2>
                  <div class="w-28 h-px mx-auto mt-3" style="background-color: var(--border-ornament);"></div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-12 gap-5 items-center">
                  <div class="md:col-span-7 space-y-3.5 font-literary text-xl sm:text-[1.27rem] leading-[2.05] text-justify">
                    <p>
                      مع أولِ خيطٍ من الفجر، أغلق يوسف نافذته برفق، وأشعل مصباحه الزيتي الصغير فوق الطاولة.
                      لم يكن الضوءُ ساطعاً، لكنّه كان دافئاً بما يكفي ليُحييَ الحروف الساكنة بين دفّتي كتابه.
                    </p>
                    <p>
                      كتب في الصفحة الأخيرة كلمةً واحدةً تظلّ رفيقته كلّما ضاق الأفق:
                      <span class="accent-text font-bold">«ارتقِ».</span>
                      فالذي يتعلّم كيف ينظرُ بعين الخيال، ويبحثُ عن النور في أبسط التفاصيل،
                      يُصبحُ في ذاته نافذةً تفتحُ للآخرين أبوابَ السكينة والأمل.
                    </p>
                  </div>

                  <!-- Minimalist Ink Sketch 3: Oil lamp beside an open book -->
                  <div class="md:col-span-5">
                    <div class="sketch-box">
                      <svg viewBox="0 0 220 200" class="w-full max-w-[220px] h-auto" fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" aria-label="رسمة خطية بسيطة لمصباح زيتي وكتاب مفتوح">
                        <line x1="150" y1="42" x2="150" y2="30" stroke-width="0.9" opacity="0.6" />
                        <line x1="132" y1="50" x2="124" y2="42" stroke-width="0.9" opacity="0.55" />
                        <line x1="168" y1="50" x2="176" y2="42" stroke-width="0.9" opacity="0.55" />
                        <path d="M150 56 C142 68, 144 78, 150 82 C156 78, 158 68, 150 56 Z" stroke-width="1.35" />
                        <path d="M132 90 H168 L174 114 H126 Z" stroke-width="1.4" />
                        <path d="M140 82 H160 V90 H140 Z" stroke-width="1.2" />
                        <path d="M130 114 Q150 124 170 114" stroke-width="1.2" />
                        <path d="M168 96 C182 96, 182 110, 171 112" stroke-width="1.2" />
                        <path d="M84 128 C66 118, 42 118, 26 126 V154 C42 146, 66 146, 84 156" stroke-width="1.55" />
                        <path d="M84 128 C102 118, 126 118, 142 126 V154 C126 146, 102 146, 84 156" stroke-width="1.55" />
                        <path d="M84 128 V156" stroke-width="1.3" />
                        <path d="M16 164 Q110 168 202 162" stroke-width="0.95" opacity="0.55" />
                      </svg>
                      <p class="font-literary text-sm muted-text mt-2 text-center">مصباحٌ صغير… يوقظُ شمسَ المعاني في قلبك</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-4 mt-4 border-t flex items-center justify-between text-sm" style="border-color: var(--border-ornament);">
                <span class="font-literary accent-text">تمّت القصة بحمد الله</span>
                <span class="px-4 py-1 rounded-full border font-literary font-bold accent-text" style="border-color: var(--border-ornament);">صفحة ٣ من ٣</span>
              </div>
            </div>
          </article>
          <div class="sheet-face sheet-back" aria-hidden="true"></div>
        </div>

      </div>
    </div>

    <!-- Bottom Page Flip Navigation -->
    <div class="max-w-[920px] mx-auto mt-6 flex items-center justify-between gap-4">
      <button id="prevPageBtn" type="button" class="px-5 py-2.5 rounded-full border theme-surface text-sm font-medium transition-all disabled:opacity-40 disabled:cursor-not-allowed inline-flex items-center gap-2 hover:opacity-90" style="border-color: var(--border-ornament);">
        <span aria-hidden="true">→</span>
        <span>الصفحة السابقة</span>
      </button>

      <div id="pageIndicatorText" class="font-literary text-lg muted-text">صفحة ١ من ٣</div>

      <button id="nextPageBtn" type="button" class="px-5 py-2.5 rounded-full text-sm font-medium transition-all disabled:opacity-40 disabled:cursor-not-allowed inline-flex items-center gap-2 shadow-sm hover:opacity-90" style="background-color: var(--accent); color: #fff;">
        <span>الصفحة التالية</span>
        <span aria-hidden="true">←</span>
      </button>
    </div>

    <!-- ======================================================================
         STRICT & SECURE READERS' CIRCLE & COMMENTS SECTION
         ====================================================================== -->
    <section class="max-w-[920px] mx-auto mt-14 pt-10 border-t" style="border-color: var(--border-ornament);">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
        <div>
          <div class="flex items-center gap-2.5 flex-wrap">
            <h3 class="font-literary text-3xl font-bold">مجلس القرّاء الموثّق</h3>
            <span class="text-[11px] px-2.5 py-0.5 rounded-full border accent-bg-soft font-medium" style="border-color: var(--border-ornament);">حماية ومراجعة مشدّدة</span>
          </div>
          <p class="text-sm muted-text mt-1">لا يُنشر أي تعليق إلا بعد تسجيل الدخول بحساب جوجل (Gmail) وموافقة المشرف لحماية نقاء المجلس.</p>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <button type="button" id="openAdminBtn" class="px-4 py-2 rounded-full border theme-surface text-xs font-medium inline-flex items-center gap-1.5 hover:opacity-90 transition-all" style="border-color: var(--border-ornament);">
            <span>🛡️</span>
            <span>لوحة المشرف</span>
            <span id="pendingBadge" class="hidden px-1.5 py-0.5 rounded-full text-[10px] font-bold bg-amber-600 text-white">0</span>
          </button>

          <div id="accountArea"></div>
        </div>
      </div>

      <!-- Security Rules Strip -->
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 mb-6 text-xs">
        <div class="rounded-xl border p-3 theme-surface flex items-center gap-2.5">
          <span class="text-base">🔐</span>
          <span class="secondary-text">تسجيل دخول بحساب جوجل (Gmail) فقط</span>
        </div>
        <div class="rounded-xl border p-3 theme-surface flex items-center gap-2.5">
          <span class="text-base">🚫</span>
          <span class="secondary-text">منع الروابط الخارجية، الكلمات المسيئة، والتكرار</span>
        </div>
        <div class="rounded-xl border p-3 theme-surface flex items-center gap-2.5">
          <span class="text-base">⏳</span>
          <span class="secondary-text">مهلة ٣٠ ثانية بين التعليقات ومراجعة قبل النشر</span>
        </div>
      </div>

      <!-- Global Lock Banner -->
      <div id="globalLockBanner" class="hidden rounded-2xl border p-4 mb-6 text-sm text-center font-medium" style="border-color: var(--danger); background: rgba(185,28,28,0.08); color: var(--danger);">
        🔒 تم إغلاق باب التعليقات مؤقتاً من قِبل إدارة مجلس «ارتقِ».
      </div>

      <!-- Comment Composer -->
      <div class="rounded-2xl border p-5 sm:p-6 theme-surface shadow-sm mb-8">
        <div id="composerLockedHint" class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3">
          <p class="text-sm secondary-text">المشاركة مقتصرة حصرياً على القرّاء الموثّقين بحساب جوجل (Gmail).</p>
          <button type="button" id="composerLoginBtn" class="text-xs font-medium px-4 py-2 rounded-full border accent-text hover:opacity-80 transition-all shrink-0" style="border-color: var(--border-ornament);">
            المتابعة بحساب Gmail
          </button>
        </div>

        <form id="commentForm" class="hidden space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <label for="commentText" class="text-sm font-medium">أضف تأمّلاً أو تعليقاً أدبياً</label>
            <select id="commentPageTag" class="text-xs px-3 py-1.5 rounded-full border theme-surface outline-none" style="border-color: var(--border-ornament);">
              <option value="عامة">حول القصة كاملة</option>
              <option value="الصفحة ١">الصفحة ١ • النافذة</option>
              <option value="الصفحة ٢">الصفحة ٢ • السُّلّم</option>
              <option value="الصفحة ٣">الصفحة ٣ • المصباح</option>
            </select>
          </div>
          <textarea id="commentText" rows="3" required minlength="10" maxlength="400" placeholder="اكتب رأيك بلغة راقية (بين ١٠ و٤٠٠ حرف، وبدون روابط خارجية)..." class="w-full rounded-xl border p-3.5 text-sm outline-none focus:ring-2 transition-all bg-transparent" style="border-color: var(--border-ornament);"></textarea>
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div class="text-xs muted-text">
              <span id="cooldownStatus">سيُرسَل تعليقك إلى طابور مراجعة المشرف قبل ظهوره للجميع.</span>
              <span class="mr-2 font-mono" id="charCount">0/400</span>
            </div>
            <button id="submitCommentBtn" type="submit" class="px-6 py-2 rounded-full text-sm font-medium shadow-sm hover:opacity-90 transition-all disabled:opacity-45 disabled:cursor-not-allowed" style="background-color: var(--accent); color: #fff;">
              إرسال للمراجعة
            </button>
          </div>
        </form>
      </div>

      <!-- Approved Comments List -->
      <div class="mb-3 flex items-center justify-between">
        <h4 class="text-sm font-bold secondary-text">التعليقات المعتمدة (<span id="approvedCount">0</span>)</h4>
      </div>
      <div id="commentsList" class="space-y-4"></div>
    </section>
  </main>

  <footer class="w-full border-t py-6 text-center text-xs muted-text" style="border-color: var(--border-ornament);">
    <p class="font-literary text-base accent-text mb-1">ارتقِ — حيثُ تُطوى الصفحاتُ لتفتحَ آفاقَ الروح</p>
    <p>محتوى القصة ثابت ومحمي للعرض فقط • جميع الرسومات الخطيّة أصلية • وضع التشغيل الهجين (Local / Firebase)</p>
  </footer>

  <!-- ======================================================================
       MODAL 1: Gmail Sign-In (Real Firebase OR Instant Hybrid Local Simulation)
       ====================================================================== -->
  <div id="loginModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60 backdrop-blur-sm">
    <div class="w-full max-w-md rounded-2xl border theme-surface p-6 sm:p-7 shadow-2xl relative max-h-[92vh] overflow-y-auto">
      <button type="button" id="closeLoginModalBtn" class="absolute top-4 left-4 w-8 h-8 rounded-full flex items-center justify-center muted-text hover:opacity-70" aria-label="إغلاق">✕</button>

      <div class="text-center mb-5">
        <div class="w-14 h-14 rounded-full mx-auto flex items-center justify-center theme-surface border mb-3 shadow-sm" style="border-color: var(--border-ornament);">
          <svg viewBox="0 0 24 24" class="w-7 h-7" aria-hidden="true">
            <path fill="#EA4335" d="M12 5c1.6 0 3 .6 4.1 1.6l3.1-3.1C17.3 1.7 14.8.7 12 .7 7.4.7 3.5 3.4 1.6 7.3l3.6 2.8C6 7.2 8.7 5 12 5z"/>
            <path fill="#4285F4" d="M23.5 12.3c0-.8-.1-1.6-.2-2.3H12v4.5h6.5c-.3 1.5-1.1 2.8-2.4 3.6l3.7 2.9c2.2-2 3.7-5 3.7-8.7z"/>
            <path fill="#FBBC05" d="M5.2 14.9c-.2-.8-.4-1.8-.4-2.9s.2-2 .4-2.9L1.6 6.3C.6 8.3 0 10.1 0 12s.6 3.7 1.6 5.7l3.6-2.8z"/>
            <path fill="#34A853" d="M12 23.3c3.2 0 6-1.1 8-2.9l-3.7-2.9c-1.1.7-2.5 1.2-4.3 1.2-3.3 0-6-2.2-7-5.2L1.4 16.3C3.3 20.4 7.3 23.3 12 23.3z"/>
          </svg>
        </div>
        <h4 class="text-xl font-bold">تسجيل الدخول بحساب جوجل (Gmail)</h4>
        <p id="loginModalSubtitle" class="text-xs muted-text mt-1.5 leading-relaxed">
          حفاظاً على موثوقية المجلس، يتم الدخول حصرياً بحساب Gmail موثّق.
        </p>
      </div>

      <div id="authNoticeBox" class="hidden rounded-xl border p-3 mb-4 text-xs leading-relaxed" style="border-color: var(--border-ornament); background: var(--accent-soft);"></div>

      <!-- Firebase Real Google Button -->
      <button type="button" id="firebaseGoogleBtn" class="hidden w-full py-3 px-4 rounded-full border theme-surface text-sm font-bold shadow-sm hover:opacity-90 transition-all items-center justify-center gap-2.5 mb-3" style="border-color: var(--border-ornament);">
        <span>المتابعة بنافذة Google الرسمية</span>
      </button>

      <!-- Local Hybrid Mode Instant Gmail Form -->
      <form id="localGmailForm" class="space-y-3.5">
        <div>
          <label for="localNameInput" class="block text-xs font-medium mb-1">الاسم الكامل</label>
          <input id="localNameInput" type="text" required placeholder="مثال: أحمد بن علي" class="w-full rounded-xl border px-3.5 py-2.5 text-sm bg-transparent outline-none" style="border-color: var(--border-ornament);" />
        </div>
        <div>
          <label for="localEmailInput" class="block text-xs font-medium mb-1">بريد Gmail</label>
          <input id="localEmailInput" type="email" required placeholder="name@gmail.com" class="w-full rounded-xl border px-3.5 py-2.5 text-sm bg-transparent outline-none text-left" dir="ltr" style="border-color: var(--border-ornament);" />
        </div>
        <label class="flex items-start gap-2 text-xs secondary-text cursor-pointer">
          <input id="pledgeCheckbox" type="checkbox" required class="mt-0.5 accent-amber-700" />
          <span>أتعهد بالالتزام بآداب الحوار واحترام قرّاء مجلس «ارتقِ».</span>
        </label>
        <button type="submit" class="w-full py-3 px-4 rounded-full text-sm font-bold shadow-sm hover:opacity-90 transition-all text-white" style="background-color: var(--accent);">
          إرسال رمز التحقق إلى Gmail
        </button>
      </form>

      <!-- Step 2: 6-Digit OTP Verification Form -->
      <form id="otpVerifyForm" class="hidden space-y-4">
        <div class="rounded-xl border p-3.5 text-xs leading-relaxed text-center" style="border-color: var(--border-ornament); background: var(--accent-soft);">
          تم إرسال رمز تحقق مكوّن من ٦ أرقام إلى البريد:
          <div id="otpTargetEmail" class="font-mono font-bold mt-1" dir="ltr"></div>
        </div>
        <div>
          <label for="otpCodeInput" class="block text-xs font-medium mb-1.5 text-center">أدخل رمز التحقق (٦ أرقام)</label>
          <input id="otpCodeInput" type="text" inputmode="numeric" maxlength="6" pattern="\d{6}" required placeholder="000000" dir="ltr" class="w-full rounded-xl border px-4 py-3 text-center text-2xl font-mono tracking-[0.55em] bg-transparent outline-none" style="border-color: var(--border-ornament);" />
        </div>
        <button type="submit" class="w-full py-3 px-4 rounded-full text-sm font-bold shadow-sm hover:opacity-90 transition-all text-white" style="background-color: var(--accent);">
          تأكيد الرمز
        </button>
        <div class="flex items-center justify-between text-xs pt-1">
          <button type="button" id="changeGmailBtn" class="muted-text hover:opacity-80">تغيير البريد</button>
          <button type="button" id="resendOtpBtn" class="accent-text font-medium disabled:opacity-45 disabled:cursor-not-allowed">إعادة إرسال الرمز</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ======================================================================
       MODAL 2: Comprehensive Admin Dashboard
       ====================================================================== -->
  <div id="adminModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-5 bg-black/65 backdrop-blur-sm">
    <div class="w-full max-w-4xl rounded-2xl border theme-surface p-5 sm:p-7 shadow-2xl relative max-h-[92vh] overflow-y-auto">
      <button type="button" id="closeAdminModalBtn" class="absolute top-4 left-4 w-8 h-8 rounded-full flex items-center justify-center muted-text hover:opacity-70" aria-label="إغلاق">✕</button>

      <div class="mb-5">
        <h4 class="text-2xl font-bold flex items-center gap-2"><span>🛡️</span> لوحة الإدارة والمراجعة</h4>
        <p class="text-xs muted-text mt-1">تحكّم كامل في طابور المراجعة، التعليقات المعتمدة، الردود الرسمية، حظر المستخدمين، قفل المجلس، والتصدير.</p>
      </div>

      <!-- Admin Verification Gate -->
      <div id="adminAuthGate" class="space-y-4">
        <div id="adminLocalGate" class="space-y-3">
          <p class="text-xs muted-text">هذه اللوحة محمية. أدخل كلمة مرور المشرف السرية للمتابعة.</p>
          <form id="adminPasscodeForm" class="flex flex-col sm:flex-row gap-2">
            <input id="adminPasswordInput" type="password" required autocomplete="off" placeholder="أدخل كلمة مرور المشرف" class="flex-1 rounded-xl border px-3.5 py-2.5 text-sm bg-transparent outline-none" style="border-color: var(--border-ornament);" />
            <button type="submit" class="px-6 py-2.5 rounded-xl text-sm font-medium text-white" style="background-color: var(--accent);">دخول المشرف</button>
          </form>
        </div>

        <div id="adminFirebaseGate" class="hidden space-y-3">
          <div class="rounded-xl border p-4 text-xs leading-relaxed accent-bg-soft" style="border-color: var(--border-ornament);">
            تتطلب هذه اللوحة تسجيل الدخول بحساب مشرف معتمد مُدرج في قائمة <code>ADMIN_UIDS</code> في الكود.
          </div>
          <div id="adminAuthStatus" class="text-xs muted-text"></div>
        </div>
      </div>

      <!-- Admin Dashboard Content -->
      <div id="adminDashboard" class="hidden space-y-5">
        <!-- Live Stats Bar -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 text-center">
          <div class="rounded-xl border p-3 theme-surface">
            <div class="text-2xl font-bold text-emerald-600" id="statApproved">0</div>
            <div class="text-[11px] muted-text">تعليقات معتمدة</div>
          </div>
          <div class="rounded-xl border p-3 theme-surface">
            <div class="text-2xl font-bold text-amber-600" id="statPending">0</div>
            <div class="text-[11px] muted-text">بانتظار المراجعة</div>
          </div>
          <div class="rounded-xl border p-3 theme-surface">
            <div class="text-2xl font-bold text-orange-600" id="statReported">0</div>
            <div class="text-[11px] muted-text">مُبلَّغ عنها</div>
          </div>
          <div class="rounded-xl border p-3 theme-surface">
            <div class="text-2xl font-bold text-red-600" id="statBanned">0</div>
            <div class="text-[11px] muted-text">مستخدمون محظورون</div>
          </div>
        </div>

        <!-- Admin Tabs -->
        <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b" style="border-color: var(--border-ornament);">
          <div class="flex flex-wrap gap-2 text-xs">
            <button type="button" data-admin-tab="queue" class="admin-tab-btn px-4 py-1.5 rounded-full border font-bold" style="background: var(--accent); color: #fff; border-color: var(--accent);">طابور المراجعة</button>
            <button type="button" data-admin-tab="approved" class="admin-tab-btn px-4 py-1.5 rounded-full border theme-surface" style="border-color: var(--border-ornament);">المعتمدة والردود</button>
            <button type="button" data-admin-tab="users" class="admin-tab-btn px-4 py-1.5 rounded-full border theme-surface" style="border-color: var(--border-ornament);">المستخدمون والحظر</button>
            <button type="button" data-admin-tab="settings" class="admin-tab-btn px-4 py-1.5 rounded-full border theme-surface" style="border-color: var(--border-ornament);">الإعدادات وسجل التدقيق</button>
          </div>
          <button type="button" id="logoutAdminBtn" class="text-xs muted-text hover:text-red-500">قفل اللوحة</button>
        </div>

        <!-- Dynamic Tab Container -->
        <div id="adminTabContent" class="space-y-3"></div>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="px-5 py-2.5 rounded-full text-sm font-medium shadow-xl border theme-surface text-center" style="border-color: var(--border-ornament);"></div>

  <!-- Simulated Incoming Gmail OTP Banner (For local client-side testing) -->
  <div id="gmailSimToast" class="fixed top-4 left-4 right-4 sm:left-auto sm:right-4 sm:w-96 z-[130] hidden rounded-2xl border p-4 shadow-2xl theme-surface" style="border-color: var(--border-ornament);">
    <div class="flex items-start justify-between gap-3">
      <div class="flex items-start gap-2.5">
        <span class="text-lg leading-none mt-0.5">✉️</span>
        <div>
          <div class="text-xs font-bold flex items-center gap-1.5">
            <span>إشعار Gmail</span>
            <span class="text-[10px] px-2 py-0.5 rounded-full accent-bg-soft font-normal">محاكاة بريد وارد للتجربة المحلية</span>
          </div>
          <p class="text-xs muted-text mt-1">رمز التحقق لتأكيد حسابك في مجلس «ارتقِ»:</p>
          <div id="gmailSimCode" class="font-mono text-xl font-bold tracking-[0.25em] accent-text mt-1" dir="ltr">------</div>
        </div>
      </div>
      <button type="button" id="closeGmailSimToastBtn" class="text-xs muted-text hover:opacity-70" aria-label="إغلاق">✕</button>
    </div>
  </div>

  <script>
    /* ==========================================================================
       FIREBASE CONFIGURATION (Optional — Leave as-is for Instant Local Hybrid Mode)
       ========================================================================== */
    const FIREBASE_CONFIG = {
      apiKey: "YOUR_API_KEY",
      authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
      projectId: "YOUR_PROJECT_ID",
      storageBucket: "YOUR_PROJECT_ID.appspot.com",
      messagingSenderId: "YOUR_SENDER_ID",
      appId: "YOUR_APP_ID"
    };

    const ADMIN_UIDS = [
      // "REPLACE_WITH_YOUR_FIREBASE_ADMIN_UID"
    ];

    // Precomputed SHA-256 hex digest of the secret admin passkey (plaintext is never stored)
    const ADMIN_PASSKEY_SHA256 = "699438f9f13e25243652246a2515007664667275356a7554f449c7c4128955c6";
    const STORAGE_KEY = "irtqi_hybrid_state_v1";
    const TOTAL_PAGES = 3;
    const ARABIC_DIGITS = ["٠", "١", "٢", "٣", "٤", "٥", "٦", "٧", "٨", "٩"];
    const COOLDOWN_SECONDS = 30;
    const OTP_RESEND_SECONDS = 30;
    const BANNED_WORDS = ["كذاب", "غبي", "احمق", "أحمق", "حقير", "قبيح", "سبام", "ربح سريع", "اربح"];

    /* ==========================================================================
       App State & Default Seed Data
       ========================================================================== */
    let currentPage = 1;
    let isFolded = false;
    let currentUser = null;
    let isAdminUnlocked = false;
    let activeAdminTab = "queue";
    let cooldownInterval = null;
    let lastPostTime = 0;
    let pendingAuth = null;
    let otpResendTimer = null;
    let otpResendRemaining = 0;

    let state = {
      comments: [
        {
          id: "c-seed-1",
          authorUid: "seed-user-1",
          author: "سارة المنصور",
          authorEmail: "sara.reader@gmail.com",
          authorInitials: "س",
          verified: true,
          pageTag: "الصفحة ١",
          text: "جمالُ الرسومات الخطّية البسيطة يترك للخيال مساحةً واسعةً لا تمنحها الصور المزدحمة. شعرتُ حقاً أنني أطلُّ من تلك النافذة.",
          createdAtMs: Date.now() - 86400000 * 2,
          status: "approved",
          pinned: true,
          likes: 14,
          reports: 0,
          adminReply: "شكراً لذوقكِ الرفيع يا سارة، هذا بالضبط ما أردناه في «ارتقِ»."
        }
      ],
      bannedUsers: [],
      auditLogs: [
        {
          id: "log-seed",
          action: "تهيئة مجلس ارتقِ",
          targetInfo: "النظام جاهز للعمل بالوضع الهجين",
          timestampMs: Date.now() - 86400000 * 2
        }
      ],
      globalCommentsLocked: false
    };

    /* ==========================================================================
       Safe LocalStorage Persistence
       ========================================================================== */
    function loadLocalState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && Array.isArray(parsed.comments)) {
            state = {
              comments: parsed.comments,
              bannedUsers: Array.isArray(parsed.bannedUsers) ? parsed.bannedUsers : [],
              auditLogs: Array.isArray(parsed.auditLogs) ? parsed.auditLogs : [],
              globalCommentsLocked: Boolean(parsed.globalCommentsLocked)
            };
          }
        }
        const savedUser = localStorage.getItem(STORAGE_KEY + "_user");
        if (savedUser) currentUser = JSON.parse(savedUser);
      } catch (e) {
        // Ignore storage errors gracefully
      }
    }

    function saveLocalState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        if (currentUser) {
          localStorage.setItem(STORAGE_KEY + "_user", JSON.stringify(currentUser));
        } else {
          localStorage.removeItem(STORAGE_KEY + "_user");
        }
      } catch (e) {
        // Ignore quota/privacy errors
      }
    }

    function addAuditLog(action, targetInfo = "") {
      state.auditLogs.unshift({
        id: "log-" + Date.now() + "-" + Math.random().toString(36).slice(2, 6),
        action,
        targetInfo,
        timestampMs: Date.now()
      });
      if (state.auditLogs.length > 100) state.auditLogs.pop();
      saveLocalState();
    }

    /* ==========================================================================
       Utility Helpers
       ========================================================================== */
    function toArabicNumber(num) {
      return String(num).replace(/\d/g, (d) => ARABIC_DIGITS[Number(d)]);
    }

    function escapeHtml(str) {
      return String(str ?? "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }

    function showToast(message) {
      const toast = document.getElementById("toast");
      if (!toast) return;
      toast.textContent = message;
      toast.classList.add("show");
      clearTimeout(toast._timer);
      toast._timer = setTimeout(() => toast.classList.remove("show"), 3500);
    }

    function formatTimestamp(ts) {
      try {
        return new Date(ts).toLocaleString("ar-DZ", {
          year: "numeric",
          month: "short",
          day: "numeric",
          hour: "2-digit",
          minute: "2-digit"
        });
      } catch {
        return "الآن";
      }
    }

    /* Compute SHA-256 hex digest using Web Crypto API */
    async function sha256Hex(text) {
      const encoder = new TextEncoder();
      const data = encoder.encode(text);
      const hashBuffer = await crypto.subtle.digest("SHA-256", data);
      return Array.from(new Uint8Array(hashBuffer))
        .map((b) => b.toString(16).padStart(2, "0"))
        .join("");
    }

    /* ==========================================================================
       3D Book Flip & Fold Controls
       ========================================================================== */
    function updateBookUI() {
      for (let i = 1; i <= TOTAL_PAGES; i++) {
        const sheet = document.getElementById(`sheet-${i}`);
        if (!sheet) continue;

        const shouldBeFlipped = i < currentPage;
        const wasFlipped = sheet.classList.contains("is-flipped");

        if (shouldBeFlipped !== wasFlipped) {
          sheet.classList.add("is-flipping");
          clearTimeout(sheet._flipTimer);
          sheet._flipTimer = setTimeout(() => sheet.classList.remove("is-flipping"), 960);
        }

        sheet.classList.toggle("is-flipped", shouldBeFlipped);
        sheet.style.zIndex = shouldBeFlipped ? i : (TOTAL_PAGES - i + 10);
      }

      document.querySelectorAll(".page-tab").forEach((tab) => {
        tab.classList.toggle("active", Number(tab.dataset.pageTab) === currentPage);
      });

      const prevBtn = document.getElementById("prevPageBtn");
      const nextBtn = document.getElementById("nextPageBtn");
      const indicator = document.getElementById("pageIndicatorText");
      if (prevBtn) prevBtn.disabled = isFolded || currentPage <= 1;
      if (nextBtn) nextBtn.disabled = isFolded || currentPage >= TOTAL_PAGES;
      if (indicator) {
        indicator.textContent = isFolded
          ? "الكتاب مطوي"
          : `صفحة ${toArabicNumber(currentPage)} من ${toArabicNumber(TOTAL_PAGES)}`;
      }
    }

    function goToPage(pageNum) {
      if (pageNum < 1 || pageNum > TOTAL_PAGES) return;
      if (isFolded) toggleFold(false);
      currentPage = pageNum;
      updateBookUI();
    }

    function nextPage() {
      if (isFolded) return toggleFold(false);
      if (currentPage < TOTAL_PAGES) {
        currentPage += 1;
        updateBookUI();
      }
    }

    function prevPage() {
      if (isFolded) return toggleFold(false);
      if (currentPage > 1) {
        currentPage -= 1;
        updateBookUI();
      }
    }

    function toggleFold(forceState) {
      isFolded = typeof forceState === "boolean" ? forceState : !isFolded;
      const shell = document.getElementById("bookShell");
      const label = document.getElementById("foldToggleLabel");
      if (shell) shell.classList.toggle("is-folded", isFolded);
      if (label) label.textContent = isFolded ? "فتح الكتاب" : "طيّ الكتاب";
      updateBookUI();
    }

    function isCurrentUserBanned() {
      if (!currentUser) return false;
      const email = (currentUser.email || "").toLowerCase();
      return state.bannedUsers.some(
        (b) => b.uid === currentUser.uid || (email && (b.email || "").toLowerCase() === email)
      );
    }

    function setTheme(themeName) {
      const valid = ["white", "parchment", "night"].includes(themeName) ? themeName : "white";
      document.documentElement.setAttribute("data-theme", valid);
      document.querySelectorAll(".theme-pill").forEach((btn) => {
        btn.classList.toggle("active", btn.dataset.themeBtn === valid);
      });
      try {
        localStorage.setItem(STORAGE_KEY + "_theme", valid);
      } catch (e) {}
    }

    function renderAccountUI() {
      const area = document.getElementById("accountArea");
      if (!area) return;

      if (currentUser) {
        const initial = escapeHtml((currentUser.displayName || currentUser.email || "ق").charAt(0));
        area.innerHTML = `
          <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full border theme-surface text-xs" style="border-color: var(--border-ornament);">
            <span class="w-6 h-6 rounded-full flex items-center justify-center font-bold accent-bg-soft">${initial}</span>
            <span class="font-medium max-w-[140px] truncate">${escapeHtml(currentUser.displayName || currentUser.email)}</span>
            <button type="button" id="signOutBtn" class="text-[11px] text-red-600 hover:underline mr-1">خروج</button>
          </div>
        `;
        const signOutBtn = document.getElementById("signOutBtn");
        if (signOutBtn) {
          signOutBtn.addEventListener("click", () => {
            currentUser = null;
            saveLocalState();
            renderAccountUI();
            renderComments();
            showToast("تم تسجيل الخروج.");
          });
        }
      } else {
        area.innerHTML = `
          <button type="button" id="areaLoginBtn" class="px-4 py-2 rounded-full border theme-surface text-xs sm:text-sm font-medium shadow-sm hover:opacity-90 transition-all inline-flex items-center gap-2" style="border-color: var(--border-ornament);">
            <svg viewBox="0 0 24 24" class="w-4 h-4" aria-hidden="true">
              <path fill="#EA4335" d="M12 5c1.6 0 3 .6 4.1 1.6l3.1-3.1C17.3 1.7 14.8.7 12 .7 7.4.7 3.5 3.4 1.6 7.3l3.6 2.8C6 7.2 8.7 5 12 5z"/>
              <path fill="#4285F4" d="M23.5 12.3c0-.8-.1-1.6-.2-2.3H12v4.5h6.5c-.3 1.5-1.1 2.8-2.4 3.6l3.7 2.9c2.2-2 3.7-5 3.7-8.7z"/>
              <path fill="#FBBC05" d="M5.2 14.9c-.2-.8-.4-1.8-.4-2.9s.2-2 .4-2.9L1.6 6.3C.6 8.3 0 10.1 0 12s.6 3.7 1.6 5.7l3.6-2.8z"/>
              <path fill="#34A853" d="M12 23.3c3.2 0 6-1.1 8-2.9l-3.7-2.9c-1.1.7-2.5 1.2-4.3 1.2-3.3 0-6-2.2-7-5.2L1.4 16.3C3.3 20.4 7.3 23.3 12 23.3z"/>
            </svg>
            <span>الدخول بحساب Gmail</span>
          </button>`;
        const loginBtn = document.getElementById("areaLoginBtn");
        if (loginBtn) loginBtn.addEventListener("click", openLoginModal);
      }
      updateComposerLockState();
    }

    function startOtpResendCountdown() {
      const btn = document.getElementById("resendOtpBtn");
      if (!btn) return;
      clearInterval(otpResendTimer);
      otpResendRemaining = OTP_RESEND_SECONDS;
      btn.disabled = true;
      btn.textContent = `إعادة إرسال الرمز (${toArabicNumber(otpResendRemaining)})`;
      otpResendTimer = setInterval(() => {
        otpResendRemaining -= 1;
        if (otpResendRemaining <= 0) {
          clearInterval(otpResendTimer);
          otpResendTimer = null;
          btn.disabled = false;
          btn.textContent = "إعادة إرسال الرمز";
        } else {
          btn.textContent = `إعادة إرسال الرمز (${toArabicNumber(otpResendRemaining)})`;
        }
      }, 1000);
    }

    /* ==========================================================================
       Modals, OTP & Security Helpers
       ========================================================================== */
    function openLoginModal() {
      const modal = document.getElementById("loginModal");
      if (!modal) return;
      document.getElementById("authNoticeBox")?.classList.add("hidden");
      document.getElementById("otpVerifyForm")?.classList.add("hidden");
      document.getElementById("localGmailForm")?.classList.remove("hidden");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
    }

    function closeLoginModal() {
      const modal = document.getElementById("loginModal");
      if (!modal) return;
      modal.classList.add("hidden");
      modal.classList.remove("flex");
    }

    function openAdminModal() {
      const modal = document.getElementById("adminModal");
      if (!modal) return;
      renderAdminPanel();
      modal.classList.remove("hidden");
      modal.classList.add("flex");
    }

    function closeAdminModal() {
      const modal = document.getElementById("adminModal");
      if (!modal) return;
      modal.classList.add("hidden");
      modal.classList.remove("flex");
    }

    function generateOtpCode() {
      return String(Math.floor(100000 + Math.random() * 900000));
    }

    function showSimulatedGmailNotification(code) {
      const sim = document.getElementById("gmailSimToast");
      const codeEl = document.getElementById("gmailSimCode");
      if (!sim || !codeEl) return;
      codeEl.textContent = code;
      sim.classList.remove("hidden");
    }

    function getRemainingCooldown() {
      if (!lastPostTime) return 0;
      const elapsed = Math.floor((Date.now() - lastPostTime) / 1000);
      return Math.max(0, COOLDOWN_SECONDS - elapsed);
    }

    function updateCooldownUI() {
      const status = document.getElementById("cooldownStatus");
      const submitBtn = document.getElementById("submitCommentBtn");
      if (!status || !submitBtn) return;

      clearInterval(cooldownInterval);
      const tick = () => {
        const rem = getRemainingCooldown();
        if (rem > 0) {
          submitBtn.disabled = true;
          status.textContent = `يرجى الانتظار ${toArabicNumber(rem)} ثانية قبل إرسال تعليق جديد.`;
        } else {
          submitBtn.disabled = false;
          status.textContent = "سيُرسَل تعليقك إلى طابور مراجعة المشرف قبل ظهوره للجميع.";
          clearInterval(cooldownInterval);
          cooldownInterval = null;
        }
      };
      tick();
      if (getRemainingCooldown() > 0) {
        cooldownInterval = setInterval(tick, 1000);
      }
    }

    function containsSuspiciousLink(text) {
      return /(https?:\/\/|www\.|[a-z0-9-]+\.(com|net|org|io|me|ly|info|xyz|ru)\b)/i.test(text);
    }

    function containsBannedWord(text) {
      const lower = text.toLowerCase();
      return BANNED_WORDS.some((w) => lower.includes(w.toLowerCase()));
    }

    function updateComposerLockState() {
      const lockBanner = document.getElementById("globalLockBanner");
      const hint = document.getElementById("composerLockedHint");
      const form = document.getElementById("commentForm");
      if (!lockBanner || !hint || !form) return;

      lockBanner.classList.toggle("hidden", !state.globalCommentsLocked);
      const canWrite = Boolean(currentUser) && !state.globalCommentsLocked && !isCurrentUserBanned();
      hint.classList.toggle("hidden", canWrite);
      form.classList.toggle("hidden", !canWrite);

      if (hint && !canWrite) {
        const p = hint.querySelector("p");
        if (p) {
          if (state.globalCommentsLocked) {
            p.textContent = "باب التعليقات مغلق مؤقتاً من قِبل المشرف.";
          } else if (isCurrentUserBanned()) {
            p.textContent = "عذراً، هذا الحساب محظور من المشاركة في المجلس.";
          } else {
            p.textContent = "المشاركة مقتصرة حصرياً على القرّاء الموثّقين بحساب جوجل (Gmail).";
          }
        }
      }
    }

    function renderComments() {
      const list = document.getElementById("commentsList");
      const approvedCountEl = document.getElementById("approvedCount");
      const pendingBadge = document.getElementById("pendingBadge");
      if (!list) return;

      const approved = state.comments
        .filter((c) => c.status === "approved")
        .sort((a, b) => Number(Boolean(b.pinned)) - Number(Boolean(a.pinned)) || b.createdAtMs - a.createdAtMs);
      const pendingCount = state.comments.filter((c) => c.status === "pending").length;

      if (approvedCountEl) approvedCountEl.textContent = toArabicNumber(approved.length);
      if (pendingBadge) {
        pendingBadge.textContent = pendingCount;
        pendingBadge.classList.toggle("hidden", pendingCount === 0);
      }

      if (approved.length === 0) {
        list.innerHTML = `<div class="rounded-2xl border p-8 text-center text-sm muted-text theme-surface">لا توجد تعليقات معتمدة بعد. كن أول من يشاركنا تأمّله!</div>`;
        return;
      }

      list.innerHTML = approved.map((c) => `
        <article class="rounded-2xl border p-5 theme-surface shadow-sm space-y-3" style="border-color: var(--border-ornament);">
          <div class="flex items-start justify-between gap-3">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-full flex items-center justify-center font-bold accent-bg-soft border" style="border-color: var(--border-ornament);">
                ${escapeHtml(c.authorInitials || c.author?.charAt(0) || "ق")}
              </div>
              <div>
                <div class="flex items-center gap-2 flex-wrap">
                  <span class="font-bold text-sm">${escapeHtml(c.author)}</span>
                  ${c.verified ? `<span class="text-[10px] px-2 py-0.5 rounded-full accent-bg-soft border" style="border-color: var(--border-ornament);">✓ موثّق</span>` : ""}
                  ${c.pinned ? `<span class="text-[10px] px-2 py-0.5 rounded-full bg-amber-600/15 text-amber-700 dark:text-amber-300 font-bold">📌 مثبّت</span>` : ""}
                </div>
                <div class="text-[11px] muted-text mt-0.5">${escapeHtml(c.pageTag || "عامة")} • ${formatTimestamp(c.createdAtMs)}</div>
              </div>
            </div>
          </div>

          <p class="font-literary text-lg leading-relaxed">${escapeHtml(c.text)}</p>

          ${c.adminReply ? `
            <div class="rounded-xl border p-3.5 text-sm accent-bg-soft" style="border-color: var(--border-ornament);">
              <div class="text-[11px] font-bold accent-text mb-1">🛡️ رد المشرف الرسمي</div>
              <p class="secondary-text">${escapeHtml(c.adminReply)}</p>
            </div>
          ` : ""}

          <div class="pt-2 border-t flex items-center gap-4 text-xs muted-text" style="border-color: var(--surface-border);">
            <button type="button" data-action="like" data-id="${escapeHtml(c.id)}" class="hover:opacity-80 inline-flex items-center gap-1">
              <span>❤️</span> <span>أعجبني (${toArabicNumber(c.likes || 0)})</span>
            </button>
            <button type="button" data-action="report" data-id="${escapeHtml(c.id)}" class="hover:text-red-500 inline-flex items-center gap-1">
              <span>🚩</span> <span>إبلاغ</span>
            </button>
          </div>
        </article>
      `).join("");
    }

    function switchAdminTab(tab) {
      activeAdminTab = tab;
      document.querySelectorAll(".admin-tab-btn").forEach((btn) => {
        const isActive = btn.dataset.adminTab === tab;
        btn.style.background = isActive ? "var(--accent)" : "";
        btn.style.color = isActive ? "#fff" : "";
        btn.style.borderColor = isActive ? "var(--accent)" : "var(--border-ornament)";
      });
      renderAdminPanel();
    }

    function renderAdminPanel() {
      const gate = document.getElementById("adminAuthGate");
      const dashboard = document.getElementById("adminDashboard");
      const container = document.getElementById("adminTabContent");
      if (!gate || !dashboard || !container) return;

      gate.classList.toggle("hidden", isAdminUnlocked);
      dashboard.classList.toggle("hidden", !isAdminUnlocked);
      if (!isAdminUnlocked) return;

      const approved = state.comments.filter((c) => c.status === "approved");
      const pending = state.comments.filter((c) => c.status === "pending");
      const reported = state.comments.filter((c) => (c.reports || 0) > 0);

      document.getElementById("statApproved").textContent = approved.length;
      document.getElementById("statPending").textContent = pending.length;
      document.getElementById("statReported").textContent = reported.length;
      document.getElementById("statBanned").textContent = state.bannedUsers.length;

      if (activeAdminTab === "queue") {
        const queueItems = state.comments.filter((c) => c.status === "pending" || (c.reports || 0) > 0);
        if (queueItems.length === 0) {
          container.innerHTML = `<div class="rounded-xl border p-6 text-center text-xs muted-text">لا توجد تعليقات بانتظار المراجعة حالياً.</div>`;
          return;
        }
        container.innerHTML = queueItems.map((c) => `
          <div class="rounded-xl border p-4 theme-surface space-y-2" style="border-color: var(--border-ornament);">
            <div class="flex flex-wrap items-center justify-between gap-2 text-xs">
              <div><strong>${escapeHtml(c.author)}</strong> <span class="muted-text" dir="ltr">(${escapeHtml(c.authorEmail)})</span></div>
              <div class="flex gap-1.5">
                <span class="px-2 py-0.5 rounded-full bg-amber-500/15 text-amber-700">${escapeHtml(c.status)}</span>
                ${(c.reports || 0) > 0 ? `<span class="px-2 py-0.5 rounded-full bg-red-500/15 text-red-600">بلاغات: ${c.reports}</span>` : ""}
              </div>
            </div>
            <p class="text-sm font-literary">${escapeHtml(c.text)}</p>
            <div class="flex flex-wrap gap-2 pt-1 text-xs">
              <button type="button" data-admin-action="approve" data-id="${escapeHtml(c.id)}" class="px-3 py-1 rounded-full bg-emerald-600 text-white">اعتماد</button>
              <button type="button" data-admin-action="reject" data-id="${escapeHtml(c.id)}" class="px-3 py-1 rounded-full bg-amber-600 text-white">رفض</button>
              <button type="button" data-admin-action="delete" data-id="${escapeHtml(c.id)}" class="px-3 py-1 rounded-full bg-red-600 text-white">حذف</button>
              <button type="button" data-admin-action="ban" data-uid="${escapeHtml(c.authorUid)}" data-email="${escapeHtml(c.authorEmail)}" data-name="${escapeHtml(c.author)}" class="px-3 py-1 rounded-full border border-red-500 text-red-600">حظر الكاتب</button>
            </div>
          </div>
        `).join("");
      } else if (activeAdminTab === "approved") {
        if (approved.length === 0) {
          container.innerHTML = `<div class="rounded-xl border p-6 text-center text-xs muted-text">لا توجد تعليقات معتمدة.</div>`;
          return;
        }
        container.innerHTML = approved.map((c) => `
          <div class="rounded-xl border p-4 theme-surface space-y-2.5" style="border-color: var(--border-ornament);">
            <div class="flex items-center justify-between text-xs">
              <strong>${escapeHtml(c.author)} ${c.pinned ? "📌" : ""}</strong>
              <span class="muted-text">${formatTimestamp(c.createdAtMs)}</span>
            </div>
            <p class="text-sm font-literary">${escapeHtml(c.text)}</p>
            <div class="flex flex-col sm:flex-row gap-2">
              <input id="reply-input-${escapeHtml(c.id)}" type="text" value="${escapeHtml(c.adminReply || "")}" placeholder="اكتب رد المشرف الرسمي..." class="flex-1 rounded-lg border px-3 py-1.5 text-xs bg-transparent outline-none" style="border-color: var(--border-ornament);" />
              <button type="button" data-admin-action="reply" data-id="${escapeHtml(c.id)}" class="px-3 py-1.5 rounded-lg text-xs text-white" style="background: var(--accent);">حفظ الرد</button>
            </div>
            <div class="flex flex-wrap gap-2 text-xs">
              <button type="button" data-admin-action="pin" data-id="${escapeHtml(c.id)}" class="px-3 py-1 rounded-full border theme-surface" style="border-color: var(--border-ornament);">${c.pinned ? "إلغاء التثبيت" : "تثبيت"}</button>
              <button type="button" data-admin-action="delete" data-id="${escapeHtml(c.id)}" class="px-3 py-1 rounded-full bg-red-600 text-white">حذف</button>
            </div>
          </div>
        `).join("");
      } else if (activeAdminTab === "users") {
        container.innerHTML = `
          <div class="rounded-xl border p-4 theme-surface space-y-3" style="border-color: var(--border-ornament);">
            <div class="text-xs font-bold">حظر يدوي عبر البريد</div>
            <div class="flex gap-2">
              <input id="manualBanEmail" type="email" dir="ltr" placeholder="user@gmail.com" class="flex-1 rounded-lg border px-3 py-2 text-xs bg-transparent outline-none" style="border-color: var(--border-ornament);" />
              <button type="button" data-admin-action="manual-ban" class="px-4 py-2 rounded-lg bg-red-600 text-white text-xs">حظر</button>
            </div>
          </div>
          ${state.bannedUsers.length === 0 ? `<div class="text-xs muted-text text-center p-4">لا يوجد مستخدمون محظورون.</div>` : state.bannedUsers.map((b) => `
            <div class="rounded-xl border p-3 theme-surface flex items-center justify-between text-xs" style="border-color: var(--border-ornament);">
              <div><strong>${escapeHtml(b.name)}</strong> <span class="muted-text" dir="ltr">(${escapeHtml(b.email || b.uid)})</span></div>
              <button type="button" data-admin-action="unban" data-uid="${escapeHtml(b.uid)}" class="px-3 py-1 rounded-full bg-emerald-600 text-white">رفع الحظر</button>
            </div>
          `).join("")}
        `;
      } else if (activeAdminTab === "settings") {
        container.innerHTML = `
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-xs">
            <button type="button" data-admin-action="toggle-lock" class="rounded-xl border p-3.5 font-bold theme-surface hover:opacity-90" style="border-color: var(--border-ornament);">
              ${state.globalCommentsLocked ? "🔓 فتح باب التعليقات" : "🔒 قفل باب التعليقات"}
            </button>
            <button type="button" data-admin-action="export-json" class="rounded-xl border p-3.5 font-bold theme-surface hover:opacity-90" style="border-color: var(--border-ornament);">
              ⬇️ تصدير JSON
            </button>
            <button type="button" data-admin-action="export-csv" class="rounded-xl border p-3.5 font-bold theme-surface hover:opacity-90" style="border-color: var(--border-ornament);">
              ⬇️ تصدير CSV
            </button>
          </div>
          <div class="rounded-xl border p-4 theme-surface space-y-2" style="border-color: var(--border-ornament);">
            <div class="text-xs font-bold mb-2">سجل التدقيق الزمني (Audit Log)</div>
            <div class="max-h-56 overflow-y-auto space-y-1.5 text-xs">
              ${state.auditLogs.map((l) => `
                <div class="flex items-center justify-between border-b pb-1.5" style="border-color: var(--surface-border);">
                  <span><strong>${escapeHtml(l.action)}</strong> — <span class="muted-text">${escapeHtml(l.targetInfo)}</span></span>
                  <span class="muted-text text-[10px]">${formatTimestamp(l.timestampMs)}</span>
                </div>
              `).join("")}
            </div>
          </div>
        `;
      }
    }

    function exportData(format) {
      let content = "";
      let mime = "application/json";
      let ext = "json";
      if (format === "json") {
        content = JSON.stringify(state, null, 2);
      } else {
        mime = "text/csv;charset=utf-8;";
        ext = "csv";
        const rows = [["id", "author", "email", "pageTag", "status", "likes", "reports", "text"]];
        state.comments.forEach((c) => {
          rows.push([c.id, c.author, c.authorEmail, c.pageTag, c.status, c.likes, c.reports, `"${String(c.text).replace(/"/g, '""')}"`]);
        });
        content = rows.map((r) => r.join(",")).join("\n");
      }
      const blob = new Blob([content], { type: mime });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `irtqi-comments.${ext}`;
      a.click();
      URL.revokeObjectURL(url);
      showToast(`تم تصدير البيانات بصيغة ${format.toUpperCase()}.`);
    }

    document.addEventListener("DOMContentLoaded", () => {
      loadLocalState();
      try {
        const savedTheme = localStorage.getItem(STORAGE_KEY + "_theme");
        if (savedTheme) setTheme(savedTheme);
      } catch (e) {}

      // Bind Theme Switcher
      document.querySelectorAll("[data-theme-btn]").forEach((btn) => {
        btn.addEventListener("click", () => setTheme(btn.dataset.themeBtn));
      });

      // Bind Book Navigation & Flip Controls
      document.querySelectorAll("[data-page-tab]").forEach((tab) => {
        tab.addEventListener("click", () => goToPage(Number(tab.dataset.pageTab)));
      });
      document.getElementById("prevPageBtn")?.addEventListener("click", prevPage);
      document.getElementById("nextPageBtn")?.addEventListener("click", nextPage);
      document.getElementById("foldToggleBtn")?.addEventListener("click", () => toggleFold());
      document.getElementById("openBookCoverBtn")?.addEventListener("click", () => toggleFold(false));
      document.querySelectorAll(".edge-flip-zone").forEach((zone) => {
        zone.addEventListener("click", () => {
          if (zone.dataset.flip === "next") nextPage();
          if (zone.dataset.flip === "prev") prevPage();
        });
      });

      // Bind Modal Open/Close Buttons
      document.getElementById("composerLoginBtn")?.addEventListener("click", openLoginModal);
      document.getElementById("closeLoginModalBtn")?.addEventListener("click", closeLoginModal);
      document.getElementById("headerAdminBtn")?.addEventListener("click", openAdminModal);
      document.getElementById("openAdminBtn")?.addEventListener("click", openAdminModal);
      document.getElementById("closeAdminModalBtn")?.addEventListener("click", closeAdminModal);
      document.getElementById("logoutAdminBtn")?.addEventListener("click", () => {
        isAdminUnlocked = false;
        renderAdminPanel();
        showToast("تم قفل لوحة الإدارة.");
      });

      updateBookUI();
      renderAccountUI();
      renderComments();
      updateCooldownUI();

      // Local Gmail Sign-In Form (Step 1: Send 6-Digit OTP)
      document.getElementById("localGmailForm").addEventListener("submit", (e) => {
        e.preventDefault();
        const box = document.getElementById("authNoticeBox");
        const name = document.getElementById("localNameInput").value.trim();
        const email = document.getElementById("localEmailInput").value.trim().toLowerCase();
        if (!name || !email.endsWith("@gmail.com")) {
          box.textContent = "يرجى إدخال اسمك وبريد إلكتروني صحيح ينتهي بـ @gmail.com.";
          box.style.color = "var(--danger)";
          box.classList.remove("hidden");
          return;
        }
        box.classList.add("hidden");
        const code = generateOtpCode();
        pendingAuth = { name, email, code };
        document.getElementById("otpTargetEmail").textContent = email;
        document.getElementById("otpCodeInput").value = "";
        document.getElementById("localGmailForm").classList.add("hidden");
        document.getElementById("otpVerifyForm").classList.remove("hidden");
        startOtpResendCountdown();
        showSimulatedGmailNotification(code);
        showToast("تم إرسال رمز التحقق إلى بريدك Gmail.");
      });

      // Step 2: Verify 6-Digit OTP Code
      document.getElementById("otpVerifyForm").addEventListener("submit", (e) => {
        e.preventDefault();
        const box = document.getElementById("authNoticeBox");
        const entered = document.getElementById("otpCodeInput").value.trim();
        if (!pendingAuth || entered !== pendingAuth.code) {
          box.textContent = "رمز التحقق غير صحيح. يرجى التحقق من الرمز وإعادة المحاولة.";
          box.style.color = "var(--danger)";
          box.classList.remove("hidden");
          return;
        }
        box.classList.add("hidden");
        currentUser = {
          uid: "local-" + pendingAuth.email.replace(/[^a-z0-9]/g, "-"),
          displayName: pendingAuth.name,
          email: pendingAuth.email
        };
        pendingAuth = null;
        clearInterval(otpResendTimer);
        document.getElementById("gmailSimToast").classList.add("hidden");
        saveLocalState();
        renderAccountUI();
        closeLoginModal();
        showToast("تم التحقق من الرمز وتوثيق حسابك (Gmail) بنجاح.");
      });

      document.getElementById("resendOtpBtn").addEventListener("click", () => {
        if (!pendingAuth || otpResendRemaining > 0) return;
        pendingAuth.code = generateOtpCode();
        startOtpResendCountdown();
        showSimulatedGmailNotification(pendingAuth.code);
        showToast("تم إرسال رمز تحقق جديد.");
      });

      document.getElementById("changeGmailBtn").addEventListener("click", () => {
        document.getElementById("otpVerifyForm").classList.add("hidden");
        document.getElementById("localGmailForm").classList.remove("hidden");
        document.getElementById("authNoticeBox").classList.add("hidden");
      });

      document.getElementById("closeGmailSimToastBtn").addEventListener("click", () => {
        document.getElementById("gmailSimToast").classList.add("hidden");
      });

      // Comment character counter
      const commentInput = document.getElementById("commentText");
      commentInput.addEventListener("input", () => {
        document.getElementById("charCount").textContent = `${commentInput.value.length}/400`;
      });

      // Submit Comment
      document.getElementById("commentForm").addEventListener("submit", (e) => {
        e.preventDefault();
        if (!currentUser) return openLoginModal();
        if (state.globalCommentsLocked) return showToast("باب التعليقات مغلق حالياً.");
        if (isCurrentUserBanned()) return showToast("حسابك محظور من المشاركة.");

        const remaining = getRemainingCooldown();
        if (remaining > 0) return showToast(`يرجى الانتظار ${toArabicNumber(remaining)} ثانية.`);

        const text = commentInput.value.trim();
        if (text.length < 10) return showToast("التعليق قصير جداً، اكتب ١٠ أحرف على الأقل.");
        if (containsSuspiciousLink(text)) return showToast("حماية المجلس: يُمنع إدراج روابط خارجية.");
        if (containsBannedWord(text)) return showToast("تم رفض التعليق لاحتوائه على عبارات غير لائقة.");
        if (state.comments.some((c) => c.text.trim() === text)) return showToast("هذا التعليق مُرسَل مسبقاً، يُمنع التكرار.");

        state.comments.unshift({
          id: "c-" + Date.now(),
          authorUid: currentUser.uid,
          author: currentUser.displayName,
          authorEmail: currentUser.email,
          authorInitials: currentUser.displayName.charAt(0),
          verified: true,
          pageTag: document.getElementById("commentPageTag").value,
          text,
          createdAtMs: Date.now(),
          status: "pending",
          pinned: false,
          likes: 0,
          reports: 0,
          adminReply: ""
        });
        lastPostTime = Date.now();
        commentInput.value = "";
        document.getElementById("charCount").textContent = "0/400";
        saveLocalState();
        renderComments();
        updateCooldownUI();
        showToast("تم إرسال تعليقك بنجاح! وهو الآن بانتظار موافقة المشرف.");
      });

      // Delegated actions on approved comments (Like & Report)
      document.getElementById("commentsList").addEventListener("click", (e) => {
        const btn = e.target.closest("[data-action]");
        if (!btn) return;
        const action = btn.dataset.action;
        const id = btn.dataset.id;
        const comment = state.comments.find((c) => c.id === id);
        if (!comment) return;

        if (action === "like") {
          comment.likes = (comment.likes || 0) + 1;
          saveLocalState();
          renderComments();
        } else if (action === "report") {
          comment.reports = (comment.reports || 0) + 1;
          addAuditLog("بلاغ على تعليق", comment.author);
          saveLocalState();
          renderComments();
          renderAdminPanel();
          showToast("تم إرسال البلاغ إلى طابور مراجعة المشرف.");
        }
      });

      // Admin Passcode Form (SHA-256 verification without plaintext password)
      document.getElementById("adminPasscodeForm").addEventListener("submit", async (e) => {
        e.preventDefault();
        const val = document.getElementById("adminPasswordInput").value;
        try {
          const digest = await sha256Hex(val);
          if (digest !== ADMIN_PASSKEY_SHA256) {
            showToast("كلمة مرور المشرف غير صحيحة.");
            return;
          }
          isAdminUnlocked = true;
          document.getElementById("adminPasswordInput").value = "";
          addAuditLog("دخول المشرف", "تم فتح لوحة الإدارة");
          renderAdminPanel();
          showToast("تم فتح لوحة الإدارة بنجاح.");
        } catch (err) {
          showToast("تعذر التحقق من كلمة المرور.");
        }
      });

      // Admin Tabs
      document.querySelectorAll(".admin-tab-btn").forEach((btn) => {
        btn.addEventListener("click", () => switchAdminTab(btn.dataset.adminTab));
      });

      // Delegated Admin Actions
      document.getElementById("adminTabContent").addEventListener("click", (e) => {
        const btn = e.target.closest("[data-admin-action]");
        if (!btn) return;
        const action = btn.dataset.adminAction;
        const id = btn.dataset.id;

        if (action === "approve") {
          const c = state.comments.find((x) => x.id === id);
          if (c) { c.status = "approved"; addAuditLog("اعتماد تعليق", c.author); }
          showToast("تم اعتماد التعليق ونشره.");
        } else if (action === "reject") {
          const c = state.comments.find((x) => x.id === id);
          if (c) { c.status = "rejected"; addAuditLog("رفض تعليق", c.author); }
          showToast("تم رفض التعليق.");
        } else if (action === "delete") {
          state.comments = state.comments.filter((x) => x.id !== id);
          addAuditLog("حذف تعليق نهائياً", id);
          showToast("تم حذف التعليق نهائياً.");
        } else if (action === "pin") {
          const c = state.comments.find((x) => x.id === id);
          if (c) {
            c.pinned = !c.pinned;
            addAuditLog(c.pinned ? "تثبيت تعليق" : "إلغاء تثبيت تعليق", c.author);
            showToast(c.pinned ? "تم تثبيت التعليق في الأعلى." : "تم إلغاء تثبيت التعليق.");
          }
        } else if (action === "reply") {
          const c = state.comments.find((x) => x.id === id);
          const input = document.getElementById(`reply-input-${id}`);
          if (c && input) {
            c.adminReply = input.value.trim();
            addAuditLog("إضافة رد مشرف رسمي", c.author);
            showToast("تم حفظ رد المشرف الرسمي.");
          }
        } else if (action === "ban") {
          const uid = btn.dataset.uid;
          const email = btn.dataset.email;
          const name = btn.dataset.name;
          if (!state.bannedUsers.some((b) => b.uid === uid)) {
            state.bannedUsers.push({ uid, email, name, bannedAtMs: Date.now() });
            addAuditLog("حظر مستخدم", `${name} (${email || uid})`);
          }
          showToast(`تم حظر المستخدم: ${name}`);
        } else if (action === "manual-ban") {
          const input = document.getElementById("manualBanEmail");
          const email = input ? input.value.trim().toLowerCase() : "";
          if (!email) return showToast("أدخل بريداً إلكترونياً أولاً.");
          const uid = "manual-" + email.replace(/[^a-z0-9]/g, "-");
          if (!state.bannedUsers.some((b) => b.email === email)) {
            state.bannedUsers.push({ uid, email, name: email, bannedAtMs: Date.now() });
            addAuditLog("حظر يدوي", email);
          }
          showToast(`تم حظر البريد: ${email}`);
        } else if (action === "unban") {
          const uid = btn.dataset.uid;
          state.bannedUsers = state.bannedUsers.filter((b) => b.uid !== uid);
          addAuditLog("رفع حظر مستخدم", uid);
          showToast("تم رفع الحظر عن المستخدم.");
        } else if (action === "toggle-lock") {
          state.globalCommentsLocked = !state.globalCommentsLocked;
          addAuditLog(state.globalCommentsLocked ? "قفل التعليقات عامّاً" : "فتح التعليقات عامّاً");
          updateComposerLockState();
          showToast(state.globalCommentsLocked ? "تم قفل باب التعليقات." : "تم فتح باب التعليقات.");
        } else if (action === "export-json") {
          exportData("json");
          return;
        } else if (action === "export-csv") {
          exportData("csv");
          return;
        }

        saveLocalState();
        renderComments();
        updateComposerLockState();
        renderAdminPanel();
      });

      // Keyboard navigation
      document.addEventListener("keydown", (e) => {
        if (e.key === "Escape") {
          closeLoginModal();
          closeAdminModal();
        }
        if (e.target.tagName === "INPUT" || e.target.tagName === "TEXTAREA") return;
        if (e.key === "ArrowLeft") nextPage();
        if (e.key === "ArrowRight") prevPage();
      });
    });
  </script>
</body>
</html>سي
