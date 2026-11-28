<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>tieng-trung-moi-ngay</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700;800&family=Noto+Sans+SC:wght@400;500;700&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Be Vietnam Pro"', 'system-ui', 'sans-serif'],
            hanzi: ['"Noto Sans SC"', '"PingFang SC"', '"Microsoft YaHei"', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <style>
    :root {
      --bg-page: #FFFBF7;
      --bg-card: #FFFFFF;
      --bg-soft: #FFF7ED;
      --text-main: #1E293B;
      --text-sub: #475569;
      --border-orange: #FB923C;
    }
    html.dark {
      --bg-page: #0F172A;
      --bg-card: #1E293B;
      --bg-soft: #263244;
      --text-main: #F8FAFC;
      --text-sub: #CBD5E1;
      --border-orange: #EA580C;
    }
    html, body {
      background-color: var(--bg-page) !important;
      color: var(--text-main) !important;
      scroll-behavior: smooth;
      overflow-x: hidden;
      transition: background-color 0.25s ease, color 0.25s ease;
    }
    /* Nét viền màu cam đồng bộ cho toàn bộ các mục và thẻ */
    .border-slate-200, .border-slate-100, .border-orange-300, .orange-box {
      border-color: var(--border-orange) !important;
    }
    html.dark .bg-white, html.dark .bg-white\/95 { background-color: var(--bg-card) !important; }
    html.dark .bg-slate-50, html.dark .bg-slate-50\/60, html.dark .bg-slate-50\/50, html.dark .bg-slate-100, html.dark .bg-orange-50, html.dark .bg-orange-50\/60 {
      background-color: var(--bg-soft) !important;
    }
    html.dark .text-slate-900, html.dark .text-slate-800 { color: var(--text-main) !important; }
    html.dark .text-slate-700, html.dark .text-slate-600, html.dark .text-slate-500 { color: var(--text-sub) !important; }
    html.dark input, html.dark select, html.dark textarea {
      background-color: #0F172A !important;
      color: #F8FAFC !important;
      border-color: #EA580C !important;
    }
    html.dark .from-white { --tw-gradient-from: #1E293B !important; }
    html.dark .via-orange-50\/50 { --tw-gradient-via: #1E293B !important; }
    html.dark .to-slate-50 { --tw-gradient-to: #0F172A !important; }
    html.dark .from-slate-50 { --tw-gradient-from: #263244 !important; }
    html.dark .to-white { --tw-gradient-to: #1E293B !important; }

    .hanzi { font-family: "Noto Sans SC", "PingFang SC", "Microsoft YaHei", sans-serif; }
    .tone-1 { color: #E11D48; }
    .tone-2 { color: #D97706; }
    .tone-3 { color: #059669; }
    .tone-4 { color: #2563EB; }
    .tone-0 { color: #64748B; }
    html.dark .tone-1 { color: #FB7185; }
    html.dark .tone-2 { color: #FBBF24; }
    html.dark .tone-3 { color: #34D399; }
    html.dark .tone-4 { color: #60A5FA; }

    .tianzige {
      background-image:
        linear-gradient(to right, transparent 49.5%, rgba(234, 88, 12, 0.32) 49.5%, rgba(234, 88, 12, 0.32) 50.5%, transparent 50.5%),
        linear-gradient(to bottom, transparent 49.5%, rgba(234, 88, 12, 0.32) 49.5%, rgba(234, 88, 12, 0.32) 50.5%, transparent 50.5%),
        linear-gradient(45deg, transparent 49.6%, rgba(234, 88, 12, 0.16) 49.6%, rgba(234, 88, 12, 0.16) 50.4%, transparent 50.4%),
        linear-gradient(-45deg, transparent 49.6%, rgba(234, 88, 12, 0.16) 49.6%, rgba(234, 88, 12, 0.16) 50.4%, transparent 50.4%);
      touch-action: none;
    }

    @keyframes floatFun {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-3px) rotate(2deg); }
    }
    .fun-float { animation: floatFun 3s ease-in-out infinite; }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: var(--bg-soft); }
    ::-webkit-scrollbar-thumb { background: #FB923C; border-radius: 999px; }
  </style>
</head>
<body class="font-sans antialiased pb-20 lg:pb-0 selection:bg-orange-100 selection:text-orange-700">

  <!-- TOAST -->
  <div id="toast-container" class="fixed top-16 right-3 left-3 sm:left-auto z-[100] flex flex-col gap-2 sm:max-w-sm"></div>

  <!-- HEADER -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b-2 border-orange-300 shadow-sm">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 h-14 sm:h-16 flex items-center justify-between gap-2">
      <a href="#top" class="flex items-center gap-2 shrink-0">
        <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-xl bg-gradient-to-br from-orange-500 to-rose-600 flex items-center justify-center text-white font-hanzi text-lg sm:text-xl font-bold shadow-sm border border-orange-300">
          中
        </div>
        <div>
          <span class="font-extrabold text-sm sm:text-lg tracking-tight text-slate-900">Tiếng Trung <span class="text-orange-600">Quang Phú</span></span>
          <span class="hidden sm:block text-[11px] font-medium text-slate-500 -mt-1">HSK 1–6 · Phản xạ · Xem phim · Voice AI</span>
        </div>
      </a>

      <nav class="hidden lg:flex items-center gap-4 text-xs xl:text-sm font-bold text-slate-600">
        <a href="#roadmap" class="hover:text-orange-600 transition">HSK 1–6</a>
        <a href="#workspace" onclick="switchLessonTab('vocab')" class="hover:text-orange-600 transition">Từ vựng</a>
        <a href="#workspace" onclick="switchLessonTab('reflex')" class="hover:text-orange-600 transition">⚡ Phản xạ</a>
        <a href="#workspace" onclick="switchLessonTab('movies')" class="hover:text-orange-600 transition">🎬 Xem phim</a>
        <a href="#workspace" onclick="switchLessonTab('exam')" class="hover:text-orange-600 transition">🎓 Ôn thi HSK</a>
        <a href="#ai-tutor-panel" class="hover:text-orange-600 transition flex items-center gap-1">
          <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span> Voice AI
        </a>
        <a href="#student-hub" class="hover:text-orange-600 transition">Báo cáo</a>
        <button onclick="openSecurityModal('security')" class="text-teal-600 hover:underline">🛡️ 2FA</button>
      </nav>

      <div class="flex items-center gap-1.5 shrink-0">
        <button id="theme-toggle-btn" onclick="toggleTheme()" class="px-2.5 py-1.5 rounded-xl border-2 border-orange-300 bg-orange-50 text-xs font-bold text-slate-700 flex items-center gap-1">
          🌙 <span class="hidden sm:inline">Tối</span>
        </button>
        <div id="header-auth-area" class="flex items-center gap-1.5"></div>
      </div>
    </div>
  </header>

  <!-- HERO + TÌM KIẾM CÂU DÀI & TỪ VỰNG -->
  <section id="top" class="bg-gradient-to-b from-white via-orange-50/50 to-slate-50 border-b-2 border-orange-300">
    <div class="max-w-7xl mx-auto px-3.5 sm:px-6 py-6 sm:py-9">
      <div class="grid lg:grid-cols-12 gap-5 items-center">
        <div class="lg:col-span-7 space-y-3.5">
          <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-orange-50 border-2 border-orange-300 text-orange-700 text-[11px] sm:text-xs font-bold">
            ✨ Tiếng Trung Quang Phú · Học vui · Phản xạ nhanh · Luyện thi HSK
          </div>
          <h1 class="text-2xl sm:text-4xl lg:text-5xl font-extrabold text-slate-900 leading-tight">
            Chinh phục Tiếng Trung cùng <span class="text-orange-600">Gia Sư Voice AI</span>
          </h1>
          <p class="text-slate-600 text-xs sm:text-base leading-relaxed max-w-2xl">
            Từ vựng có hình minh họa vui nhộn, luyện phản xạ 6 giây, xem phim hoạt hình & ngôn tình song ngữ, bộ đề 10–60 câu mỗi cấp, ôn thi HSK tính giờ và trợ lý AI Voice Chat 2 chiều.
          </p>

          <!-- Thanh tìm kiếm từ vựng & câu dài -->
          <div class="relative max-w-xl">
            <div class="flex items-center bg-white border-2 border-orange-400 focus-within:ring-4 focus-within:ring-orange-200 rounded-2xl p-1 shadow-sm transition">
              <span class="pl-2.5 pr-1.5 text-orange-500">🔍</span>
              <input
                id="quick-search-input"
                type="text"
                oninput="handleQuickSearch(this.value)"
                placeholder="Tìm từ vựng hoặc câu dài (VD: nha hang, phong van, hoi duong...)"
                class="w-full py-2 text-xs sm:text-sm text-slate-800 placeholder:text-slate-400 focus:outline-none bg-transparent"
              />
              <button onclick="document.getElementById('quick-search-input').value=''; handleQuickSearch('');" class="px-2.5 py-1.5 text-xs font-bold text-slate-500 hover:text-orange-600 shrink-0">Xóa</button>
            </div>
            <div class="flex flex-wrap gap-1.5 mt-2">
              <span class="text-[11px] font-bold text-slate-500 py-1">Câu dài hay dùng:</span>
              <button type="button" onclick="quickFillSearch('nhà hàng')" class="px-2.5 py-1 rounded-full bg-white border border-orange-300 text-[11px] font-semibold text-slate-700">🍜 Nhà hàng</button>
              <button type="button" onclick="quickFillSearch('phỏng vấn')" class="px-2.5 py-1 rounded-full bg-white border border-orange-300 text-[11px] font-semibold text-slate-700">💼 Phỏng vấn</button>
              <button type="button" onclick="quickFillSearch('hỏi đường')" class="px-2.5 py-1 rounded-full bg-white border border-orange-300 text-[11px] font-semibold text-slate-700">🗺️ Hỏi đường</button>
              <button type="button" onclick="quickFillSearch('ngôn tình')" class="px-2.5 py-1 rounded-full bg-white border border-orange-300 text-[11px] font-semibold text-slate-700">💖 Thoại phim</button>
            </div>
            <div id="quick-search-results" class="hidden absolute left-0 right-0 mt-1.5 bg-white border-2 border-orange-400 rounded-2xl shadow-2xl z-30 max-h-[60vh] overflow-y-auto divide-y divide-orange-200"></div>
          </div>
        </div>

        <div class="lg:col-span-5 grid grid-cols-2 gap-3">
          <div class="bg-white p-3.5 rounded-2xl border-2 border-orange-300 shadow-sm">
            <div class="text-[11px] font-bold uppercase text-slate-400">Ngân hàng đề HSK</div>
            <div class="text-xl sm:text-2xl font-extrabold text-orange-600 mt-1">210 Câu HSK</div>
            <p class="text-[11px] text-slate-500 mt-0.5">HSK 1 (10) → HSK 6 (60)</p>
          </div>
          <div class="bg-white p-3.5 rounded-2xl border-2 border-orange-300 shadow-sm">
            <div class="text-[11px] font-bold uppercase text-slate-400">Chuỗi luyện tập</div>
            <div class="text-xl sm:text-2xl font-extrabold text-amber-500 mt-1" id="stat-streak">🔥 1 ngày</div>
            <p class="text-[11px] text-slate-500 mt-0.5" id="stat-today-date">Đề mới mỗi ngày</p>
          </div>
          <div class="col-span-2 bg-white p-3.5 rounded-2xl border-2 border-orange-300 shadow-sm">
            <div class="flex items-center justify-between mb-2">
              <span class="text-[11px] font-bold uppercase tracking-wider text-slate-500">4 Thanh điệu Pinyin</span>
              <span class="text-[10px] px-2 py-0.5 rounded-full bg-orange-100 text-orange-700 font-bold">Màu dễ nhớ</span>
            </div>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-1.5 text-center text-[11px] font-bold">
              <div class="p-1.5 rounded-xl bg-rose-500/10 border border-orange-200 tone-1">1. Ngang (mā)</div>
              <div class="p-1.5 rounded-xl bg-amber-500/10 border border-orange-200 tone-2">2. Sắc (má)</div>
              <div class="p-1.5 rounded-xl bg-emerald-500/10 border border-orange-200 tone-3">3. Hỏi (mǎ)</div>
              <div class="p-1.5 rounded-xl bg-blue-500/10 border border-orange-200 tone-4">4. Nặng (mà)</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- PHÂN CẤP BẬC HỌC HSK 1 - HSK 6 -->
  <section id="roadmap" class="max-w-7xl mx-auto px-3.5 sm:px-6 py-6 sm:py-8">
    <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-3 mb-4">
      <div>
        <span class="text-[11px] font-bold uppercase tracking-wider text-orange-600">Lộ trình chuẩn quốc tế</span>
        <h2 class="text-xl sm:text-3xl font-extrabold text-slate-900 mt-0.5">Phân cấp bậc học (HSK 1 – HSK 6)</h2>
      </div>
      <div class="flex overflow-x-auto no-scrollbar bg-white p-1 rounded-xl border-2 border-orange-300 shadow-sm text-xs font-bold self-start max-w-full">
        <button onclick="filterLevels('all')" id="filter-all" class="px-3 py-1.5 rounded-lg bg-orange-500 text-white shrink-0">Tất cả</button>
        <button onclick="filterLevels('beginner')" id="filter-beginner" class="px-3 py-1.5 rounded-lg text-slate-600 shrink-0">Sơ cấp (1-2)</button>
        <button onclick="filterLevels('intermediate')" id="filter-intermediate" class="px-3 py-1.5 rounded-lg text-slate-600 shrink-0">Trung cấp (3-4)</button>
        <button onclick="filterLevels('advanced')" id="filter-advanced" class="px-3 py-1.5 rounded-lg text-slate-600 shrink-0">Cao cấp (5-6)</button>
      </div>
    </div>
    <div id="hsk-cards-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3.5 sm:gap-4"></div>
  </section>

  <!-- KHU VỰC HỌC TẬP TOÀN DIỆN + VOICE AI PRO -->
  <section id="workspace" class="max-w-7xl mx-auto px-3.5 sm:px-6 pb-10">
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">

      <!-- CỘT TRÁI (7/12): 9 CHẾ ĐỘ HỌC & LUYỆN THI -->
      <div class="lg:col-span-7 bg-white rounded-2xl border-2 border-orange-300 shadow-sm overflow-hidden">
        <div class="p-4 sm:p-5 bg-gradient-to-r from-slate-50 to-white border-b-2 border-orange-300">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <div class="flex items-center gap-2">
                <span id="active-level-badge" class="px-2.5 py-0.5 rounded-lg bg-orange-100 text-orange-700 text-xs font-extrabold border border-orange-300">HSK 1</span>
                <span id="active-tier-badge" class="px-2.5 py-0.5 rounded-lg bg-amber-100 text-amber-800 text-xs font-bold">Sơ cấp</span>
              </div>
              <h3 id="active-lesson-title" class="text-lg sm:text-xl font-extrabold text-slate-900 mt-1.5"></h3>
              <p id="active-lesson-desc" class="text-xs sm:text-sm text-slate-600 mt-0.5"></p>
            </div>
            <label class="inline-flex items-center gap-2 cursor-pointer bg-white px-3 py-1.5 rounded-xl border-2 border-orange-300 text-xs font-bold text-slate-700">
              <input type="checkbox" id="toggle-pinyin" checked onchange="renderLessonContent()" class="accent-orange-600 w-4 h-4" />
              Hiện Pinyin
            </label>
          </div>

          <!-- Dãy Tab tính năng (cuộn ngang mượt trên điện thoại) -->
          <div class="flex overflow-x-auto no-scrollbar gap-1.5 mt-4 pb-1">
            <button onclick="switchLessonTab('vocab')" id="tab-btn-vocab" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold border border-orange-300 bg-orange-500 text-white">📖 Từ vựng vui</button>
            <button onclick="switchLessonTab('reflex')" id="tab-btn-reflex" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold border border-orange-300 bg-slate-100 text-slate-700">⚡ Luyện phản xạ</button>
            <button onclick="switchLessonTab('movies')" id="tab-btn-movies" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold border border-orange-300 bg-slate-100 text-slate-700">🎬 Xem phim</button>
            <button onclick="switchLessonTab('reading')" id="tab-btn-reading" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold border border-orange-300 bg-slate-100 text-slate-700">📰 Đọc & Dịch</button>
            <button onclick="switchLessonTab('grammar')" id="tab-btn-grammar" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold border border-orange-300 bg-slate-100 text-slate-700">📐 Ngữ pháp</button>
            <button onclick="switchLessonTab('writing')" id="tab-btn-writing" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold border border-orange-300 bg-slate-100 text-slate-700">✍️ Tập viết</button>
            <button onclick="switchLessonTab('quiz')" id="tab-btn-quiz" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold border border-orange-300 bg-slate-100 text-slate-700">✅ Bài tập (10–60)</button>
            <button onclick="switchLessonTab('exam')" id="tab-btn-exam" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold border border-orange-300 bg-slate-100 text-slate-700">🎓 Ôn thi HSK</button>
            <button onclick="switchLessonTab('daily')" id="tab-btn-daily" class="shrink-0 px-3 py-2 rounded-xl text-xs font-bold border border-orange-300 bg-amber-100 text-amber-800">🔥 Đề hôm nay</button>
          </div>
        </div>

        <div id="lesson-tab-content" class="p-3.5 sm:p-5 min-h-[400px]"></div>
      </div>

      <!-- CỘT PHẢI (5/12): GIA SƯ VOICE AI PRO -->
      <div id="ai-tutor-panel" class="lg:col-span-5 bg-white rounded-2xl border-2 border-orange-400 shadow-sm overflow-hidden flex flex-col h-[500px] lg:h-[700px] lg:sticky lg:top-20">
        <div class="p-3.5 bg-gradient-to-r from-orange-500 via-rose-600 to-amber-500 text-white flex items-center justify-between gap-2 border-b-2 border-orange-300">
          <div class="flex items-center gap-2.5 min-w-0">
            <div class="w-10 h-10 rounded-full bg-white text-orange-600 flex items-center justify-center font-extrabold text-lg shadow-sm shrink-0 border-2 border-orange-200">老</div>
            <div class="min-w-0">
              <div class="font-extrabold text-sm flex items-center gap-1.5 truncate">
                Cô Tiểu Hoa AI Pro
                <span class="px-1.5 py-0.5 rounded bg-white/25 text-[9px] uppercase">Voice</span>
              </div>
              <div id="ai-mode-status" class="text-[11px] text-orange-50 truncate">AI Pro + Voice Chat 2 chiều</div>
            </div>
          </div>
          <div class="flex items-center gap-1 shrink-0">
            <button id="ai-auto-voice-btn" onclick="toggleAIAutoVoice()" title="Tự động đọc giọng AI" class="px-2 py-1.5 rounded-xl bg-white/20 hover:bg-white/30 text-[11px] font-bold">🔊 Bật</button>
            <button onclick="openGeminiKeyModal()" class="px-2.5 py-1.5 rounded-xl bg-white/20 hover:bg-white/30 text-[11px] font-bold">🔑 Pro Key</button>
          </div>
        </div>

        <!-- Gợi ý & Chọn ngôn ngữ Mic -->
        <div class="p-2 bg-orange-50/60 border-b border-orange-200 flex items-center justify-between gap-2">
          <div class="flex overflow-x-auto no-scrollbar gap-1.5">
            <button onclick="sendQuickAI('Luyện hội thoại giao tiếp phản xạ HSK với tôi')" class="shrink-0 px-2.5 py-1 rounded-lg bg-white border border-orange-300 text-[11px] font-semibold text-slate-700">💬 Hội thoại</button>
            <button onclick="sendQuickAI('Giải thích từ vựng và mẹo nhớ vui cho cấp độ đang học')" class="shrink-0 px-2.5 py-1 rounded-lg bg-white border border-orange-300 text-[11px] font-semibold text-slate-700">🎨 Mẹo nhớ</button>
            <button onclick="sendQuickAI('Cho tôi mẹo đạt điểm cao kỳ thi HSK')" class="shrink-0 px-2.5 py-1 rounded-lg bg-white border border-orange-300 text-[11px] font-semibold text-slate-700">🎓 Mẹo thi HSK</button>
          </div>
          <select id="voice-lang-select" class="shrink-0 px-2 py-1 rounded-lg border border-orange-300 bg-white text-[10px] font-bold text-slate-700">
            <option value="zh-CN">🎙️ Nói Trung</option>
            <option value="vi-VN">🎙️ Nói Việt</option>
          </select>
        </div>

        <div id="ai-chat-messages" class="flex-1 overflow-y-auto p-3.5 space-y-3 bg-slate-50/40"></div>

        <!-- Thanh nhập Voice + Text -->
        <form onsubmit="handleSendAI(event)" class="p-2.5 bg-white border-t-2 border-orange-200 flex items-center gap-1.5">
          <button type="button" id="ai-mic-btn" onclick="startAIVoiceInput()" title="Bấm để nói Voice Chat" class="w-10 h-10 rounded-xl bg-orange-100 hover:bg-orange-200 border border-orange-300 text-orange-700 flex items-center justify-center text-base shrink-0 transition">
            🎙️
          </button>
          <input id="ai-chat-input" type="text" placeholder="Nói hoặc gõ tiếng Trung / Việt..." class="flex-1 min-w-0 px-3 py-2 rounded-xl bg-slate-50 border border-orange-300 focus:border-orange-500 text-xs sm:text-sm text-slate-800 focus:outline-none" />
          <button type="submit" id="ai-send-btn" class="px-3.5 py-2 rounded-xl bg-orange-500 hover:bg-orange-600 text-white text-xs sm:text-sm font-bold shrink-0">Gửi</button>
        </form>
      </div>

    </div>
  </section>

  <!-- GỬI THÔNG TIN HỌC VIÊN & PHẢN HỒI ĐÁNH GIÁ -->
  <section id="student-hub" class="max-w-7xl mx-auto px-3.5 sm:px-6 pb-12">
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">

      <div class="lg:col-span-6 bg-white rounded-2xl border-2 border-orange-300 shadow-sm p-4 sm:p-6 space-y-4">
        <div class="flex items-start justify-between gap-2">
          <div>
            <span class="text-[11px] font-bold uppercase text-orange-600">Đồng bộ kết quả</span>
            <h3 class="text-lg sm:text-xl font-extrabold text-slate-900 mt-0.5">📩 Gửi thông tin học viên về Trung tâm</h3>
          </div>
          <button onclick="exportReportsCSV()" class="shrink-0 px-3 py-1.5 rounded-xl bg-orange-50 border border-orange-300 text-xs font-bold text-orange-700">⬇️ Xuất CSV</button>
        </div>

        <form onsubmit="submitStudentReport(event)" class="space-y-3">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <input id="rep-name" type="text" required class="px-3 py-2 rounded-xl border border-orange-300 text-sm" placeholder="Họ tên học viên *" />
            <input id="rep-phone" type="tel" required class="px-3 py-2 rounded-xl border border-orange-300 text-sm" placeholder="SĐT / Zalo *" />
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <input id="rep-email" type="email" class="px-3 py-2 rounded-xl border border-orange-300 text-sm" placeholder="Email học viên" />
            <select id="rep-target" class="px-3 py-2 rounded-xl border border-orange-300 text-sm">
              <option value="HSK 1">Mục tiêu: HSK 1</option>
              <option value="HSK 2">Mục tiêu: HSK 2</option>
              <option value="HSK 3">Mục tiêu: HSK 3</option>
              <option value="HSK 4" selected>Mục tiêu: HSK 4</option>
              <option value="HSK 5">Mục tiêu: HSK 5</option>
              <option value="HSK 6">Mục tiêu: HSK 6</option>
            </select>
          </div>
          <textarea id="rep-note" rows="2" class="w-full px-3 py-2 rounded-xl border border-orange-300 text-sm" placeholder="Ghi chú kết quả thi thử / lịch học muốn gửi thầy cô Quang Phú..."></textarea>
          <details class="p-3 rounded-xl bg-orange-50/60 border border-orange-300 text-xs">
            <summary class="font-bold text-slate-700 cursor-pointer">⚙️ Cấu hình Email giáo viên / Webhook nhận dữ liệu</summary>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 mt-2">
              <input id="admin-email-target" type="email" value="quangphu.center@gmail.com" class="px-2.5 py-1.5 rounded-lg border border-orange-300 text-xs" />
              <input id="admin-webhook-url" type="url" placeholder="https://formspree.io/f/..." class="px-2.5 py-1.5 rounded-lg border border-orange-300 text-xs" />
            </div>
          </details>
          <div class="flex flex-col sm:flex-row gap-2">
            <button type="submit" class="flex-1 py-2.5 px-4 rounded-xl bg-orange-500 hover:bg-orange-600 text-white font-bold text-sm">📤 Gửi thông tin & Điểm số</button>
            <button type="button" onclick="sendViaEmailApp()" class="px-4 py-2.5 rounded-xl bg-rose-50 text-rose-700 border border-orange-300 font-bold text-xs">✉️ Mở app Email</button>
          </div>
        </form>

        <div class="pt-3 border-t border-orange-200">
          <div class="text-xs font-extrabold text-slate-700 mb-2">📋 Hồ sơ đã ghi nhận (<span id="reports-count">0</span>)</div>
          <div id="submitted-reports-list" class="space-y-2 max-h-36 overflow-y-auto"></div>
        </div>
      </div>

      <div class="lg:col-span-6 bg-white rounded-2xl border-2 border-orange-300 shadow-sm p-4 sm:p-6 space-y-4">
        <div class="flex items-center justify-between gap-2">
          <div>
            <span class="text-[11px] font-bold uppercase text-amber-600">Cộng đồng học viên</span>
            <h3 class="text-lg sm:text-xl font-extrabold text-slate-900 mt-0.5">⭐ Phản hồi & Đánh giá</h3>
          </div>
          <div class="text-right bg-amber-50 border-2 border-orange-300 px-3 py-1.5 rounded-2xl shrink-0">
            <div class="text-base sm:text-lg font-extrabold text-amber-600" id="avg-rating-score">5.0 ★</div>
            <div class="text-[10px] font-bold text-slate-600" id="total-reviews-count">3 đánh giá</div>
          </div>
        </div>

        <form onsubmit="submitReview(event)" class="p-3.5 rounded-2xl bg-orange-50/50 border border-orange-300 space-y-2.5">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span class="text-xs font-bold text-slate-700">Chấm điểm trải nghiệm:</span>
            <div id="star-rating-picker" class="flex items-center gap-1 text-2xl cursor-pointer select-none">
              <button type="button" onclick="setRating(1)">★</button>
              <button type="button" onclick="setRating(2)">★</button>
              <button type="button" onclick="setRating(3)">★</button>
              <button type="button" onclick="setRating(4)">★</button>
              <button type="button" onclick="setRating(5)">★</button>
            </div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
            <input id="rev-name" type="text" required placeholder="Tên của bạn" class="px-3 py-2 rounded-xl border border-orange-300 text-sm" />
            <select id="rev-category" class="px-3 py-2 rounded-xl border border-orange-300 text-sm">
              <option value="Từ vựng hình ảnh vui">Từ vựng hình ảnh vui</option>
              <option value="Phản xạ & Voice AI">Phản xạ & Voice AI</option>
              <option value="Xem phim & Đọc dịch">Xem phim & Đọc dịch</option>
              <option value="Ôn thi HSK 1-6">Ôn thi HSK 1-6</option>
            </select>
          </div>
          <textarea id="rev-comment" rows="2" required placeholder="Nhận xét hoặc góp ý của bạn..." class="w-full px-3 py-2 rounded-xl border border-orange-300 text-sm"></textarea>
          <button type="submit" class="w-full py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm">Gửi đánh giá</button>
        </form>

        <div id="reviews-list" class="space-y-2.5 max-h-52 overflow-y-auto"></div>
      </div>

    </div>
  </section>

  <!-- FOOTER -->
  <footer class="bg-white border-t-2 border-orange-300 py-6">
    <div class="max-w-7xl mx-auto px-4 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-slate-500 text-center">
      <div><strong class="text-slate-800">Tiếng Trung Quang Phú</strong> — HSK 1–6 · Phản xạ · Xem phim · Voice AI Pro · Bảo mật 2FA.</div>
      <div class="flex items-center gap-4 font-semibold">
        <button onclick="openSecurityModal('profile')" class="hover:text-orange-600">Hồ sơ</button>
        <button onclick="openSecurityModal('security')" class="hover:text-orange-600">Bảo mật 2FA</button>
        <a href="#student-hub" class="hover:text-orange-600">Báo cáo</a>
      </div>
    </div>
  </footer>

  <!-- THANH ĐIỀU HƯỚNG DƯỚI CÙNG CHO ĐIỆN THOẠI -->
  <nav class="lg:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur border-t-2 border-orange-400 shadow-lg">
    <div class="grid grid-cols-5 h-16 text-[10px] font-bold text-slate-600">
      <a href="#workspace" onclick="switchLessonTab('vocab')" class="flex flex-col items-center justify-center gap-0.5 hover:text-orange-600"><span class="text-lg">📖</span><span>Từ vựng</span></a>
      <a href="#workspace" onclick="switchLessonTab('reflex')" class="flex flex-col items-center justify-center gap-0.5 hover:text-orange-600"><span class="text-lg">⚡</span><span>Phản xạ</span></a>
      <a href="#workspace" onclick="switchLessonTab('movies')" class="flex flex-col items-center justify-center gap-0.5 hover:text-orange-600"><span class="text-lg">🎬</span><span>Xem phim</span></a>
      <a href="#workspace" onclick="switchLessonTab('exam')" class="flex flex-col items-center justify-center gap-0.5 hover:text-orange-600"><span class="text-lg">🎓</span><span>Thi HSK</span></a>
      <a href="#ai-tutor-panel" class="flex flex-col items-center justify-center gap-0.5 text-orange-600"><span class="text-lg">🎙️</span><span>Voice AI</span></a>
    </div>
  </nav>

  <!-- MODAL 1: ĐĂNG NHẬP / ĐĂNG KÝ -->
  <div id="auth-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-3">
    <div class="bg-white w-full max-w-md rounded-2xl border-2 border-orange-400 shadow-2xl overflow-hidden max-h-[90vh] overflow-y-auto">
      <div class="px-5 py-3.5 bg-orange-50 border-b border-orange-200 flex items-center justify-between">
        <div>
          <h3 id="auth-modal-title" class="font-extrabold text-base text-slate-900">Đăng nhập Tiếng Trung Quang Phú</h3>
          <p class="text-[11px] text-slate-500">Bảo mật 2 lớp (2FA) · Liên kết MXH</p>
        </div>
        <button onclick="closeModal('auth-modal')" class="w-8 h-8 rounded-lg hover:bg-orange-100 text-slate-500 font-bold">✕</button>
      </div>
      <div class="p-5 space-y-3.5">
        <div class="grid grid-cols-2 bg-slate-100 p-1 rounded-xl text-xs font-bold border border-orange-200">
          <button onclick="switchAuthMode('login')" id="auth-tab-login" class="py-2 rounded-lg bg-white text-slate-900 shadow-xs">Đăng nhập</button>
          <button onclick="switchAuthMode('register')" id="auth-tab-register" class="py-2 rounded-lg text-slate-600">Đăng ký mới</button>
        </div>
        <form onsubmit="handleAuthSubmit(event)" class="space-y-3">
          <div id="register-name-group" class="hidden"><input id="auth-name" type="text" placeholder="Họ và tên" class="w-full px-3 py-2.5 rounded-xl border border-orange-300 text-sm" /></div>
          <input id="auth-email" type="email" required value="hocvien@quangphu.vn" placeholder="Email" class="w-full px-3 py-2.5 rounded-xl border border-orange-300 text-sm" />
          <div id="register-phone-group" class="hidden"><input id="auth-phone" type="tel" placeholder="Số điện thoại (+84)" class="w-full px-3 py-2.5 rounded-xl border border-orange-300 text-sm" /></div>
          <div class="relative">
            <input id="auth-password" type="password" required oninput="evaluatePasswordStrength(this.value)" value="QuangPhu@2026" class="w-full px-3 py-2.5 pr-14 rounded-xl border border-orange-300 text-sm" />
            <button type="button" onclick="togglePasswordVisibility('auth-password', this)" class="absolute right-3 top-2.5 text-xs font-bold text-slate-500">Hiện</button>
          </div>
          <div id="password-strength-box" class="hidden">
            <div class="h-1.5 w-full bg-slate-100 rounded-full overflow-hidden"><div id="password-strength-bar" class="h-full w-0 transition-all"></div></div>
            <p id="password-strength-text" class="text-[11px] text-slate-500 mt-1">Gồm chữ hoa, thường, số & ký tự đặc biệt</p>
          </div>
          <label id="register-terms-group" class="hidden items-start gap-2 text-xs text-slate-600 cursor-pointer">
            <input id="auth-terms" type="checkbox" class="mt-0.5 accent-orange-600 w-4 h-4 rounded" />
            <span>Tôi đồng ý Điều khoản & Chính sách bảo mật dữ liệu cá nhân.</span>
          </label>
          <button type="submit" id="auth-submit-btn" class="w-full py-2.5 rounded-xl bg-orange-500 text-white font-bold text-sm">Đăng nhập an toàn</button>
        </form>
        <div class="grid grid-cols-2 gap-2 text-xs font-bold">
          <button onclick="handleSocialLogin('Google')" class="py-2 rounded-xl border border-orange-300 text-slate-700"><span class="text-rose-600">G</span> Google</button>
          <button onclick="handleSocialLogin('Facebook')" class="py-2 rounded-xl border border-orange-300 text-blue-700">f Facebook</button>
          <button onclick="handleSocialLogin('Zalo')" class="py-2 rounded-xl border border-orange-300 text-sky-600">Z Zalo</button>
          <button onclick="handleSocialLogin('Apple')" class="py-2 rounded-xl border border-orange-300 text-slate-900"> Apple</button>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL 2: 2FA CHALLENGE -->
  <div id="mfa-challenge-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-sm rounded-2xl border-2 border-orange-400 shadow-2xl p-5 space-y-4">
      <div class="text-center">
        <div class="text-3xl mb-1">🛡️</div>
        <h3 class="font-extrabold text-lg">Xác thực 2 lớp (2FA)</h3>
        <p class="text-xs text-slate-600 mt-1">Mã dùng thử: <strong class="text-orange-600">123456</strong></p>
      </div>
      <form onsubmit="verifyLogin2FA(event)" class="space-y-3">
        <input id="mfa-login-code" type="text" maxlength="6" required placeholder="123456" class="w-full text-center tracking-[0.4em] font-extrabold text-lg px-4 py-3 rounded-xl border-2 border-orange-300" />
        <button type="submit" class="w-full py-2.5 rounded-xl bg-orange-500 text-white font-bold text-sm">Xác nhận</button>
        <button type="button" onclick="closeModal('mfa-challenge-modal')" class="w-full py-1.5 text-xs font-semibold text-slate-500">Hủy</button>
      </form>
    </div>
  </div>

  <!-- MODAL 3: TRUNG TÂM TÀI KHOẢN & BẢO MẬT -->
  <div id="security-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-3">
    <div class="bg-white w-full max-w-3xl rounded-2xl border-2 border-orange-400 shadow-2xl overflow-hidden max-h-[90vh] flex flex-col">
      <div class="px-5 py-3.5 bg-orange-50 border-b border-orange-200 flex items-center justify-between">
        <h3 class="font-extrabold text-base sm:text-lg text-slate-900">🛡️ Tài khoản, Liên kết MXH & Bảo mật 2FA</h3>
        <button onclick="closeModal('security-modal')" class="w-8 h-8 rounded-lg hover:bg-orange-100 font-bold">✕</button>
      </div>
      <div class="px-4 pt-2.5 bg-orange-50/50 border-b border-orange-200 flex gap-2 overflow-x-auto no-scrollbar text-xs font-bold">
        <button onclick="switchSecurityTab('profile')" id="sec-tab-profile" class="shrink-0 px-3.5 py-2 rounded-t-xl bg-white border border-b-0 border-orange-300 text-orange-600">👤 Hồ sơ & MXH</button>
        <button onclick="switchSecurityTab('security')" id="sec-tab-security" class="shrink-0 px-3.5 py-2 rounded-t-xl text-slate-600">🔐 Bảo mật 2FA</button>
        <button onclick="switchSecurityTab('sessions')" id="sec-tab-sessions" class="shrink-0 px-3.5 py-2 rounded-t-xl text-slate-600">📱 Thiết bị</button>
      </div>
      <div id="security-modal-body" class="p-4 sm:p-6 overflow-y-auto space-y-4"></div>
    </div>
  </div>

  <!-- MODAL 4: CẤU HÌNH AI PRO GEMINI KEY -->
  <div id="gemini-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-md rounded-2xl border-2 border-orange-400 shadow-2xl p-5 space-y-3.5">
      <div class="flex items-center justify-between">
        <h3 class="font-extrabold text-base sm:text-lg">🔑 Cấu hình AI Pro (Google Gemini)</h3>
        <button onclick="closeModal('gemini-modal')" class="text-slate-400 font-bold">✕</button>
      </div>
      <p class="text-xs text-slate-600">Dán API Key miễn phí từ <strong>aistudio.google.com</strong> và chọn cấp độ AI mạnh nhất để Cô Tiểu Hoa hỗ trợ chuyên sâu.</p>
      <div>
        <label class="text-xs font-bold text-slate-700">Model AI ưu tiên:</label>
        <select id="gemini-model-select" class="w-full mt-1 px-3 py-2 rounded-xl border border-orange-300 text-xs font-bold">
          <option value="gemini-3.8-flash">Gemini 3.8 Flash (Thông minh nhất & Phản hồi siêu nhanh)</option>
          <option value="gemini-pro-latest">Gemini Pro Latest (Lập luận & Ngữ pháp chuyên sâu)</option>
          <option value="gemini-3.1-pro-preview">Gemini 3.1 Pro Preview (Phân tích học thuật HSK 5-6)</option>
        </select>
      </div>
      <input id="gemini-key-input" type="password" placeholder="Dán API Key AIzaSy..." class="w-full px-3.5 py-2.5 rounded-xl border border-orange-300 text-sm" />
      <div class="flex gap-2">
        <button onclick="saveGeminiKey()" class="flex-1 py-2.5 rounded-xl bg-orange-500 text-white font-bold text-sm">Lưu & Kích hoạt AI Pro</button>
        <button onclick="clearGeminiKey()" class="px-4 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-bold text-xs">Xóa Key</button>
      </div>
    </div>
  </div>

  <script>
    // ==================== 1. CÂU DÀI GIAO TIẾP & KHO PHIM HOẠT HÌNH + NGÔN TÌNH ====================
    const LONG_SENTENCES = [
      { topic: "Chào hỏi", hsk: "HSK 1", hanzi: "你好！很高兴认识你，请问你叫什么名字？", pinyin: "Nǐ hǎo! Hěn gāoxìng rènshi nǐ, qǐngwèn nǐ jiào shénme míngzi?", viet: "Xin chào! Rất vui được làm quen với bạn, xin hỏi bạn tên là gì?" },
      { topic: "Nhà hàng", hsk: "HSK 1", hanzi: "服务员，请给我一碗牛肉面和一杯热茶，谢谢！", pinyin: "Fúwùyuán, qǐng gěi wǒ yì wǎn niúròumiàn hé yì bēi rè chá, xièxie!", viet: "Phục vụ ơi, làm ơn cho tôi một bát mì bò và một ly trà nóng, cảm ơn!" },
      { topic: "Mua sắm", hsk: "HSK 1", hanzi: "这件衣服很好看，请问一共多少钱？可以便宜一点儿吗？", pinyin: "Zhè jiàn yīfu hěn hǎokàn, qǐngwèn yígòng duōshao qián? Kěyǐ piányi yìdiǎnr ma?", viet: "Chiếc áo này rất đẹp, xin hỏi tổng cộng bao nhiêu tiền? Rẻ hơn chút được không?" },
      { topic: "Hỏi đường", hsk: "HSK 2", hanzi: "请问，从这里去火车站怎么走？坐地铁几号线可以到？", pinyin: "Qǐngwèn, cóng zhèlǐ qù huǒchēzhàn zěnme zǒu? Zuò dìtiě jǐ hào xiàn kěyǐ dào?", viet: "Xin hỏi từ đây đi ga tàu hỏa đi thế nào? Đi tàu điện ngầm tuyến số mấy thì tới?" },
      { topic: "Du lịch", hsk: "HSK 2", hanzi: "我打算下个月和朋友一起去北京旅游，顺便看长城。", pinyin: "Wǒ dǎsuàn xià gè yuè hé péngyou yìqǐ qù Běijīng lǚyóu, shùnbiàn kàn Chángchéng.", viet: "Tôi dự định tháng sau cùng bạn bè đi Bắc Kinh du lịch, tiện thể thăm Vạn Lý Trường Thành." },
      { topic: "Phỏng vấn", hsk: "HSK 4", hanzi: "我有三年相关工作经验，而且非常喜欢团队合作，希望能加入贵公司。", pinyin: "Wǒ yǒu sān nián xiāngguān gōngzuò jīngyàn, érqiě fēicháng xǐhuan tuánduì hézuò, xīwàng néng jiārù guì gōngsī.", viet: "Tôi có 3 năm kinh nghiệm liên quan và rất thích làm việc nhóm, hy vọng được gia nhập quý công ty." },
      { topic: "Ngôn tình", hsk: "HSK 3", hanzi: "不管未来发生什么事情，我都会一直陪在你身边支持你。", pinyin: "Bùguǎn wèilái fāshēng shénme shìqing, wǒ dōu huì yìzhí péi zài nǐ shēnbiān zhīchí nǐ.", viet: "Bất kể tương lai xảy ra chuyện gì, anh/em cũng sẽ luôn ở bên cạnh ủng hộ em/anh." },
      { topic: "Thành công", hsk: "HSK 5", hanzi: "与其遇到困难就轻易放弃，不如静下心来认真分析并寻找解决办法。", pinyin: "Yǔqí yùdào kùnnan jiù qīngyì fàngqì, bùrú jìngxià xīn lái rènzhēn fēnxī bìng xúnzhǎo jiějué bànfǎ.", viet: "Thay vì gặp khó khăn đã dễ dàng bỏ cuộc, chi bằng bình tĩnh phân tích kỹ và tìm giải pháp." }
    ];

    const MOVIES_DATA = [
      {
        id: "m1", cat: "cartoon", catName: "🧸 Hoạt hình", level: "HSK 1–2",
        title: "大头儿子和小头爸爸", vietTitle: "Bố Đầu Nhỏ Con Đầu To",
        desc: "Phim hoạt hình quốc dân Trung Quốc với câu thoại ngắn, phát âm chuẩn Bắc Kinh cực dễ nghe.",
        posterEmoji: "👦⚽👨", bg: "from-sky-400 to-blue-600",
        ytSearch: "大头儿子和小头爸爸 普通话",
        lines: [
          { spk: "大头儿子", cn: "爸爸，今天周末我们去公园玩儿好不好？", py: "Bàba, jīntiān zhōumò wǒmen qù gōngyuán wánr hǎo bu hǎo?", vi: "Bố ơi, cuối tuần hôm nay mình đi công viên chơi được không ạ?" },
          { spk: "小头爸爸", cn: "好呀！不过你要先把作业写完，再整理好房间。", py: "Hǎo ya! Búguò nǐ yào xiān bǎ zuòyè xiě wán, zài zhěnglǐ hǎo fángjiān.", vi: "Được chứ! Nhưng con phải làm xong bài tập rồi dọn phòng gọn gàng trước đã." },
          { spk: "大头儿子", cn: "没问题！我十分钟就能做完！", py: "Méi wèntí! Wǒ shí fēnzhōng jiù néng zuò wán!", vi: "Không thành vấn đề! Mười phút là con làm xong ngay!" }
        ]
      },
      {
        id: "m2", cat: "cartoon", catName: "🧸 Hoạt hình", level: "HSK 2–3",
        title: "喜羊羊与灰太狼", vietTitle: "Cừu Vui Vẻ và Sói Xám",
        desc: "Hài hước, sinh động, giúp luyện phản xạ nghe nhanh và từ vựng giao tiếp vui nhộn.",
        posterEmoji: "🐑🧠🐺", bg: "from-emerald-400 to-teal-600",
        ytSearch: "喜羊羊与灰太狼 高清",
        lines: [
          { spk: "灰太狼", cn: "可恶的小羊们，我一定会抓到你们的！", py: "Kěwù de xiǎoyángmen, wǒ yídìng huì zhuādào nǐmen de!", vi: "Lũ cừu đáng ghét kia, ta nhất định sẽ bắt được các ngươi!" },
          { spk: "喜羊羊", cn: "大家别害怕，只要我们团结一致，就能想出好办法！", py: "Dàjiā bié hàipà, zhǐyào wǒmen tuánjié yízhì, jiù néng xiǎngchū hǎo bànfǎ!", vi: "Mọi người đừng sợ, chỉ cần chúng ta đoàn kết nhất trí là sẽ nghĩ ra cách hay!" }
        ]
      },
      {
        id: "m3", cat: "cartoon", catName: "🧸 Hoạt hình", level: "HSK 3–4",
        title: "哪吒之魔童降世", vietTitle: "Na Tra: Ma Đồng Giáng Thế",
        desc: "Siêu phẩm hoạt hình 3D với nhiều câu thoại truyền cảm hứng và thành ngữ đắt giá.",
        posterEmoji: "🔥🪷⚡", bg: "from-orange-500 to-rose-600",
        ytSearch: "哪吒之魔童降世 经典台词",
        lines: [
          { spk: "哪吒", cn: "我命由我不由天！是魔是仙，我自己说了才算！", py: "Wǒ mìng yóu wǒ bù yóu tiān! Shì mó shì xiān, wǒ zìjǐ shuō le cái suàn!", vi: "Mệnh của ta do ta quyết chứ không do trời! Là ma hay tiên, tự ta định đoạt!" },
          { spk: "敖丙", cn: "不管别人怎么看你，你永远是我唯一的朋友。", py: "Bùguǎn biérén zěnme kàn nǐ, nǐ yǒngyuǎn shì wǒ wéiyī de péngyou.", vi: "Bất kể người khác nhìn cậu thế nào, cậu mãi mãi là người bạn duy nhất của tớ." }
        ]
      },
      {
        id: "m4", cat: "romance", catName: "💖 Ngôn tình", level: "HSK 2–4",
        title: "偷偷藏不住", vietTitle: "Vụng Trộm Không Thể Giấu",
        desc: "Phim ngôn tình thanh xuân ngọt ngào, câu thoại đời thường cực dễ áp dụng giao tiếp.",
        posterEmoji: "🌸🥛💌", bg: "from-pink-400 to-rose-500",
        ytSearch: "偷偷藏不住 片段 中文字幕",
        lines: [
          { spk: "段嘉许", cn: "小朋友，以后有什么困难，记得第一时间告诉我。", py: "Xiǎopéngyǒu, yǐhòu yǒu shénme kùnnan, jìde dìyī shíjiān gàosu wǒ.", vi: "Cô bé à, sau này gặp khó khăn gì nhớ nói với anh ngay lập tức nhé." },
          { spk: "桑稚", cn: "嗯！等我长大以后，我也会努力保护你的。", py: "Ng! Děng wǒ zhǎngdà yǐhòu, wǒ yě huì nǔlì bǎohù nǐ de.", vi: "Vâng! Đợi khi em lớn lên, em cũng sẽ cố gắng bảo vệ anh." }
        ]
      },
      {
        id: "m5", cat: "romance", catName: "💖 Ngôn tình", level: "HSK 3–4",
        title: "微微一笑很倾城", vietTitle: "Yêu Em Từ Cái Nhìn Đầu Tiên",
        desc: "Ngôn tình kinh điển học đường - công sở, luyện từ vựng tình cảm và công nghệ.",
        posterEmoji: "💻✨💕", bg: "from-purple-500 to-indigo-600",
        ytSearch: "微微一笑很倾城 经典片段",
        lines: [
          { spk: "肖奈", cn: "如果我知道有一天我会这么爱你，我一定对你一见钟情。", py: "Rúguǒ wǒ zhīdào yǒu yì tiān wǒ huì zhème ài nǐ, wǒ yídìng duì nǐ yíjiàn-zhōngqíng.", vi: "Nếu biết có ngày anh yêu em nhiều thế này, nhất định anh sẽ yêu em ngay từ cái nhìn đầu tiên." },
          { spk: "贝微微", cn: "只要能和你在一起，无论做什么我都觉得很幸福。", py: "Zhǐyào néng hé nǐ zài yìqǐ, wúlùn zuò shénme wǒ dōu juéde hěn xìngfú.", vi: "Chỉ cần được ở bên anh, bất kể làm gì em cũng thấy rất hạnh phúc." }
        ]
      },
      {
        id: "m6", cat: "romance", catName: "💖 Ngôn tình", level: "HSK 4–5",
        title: "去有风的地方", vietTitle: "Đi Đến Nơi Có Gió",
        desc: "Phim chữa lành nhẹ nhàng tại Vân Nam, lời thoại sâu sắc rất hợp luyện HSK 4–5.",
        posterEmoji: "🍃🏡🌅", bg: "from-amber-400 to-orange-500",
        ytSearch: "去有风的地方 台词 中文字幕",
        lines: [
          { spk: "许红豆", cn: "人不能一直往后看，总要向前走，去看看更大的世界。", py: "Rén bù néng yìzhí wǎng hòu kàn, zǒng yào xiàng qián zǒu, qù kànkan gèng dà de shìjiè.", vi: "Con người không thể cứ ngoái nhìn quá khứ mãi, rồi cũng phải bước về phía trước để ngắm thế giới rộng lớn hơn." },
          { spk: "谢之遥", cn: "累了就停下来吹吹风，这里永远欢迎你回来。", py: "Lèi le jiù tíng xiàlái chuīchui fēng, zhèlǐ yǒngyuǎn huānyíng nǐ huílái.", vi: "Mệt rồi thì dừng lại hóng gió một chút, nơi đây mãi mãi chào đón em quay về." }
        ]
      }
    ];

    // ==================== 2. KHO HSK 1 - HSK 6 (CÓ HÌNH MINH HỌA VUI NHỘN CHO MỌI TỪ VỰNG) ====================
    const HSK_DATA = [
      {
        level: 1, code: "HSK 1", tier: "beginner", tierName: "Sơ cấp",
        wordsCount: "150 từ", quizTarget: 10, duration: "4–6 tuần",
        examInfo: { totalScore: 200, passScore: 120, timeMin: 40, parts: "Nghe (20 câu) + Đọc (20 câu)" },
        goal: "Chào hỏi, gia đình, ăn uống, mua sắm và giao tiếp cơ bản.",
        lessonTitle: "HSK 1: Giao tiếp nhập môn & Từ vựng hình ảnh vui",
        lessonDesc: "10 từ vựng kèm tranh vui nhộn, 10 câu bài tập, đọc hiểu & phản xạ.",
        vocab: [
          { hanzi: "你好", pinyin: "nǐ hǎo", tones: [3,3], radical: "亻+ 女", meaning: "Xin chào", emoji: "👋😄", bg: "from-orange-100 to-amber-100", funTip: "Gặp nhau vẫy tay nhiệt tình muốn rụng cánh tay!", example: "你好！很高兴认识你。", exPinyin: "Nǐ hǎo! Hěn gāoxìng rènshi nǐ.", exViet: "Xin chào! Rất vui được quen bạn." },
          { hanzi: "谢谢", pinyin: "xiè xie", tones: [4,0], radical: "讠+ 身", meaning: "Cảm ơn", emoji: "🙏💐", bg: "from-rose-100 to-pink-100", funTip: "Tặng hoa cúi đầu cảm ơn lễ phép 10 điểm!", example: "谢谢你今天帮我买早饭。", exPinyin: "Xièxie nǐ jīntiān bāng wǒ mǎi zǎofàn.", exViet: "Cảm ơn bạn hôm nay đã mua bữa sáng giúp tôi." },
          { hanzi: "老师", pinyin: "lǎo shī", tones: [3,1], radical: "耂 + 巾", meaning: "Giáo viên", emoji: "👩‍🏫📏", bg: "from-sky-100 to-blue-100", funTip: "Cô giáo cầm thước nhưng giảng bài siêu hài!", example: "王老师教我们说汉语。", exPinyin: "Wáng lǎoshī jiāo wǒmen shuō Hànyǔ.", exViet: "Thầy Vương dạy chúng tôi nói tiếng Trung." },
          { hanzi: "学习", pinyin: "xué xí", tones: [2,2], radical: "子 + 习", meaning: "Học tập", emoji: "📚🤓", bg: "from-emerald-100 to-teal-100", funTip: "Đeo kính cận cày sách xuyên màn đêm!", example: "我每天晚上学习汉语。", exPinyin: "Wǒ měitiān wǎnshang xuéxí Hànyǔ.", exViet: "Mỗi tối tôi đều học tiếng Trung." },
          { hanzi: "中国", pinyin: "Zhōng guó", tones: [1,2], radical: "丨 + 囗", meaning: "Trung Quốc", emoji: "🐼🏮", bg: "from-red-100 to-orange-100", funTip: "Gấu trúc mập ú ôm đèn lồng đỏ rực rỡ!", example: "我有很多中国朋友。", exPinyin: "Wǒ yǒu hěn duō Zhōngguó péngyou.", exViet: "Tôi có rất nhiều bạn Trung Quốc." },
          { hanzi: "朋友", pinyin: "péng you", tones: [2,0], radical: "月 + 又", meaning: "Bạn bè", emoji: "🧑‍🤝‍🧑🎉", bg: "from-yellow-100 to-amber-100", funTip: "Hai vầng trăng (月月) đứng cạnh nhau thành đôi bạn thân!", example: "周末我常和朋友去喝茶。", exPinyin: "Zhōumò wǒ cháng hé péngyou qù hē chá.", exViet: "Cuối tuần tôi hay đi uống trà với bạn bè." },
          { hanzi: "喝茶", pinyin: "hē chá", tones: [1,2], radical: "口 + 艹", meaning: "Uống trà", emoji: "🍵😌", bg: "from-lime-100 to-emerald-100", funTip: "Nhấp ngụm trà nóng thư giãn hết nấc!", example: "爸爸喜欢早上喝茶。", exPinyin: "Bàba xǐhuan zǎoshang hē chá.", exViet: "Bố thích uống trà vào buổi sáng." },
          { hanzi: "高兴", pinyin: "gāo xìng", tones: [1,4], radical: "高 + 八", meaning: "Vui vẻ", emoji: "🥳🎈", bg: "from-fuchsia-100 to-pink-100", funTip: "Vui tới mức nhảy cẫng cao tít lên trời!", example: "今天见到你我非常高兴。", exPinyin: "Jīntiān jiàndào nǐ wǒ fēicháng gāoxìng.", exViet: "Hôm nay gặp được bạn tôi vô cùng vui." },
          { hanzi: "喜欢", pinyin: "xǐ huan", tones: [3,0], radical: "口 + 又", meaning: "Thích", emoji: "😍❤️", bg: "from-pink-100 to-rose-100", funTip: "Mắt chớp tim bay khi nhìn thấy món ngon!", example: "我很喜欢吃中国菜。", exPinyin: "Wǒ hěn xǐhuan chī Zhōngguó cài.", exViet: "Tôi rất thích ăn món Trung Quốc." },
          { hanzi: "再见", pinyin: "zài jiàn", tones: [4,4], radical: "冂 + 见", meaning: "Tạm biệt", emoji: "🏃‍♂️💨", bg: "from-indigo-100 to-sky-100", funTip: "Vẫy tay chào tạm biệt rồi chạy biến về nhà!", example: "老师再见，明天见！", exPinyin: "Lǎoshī zàijiàn, míngtiān jiàn!", exViet: "Chào tạm biệt thầy, hẹn ngày mai gặp!" }
        ],
        reading: [{ title: "我的一天", titleViet: "Một ngày của tôi", sentences: [
          { cn: "大家好！我叫明英，是一名大学生。", py: "Dàjiā hǎo! Wǒ jiào Míngyīng, shì yì míng dàxuéshēng.", vi: "Chào mọi người! Tôi tên Minh Anh, là sinh viên đại học." },
          { cn: "每天早上七点起床以后，我先喝一杯热茶，然后去上课。", py: "Měitiān zǎoshang qī diǎn qǐchuáng yǐhòu, wǒ xiān hē yì bēi rè chá, ránhòu qù shàngkè.", vi: "Mỗi sáng dậy lúc 7 giờ, tôi uống một ly trà nóng rồi đi học." },
          { cn: "晚上回家后，我认真学习汉语，我觉得很有意思！", py: "Wǎnshang huíjiā hòu, wǒ rènzhēn xuéxí Hànyǔ, wǒ juéde hěn yǒuyìsi!", vi: "Tối về nhà tôi chăm chỉ học tiếng Trung, thấy rất thú vị!" }
        ]}],
        grammar: [
          { formula: "Chủ ngữ + 很 (hěn) + Tính từ", explain: "Tính từ làm vị ngữ thường đi kèm 很 để câu tự nhiên.", example: "我今天很高兴。— Hôm nay tôi rất vui.", note: "Phủ định dùng 不 (bù)." },
          { formula: "Câu hỏi Có/Không với 吗 (ma)", explain: "Đặt 吗 cuối câu trần thuật để tạo câu hỏi.", example: "你喜欢喝茶吗？— Bạn có thích uống trà không?", note: "Không dùng chung với 什么, 谁." }
        ],
        writing: [
          { char: "你", pinyin: "nǐ", strokes: "7 nét", tip: "Bộ Nhân đứng (亻) chỉ người ở bên trái.", order: "Phẩy → Sổ → Phẩy → Ngang móc → Sổ móc → Phẩy → Chấm" },
          { char: "好", pinyin: "hǎo", strokes: "6 nét", tip: "Mẹ (女) bên con (子) là điều tốt đẹp.", order: "Phẩy chấm → Phẩy → Ngang → Ngang phẩy → Cong móc → Ngang" },
          { char: "中", pinyin: "zhōng", strokes: "4 nét", tip: "Chia đôi chính giữa → Trung tâm.", order: "Sổ → Ngang gập → Ngang → Sổ" }
        ],
        quiz: [
          { q: "Câu hỏi: 'Bạn tên là gì?' nói thế nào?", options: ["你叫什么名字？", "你什么名字吗？", "什么你叫名字？", "你好名字吗？"], answer: 0 },
          { q: "Từ nào diễn tả hành động 'Học tập'?", options: ["喝茶", "学习", "再见", "高兴"], answer: 1 }
        ]
      },
      {
        level: 2, code: "HSK 2", tier: "beginner", tierName: "Sơ cấp",
        wordsCount: "300 từ", quizTarget: 20, duration: "6–8 tuần",
        examInfo: { totalScore: 200, passScore: 120, timeMin: 55, parts: "Nghe (35 câu) + Đọc (25 câu)" },
        goal: "Thời tiết, du lịch, sở thích, nguyên nhân kết quả và hỏi thăm sức khỏe.",
        lessonTitle: "HSK 2: Đời sống, Du lịch & Diễn đạt nguyên nhân",
        lessonDesc: "10 từ vựng minh họa vui, 20 câu bài tập, đọc hiểu & phản xạ.",
        vocab: [
          { hanzi: "天气", pinyin: "tiān qì", tones: [1,4], radical: "大 + 气", meaning: "Thời tiết", emoji: "☀️🌧️", bg: "from-sky-100 to-cyan-100", funTip: "Nắng mưa thất thường như tâm trạng sáng nắng chiều mưa!", example: "今天的天气非常凉快。", exPinyin: "Jīntiān de tiānqì fēicháng liángkuai.", exViet: "Thời tiết hôm nay rất mát mẻ." },
          { hanzi: "准备", pinyin: "zhǔn bèi", tones: [3,4], radical: "冫 + 亻", meaning: "Chuẩn bị", emoji: "🎒✅", bg: "from-amber-100 to-orange-100", funTip: "Xếp ba lô gọn gàng sẵn sàng lên đường!", example: "我已经准备好行李了。", exPinyin: "Wǒ yǐjīng zhǔnbèi hǎo xíngli le.", exViet: "Tôi đã chuẩn bị xong hành lý rồi." },
          { hanzi: "因为", pinyin: "yīn wèi", tones: [1,4], radical: "囗 + 丶", meaning: "Bởi vì", emoji: "🌧️❓", bg: "from-blue-100 to-indigo-100", funTip: "Mọi lý do bắt đầu từ 'Tại vì...'!", example: "因为下雨，我不去公园了。", exPinyin: "Yīnwèi xiàyǔ, wǒ bú qù gōngyuán le.", exViet: "Vì trời mưa nên tôi không đi công viên nữa." },
          { hanzi: "所以", pinyin: "suǒ yǐ", tones: [3,3], radical: "户 + 人", meaning: "Cho nên", emoji: "🚇👉", bg: "from-teal-100 to-emerald-100", funTip: "Tắc đường quá nên chuyển qua tàu điện ngầm cho lẹ!", example: "道路很堵，所以我们坐地铁。", exPinyin: "Dàolù hěn dǔ, suǒyǐ wǒmen zuò dìtiě.", exViet: "Đường tắc nên chúng tôi đi tàu điện ngầm." },
          { hanzi: "运动", pinyin: "yùn dòng", tones: [4,4], radical: "辶 + 力", meaning: "Vận động", emoji: "🏃‍♂️⚽", bg: "from-lime-100 to-green-100", funTip: "Chạy bộ sút bóng tiêu mỡ bụng ngay thôi!", example: "每天坚持运动对身体很好。", exPinyin: "Měitiān jiānchí yùndòng duì shēntǐ hěn hǎo.", exViet: "Mỗi ngày vận động rất tốt cho sức khỏe." },
          { hanzi: "帮助", pinyin: "bāng zhù", tones: [1,4], radical: "巾 + 力", meaning: "Giúp đỡ", emoji: "🤝🦸", bg: "from-orange-100 to-yellow-100", funTip: "Siêu anh hùng đưa tay ra cứu bạn lúc khó khăn!", example: "谢谢你一直耐心帮助我。", exPinyin: "Xièxie nǐ yìzhí nàixīn bāngzhù wǒ.", exViet: "Cảm ơn bạn luôn kiên nhẫn giúp đỡ tôi." },
          { hanzi: "快乐", pinyin: "kuài lè", tones: [4,4], radical: "忄 + 乐", meaning: "Vui vẻ, hạnh phúc", emoji: "🎂🥳", bg: "from-pink-100 to-rose-100", funTip: "Thổi nến sinh nhật cười tít mắt!", example: "祝你生日快乐！", exPinyin: "Zhù nǐ shēngrì kuàilè!", exViet: "Chúc bạn sinh nhật vui vẻ!" },
          { hanzi: "旅游", pinyin: "lǚ yóu", tones: [3,2], radical: "方 + 氵", meaning: "Du lịch", emoji: "✈️🏖️", bg: "from-cyan-100 to-sky-100", funTip: "Bay ra biển tắm nắng uống nước dừa!", example: "我最喜欢去海边旅游。", exPinyin: "Wǒ zuì xǐhuan qù hǎibiān lǚyóu.", exViet: "Tôi thích nhất đi du lịch biển." },
          { hanzi: "介绍", pinyin: "jiè shào", tones: [4,4], radical: "人 + 纟", meaning: "Giới thiệu", emoji: "🎤🪪", bg: "from-violet-100 to-purple-100", funTip: "Cầm micro tự giới thiệu bản thân cực ngầu!", example: "请允许我自我介绍一下。", exPinyin: "Qǐng yǔnxǔ wǒ zìwǒ jièshào yíxià.", exViet: "Xin cho phép tôi tự giới thiệu." },
          { hanzi: "希望", pinyin: "xī wàng", tones: [1,4], radical: "巾 + 月", meaning: "Hy vọng", emoji: "🌠🤞", bg: "from-yellow-100 to-orange-100", funTip: "Nhìn sao băng ước nguyện thành sự thật!", example: "我希望明年去北京留学。", exPinyin: "Wǒ xīwàng míngnián qù Běijīng liúxué.", exViet: "Tôi hy vọng năm sau đi Bắc Kinh du học." }
        ],
        reading: [{ title: "去北京旅游", titleViet: "Chuyến du lịch Bắc Kinh", sentences: [
          { cn: "上个月我和家人一起去北京旅游了一个星期。", py: "Shàng gè yuè wǒ hé jiārén yìqǐ qù Běijīng lǚyóu le yí gè xīngqī.", vi: "Tháng trước tôi cùng gia đình đi du lịch Bắc Kinh một tuần." },
          { cn: "我们参观了长城和故宫，还拍了很多漂亮的照片。", py: "Wǒmen cānguān le Chángchéng hé Gùgōng, hái pāi le hěn duō piàoliang de zhàopiàn.", vi: "Chúng tôi tham quan Trường Thành, Cố Cung và chụp nhiều ảnh đẹp." },
          { cn: "虽然走路走得很累，但是大家都玩得非常快乐！", py: "Suīrán zǒulù zǒu de hěn lèi, dànshì dàjiā dōu wán de fēicháng kuàilè!", vi: "Tuy đi bộ rất mệt nhưng mọi người đều chơi vô cùng vui!" }
        ]}],
        grammar: [
          { formula: "因为 ... 所以 ... (Bởi vì ... cho nên ...)", explain: "Quan hệ nhân quả.", example: "因为下雨，所以我没去跑步。", note: "Không dùng chung với 但是." },
          { formula: "虽然 ... 但是 ... (Tuy ... nhưng ...)", explain: "Sự tương phản hai vế.", example: "虽然汉字很难，但是很有意思。", note: "Có thể dùng 可是 thay 但是." }
        ],
        writing: [
          { char: "天", pinyin: "tiān", strokes: "4 nét", tip: "Nét Ngang trên chữ Đại (大) → Bầu trời.", order: "Ngang → Ngang → Phẩy → Mác" },
          { char: "乐", pinyin: "lè", strokes: "5 nét", tip: "Nhạc cụ cổ mang lại niềm vui.", order: "Phẩy → Sổ gập → Sổ móc → Phẩy → Chấm" }
        ],
        quiz: [
          { q: "Cặp liên từ nào nghĩa là 'Tuy... nhưng...'?", options: ["因为...所以...", "虽然...但是...", "只要...就...", "如果...就..."], answer: 1 },
          { q: "Câu chúc 'Sinh nhật vui vẻ' viết thế nào?", options: ["生日快乐", "天气真好", "准备出发", "自我介绍"], answer: 0 }
        ]
      },
      {
        level: 3, code: "HSK 3", tier: "intermediate", tierName: "Trung cấp",
        wordsCount: "600 từ", quizTarget: 30, duration: "8–10 tuần",
        examInfo: { totalScore: 300, passScore: 180, timeMin: 90, parts: "Nghe (40) + Đọc (30) + Viết (10)" },
        goal: "Giao tiếp tự tin công sở, so sánh, câu chữ 把 / 被 và kể chuyện mạch lạc.",
        lessonTitle: "HSK 3: Thói quen, Công việc & Cấu trúc 把 / 被",
        lessonDesc: "10 từ vựng kèm tranh vui, 30 câu bài tập, đọc hiểu & ngữ pháp.",
        vocab: [
          { hanzi: "解决", pinyin: "jiě jué", tones: [3,2], radical: "角 + 冫", meaning: "Giải quyết", emoji: "🧩💡", bg: "from-amber-100 to-yellow-100", funTip: "Bóng đèn lóe sáng tìm ra mảnh ghép cuối!", example: "我们终于把这个难题解决了。", exPinyin: "Wǒmen zhōngyú bǎ zhège nántí jiějué le.", exViet: "Cuối cùng chúng tôi đã giải quyết xong bài toán khó." },
          { hanzi: "认真", pinyin: "rèn zhēn", tones: [4,1], radical: "讠+ 目", meaning: "Nghiêm túc", emoji: "🧐📝", bg: "from-slate-100 to-blue-100", funTip: "Soi kính lúp kiểm tra từng dấu chấm phẩy!", example: "不管做什么事都要认真对待。", exPinyin: "Bùguǎn zuò shénme shì dōu yào rènzhēn duìdài.", exViet: "Làm việc gì cũng phải nghiêm túc." },
          { hanzi: "习惯", pinyin: "xí guàn", tones: [2,4], radical: "习 + 忄", meaning: "Thói quen", emoji: "⏰☕", bg: "from-orange-100 to-rose-100", funTip: "Chuông reo 6h sáng tự bật dậy không cần năn nỉ!", example: "我已经习惯每天早起了。", exPinyin: "Wǒ yǐjīng xíguàn měitiān zǎoqǐ le.", exViet: "Tôi đã quen dậy sớm mỗi ngày." },
          { hanzi: "决定", pinyin: "jué dìng", tones: [2,4], radical: "冫+ 宀", meaning: "Quyết định", emoji: "🎯🔨", bg: "from-red-100 to-orange-100", funTip: "Đập búa chốt hạ một phát ăn ngay!", example: "他决定去上海工作。", exPinyin: "Tā juédìng qù Shànghǎi gōngzuò.", exViet: "Anh ấy quyết định đi Thượng Hải làm việc." },
          { hanzi: "环境", pinyin: "huán jìng", tones: [2,4], radical: "王 + 土", meaning: "Môi trường", emoji: "🌳🌍", bg: "from-emerald-100 to-green-100", funTip: "Trái Đất xanh mát đầy cây cối!", example: "我们需要共同保护自然环境。", exPinyin: "Wǒmen xūyào gòngtóng bǎohù zìrán huánjìng.", exViet: "Chúng ta cần chung tay bảo vệ môi trường." },
          { hanzi: "关心", pinyin: "guān xīn", tones: [1,1], radical: "丷 + 心", meaning: "Quan tâm", emoji: "🫶🍲", bg: "from-rose-100 to-amber-100", funTip: "Nấu tô cháo nóng hổi gửi người thân yêu!", example: "父母时刻关心着我。", exPinyin: "Fùmǔ shíkè guānxīn zhe wǒ.", exViet: "Bố mẹ luôn quan tâm tôi." },
          { hanzi: "提高", pinyin: "tí gāo", tones: [2,1], radical: "扌+ 高", meaning: "Nâng cao", emoji: "📈🚀", bg: "from-sky-100 to-indigo-100", funTip: "Biểu đồ điểm số phóng thẳng lên cung trăng!", example: "多说能快速提高口语水平。", exPinyin: "Duō shuō néng kuàisù tígāo kǒuyǔ shuǐpíng.", exViet: "Nói nhiều giúp nâng cao khẩu ngữ." },
          { hanzi: "选择", pinyin: "xuǎn zé", tones: [3,2], radical: "辶 + 扌", meaning: "Lựa chọn", emoji: "🔀🤔", bg: "from-purple-100 to-pink-100", funTip: "Đứng ở ngã ba đường chọn trà sữa hay cà phê?", example: "人生中常常面临不同选择。", exPinyin: "Rénshēng zhōng chángcháng miànlín bùtóng xuǎnzé.", exViet: "Cuộc sống thường đối mặt nhiều lựa chọn." },
          { hanzi: "比较", pinyin: "bǐ jiào", tones: [3,4], radical: "比 + 车", meaning: "Tương đối / So sánh", emoji: "⚖️👀", bg: "from-teal-100 to-cyan-100", funTip: "Đặt hai cái lên bàn cân xem bên nào nặng hơn!", example: "这篇文章写得比较清楚。", exPinyin: "Zhè piān wénzhāng xiě de bǐjiào qīngchu.", exViet: "Bài viết này viết tương đối rõ ràng." },
          { hanzi: "影响", pinyin: "yǐng xiǎng", tones: [3,3], radical: "彡 + 口", meaning: "Ảnh hưởng", emoji: "🌊🔔", bg: "from-blue-100 to-cyan-100", funTip: "Ném hòn đá xuống hồ tạo sóng lan tỏa khắp nơi!", example: "熬夜会影响身体健康。", exPinyin: "Áoyè huì yǐngxiǎng shēntǐ jiànkāng.", exViet: "Thức khuya sẽ ảnh hưởng sức khỏe." }
        ],
        reading: [{ title: "养成早起的好习惯", titleViet: "Hình thành thói quen dậy sớm", sentences: [
          { cn: "以前我经常熬夜看手机，所以每天早上起得很晚。", py: "Yǐqián wǒ jīngcháng áoyè kàn shǒujī, suǒyǐ měitiān zǎoshang qǐ de hěn wǎn.", vi: "Trước đây tôi hay thức khuya xem điện thoại nên sáng dậy rất muộn." },
          { cn: "于是我决定把手机放在客厅里，十点半准时睡觉。", py: "Yúshì wǒ juédìng bǎ shǒujī fàng zài kètīng lǐ, shí diǎn bàn zhǔnshí shuìjiào.", vi: "Thế là tôi quyết định để điện thoại ở phòng khách, 10 rưỡi đi ngủ đúng giờ." },
          { cn: "坚持一个月后，我慢慢习惯了早起，精神也更好了。", py: "Jiānchí yí gè yuè hòu, wǒ mànmàn xíguàn le zǎoqǐ, jīngshén yě gèng hǎo le.", vi: "Sau một tháng kiên trì, tôi dần quen dậy sớm và tinh thần cũng tốt hơn." }
        ]}],
        grammar: [
          { formula: "Chủ ngữ + 把 + Tân ngữ + Động từ + Bổ ngữ", explain: "Tác động làm thay đổi vị trí/trạng thái tân ngữ.", example: "请把书放在桌子上。— Xin đặt sách lên bàn.", note: "Động từ không đứng trơ một mình." },
          { formula: "A 比 B + Tính từ + 得多", explain: "So sánh hơn mức độ nhiều.", example: "他比我高得多。— Anh ấy cao hơn tôi nhiều.", note: "Cấm dùng 很 trước tính từ sau 比." }
        ],
        writing: [
          { char: "解", pinyin: "jiě", strokes: "13 nét", tip: "Dùng dao (刀) tách sừng (角) → Giải quyết.", order: "角 → 刀 → 牛" },
          { char: "心", pinyin: "xīn", strokes: "4 nét", tip: "Hình trái tim → Tâm tư.", order: "Chấm trái → Nằm móc → Chấm giữa → Chấm phải" }
        ],
        quiz: [
          { q: "Câu nào dùng ĐÚNG cấu trúc chữ 把?", options: ["我把茶喝。", "请把门关上。", "我茶把喝了。", "把我看电影。"], answer: 1 },
          { q: "Chọn câu so sánh ĐÚNG:", options: ["他比我很高。", "他比我高得多。", "他很比我高。", "他比不高我。"], answer: 1 }
        ]
      },
      {
        level: 4, code: "HSK 4", tier: "intermediate", tierName: "Trung cấp",
        wordsCount: "1.200 từ", quizTarget: 40, duration: "10–12 tuần",
        examInfo: { totalScore: 300, passScore: 180, timeMin: 105, parts: "Nghe (45) + Đọc (40) + Viết (15)" },
        goal: "Phỏng vấn, thảo luận công việc – đời sống, đọc hiểu bài báo ngắn.",
        lessonTitle: "HSK 4: Phát triển bản thân & Công sở",
        lessonDesc: "10 từ vựng kèm tranh vui, 40 câu bài tập & luyện thi HSK 4.",
        vocab: [
          { hanzi: "效率", pinyin: "xiào lǜ", tones: [4,4], radical: "攵+ 玄", meaning: "Hiệu suất", emoji: "⚡🏎️", bg: "from-yellow-100 to-orange-100", funTip: "Làm việc nhanh như xe đua F1 về đích!", example: "合理安排时间能提高工作效率。", exPinyin: "Hélǐ ānpái shíjiān néng tígāo gōngzuò xiàolǜ.", exViet: "Sắp xếp thời gian hợp lý giúp tăng hiệu suất." },
          { hanzi: "坚持", pinyin: "jiān chí", tones: [1,2], radical: "土 + 扌", meaning: "Kiên trì", emoji: "🧗‍♂️💪", bg: "from-rose-100 to-orange-100", funTip: "Bám vách núi leo lên tới đỉnh không chịu buông!", example: "只要坚持到底，一定会成功。", exPinyin: "Zhǐyào jiānchí dàodǐ, yídìng huì chénggōng.", exViet: "Chỉ cần kiên trì tới cùng nhất định thành công." },
          { hanzi: "经验", pinyin: "jīng yàn", tones: [1,4], radical: "纟+ 马", meaning: "Kinh nghiệm", emoji: "🧙‍♂️📜", bg: "from-amber-100 to-yellow-100", funTip: "Sư phụ râu dài truyền lại bí kíp võ công!", example: "失败能带给我们宝贵的经验。", exPinyin: "Shībài néng dàigěi wǒmen bǎoguì de jīngyàn.", exViet: "Thất bại mang lại kinh nghiệm quý báu." },
          { hanzi: "负责", pinyin: "fù zé", tones: [4,2], radical: "贝 + 责", meaning: "Phụ trách", emoji: "🫡📋", bg: "from-blue-100 to-sky-100", funTip: "Đội trưởng đứng ra nhận nhiệm vụ bảo vệ team!", example: "小王负责这个项目。", exPinyin: "Xiǎo Wáng fùzé zhège xiàngmù.", exViet: "Tiểu Vương phụ trách dự án này." },
          { hanzi: "鼓励", pinyin: "gǔ lì", tones: [3,4], radical: "鼓 + 力", meaning: "Khích lệ, cổ vũ", emoji: "📣👏", bg: "from-pink-100 to-rose-100", funTip: "Hét vang loa cổ vũ đồng đội cố lên!", example: "家人的鼓励是我最大的动力。", exPinyin: "Jiārén de gǔlì shì wǒ zuìdà de dònglì.", exViet: "Sự khích lệ của gia đình là động lực lớn nhất." },
          { hanzi: "改变", pinyin: "gǎi biàn", tones: [3,4], radical: "攵+ 亦", meaning: "Thay đổi", emoji: "🦋✨", bg: "from-purple-100 to-indigo-100", funTip: "Sâu bướm lột xác hóa bướm xinh lung linh!", example: "科技改变了我们的生活。", exPinyin: "Kējì gǎibiàn le wǒmen de shēnghuó.", exViet: "Công nghệ đã thay đổi cuộc sống chúng ta." },
          { hanzi: "尊重", pinyin: "zūn zhòng", tones: [1,4], radical: "酉 + 寸", meaning: "Tôn trọng", emoji: "🙇‍♂️🎩", bg: "from-emerald-100 to-teal-100", funTip: "Ngả mũ cúi chào lịch lãm với mọi người!", example: "我们要学会尊重别人。", exPinyin: "Wǒmen yào xuéhuì zūnzhòng biérén.", exViet: "Chúng ta cần học cách tôn trọng người khác." },
          { hanzi: "交流", pinyin: "jiāo liú", tones: [1,2], radical: "亠 + 氵", meaning: "Giao lưu", emoji: "🗣️🌉", bg: "from-cyan-100 to-blue-100", funTip: "Bắc cây cầu kết nối chuyện trò xuyên biên giới!", example: "语言是人与人交流的桥梁。", exPinyin: "Yǔyán shì rén yǔ rén jiāoliú de qiáoliáng.", exViet: "Ngôn ngữ là cầu nối giao lưu giữa con người." },
          { hanzi: "丰富", pinyin: "fēng fù", tones: [1,4], radical: "丨+ 宀", meaning: "Phong phú", emoji: "🌈🍱", bg: "from-orange-100 to-amber-100", funTip: "Hộp cơm bento đầy ắp đủ màu sắc món ngon!", example: "多旅行可以丰富人生阅历。", exPinyin: "Duō lǚxíng kěyǐ fēngfù rénshēng yuèlì.", exViet: "Du lịch nhiều giúp làm phong phú vốn sống." },
          { hanzi: "态度", pinyin: "tài du", tones: [4,0], radical: "太 + 广", meaning: "Thái độ", emoji: "😊👍", bg: "from-lime-100 to-emerald-100", funTip: "Thái độ quyết định trình độ: luôn cười tươi!", example: "积极的态度能带来好机会。", exPinyin: "Jījí de tàidù néng dàilái hǎo jīhuì.", exViet: "Thái độ tích cực mang lại cơ hội tốt." }
        ],
        reading: [{ title: "工作与生活的平衡", titleViet: "Cân bằng công việc và cuộc sống", sentences: [
          { cn: "加班时间长并不代表工作效率高，反而容易让人感到疲惫。", py: "Jiābān shíjiān cháng bìng bù dàibiǎo gōngzuò xiàolǜ gāo, fǎn'ér róngyì ràng rén gǎndào píbèi.", vi: "Tăng ca nhiều không có nghĩa hiệu suất cao, trái lại dễ làm người ta mệt mỏi." },
          { cn: "只有学会合理安排时间，才能做好工作又享受生活。", py: "Zhǐyào xuéhuì hélǐ ānpái shíjiān, cái néng zuòhǎo gōngzuò yòu xiǎngshòu shēnghuó.", vi: "Chỉ có biết sắp xếp thời gian hợp lý mới làm tốt việc và tận hưởng cuộc sống." }
        ]}],
        grammar: [
          { formula: "只要 A，就 B (Chỉ cần A thì B)", explain: "Điều kiện đủ.", example: "只要坚持练习，口语就会流利。", note: "Vế sau đi với 就." },
          { formula: "只有 A，才 B (Chỉ có A mới B)", explain: "Điều kiện cần duy nhất.", example: "只有努力，才能成功。", note: "Vế sau bắt buộc dùng 才." }
        ],
        writing: [
          { char: "坚", pinyin: "jiān", strokes: "7 nét", tip: "Bộ Thổ (土) bên dưới → Nền đất vững chắc.", order: "Sổ → Sổ → Ngang phẩy → Chấm → Ngang → Sổ → Ngang" },
          { char: "持", pinyin: "chí", strokes: "9 nét", tip: "Bàn tay (扌) nắm giữ bền bỉ → Kiên trì.", order: "Ngang → Sổ móc → Hất → Ngang → Sổ → Ngang → Ngang → Sổ móc → Chấm" }
        ],
        quiz: [
          { q: "Điền đúng: 只有认真准备，___ 能通过面试。", options: ["就", "才", "却", "也"], answer: 1 },
          { q: "Chọn từ đúng: 他不仅聪明，___ 很负责任。", options: ["但是", "所以", "而且", "虽然"], answer: 2 }
        ]
      },
      {
        level: 5, code: "HSK 5", tier: "advanced", tierName: "Cao cấp",
        wordsCount: "2.500 từ", quizTarget: 50, duration: "14–16 tuần",
        examInfo: { totalScore: 300, passScore: 180, timeMin: 125, parts: "Nghe (45) + Đọc (45) + Viết (10)" },
        goal: "Đọc báo chí, hiểu thành ngữ 4 chữ, thuyết trình và viết luận chuyên sâu.",
        lessonTitle: "HSK 5: Thành ngữ tinh hoa & Tư duy đọc sâu",
        lessonDesc: "10 từ vựng kèm tranh vui, 50 câu bài tập & ôn thi HSK 5.",
        vocab: [
          { hanzi: "体会", pinyin: "tǐ huì", tones: [3,4], radical: "亻+ 人", meaning: "Thấu hiểu, chiêm nghiệm", emoji: "🧘‍♂️💭", bg: "from-indigo-100 to-purple-100", funTip: "Ngồi thiền thấm thía chân lý cuộc đời!", example: "经历了这件事，我深有体会。", exPinyin: "Jīnglì le zhè jiàn shì, wǒ shēn yǒu tǐhuì.", exViet: "Trải qua chuyện này tôi thấm thía sâu sắc." },
          { hanzi: "专心致志", pinyin: "zhuān xīn zhì zhì", tones: [1,1,4,4], radical: "Thành ngữ", meaning: "Chuyên tâm nhất trí", emoji: "🎯🏹", bg: "from-orange-100 to-rose-100", funTip: "Bắn cung mắt không chớp trúng hồng tâm 100 điểm!", example: "无论做什么都要专心致志。", exPinyin: "Wúlùn zuò shénme dōu yào zhuānxīn-zhìzhì.", exViet: "Làm gì cũng phải chuyên tâm nhất trí." },
          { hanzi: "启发", pinyin: "qǐ fā", tones: [3,1], radical: "口 + 癶", meaning: "Gợi mở, truyền cảm hứng", emoji: "⚡🧠", bg: "from-yellow-100 to-amber-100", funTip: "Tia sét ý tưởng đánh trúng não cái tách!", example: "这本书给了我很大的启发。", exPinyin: "Zhè běn shū gěi le wǒ hěn dà de qǐfā.", exViet: "Cuốn sách này gợi mở cho tôi rất nhiều." },
          { hanzi: "趋势", pinyin: "qū shì", tones: [1,4], radical: "走 + 力", meaning: "Xu hướng", emoji: "🌊🏄", bg: "from-cyan-100 to-teal-100", funTip: "Lướt sóng bắt đúng con trend cực đỉnh!", example: "移动学习已成为全球趋势。", exPinyin: "Yídòng xuéxí yǐ chéngwéi quánqiú qūshì.", exViet: "Học qua di động đã thành xu thế toàn cầu." },
          { hanzi: "克服", pinyin: "kè fú", tones: [4,2], radical: "十 + 月", meaning: "Khắc phục, vượt qua", emoji: "🏋️‍♂️🔥", bg: "from-red-100 to-orange-100", funTip: "Nâng tạ trăm ký vượt qua giới hạn bản thân!", example: "我们要勇敢克服一切障碍。", exPinyin: "Wǒmen yào yǒnggǎn kèfú yíqiè zhàng'ài.", exViet: "Chúng ta cần dũng cảm vượt qua mọi trở ngại." },
          { hanzi: "珍惜", pinyin: "zhēn xī", tones: [1,1], radical: "王 + 忄", meaning: "Trân trọng", emoji: "💎🤲", bg: "from-pink-100 to-purple-100", funTip: "Nâng niu viên kim cương quý giá bằng hai tay!", example: "请珍惜当下拥有的一切。", exPinyin: "Qǐng zhēnxī dāngxià yōngyǒu de yíqiè.", exViet: "Hãy trân trọng tất cả những gì đang có." },
          { hanzi: "思考", pinyin: "sī kǎo", tones: [1,3], radical: "田 + 耂", meaning: "Suy ngẫm, tư duy", emoji: "🤔💭", bg: "from-sky-100 to-blue-100", funTip: "Chống cằm suy nghĩ sâu xa như nhà triết học!", example: "阅读能培养独立思考的能力。", exPinyin: "Yuèdú néng péiyǎng dúlì sīkǎo de nénglì.", exViet: "Đọc sách rèn luyện tư duy độc lập." },
          { hanzi: "价值", pinyin: "jià zhí", tones: [4,2], radical: "亻+ 直", meaning: "Giá trị", emoji: "🪙🌟", bg: "from-amber-100 to-yellow-100", funTip: "Đồng tiền vàng lấp lánh không chỉ đo bằng tiền!", example: "时间比金钱更有价值。", exPinyin: "Shíjiān bǐ jīnqián gèng yǒu jiàzhí.", exViet: "Thời gian có giá trị hơn tiền bạc." },
          { hanzi: "保持", pinyin: "bǎo chí", tones: [3,2], radical: "亻+ 扌", meaning: "Duy trì", emoji: "🧊😌", bg: "from-teal-100 to-emerald-100", funTip: "Giữ cái đầu lạnh như cục đá dù deadline dí!", example: "面对困难时要保持冷静。", exPinyin: "Miànduì kùnnan shí yào bǎochí lěngjìng.", exViet: "Đối mặt khó khăn cần giữ bình tĩnh." },
          { hanzi: "目标", pinyin: "mù biāo", tones: [4,1], radical: "目 + 木", meaning: "Mục tiêu", emoji: "🚩⛰️", bg: "from-rose-100 to-amber-100", funTip: "Cắm lá cờ đỏ trên đỉnh núi ước mơ!", example: "有了目标，学习才更有动力。", exPinyin: "Yǒu le mùbiāo, xuéxí cái gèng yǒu dònglì.", exViet: "Có mục tiêu thì việc học mới có động lực." }
        ],
        reading: [{ title: "数字时代的阅读", titleViet: "Đọc sách thời đại số", sentences: [
          { cn: "与其只看碎片化的短消息，不如每天专心致志地读几页好书。", py: "Yǔqí zhǐ kàn suìpiànhuà de duǎn xiāoxi, bùrú měitiān zhuānxīn-zhìzhì de dú jǐ yè hǎo shū.", vi: "Thay vì chỉ xem tin nhắn ngắn rời rạc, chi bằng mỗi ngày chuyên tâm đọc vài trang sách hay." },
          { cn: "深度阅读能带来新的启发，让我们学会独立思考。", py: "Shēndù yuèdú néng dàilái xīn de qǐfā, ràng wǒmen xuéhuì dúlì sīkǎo.", vi: "Đọc sâu mang lại gợi mở mới, giúp ta học cách tư duy độc lập." }
        ]}],
        grammar: [
          { formula: "与其 A，不如 B (Thà A chi bằng B)", explain: "Chọn phương án B hợp lý hơn.", example: "与其抱怨，不如立刻行动。", note: "Rất đắt giá khi viết luận HSK 5." },
          { formula: "无论 ... 都 ... (Bất kể ... đều ...)", explain: "Kết quả không đổi.", example: "无论多难，我都不会放弃。", note: "Cần có từ hỏi hoặc lựa chọn." }
        ],
        writing: [
          { char: "体", pinyin: "tǐ", strokes: "7 nét", tip: "Người (亻) tựa gốc (本) → Cơ thể.", order: "Phẩy → Sổ → Ngang → Sổ → Phẩy → Mác → Ngang" },
          { char: "志", pinyin: "zhì", strokes: "7 nét", tip: "Kẻ sĩ (士) giữ tấm lòng (心) → Ý chí.", order: "Ngang → Sổ → Ngang → Chấm → Nằm móc → Chấm → Chấm" }
        ],
        quiz: [
          { q: "Hoàn thành câu: 与其等待机会，___ 主动创造机会。", options: ["不如", "但是", "所以", "而且"], answer: 0 },
          { q: "Điền từ đúng: 无论发生什么，我们 ___ 要保持冷静。", options: ["就", "都", "才", "而"], answer: 1 }
        ]
      },
      {
        level: 6, code: "HSK 6", tier: "advanced", tierName: "Cao cấp",
        wordsCount: "5.000+ từ", quizTarget: 60, duration: "16–20 tuần",
        examInfo: { totalScore: 300, passScore: 180, timeMin: 140, parts: "Nghe (50) + Đọc (50) + Tóm tắt viết (1 bài)" },
        goal: "Thương mại, học thuật, thành ngữ tinh hoa và lập luận sắc bén bậc cao.",
        lessonTitle: "HSK 6: Đổi mới, Kiên định & Thành ngữ cao cấp",
        lessonDesc: "10 từ vựng kèm tranh vui, 60 câu bài tập & phòng thi HSK 6.",
        vocab: [
          { hanzi: "与时俱进", pinyin: "yǔ shí jù jìn", tones: [3,2,4,4], radical: "Thành ngữ", meaning: "Tiến bộ cùng thời đại", emoji: "🤖🛸", bg: "from-cyan-100 to-indigo-100", funTip: "Lên phi thuyền công nghệ bắt kịp tương lai!", example: "教育方法也需要与时俱进。", exPinyin: "Jiàoyù fāngfǎ yě xūyào yǔshí-jùjìn.", exViet: "Phương pháp giáo dục cũng cần bắt kịp thời đại." },
          { hanzi: "潜移默化", pinyin: "qián yí mò huà", tones: [2,2,4,4], radical: "Thành ngữ", meaning: "Mưa dầm thấm lâu", emoji: "🌱💧", bg: "from-emerald-100 to-teal-100", funTip: "Tưới nước mỗi ngày mầm cây âm thầm lớn phổng!", example: "环境会潜移默化地影响人。", exPinyin: "Huánjìng huì qiányí-mòhuà de yǐngxiǎng rén.", exViet: "Môi trường ảnh hưởng âm thầm tới con người." },
          { hanzi: "精益求精", pinyin: "jīng yì qiú jīng", tones: [1,4,2,1], radical: "Thành ngữ", meaning: "Đã tốt lại muốn tốt hơn", emoji: "🎨🔍", bg: "from-amber-100 to-rose-100", funTip: "Nghệ nhân đánh bóng từng milimet tới mức hoàn mỹ!", example: "对待专业必须精益求精。", exPinyin: "Duìdài zhuānyè bìxū jīngyì-qiújīng.", exViet: "Với chuyên môn phải không ngừng hoàn thiện." },
          { hanzi: "统筹", pinyin: "tǒng chóu", tones: [3,2], radical: "纟+ 竹", meaning: "Điều phối tổng thể", emoji: "♟️🗺️", bg: "from-slate-100 to-orange-100", funTip: "Bày bàn cờ nhìn bao quát toàn bộ chiến trường!", example: "领导要善于统筹全局。", exPinyin: "Lǐngdǎo yào shànyú tǒngchóu quánjú.", exViet: "Lãnh đạo cần giỏi điều phối toàn cục." },
          { hanzi: "突破", pinyin: "tū pò", tones: [1,4], radical: "穴 + 石", meaning: "Đột phá", emoji: "💥🧱", bg: "from-red-100 to-yellow-100", funTip: "Đấm vỡ bức tường giới hạn lao ra ngoài!", example: "敢于尝试才能实现突破。", exPinyin: "Gǎnyú chángshì cái néng shíxiàn tūpò.", exViet: "Dám thử sức mới tạo nên đột phá." },
          { hanzi: "韧性", pinyin: "rèn xìng", tones: [4,4], radical: "韦 + 忄", meaning: "Sự bền bỉ, dẻo dai", emoji: "🎋🌪️", bg: "from-lime-100 to-teal-100", funTip: "Cây tre gặp bão cong xuống rồi bật dậy thẳng tắp!", example: "心理韧性决定你能走多远。", exPinyin: "Xīnlǐ rènxìng juédìng nǐ néng zǒu duō yuǎn.", exViet: "Độ bền bỉ quyết định bạn đi xa tới đâu." },
          { hanzi: "洞察", pinyin: "dòng chá", tones: [4,2], radical: "氵+ 宀", meaning: "Thấu suốt, nhìn sâu", emoji: "🦅👁️", bg: "from-blue-100 to-indigo-100", funTip: "Mắt đại bàng nhìn thấu mọi chi tiết từ trên cao!", example: "他具备敏锐的市场洞察力。", exPinyin: "Tā jùbèi mǐnruì de shìchǎng dòngchálì.", exViet: "Anh ấy có khả năng thấu suốt thị trường nhạy bén." },
          { hanzi: "融合", pinyin: "róng hé", tones: [2,2], radical: "虫 + 人", meaning: "Hòa hợp, dung hợp", emoji: "🧪🌈", bg: "from-fuchsia-100 to-purple-100", funTip: "Pha trộn hai sắc màu tạo nên bức tranh tuyệt đẹp!", example: "传统与现代完美融合。", exPinyin: "Chuántǒng yǔ xiàndài wánměi rónghé.", exViet: "Truyền thống và hiện đại hòa quyện hoàn hảo." },
          { hanzi: "严谨", pinyin: "yán jǐn", tones: [2,3], radical: "一 + 讠", meaning: "Chặt chẽ, nghiêm ngặt", emoji: "🔬📏", bg: "from-cyan-100 to-sky-100", funTip: "Đo bằng thước kẹp không sai một ly!", example: "科学研究需要严谨的态度。", exPinyin: "Kēxué yánjiū xūyào yánjǐn de tàidù.", exViet: "Nghiên cứu khoa học cần thái độ chặt chẽ." },
          { hanzi: "凝聚", pinyin: "níng jù", tones: [2,4], radical: "冫+ 耳", meaning: "Ngưng tụ, gắn kết", emoji: "🧲🤝", bg: "from-orange-100 to-amber-100", funTip: "Nam châm hút chặt cả tập thể về một mối!", example: "共同目标凝聚了团队力量。", exPinyin: "Gòngtóng mùbiāo níngjù le tuánduì lìliàng.", exViet: "Mục tiêu chung gắn kết sức mạnh tập thể." }
        ],
        reading: [{ title: "坚持与创新的力量", titleViet: "Sức mạnh của kiên trì và đổi mới", sentences: [
          { cn: "个人与企业要想立于不败之地，必须做到与时俱进。", py: "Gèrén yǔ qǐyè yào xiǎng lìyú búbài zhīdì, bìxū zuòdào yǔshí-jùjìn.", vi: "Cá nhân và doanh nghiệp muốn đứng vững bắt buộc phải tiến bộ cùng thời đại." },
          { cn: "归根结底，将传统智慧与现代技术融合，方能行稳致远。", py: "Guīgēn-jiédǐ, jiāng chuántǒng zhìhuì yǔ xiàndài jìshù rónghé, fāng néng xíngwěn-zhìyuǎn.", vi: "Suy cho cùng, dung hợp trí tuệ truyền thống và công nghệ hiện đại mới giúp đi vững vươn xa." }
        ]}],
        grammar: [
          { formula: "不仅如此，... (Không chỉ dừng ở đó, ...)", explain: "Mở rộng lập luận trang trọng.", example: "AI能纠正发音，不仅如此，它还能模拟真实语境。", note: "Đặt đầu vế thứ hai." },
          { formula: "归根结底 (Suy cho cùng)", explain: "Chốt bản chất cốt lõi.", example: "成功归根结底在于坚持。", note: "Dùng rất đắt khi kết luận." }
        ],
        writing: [
          { char: "潜", pinyin: "qián", strokes: "15 nét", tip: "Thủy (氵) + 替 → lặn sâu dưới nước.", order: "Ba chấm thủy → Phần 替" },
          { char: "破", pinyin: "pò", strokes: "10 nét", tip: "Đá (石) + da (皮) → đập vỡ, đột phá.", order: "Ngang → Phẩy → Khẩu → 皮" }
        ],
        quiz: [
          { q: "Cụm '归根结底' dùng khi nào?", options: ["Chào hỏi", "Chốt bản chất cốt lõi vấn đề", "Xin lỗi", "Hỏi đường"], answer: 1 },
          { q: "Chọn từ trang trọng: ___ 目前形势复杂，需谨慎决定。", options: ["鉴于", "与其", "哪怕", "尽管"], answer: 0 }
        ]
      }
    ];

    // ==================== 3. STATE & TIỆN ÍCH ====================
    const DEFAULT_USER = {
      isLoggedIn: false, name: "Nguyễn Minh Anh", email: "hocvien@quangphu.vn", emailVerified: true,
      phone: "0987654321", phoneVerified: false,
      linkedSocials: { Google: true, Facebook: false, Zalo: false, Apple: false },
      mfaEnabled: false, backupCodes: ["QP84-2910", "QP31-7742", "QP90-5518", "QP12-6034"],
      sessions: [{ id: 1, device: "Thiết bị hiện tại", location: "Việt Nam", time: "Đang hoạt động", current: true }]
    };

    const DEFAULT_REVIEWS = [
      { id: 1, name: "Trần Bảo Ngọc", category: "Từ vựng hình ảnh vui", rating: 5, comment: "Mỗi từ đều có tranh icon hài hước và mẹo nhớ siêu dễ thương, học không bị chán!", date: "Hôm qua" },
      { id: 2, name: "Lê Hoàng Nam", category: "Phản xạ & Voice AI", rating: 5, comment: "Luyện phản xạ 6 giây và nói trực tiếp với cô Tiểu Hoa bằng mic quá cuốn, viền cam nhìn rất nổi!", date: "2 ngày trước" },
      { id: 3, name: "Phạm Thu Hà", category: "Xem phim & Ôn thi HSK", rating: 5, comment: "Có cả phim hoạt hình lẫn ngôn tình kèm phòng thi thử HSK tính giờ thật sự quá tiện!", date: "3 ngày trước" }
    ];

    const todayKey = new Date().toISOString().slice(0, 10);

    let state = {
      activeLevel: 1,
      activeTab: "vocab",
      activeWriteIdx: 0,
      showWriteGuide: true,
      showAllReadingViet: {},
      shownSentences: {},
      filterTier: "all",
      // Phim
      movieFilter: "all",
      activeMovieId: "m1",
      movieRate: 0.9,
      moviePlaying: false,
      movieYtEmbedId: "",
      // Phản xạ
      reflexMode: "listen", // 'listen' | 'speak'
      reflexScore: 0,
      reflexCombo: 0,
      reflexTimer: 6.0,
      reflexCurrent: null,
      reflexSpeakPromptIdx: 0,
      reflexSpeakResult: "",
      // Bài tập HSK 10-60 câu
      quizPage: 0,
      quizAnswers: {}, // { "1-0": 2 }
      quizSubmitted: {},
      // Phòng thi HSK
      examLevel: 1,
      examStarted: false,
      examFinished: false,
      examTimeLeft: 600,
      examQuestions: [],
      examAnswers: {},
      // Voice AI
      aiAutoVoice: true,
      theme: localStorage.getItem("quangphu_theme") || "light",
      user: JSON.parse(localStorage.getItem("quangphu_user")) || DEFAULT_USER,
      progress: JSON.parse(localStorage.getItem("quangphu_progress")) || { 1: 45, 2: 20, 3: 10, 4: 0, 5: 0, 6: 0 },
      streak: Number(localStorage.getItem("quangphu_streak")) || 1,
      lastDailyDate: localStorage.getItem("quangphu_daily_date") || "",
      geminiKey: localStorage.getItem("quangphu_gemini_key") || "",
      geminiModel: localStorage.getItem("quangphu_gemini_model") || "gemini-3.8-flash",
      reports: JSON.parse(localStorage.getItem("quangphu_reports")) || [],
      reviews: JSON.parse(localStorage.getItem("quangphu_reviews")) || DEFAULT_REVIEWS,
      selectedRating: 5,
      authMode: "login",
      securityTab: "profile",
      chatHistory: [
        { role: "ai", text: "你好 (Nǐ hǎo)! Mình là **Cô Tiểu Hoa AI Pro**!\nBấm **🎙️** cạnh ô chat để **Voice Chat** bằng giọng nói với mình, hoặc hỏi từ vựng, phim, mẹo thi HSK bất kỳ nhé!" }
      ]
    };

    let reflexInterval = null;
    let examInterval = null;

    function saveState() {
      localStorage.setItem("quangphu_user", JSON.stringify(state.user));
      localStorage.setItem("quangphu_progress", JSON.stringify(state.progress));
      localStorage.setItem("quangphu_reports", JSON.stringify(state.reports));
      localStorage.setItem("quangphu_reviews", JSON.stringify(state.reviews));
      localStorage.setItem("quangphu_streak", String(state.streak));
      localStorage.setItem("quangphu_daily_date", state.lastDailyDate);
    }

    function normalizeText(str) {
      return String(str || "").normalize("NFD").replace(/[\u0300-\u036f]/g, "").replace(/đ/g, "d").replace(/Đ/g, "D").toLowerCase();
    }

    function applyTheme() {
      document.documentElement.classList.toggle("dark", state.theme === "dark");
      document.getElementById("theme-toggle-btn").innerHTML = state.theme === "dark" ? `☀️ <span class="hidden sm:inline">Sáng</span>` : `🌙 <span class="hidden sm:inline">Tối</span>`;
      const c = document.getElementById("writing-canvas");
      if (c) c.getContext("2d").strokeStyle = state.theme === "dark" ? "#F8FAFC" : "#1E293B";
    }
    function toggleTheme() {
      state.theme = state.theme === "light" ? "dark" : "light";
      localStorage.setItem("quangphu_theme", state.theme);
      applyTheme();
      showToast(state.theme === "dark" ? "Đã bật chế độ Tối" : "Đã bật chế độ Sáng", "info");
    }

    function showToast(msg, type = "success") {
      const container = document.getElementById("toast-container");
      const colors = { success: "bg-emerald-600 text-white", error: "bg-rose-600 text-white", info: "bg-slate-800 text-white", warning: "bg-amber-500 text-white" };
      const el = document.createElement("div");
      el.className = `${colors[type] || colors.info} px-4 py-2.5 rounded-xl border-2 border-orange-300 shadow-lg text-xs sm:text-sm font-semibold`;
      el.textContent = msg;
      container.appendChild(el);
      setTimeout(() => el.remove(), 3000);
    }

    function speakChinese(text, rate = 0.85, onEnd = null) {
      if (!("speechSynthesis" in window)) return;
      window.speechSynthesis.cancel();
      const utter = new SpeechSynthesisUtterance(text);
      utter.lang = "zh-CN";
      utter.rate = rate;
      if (onEnd) utter.onend = onEnd;
      window.speechSynthesis.speak(utter);
    }

    function renderColoredPinyin(pinyin, tones) {
      if (!pinyin) return "";
      return pinyin.split(" ").map((p, idx) => `<span class="tone-${(tones && tones[idx] !== undefined) ? tones[idx] : 0} font-semibold">${p}</span>`).join(" ");
    }

    // ==================== 4. TÌM KIẾM THÔNG MINH ====================
    function quickFillSearch(txt) {
      const inp = document.getElementById("quick-search-input");
      inp.value = txt; handleQuickSearch(txt); inp.focus();
    }

    function handleQuickSearch(query) {
      const box = document.getElementById("quick-search-results");
      const raw = query.trim();
      if (!raw) { box.classList.add("hidden"); return; }
      const q = normalizeText(raw);
      const results = [];

      LONG_SENTENCES.forEach(s => {
        if (s.hanzi.includes(raw) || normalizeText(s.pinyin).includes(q) || normalizeText(s.viet).includes(q) || normalizeText(s.topic).includes(q)) {
          results.push({ badge: `Câu dài · ${s.topic}`, hsk: s.hsk, hanzi: s.hanzi, pinyin: s.pinyin, viet: s.viet });
        }
      });
      MOVIES_DATA.forEach(m => m.lines.forEach(l => {
        if (l.cn.includes(raw) || normalizeText(l.py).includes(q) || normalizeText(l.vi).includes(q) || normalizeText(m.vietTitle).includes(q)) {
          results.push({ badge: `Thoại phim · ${m.vietTitle}`, hsk: m.level, hanzi: l.cn, pinyin: l.py, viet: l.vi });
        }
      }));
      HSK_DATA.forEach(lvl => {
        lvl.vocab.forEach(v => {
          if (v.hanzi.includes(raw) || normalizeText(v.pinyin).includes(q) || normalizeText(v.meaning).includes(q)) {
            results.push({ badge: `${v.emoji} Từ vựng`, hsk: lvl.code, hanzi: v.hanzi, pinyin: v.pinyin, viet: v.meaning });
          }
          if (v.example.includes(raw) || normalizeText(v.exPinyin).includes(q) || normalizeText(v.exViet).includes(q)) {
            results.push({ badge: "Câu ví dụ dài", hsk: lvl.code, hanzi: v.example, pinyin: v.exPinyin, viet: v.exViet });
          }
        });
      });

      box.classList.remove("hidden");
      if (!results.length) {
        box.innerHTML = `<div class="p-4 text-xs text-slate-500">Không tìm thấy "${raw}". Bấm <button onclick="sendQuickAI(document.getElementById('quick-search-input').value); document.getElementById('quick-search-results').classList.add('hidden'); document.getElementById('ai-tutor-panel').scrollIntoView({behavior:'smooth'});" class="text-orange-600 font-bold underline">Hỏi AI Pro</button> để được giải đáp!</div>`;
        return;
      }
      window._lastSearchResults = results.slice(0, 18);
      box.innerHTML = window._lastSearchResults.map((m, i) => `
        <div class="p-3 hover:bg-orange-50/50 flex flex-col gap-1">
          <div class="flex items-center justify-between gap-2">
            <div class="flex flex-wrap gap-1.5"><span class="text-[10px] px-2 py-0.5 rounded-full bg-orange-100 text-orange-700 font-extrabold">${m.badge}</span><span class="text-[10px] px-2 py-0.5 rounded bg-slate-100 font-bold">${m.hsk}</span></div>
            <div class="flex gap-1 shrink-0">
              <button type="button" onclick="speakSearchResult(${i})" class="px-2 py-1 rounded-lg bg-orange-50 border border-orange-300 text-[11px] font-bold">🔊</button>
              <button type="button" onclick="askAISearchResult(${i})" class="px-2 py-1 rounded-lg bg-teal-50 border border-orange-300 text-teal-700 text-[11px] font-bold">🤖 AI</button>
            </div>
          </div>
          <div class="hanzi text-base font-bold text-slate-900">${m.hanzi}</div>
          <div class="text-xs text-rose-600 font-medium">${m.pinyin}</div>
          <div class="text-xs text-slate-600">👉 ${m.viet}</div>
        </div>
      `).join("");
    }
    function speakSearchResult(i) { const x = window._lastSearchResults?.[i]; if (x) speakChinese(x.hanzi); }
    function askAISearchResult(i) {
      const x = window._lastSearchResults?.[i]; if (!x) return;
      document.getElementById("quick-search-results").classList.add("hidden");
      sendQuickAI(`Giải thích chi tiết nghĩa và ngữ pháp: ${x.hanzi}`);
      document.getElementById("ai-tutor-panel").scrollIntoView({ behavior: "smooth" });
    }

    // ==================== 5. BỘ SINH ĐỀ CHÍNH XÁC 10 / 20 / 30 / 40 / 50 / 60 CÂU ====================
    function buildLevelQuiz(level) {
      const targetCount = level * 10; // HSK1:10, HSK2:20, HSK3:30, HSK4:40, HSK5:50, HSK6:60
      const lesson = HSK_DATA.find(x => x.level === level) || HSK_DATA[0];
      const allV = HSK_DATA.flatMap(l => l.vocab);
      const pool = [];

      // 1. Câu ngữ pháp riêng của cấp độ
      lesson.quiz.forEach(q => pool.push(q));

      // 2. Gom từ vựng ưu tiên cấp độ hiện tại trước, sau đó mở rộng từ các cấp đã học (và toàn bộ nếu HSK 6)
      const orderedVocab = [
        ...lesson.vocab,
        ...HSK_DATA.filter(l => l.level < level).flatMap(l => l.vocab),
        ...HSK_DATA.filter(l => l.level > level).flatMap(l => l.vocab)
      ];

      orderedVocab.forEach((v, idx) => {
        const distractors = allV.filter(w => w.hanzi !== v.hanzi);
        const pick = (arr, fn, ansText) => {
          const ops = [arr[(idx * 3 + 1) % arr.length], arr[(idx * 5 + 3) % arr.length], arr[(idx * 7 + 5) % arr.length]].map(fn);
          const unique = [...new Set(ops)].filter(x => x !== ansText);
          while (unique.length < 3) unique.push(fn(arr[(idx + unique.length + 2) % arr.length]));
          const pos = (idx + v.hanzi.charCodeAt(0)) % 4;
          const finalOpts = unique.slice(0, 3);
          finalOpts.splice(pos, 0, ansText);
          return { options: finalOpts, answer: pos };
        };

        // Dạng A: Hán tự -> Nghĩa Việt
        const dA = pick(distractors, w => w.meaning, v.meaning);
        pool.push({ q: `Từ "${v.hanzi}" (${v.pinyin}) có nghĩa tiếng Việt là gì?`, ...dA, audio: v.hanzi });

        // Dạng B: Điền từ vào câu ví dụ (nếu câu có chứa từ đó)
        if (v.example.includes(v.hanzi)) {
          const dB = pick(distractors, w => w.hanzi, v.hanzi);
          pool.push({ q: `Điền từ đúng vào chỗ trống: "${v.example.replace(v.hanzi, "______")}" (${v.exViet})`, ...dB, audio: v.example });
        }

        // Dạng C: Nghĩa Việt -> Hán tự
        const dC = pick(distractors, w => w.hanzi, v.hanzi);
        pool.push({ q: `Chữ Hán nào mang nghĩa "${v.meaning}"?`, ...dC, audio: v.hanzi });

        // Dạng D: Nhận diện Pinyin
        const dD = pick(distractors, w => w.pinyin, v.pinyin);
        pool.push({ q: `Phiên âm Pinyin đúng của từ "${v.hanzi}" là gì?`, ...dD, audio: v.hanzi });
      });

      return pool.slice(0, targetCount);
    }

    // ==================== 6. HEADER & HSK CARDS ====================
    function renderHeaderAuth() {
      const container = document.getElementById("header-auth-area");
      if (state.user.isLoggedIn) {
        container.innerHTML = `<button onclick="openSecurityModal('profile')" class="flex items-center gap-1.5 pl-1 pr-2.5 py-1 rounded-xl border-2 border-orange-300 bg-white"><div class="w-7 h-7 rounded-lg bg-orange-500 text-white font-bold text-xs flex items-center justify-center">${state.user.name.trim().slice(-1).toUpperCase()}</div><span class="hidden sm:inline text-xs font-bold max-w-[80px] truncate">${state.user.name}</span></button><button onclick="logoutUser()" class="px-2 py-1.5 rounded-xl text-xs font-bold text-slate-500">Thoát</button>`;
      } else {
        container.innerHTML = `<button onclick="openAuthModal('login')" class="px-2.5 py-1.5 rounded-xl text-xs font-bold text-slate-700 border border-orange-300">Đăng nhập</button><button onclick="openAuthModal('register')" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-orange-500 text-white">Đăng ký</button>`;
      }
    }

    function filterLevels(tier) {
      state.filterTier = tier;
      ["all", "beginner", "intermediate", "advanced"].forEach(t => {
        document.getElementById(`filter-${t}`).className = t === tier ? "px-3 py-1.5 rounded-lg bg-orange-500 text-white shrink-0" : "px-3 py-1.5 rounded-lg text-slate-600 shrink-0";
      });
      renderHSKCards();
    }

    function renderHSKCards() {
      const grid = document.getElementById("hsk-cards-grid");
      const items = HSK_DATA.filter(x => state.filterTier === "all" || x.tier === state.filterTier);
      grid.innerHTML = items.map(item => {
        const isActive = item.level === state.activeLevel;
        const pct = state.progress[item.level] || 0;
        return `
          <div onclick="selectLevel(${item.level})" class="cursor-pointer bg-white rounded-2xl p-4 sm:p-5 border-2 ${isActive ? 'border-orange-500 ring-4 ring-orange-200' : 'border-orange-300'} shadow-sm transition flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between gap-2 mb-2">
                <span class="px-2.5 py-1 rounded-xl bg-orange-500 text-white text-xs font-extrabold">${item.code}</span>
                <span class="px-2.5 py-0.5 rounded-full border border-orange-300 bg-orange-50 text-orange-700 text-[11px] font-bold">${item.tierName} · ${item.quizTarget} câu</span>
              </div>
              <h3 class="font-bold text-slate-900 text-sm sm:text-base">${item.lessonTitle}</h3>
              <p class="text-xs text-slate-600 mt-1">${item.goal}</p>
              <div class="grid grid-cols-3 gap-1.5 mt-3 py-2 px-2 bg-orange-50/70 border border-orange-200 rounded-xl text-[11px] font-semibold text-slate-700 text-center">
                <div>📚 ${item.wordsCount}</div>
                <div>📝 ${item.quizTarget} câu</div>
                <div>⏱️ ${item.duration}</div>
              </div>
            </div>
            <div class="mt-3">
              <div class="flex justify-between text-[11px] font-bold text-slate-500 mb-1"><span>Tiến độ</span><span class="text-orange-600">${pct}%</span></div>
              <div class="h-2 bg-slate-100 rounded-full overflow-hidden border border-orange-200"><div class="h-full bg-gradient-to-r from-orange-500 to-rose-500 rounded-full" style="width:${pct}%"></div></div>
            </div>
          </div>
        `;
      }).join("");
    }

    function selectLevel(level) {
      state.activeLevel = level;
      state.activeWriteIdx = 0;
      state.quizPage = 0;
      state.examLevel = level;
      renderHSKCards();
      renderLessonContent();
      document.getElementById("workspace").scrollIntoView({ behavior: "smooth", block: "start" });
    }

    // ==================== 7. CHUYỂN TAB & RENDER NỘI DUNG TỪNG MỤC ====================
    function switchLessonTab(tab) {
      if (state.activeTab === "reflex" && tab !== "reflex") stopReflexTimer();
      if (state.activeTab === "movies" && tab !== "movies") stopMoviePlayback();
      state.activeTab = tab;
      ["vocab", "reflex", "movies", "reading", "grammar", "writing", "quiz", "exam", "daily"].forEach(t => {
        const btn = document.getElementById(`tab-btn-${t}`);
        if (!btn) return;
        btn.className = t === tab
          ? "shrink-0 px-3 py-2 rounded-xl text-xs font-bold border border-orange-400 bg-orange-500 text-white shadow-xs"
          : (t === "daily" ? "shrink-0 px-3 py-2 rounded-xl text-xs font-bold border border-orange-300 bg-amber-100 text-amber-800" : "shrink-0 px-3 py-2 rounded-xl text-xs font-bold border border-orange-300 bg-slate-100 text-slate-700");
      });
      renderLessonContent();
    }

    function renderLessonContent() {
      const lesson = HSK_DATA.find(x => x.level === state.activeLevel) || HSK_DATA[0];
      const showPinyin = document.getElementById("toggle-pinyin").checked;
      document.getElementById("active-level-badge").textContent = lesson.code;
      document.getElementById("active-tier-badge").textContent = `${lesson.tierName} · ${lesson.quizTarget} câu`;
      document.getElementById("active-lesson-title").textContent = lesson.lessonTitle;
      document.getElementById("active-lesson-desc").textContent = lesson.lessonDesc;
      const container = document.getElementById("lesson-tab-content");

      // TAB 1: TỪ VỰNG CÓ HÌNH MINH HỌA VUI NHỘN
      if (state.activeTab === "vocab") {
        container.innerHTML = `<div class="space-y-3.5">` + lesson.vocab.map((v, idx) => `
          <div class="p-3.5 sm:p-4 rounded-2xl border-2 border-orange-300 bg-white shadow-xs">
            <div class="flex flex-col sm:flex-row gap-3.5 items-stretch sm:items-center">
              <!-- Khung hình minh họa vui nhộn -->
              <div class="sm:w-32 shrink-0 rounded-2xl bg-gradient-to-br ${v.bg} border-2 border-orange-300 p-3 flex flex-col items-center justify-center text-center">
                <div class="text-3xl sm:text-4xl fun-float select-none">${v.emoji}</div>
                <div class="text-[10px] font-bold text-slate-700 mt-1.5 leading-tight">${v.funTip}</div>
              </div>
              <div class="flex-1 min-w-0">
                <div class="flex flex-wrap items-start justify-between gap-2">
                  <div>
                    <div class="flex flex-wrap items-baseline gap-2">
                      <span class="hanzi text-2xl sm:text-3xl font-bold text-slate-900">${v.hanzi}</span>
                      ${showPinyin ? `<span class="text-sm sm:text-base">${renderColoredPinyin(v.pinyin, v.tones)}</span>` : ""}
                    </div>
                    <div class="text-sm font-extrabold text-orange-600 mt-0.5">${v.meaning}</div>
                    <div class="text-[11px] text-slate-500">Bộ thủ: <span class="font-semibold text-slate-700">${v.radical}</span></div>
                  </div>
                  <div class="flex gap-1.5">
                    <button onclick="speakVocab(${lesson.level}, ${idx})" class="px-2.5 py-1.5 rounded-xl bg-orange-50 border border-orange-300 text-xs font-bold text-slate-800">🔊 Nghe</button>
                    <button onclick="askAIVocab(${lesson.level}, ${idx})" class="px-2.5 py-1.5 rounded-xl bg-teal-50 border border-orange-300 text-xs font-bold text-teal-700">🤖 AI</button>
                  </div>
                </div>
                <div class="mt-2.5 pt-2 border-t border-orange-200 flex items-center justify-between gap-2">
                  <div class="text-xs space-y-0.5 min-w-0">
                    <div class="hanzi font-semibold text-slate-900 text-sm">${v.example}</div>
                    ${showPinyin ? `<div class="text-rose-600 font-medium">${v.exPinyin}</div>` : ""}
                    <div class="text-slate-600">👉 ${v.exViet}</div>
                  </div>
                  <button onclick="speakVocabExample(${lesson.level}, ${idx})" class="shrink-0 px-2.5 py-1.5 rounded-lg bg-orange-50 border border-orange-300 text-xs font-bold">🔊 Câu</button>
                </div>
              </div>
            </div>
          </div>
        `).join("") + `</div>`;
      }

      // TAB 2: LUYỆN PHẢN XẠ SIÊU TỐC (NGHE CHỌN 6 GIÂY + NÓI MIC)
      else if (state.activeTab === "reflex") {
        container.innerHTML = `
          <div class="space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2 p-3 rounded-2xl bg-orange-50 border-2 border-orange-300">
              <div class="flex gap-2 text-xs font-bold">
                <button onclick="state.reflexMode='listen'; stopReflexTimer(); renderLessonContent();" class="px-3 py-1.5 rounded-xl border border-orange-300 ${state.reflexMode==='listen'?'bg-orange-500 text-white':'bg-white text-slate-700'}">🎧 Phản xạ Nghe 6s</button>
                <button onclick="state.reflexMode='speak'; stopReflexTimer(); renderLessonContent();" class="px-3 py-1.5 rounded-xl border border-orange-300 ${state.reflexMode==='speak'?'bg-orange-500 text-white':'bg-white text-slate-700'}">🎙️ Phản xạ Nói</button>
              </div>
              <div class="text-xs font-extrabold text-orange-700">🏆 Điểm: ${state.reflexScore} · 🔥 Combo x${state.reflexCombo}</div>
            </div>
            ${state.reflexMode === "listen" ? renderReflexListenUI() : renderReflexSpeakUI()}
          </div>
        `;
      }

      // TAB 3: XEM PHIM HOẠT HÌNH & NGÔN TÌNH LUYỆN TIẾNG TRUNG
      else if (state.activeTab === "movies") {
        const filteredMovies = MOVIES_DATA.filter(m => state.movieFilter === "all" || m.cat === state.movieFilter);
        const curMovie = MOVIES_DATA.find(m => m.id === state.activeMovieId) || MOVIES_DATA[0];
        container.innerHTML = `
          <div class="space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div class="flex gap-1.5 text-xs font-bold">
                <button onclick="state.movieFilter='all'; renderLessonContent();" class="px-3 py-1.5 rounded-xl border border-orange-300 ${state.movieFilter==='all'?'bg-orange-500 text-white':'bg-white text-slate-700'}">Tất cả phim</button>
                <button onclick="state.movieFilter='cartoon'; renderLessonContent();" class="px-3 py-1.5 rounded-xl border border-orange-300 ${state.movieFilter==='cartoon'?'bg-orange-500 text-white':'bg-white text-slate-700'}">🧸 Hoạt hình</button>
                <button onclick="state.movieFilter='romance'; renderLessonContent();" class="px-3 py-1.5 rounded-xl border border-orange-300 ${state.movieFilter==='romance'?'bg-orange-500 text-white':'bg-white text-slate-700'}">💖 Ngôn tình</button>
              </div>
              <a href="https://www.youtube.com/results?search_query=${encodeURIComponent(curMovie.ytSearch)}" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-xl bg-rose-600 text-white text-xs font-bold">▶️ Tìm phim trên YouTube</a>
            </div>

            <!-- Danh sách chọn phim -->
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-2.5">
              ${filteredMovies.map(m => `
                <button onclick="selectMovie('${m.id}')" class="text-left p-3 rounded-2xl border-2 ${m.id===curMovie.id?'border-orange-500 ring-2 ring-orange-200':'border-orange-300'} bg-white transition">
                  <div class="text-xl mb-1">${m.posterEmoji}</div>
                  <div class="text-[10px] font-bold text-orange-600">${m.catName} · ${m.level}</div>
                  <div class="font-extrabold text-xs text-slate-900 truncate">${m.vietTitle}</div>
                  <div class="hanzi text-[11px] text-slate-500 truncate">${m.title}</div>
                </button>
              `).join("")}
            </div>

            <!-- Rạp chiếu tương tác & Nhúng YouTube -->
            <div class="rounded-2xl border-2 border-orange-400 overflow-hidden bg-white">
              <div class="p-4 bg-gradient-to-r ${curMovie.bg} text-white flex flex-wrap items-center justify-between gap-2">
                <div>
                  <div class="text-xs font-bold opacity-90">${curMovie.catName} · ${curMovie.level}</div>
                  <h4 class="text-lg font-extrabold"><span class="hanzi">${curMovie.title}</span> — ${curMovie.vietTitle}</h4>
                  <p class="text-xs opacity-90">${curMovie.desc}</p>
                </div>
                <div class="flex gap-1.5">
                  <button onclick="playMovieScene()" class="px-3 py-1.5 rounded-xl bg-white text-slate-900 text-xs font-extrabold">${state.moviePlaying ? '⏹️ Dừng' : '▶️ Nghe cả cảnh'}</button>
                  <button onclick="toggleMovieRate()" class="px-2.5 py-1.5 rounded-xl bg-black/25 text-white text-xs font-bold">${state.movieRate}x</button>
                </div>
              </div>

              ${state.movieYtEmbedId ? `
                <div class="aspect-video w-full bg-black border-b-2 border-orange-300">
                  <iframe class="w-full h-full" src="https://www.youtube.com/embed/${state.movieYtEmbedId}" allowfullscreen></iframe>
                </div>
              ` : ""}

              <div class="p-3 bg-orange-50/50 border-b border-orange-200 flex flex-wrap gap-2 items-center">
                <input id="yt-paste-input" type="text" placeholder="Dán link YouTube tập phim vào đây để xem trực tiếp..." class="flex-1 min-w-[180px] px-3 py-1.5 rounded-xl border border-orange-300 text-xs" />
                <button onclick="loadMovieYouTube()" class="px-3 py-1.5 rounded-xl bg-orange-500 text-white text-xs font-bold">Nhúng video</button>
              </div>

              <!-- Kịch bản thoại song ngữ -->
              <div class="p-3.5 space-y-2.5">
                ${curMovie.lines.map((l, idx) => `
                  <div class="p-3 rounded-xl border border-orange-300 bg-orange-50/30 space-y-1">
                    <div class="flex items-center justify-between gap-2">
                      <span class="text-[11px] font-extrabold text-orange-700 hanzi">🎭 ${l.spk}</span>
                      <div class="flex gap-1">
                        <button onclick="speakMovieLine('${curMovie.id}', ${idx})" class="px-2 py-0.5 rounded-lg bg-white border border-orange-300 text-[11px] font-bold">🔊 Nghe</button>
                        <button onclick="askAIMovieLine('${curMovie.id}', ${idx})" class="px-2 py-0.5 rounded-lg bg-teal-50 border border-orange-300 text-teal-700 text-[11px] font-bold">🤖 AI</button>
                      </div>
                    </div>
                    <p class="hanzi text-base font-bold text-slate-900">${l.cn}</p>
                    ${showPinyin ? `<p class="text-xs text-rose-600 font-medium">${l.py}</p>` : ""}
                    <p class="text-xs text-slate-600">🇻🇳 ${l.vi}</p>
                  </div>
                `).join("")}
              </div>
            </div>
          </div>
        `;
      }

      // TAB 4: ĐỌC & DỊCH TIẾNG VIỆT
      else if (state.activeTab === "reading") {
        const passages = lesson.reading || [];
        container.innerHTML = `<div class="space-y-4">` + passages.map((p, pIdx) => {
          const pKey = `${lesson.level}-${pIdx}`;
          const showFullViet = !!state.showAllReadingViet[pKey];
          return `
            <div class="p-4 rounded-2xl border-2 border-orange-300 bg-orange-50/30 space-y-3">
              <div class="flex flex-wrap items-start justify-between gap-2 pb-2.5 border-b border-orange-200">
                <div>
                  <h4 class="hanzi text-lg font-extrabold text-slate-900">${p.title}</h4>
                  ${showFullViet ? `<div class="text-xs font-bold text-teal-700">${p.titleViet}</div>` : `<div class="text-[11px] text-slate-400 italic">(Bấm Xem dịch Tiếng Việt để đối chiếu)</div>`}
                </div>
                <div class="flex gap-1.5">
                  <button onclick="speakReadingFull(${lesson.level}, ${pIdx})" class="px-2.5 py-1.5 rounded-xl bg-white border border-orange-300 text-xs font-bold">🔊 Đọc bài</button>
                  <button onclick="toggleReadingViet('${pKey}')" class="px-2.5 py-1.5 rounded-xl border border-orange-300 text-xs font-bold ${showFullViet?'bg-orange-500 text-white':'bg-white text-orange-700'}">${showFullViet?'🙈 Ẩn dịch':'👁️ Dịch Tiếng Việt'}</button>
                </div>
              </div>
              <div class="space-y-2">
                ${p.sentences.map((st, sIdx) => {
                  const sKey = `${lesson.level}-${pIdx}-${sIdx}`;
                  const showSent = showFullViet || !!state.shownSentences[sKey];
                  return `
                    <div class="p-3 rounded-xl bg-white border border-orange-300 space-y-1">
                      <div class="flex justify-between gap-2">
                        <p class="hanzi text-base font-medium text-slate-900">${st.cn}</p>
                        <div class="flex gap-1 shrink-0">
                          <button onclick="speakReadingSentence(${lesson.level}, ${pIdx}, ${sIdx})" class="px-2 py-1 rounded-lg bg-orange-50 border border-orange-200 text-xs font-bold">🔊</button>
                          <button onclick="toggleSentenceViet('${sKey}')" class="px-2 py-1 rounded-lg bg-amber-50 border border-orange-200 text-[11px] font-bold text-orange-700">${showSent?'Ẩn':'Dịch'}</button>
                        </div>
                      </div>
                      ${showPinyin ? `<p class="text-xs text-rose-600">${st.py}</p>` : ""}
                      ${showSent ? `<p class="text-xs text-teal-700 font-semibold pt-1 border-t border-orange-100">🇻🇳 ${st.vi}</p>` : ""}
                    </div>
                  `;
                }).join("")}
              </div>
            </div>
          `;
        }).join("") + `</div>`;
      }

      // TAB 5: NGỮ PHÁP
      else if (state.activeTab === "grammar") {
        container.innerHTML = `<div class="space-y-3">` + lesson.grammar.map((g, i) => `
          <div class="p-4 rounded-2xl border-2 border-orange-300 bg-orange-50/30 space-y-2">
            <span class="px-2.5 py-0.5 rounded-lg bg-orange-500 text-white text-xs font-extrabold">Ngữ pháp ${i + 1}</span>
            <div class="text-base font-extrabold text-slate-900">${g.formula}</div>
            <p class="text-xs sm:text-sm text-slate-700">${g.explain}</p>
            <div class="p-3 rounded-xl bg-white border border-orange-300 text-xs sm:text-sm font-semibold">💡 ${g.example}</div>
            <div class="text-xs text-rose-700 bg-rose-50 px-3 py-2 rounded-xl border border-orange-200">⚠️ ${g.note}</div>
          </div>
        `).join("") + `</div>`;
      }

      // TAB 6: TẬP VIẾT
      else if (state.activeTab === "writing") {
        const wList = lesson.writing;
        const w = wList[state.activeWriteIdx] || wList[0];
        container.innerHTML = `
          <div class="space-y-4">
            <div class="flex flex-wrap gap-2">
              ${wList.map((item, idx) => `<button onclick="state.activeWriteIdx=${idx}; renderLessonContent();" class="hanzi px-3.5 py-1.5 rounded-xl text-lg font-bold border-2 ${idx===state.activeWriteIdx?'border-orange-500 bg-orange-100 text-orange-700':'border-orange-300 bg-white'}">${item.char}</button>`).join("")}
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-12 gap-4 items-center p-4 rounded-2xl border-2 border-orange-300 bg-orange-50/40">
              <div class="sm:col-span-5 flex flex-col items-center gap-2">
                <div class="relative w-[210px] h-[210px] rounded-2xl border-2 border-orange-500 bg-white tianzige overflow-hidden">
                  <div class="${state.showWriteGuide?'':'hidden'} absolute inset-0 flex items-center justify-center hanzi text-[140px] font-bold text-slate-400/25 pointer-events-none select-none">${w.char}</div>
                  <canvas id="writing-canvas" width="210" height="210" class="relative z-10 cursor-crosshair w-full h-full"></canvas>
                </div>
                <div class="flex gap-1.5 text-xs font-bold">
                  <button type="button" onclick="clearWritingCanvas()" class="px-3 py-1.5 rounded-lg bg-orange-500 text-white">Xóa viết lại</button>
                  <button type="button" onclick="state.showWriteGuide=!state.showWriteGuide; renderLessonContent();" class="px-3 py-1.5 rounded-lg border border-orange-300 bg-white">${state.showWriteGuide?'Ẩn mẫu':'Hiện mẫu'}</button>
                </div>
              </div>
              <div class="sm:col-span-7 space-y-2 text-xs sm:text-sm">
                <div class="flex items-center gap-2"><span class="hanzi text-4xl font-bold">${w.char}</span><span class="font-bold text-orange-600">(${w.pinyin}) · ${w.strokes}</span><button type="button" onclick="speakWriteChar(${lesson.level}, ${state.activeWriteIdx})" class="px-2.5 py-1 rounded-lg bg-white border border-orange-300 text-xs font-bold">🔊</button></div>
                <div class="p-3 rounded-xl bg-white border border-orange-300"><strong>🧩 Chiết tự:</strong> ${w.tip}</div>
                <div class="p-3 rounded-xl bg-white border border-orange-300"><strong>✍️ Thứ tự nét:</strong> ${w.order}</div>
              </div>
            </div>
          </div>`;
        initWritingCanvas();
      }

      // TAB 7: BÀI TẬP THEO CẤP ĐỘ (HSK1: 10, HSK2: 20, HSK3: 30, HSK4: 40, HSK5: 50, HSK6: 60 CÂU)
      else if (state.activeTab === "quiz") {
        const questions = buildLevelQuiz(lesson.level);
        const perPage = 5;
        const totalPages = Math.ceil(questions.length / perPage);
        const start = state.quizPage * perPage;
        const pageQs = questions.slice(start, start + perPage);
        const answeredCount = questions.filter((_, idx) => state.quizAnswers[`${lesson.level}-${idx}`] !== undefined).length;
        const isDone = !!state.quizSubmitted[lesson.level];
        let score = 0;
        if (isDone) questions.forEach((q, idx) => { if (state.quizAnswers[`${lesson.level}-${idx}`] === q.answer) score++; });

        container.innerHTML = `
          <div class="space-y-4">
            <div class="p-3.5 rounded-2xl bg-orange-50 border-2 border-orange-300 flex flex-wrap items-center justify-between gap-2">
              <div>
                <div class="font-extrabold text-sm text-orange-700">📝 Bộ đề ${lesson.code}: Đủ ${questions.length} câu hỏi</div>
                <div class="text-xs text-slate-600">Đã làm: <strong>${answeredCount}/${questions.length}</strong> câu · Trang ${state.quizPage + 1}/${totalPages}</div>
              </div>
              <button onclick="submitFullLevelQuiz(${lesson.level}, ${questions.length})" class="px-4 py-2 rounded-xl bg-orange-500 hover:bg-orange-600 text-white text-xs font-extrabold">Nộp chấm điểm</button>
            </div>

            ${isDone ? `
              <div class="p-4 rounded-2xl border-2 border-orange-400 ${score >= questions.length * 0.6 ? 'bg-emerald-50 text-emerald-800' : 'bg-amber-50 text-amber-800'} font-bold text-sm flex justify-between items-center">
                <span>🎯 Kết quả ${lesson.code}: Đúng ${score}/${questions.length} câu (${Math.round(score*100/questions.length)}%)</span>
                <button onclick="resetLevelQuiz(${lesson.level})" class="px-3 py-1 rounded-lg bg-white border border-orange-300 text-xs text-slate-800">Làm lại</button>
              </div>
            ` : ""}

            <!-- Bảng số câu nhảy nhanh -->
            <div class="flex flex-wrap gap-1 p-2.5 rounded-xl bg-white border border-orange-300">
              ${questions.map((_, idx) => {
                const chosen = state.quizAnswers[`${lesson.level}-${idx}`] !== undefined;
                const onPage = idx >= start && idx < start + perPage;
                let cls = chosen ? "bg-emerald-500 text-white border-emerald-600" : "bg-slate-50 text-slate-600 border-orange-200";
                if (onPage && !chosen) cls = "bg-orange-500 text-white border-orange-600";
                return `<button onclick="state.quizPage=${Math.floor(idx/perPage)}; renderLessonContent();" class="w-7 h-7 rounded-lg border text-[11px] font-bold ${cls}">${idx+1}</button>`;
              }).join("")}
            </div>

            <!-- 5 câu của trang hiện tại -->
            <div class="space-y-3">
              ${pageQs.map((q, localIdx) => {
                const qi = start + localIdx;
                const savedVal = state.quizAnswers[`${lesson.level}-${qi}`];
                return `
                  <div class="p-3.5 rounded-2xl border-2 border-orange-300 bg-white space-y-2">
                    <div class="flex items-start justify-between gap-2">
                      <div class="font-bold text-xs sm:text-sm text-slate-900">Câu ${qi + 1}/${questions.length}: ${q.q}</div>
                      ${q.audio ? `<button type="button" onclick="speakQuizAudio(${lesson.level}, ${qi})" class="px-2 py-1 rounded-lg bg-orange-50 border border-orange-300 text-xs font-bold shrink-0">🔊</button>` : ""}
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                      ${q.options.map((opt, oi) => {
                        let optStyle = savedVal === oi ? "border-orange-500 bg-orange-50 font-bold" : "border-orange-200 bg-slate-50/40";
                        if (isDone) {
                          if (oi === q.answer) optStyle = "border-emerald-500 bg-emerald-50 text-emerald-800 font-bold";
                          else if (savedVal === oi && oi !== q.answer) optStyle = "border-rose-500 bg-rose-50 text-rose-700";
                        }
                        return `
                          <label class="flex items-center gap-2 p-2.5 rounded-xl border-2 cursor-pointer text-xs sm:text-sm ${optStyle}">
                            <input type="radio" name="lquiz-${qi}" ${savedVal===oi?'checked':''} onchange="selectQuizAnswer(${lesson.level}, ${qi}, ${oi})" class="accent-orange-600" />
                            <span>${opt}</span>
                          </label>
                        `;
                      }).join("")}
                    </div>
                  </div>
                `;
              }).join("")}
            </div>

            <div class="flex justify-between items-center pt-1">
              <button ${state.quizPage===0?'disabled':''} onclick="state.quizPage--; renderLessonContent();" class="px-4 py-2 rounded-xl border border-orange-300 bg-white disabled:opacity-40 text-xs font-bold">⬅️ Trang trước</button>
              <button ${state.quizPage>=totalPages-1?'disabled':''} onclick="state.quizPage++; renderLessonContent();" class="px-4 py-2 rounded-xl bg-orange-500 text-white disabled:opacity-40 text-xs font-bold">Trang sau ➡️</button>
            </div>
          </div>
        `;
      }

      // TAB 8: ÔN LUYỆN KHÓA HSK CHO CÁC KỲ THI (MOCK EXAM SIMULATOR)
      else if (state.activeTab === "exam") {
        container.innerHTML = renderHSKExamUI();
      }

      // TAB 9: ĐỀ CẬP NHẬT MỖI NGÀY
      else if (state.activeTab === "daily") {
        const dailyQs = getDailyQuestions();
        const doneToday = state.lastDailyDate === todayKey;
        container.innerHTML = `
          <div class="space-y-3.5">
            <div class="p-3.5 rounded-2xl bg-amber-50 border-2 border-orange-300 flex flex-wrap justify-between items-center gap-2">
              <div><div class="font-extrabold text-sm text-orange-700">🔥 Thử thách ngày ${todayKey}</div><div class="text-xs text-slate-600">Tự làm mới câu hỏi mỗi ngày.</div></div>
              <span class="px-2.5 py-1 rounded-full text-xs font-extrabold ${doneToday?'bg-emerald-600 text-white':'bg-orange-500 text-white'}">${doneToday?'✓ Đã xong':'Chưa làm'}</span>
            </div>
            <form onsubmit="submitDailyQuiz(event)" class="space-y-3">
              ${dailyQs.map((q, qi) => `
                <div class="p-3.5 rounded-2xl border-2 border-orange-300 bg-white space-y-2">
                  <div class="flex justify-between gap-2"><span class="font-bold text-xs sm:text-sm">Câu ${qi+1} [${q.hsk}]: ${q.q}</span><button type="button" onclick="speakDailyItem(${qi})" class="px-2 py-1 rounded-lg bg-orange-50 border border-orange-300 text-xs font-bold">🔊</button></div>
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">${q.options.map((o, oi)=>`<label class="flex items-center gap-2 p-2.5 rounded-xl border border-orange-200 cursor-pointer text-xs sm:text-sm"><input type="radio" name="daily-${qi}" value="${oi}" required class="accent-orange-500"/><span>${o}</span></label>`).join("")}</div>
                </div>
              `).join("")}
              <button type="submit" class="px-5 py-2.5 rounded-xl bg-orange-500 text-white font-bold text-sm">Nộp bài hôm nay</button>
              <div id="daily-result-box" class="hidden p-3.5 rounded-xl text-xs sm:text-sm font-bold border border-orange-300"></div>
            </form>
          </div>`;
      }
    }

    // ==================== 8. LOGIC PHẢN XẠ (6 GIÂY + NÓI MIC) ====================
    function renderReflexListenUI() {
      if (!state.reflexCurrent) {
        return `
          <div class="p-6 rounded-2xl border-2 border-orange-300 bg-white text-center space-y-3">
            <div class="text-4xl">⚡🎧</div>
            <h4 class="font-extrabold text-base sm:text-lg">Thử thách Phản Xạ Nghe 6 Giây!</h4>
            <p class="text-xs sm:text-sm text-slate-600 max-w-md mx-auto">Hệ thống sẽ phát âm tiếng Trung ngẫu nhiên, bạn có <strong>6 giây</strong> để chọn đúng nghĩa Tiếng Việt. Chọn càng nhanh Combo càng cao!</p>
            <button onclick="startReflexRound()" class="px-6 py-3 rounded-xl bg-orange-500 hover:bg-orange-600 text-white font-extrabold text-sm shadow-sm">🚀 Bắt đầu luyện phản xạ</button>
          </div>
        `;
      }
      const r = state.reflexCurrent;
      const pct = Math.max(0, (state.reflexTimer / 6.0) * 100);
      return `
        <div class="p-4 sm:p-5 rounded-2xl border-2 border-orange-400 bg-white space-y-4">
          <div class="flex items-center justify-between text-xs font-bold">
            <span class="text-orange-600">⏱️ Thời gian còn lại: <span id="reflex-time-txt">${state.reflexTimer.toFixed(1)}s</span></span>
            <button onclick="speakChinese('${r.hanzi}')" class="px-3 py-1 rounded-lg bg-orange-100 border border-orange-300 text-orange-800">🔊 Nghe lại</button>
          </div>
          <div class="h-2.5 bg-slate-100 rounded-full overflow-hidden border border-orange-200">
            <div id="reflex-bar" class="h-full bg-gradient-to-r from-orange-500 to-rose-600 transition-all duration-100" style="width:${pct}%"></div>
          </div>
          <div class="text-center py-3">
            <div class="text-3xl mb-1">${r.emoji}</div>
            <div class="hanzi text-3xl sm:text-4xl font-extrabold text-slate-900">${r.hanzi}</div>
          </div>
          <div class="grid grid-cols-2 gap-2.5">
            ${r.options.map((opt, idx) => `
              <button onclick="answerReflexListen(${idx})" class="p-3 rounded-xl border-2 border-orange-300 bg-orange-50/40 hover:bg-orange-500 hover:text-white font-bold text-xs sm:text-sm transition">${opt}</button>
            `).join("")}
          </div>
        </div>
      `;
    }

    function startReflexRound() {
      stopReflexTimer();
      const pool = HSK_DATA.filter(l => l.level <= Math.max(2, state.activeLevel)).flatMap(l => l.vocab);
      const target = pool[Math.floor(Math.random() * pool.length)];
      const wrong = pool.filter(w => w.hanzi !== target.hanzi).sort(() => 0.5 - Math.random()).slice(0, 3).map(w => w.meaning);
      const pos = Math.floor(Math.random() * 4);
      const opts = [...wrong]; opts.splice(pos, 0, target.meaning);
      state.reflexCurrent = { hanzi: target.hanzi, emoji: target.emoji, options: opts, answer: pos };
      state.reflexTimer = 6.0;
      renderLessonContent();
      speakChinese(target.hanzi, 0.95);
      reflexInterval = setInterval(() => {
        state.reflexTimer = Math.max(0, state.reflexTimer - 0.1);
        const bar = document.getElementById("reflex-bar");
        const txt = document.getElementById("reflex-time-txt");
        if (bar) bar.style.width = `${(state.reflexTimer / 6.0) * 100}%`;
        if (txt) txt.textContent = `${state.reflexTimer.toFixed(1)}s`;
        if (state.reflexTimer <= 0) {
          stopReflexTimer();
          state.reflexCombo = 0;
          showToast(`⏰ Hết giờ! Đáp án đúng là: ${target.meaning}`, "warning");
          setTimeout(() => { if (state.activeTab === "reflex" && state.reflexMode === "listen") startReflexRound(); }, 900);
        }
      }, 100);
    }

    function stopReflexTimer() { if (reflexInterval) { clearInterval(reflexInterval); reflexInterval = null; } }

    function answerReflexListen(idx) {
      stopReflexTimer();
      const r = state.reflexCurrent;
      if (idx === r.answer) {
        state.reflexCombo++;
        state.reflexScore += 10 * state.reflexCombo;
        showToast(`⚡ Chính xác! +${10 * state.reflexCombo} điểm (Combo x${state.reflexCombo})`, "success");
      } else {
        state.reflexCombo = 0;
        showToast(`❌ Sai rồi! Đáp án là: ${r.options[r.answer]}`, "error");
      }
      setTimeout(() => { if (state.activeTab === "reflex" && state.reflexMode === "listen") startReflexRound(); }, 650);
    }

    const REFLEX_PROMPTS = [
      { q: "你好！请问你叫什么名字？", py: "Nǐ hǎo! Qǐngwèn nǐ jiào shénme míngzi?", vi: "Chào bạn! Xin hỏi bạn tên gì?", hint: "我叫 Minh Anh。(Wǒ jiào...)" },
      { q: "你今天高兴吗？为什么？", py: "Nǐ jīntiān gāoxìng ma? Wèishénme?", vi: "Hôm nay bạn vui không? Tại sao?", hint: "我今天很高兴，因为我在学汉语！" },
      { q: "周末你喜欢做什么运动？", py: "Zhōumò nǐ xǐhuan zuò shénme yùndòng?", vi: "Cuối tuần bạn thích vận động môn gì?", hint: "我喜欢跑步或者喝茶。" },
      { q: "你为什么想学习中文？", py: "Nǐ wèishénme xiǎng xuéxí Zhōngwén?", vi: "Vì sao bạn muốn học tiếng Trung?", hint: "因为我想去中国旅游和工作。" }
    ];

    function renderReflexSpeakUI() {
      const p = REFLEX_PROMPTS[state.reflexSpeakPromptIdx % REFLEX_PROMPTS.length];
      return `
        <div class="p-4 sm:p-5 rounded-2xl border-2 border-orange-400 bg-white space-y-4">
          <div class="flex justify-between items-center text-xs font-bold">
            <span class="text-orange-600">Câu hỏi phản xạ ${state.reflexSpeakPromptIdx + 1}/${REFLEX_PROMPTS.length}</span>
            <button onclick="state.reflexSpeakPromptIdx=(state.reflexSpeakPromptIdx+1)%${REFLEX_PROMPTS.length}; state.reflexSpeakResult=''; renderLessonContent();" class="px-3 py-1 rounded-lg bg-orange-50 border border-orange-300">Đổi câu khác ➡️</button>
          </div>
          <div class="p-4 rounded-xl bg-orange-50 border border-orange-300 space-y-1.5">
            <div class="flex justify-between items-start gap-2">
              <div class="hanzi text-xl font-extrabold text-slate-900">${p.q}</div>
              <button onclick="speakChinese('${p.q}')" class="px-3 py-1 rounded-lg bg-white border border-orange-300 text-xs font-bold shrink-0">🔊 Nghe</button>
            </div>
            <div class="text-xs text-rose-600 font-medium">${p.py}</div>
            <div class="text-xs text-slate-600">👉 ${p.vi}</div>
          </div>
          <div class="text-xs bg-teal-50 border border-orange-200 p-3 rounded-xl text-teal-800">
            💡 <strong>Gợi ý trả lời nhanh:</strong> <span class="hanzi font-bold">${p.hint}</span>
          </div>
          <div class="flex flex-wrap gap-2">
            <button onclick="startReflexMic()" class="flex-1 py-3 px-4 rounded-xl bg-orange-500 hover:bg-orange-600 text-white font-extrabold text-sm">🎙️ Bấm nói tiếng Trung trả lời</button>
            <button onclick="speakChinese('${p.hint}')" class="px-4 py-3 rounded-xl border-2 border-orange-300 bg-white text-xs font-bold">🔊 Nghe mẫu</button>
          </div>
          ${state.reflexSpeakResult ? `<div class="p-3 rounded-xl bg-emerald-50 border border-orange-300 text-xs sm:text-sm font-bold text-emerald-800">🎙️ Bạn vừa nói: "${state.reflexSpeakResult}" (+20 điểm phản xạ!)</div>` : ""}
        </div>
      `;
    }

    function startReflexMic() {
      const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
      if (!SR) return showToast("Trình duyệt chưa hỗ trợ Micro. Hãy dùng Chrome/Edge nhé!", "warning");
      const rec = new SR();
      rec.lang = "zh-CN";
      showToast("🎙️ Đang nghe bạn nói tiếng Trung...", "info");
      rec.onresult = ev => {
        state.reflexSpeakResult = ev.results[0][0].transcript;
        state.reflexScore += 20;
        renderLessonContent();
      };
      rec.onerror = () => showToast("Không nhận được giọng nói, hãy thử lại gần Mic hơn!", "warning");
      rec.start();
    }

    // ==================== 9. LOGIC XEM PHIM HOẠT HÌNH & NGÔN TÌNH ====================
    function selectMovie(id) { stopMoviePlayback(); state.activeMovieId = id; state.movieYtEmbedId = ""; renderLessonContent(); }
    function toggleMovieRate() { state.movieRate = state.movieRate === 0.9 ? 0.7 : state.movieRate === 0.7 ? 1.1 : 0.9; renderLessonContent(); }
    function speakMovieLine(mId, idx) {
      const l = MOVIES_DATA.find(m => m.id === mId)?.lines?.[idx];
      if (l) speakChinese(l.cn, state.movieRate);
    }
    function askAIMovieLine(mId, idx) {
      const m = MOVIES_DATA.find(x => x.id === mId);
      const l = m?.lines?.[idx];
      if (l) { sendQuickAI(`Giải thích câu thoại trong phim ${m.vietTitle}: ${l.cn}`); document.getElementById("ai-tutor-panel").scrollIntoView({ behavior: "smooth" }); }
    }
    function stopMoviePlayback() { state.moviePlaying = false; if ("speechSynthesis" in window) window.speechSynthesis.cancel(); }
    function playMovieScene() {
      if (state.moviePlaying) { stopMoviePlayback(); renderLessonContent(); return; }
      const m = MOVIES_DATA.find(x => x.id === state.activeMovieId);
      if (!m) return;
      state.moviePlaying = true;
      renderLessonContent();
      let i = 0;
      const next = () => {
        if (!state.moviePlaying || i >= m.lines.length) { state.moviePlaying = false; renderLessonContent(); return; }
        speakChinese(m.lines[i].cn, state.movieRate, () => { i++; next(); });
      };
      next();
    }
    function loadMovieYouTube() {
      const raw = document.getElementById("yt-paste-input").value.trim();
      const match = raw.match(/(?:v=|youtu\.be\/|embed\/)([A-Za-z0-9_-]{11})/);
      if (match) { state.movieYtEmbedId = match[1]; renderLessonContent(); showToast("Đã nhúng video phim!", "success"); }
      else showToast("Hãy dán đúng đường link YouTube (VD: https://www.youtube.com/watch?v=...)", "warning");
    }

    // ==================== 10. BÀI TẬP 10-60 CÂU & PHÒNG ÔN THI HSK ====================
    function selectQuizAnswer(lvl, qi, oi) { state.quizAnswers[`${lvl}-${qi}`] = oi; }
    function speakQuizAudio(lvl, qi) { const q = buildLevelQuiz(lvl)[qi]; if (q?.audio) speakChinese(q.audio); }
    function submitFullLevelQuiz(lvl, total) {
      state.quizSubmitted[lvl] = true;
      const qs = buildLevelQuiz(lvl);
      let ok = 0;
      qs.forEach((q, i) => { if (state.quizAnswers[`${lvl}-${i}`] === q.answer) ok++; });
      state.progress[lvl] = Math.max(state.progress[lvl] || 0, Math.round((ok / total) * 100));
      saveState(); renderHSKCards(); renderLessonContent();
      showToast(`Đã chấm xong đề HSK ${lvl} (${ok}/${total} câu đúng)!`, "success");
    }
    function resetLevelQuiz(lvl) {
      Object.keys(state.quizAnswers).forEach(k => { if (k.startsWith(`${lvl}-`)) delete state.quizAnswers[k]; });
      delete state.quizSubmitted[lvl];
      state.quizPage = 0;
      renderLessonContent();
    }

    function renderHSKExamUI() {
      const targetInfo = HSK_DATA.find(x => x.level === state.examLevel) || HSK_DATA[0];
      if (!state.examStarted) {
        return `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl border-2 border-orange-300 bg-orange-50/50 space-y-2">
              <h4 class="font-extrabold text-base text-orange-700">🎓 Trung tâm Ôn luyện Kỳ thi HSK Quốc tế</h4>
              <p class="text-xs text-slate-600">Chọn cấp độ kỳ thi HSK để luyện đề mô phỏng chuẩn gồm 3 phần: <strong>Nghe hiểu (🎧) + Đọc hiểu (📖) + Ngữ pháp/Điền từ (✍️)</strong> có đồng hồ tính giờ và quy đổi điểm chuẩn HSK (200 / 300 điểm).</p>
            </div>
            <!-- Bảng cấu trúc các cấp thi HSK -->
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-2.5">
              ${HSK_DATA.map(h => `
                <button onclick="state.examLevel=${h.level}; renderLessonContent();" class="text-left p-3 rounded-2xl border-2 ${state.examLevel===h.level?'border-orange-500 bg-orange-50':'border-orange-300 bg-white'}">
                  <div class="font-extrabold text-sm text-orange-600">${h.code}</div>
                  <div class="text-[11px] font-bold text-slate-800">Đậu: ${h.examInfo.passScore}/${h.examInfo.totalScore}đ</div>
                  <div class="text-[10px] text-slate-500 mt-0.5">${h.examInfo.parts}</div>
                </button>
              `).join("")}
            </div>
            <div class="p-4 rounded-2xl border-2 border-orange-400 bg-white space-y-3">
              <div class="font-extrabold text-sm">📌 Bí kíp ôn thi ${targetInfo.code}:</div>
              <ul class="text-xs text-slate-600 space-y-1 list-disc pl-4">
                <li><strong>Phần Nghe:</strong> Tập trung bắt từ khóa thời gian, địa điểm và câu phủ định (不 / 没).</li>
                <li><strong>Phần Đọc:</strong> Đọc câu hỏi trước rồi quét tìm chữ Hán tương ứng trong đoạn văn.</li>
                <li><strong>Thang điểm chuẩn ${targetInfo.code}:</strong> Đạt từ <strong>${targetInfo.examInfo.passScore}/${targetInfo.examInfo.totalScore} điểm</strong> là ĐẬU chứng chỉ!</li>
              </ul>
              <button onclick="startMockExam(${targetInfo.level})" class="w-full py-3 rounded-xl bg-orange-500 hover:bg-orange-600 text-white font-extrabold text-sm">⏱️ Bắt đầu Thi thử ${targetInfo.code} (12 câu mô phỏng - 10 phút)</button>
            </div>
          </div>
        `;
      }

      const mins = String(Math.floor(state.examTimeLeft / 60)).padStart(2, "0");
      const secs = String(state.examTimeLeft % 60).padStart(2, "0");
      let okCount = 0;
      if (state.examFinished) state.examQuestions.forEach((q, i) => { if (state.examAnswers[i] === q.answer) okCount++; });
      const scaledScore = Math.round((okCount / state.examQuestions.length) * targetInfo.examInfo.totalScore);
      const passed = scaledScore >= targetInfo.examInfo.passScore;

      return `
        <div class="space-y-4">
          <div class="p-3.5 rounded-2xl border-2 border-orange-400 bg-orange-50 flex flex-wrap justify-between items-center gap-2">
            <div class="font-extrabold text-sm text-orange-700">🎓 Phòng thi thử ${targetInfo.code}</div>
            <div class="flex items-center gap-2">
              <span id="exam-clock" class="px-3 py-1 rounded-xl bg-white border border-orange-300 font-extrabold text-xs text-rose-600">⏱️ ${mins}:${secs}</span>
              ${!state.examFinished ? `<button onclick="finishMockExam()" class="px-3.5 py-1.5 rounded-xl bg-orange-500 text-white text-xs font-bold">Nộp bài thi</button>` : `<button onclick="exitMockExam()" class="px-3.5 py-1.5 rounded-xl bg-slate-800 text-white text-xs font-bold">Thoát phòng thi</button>`}
            </div>
          </div>

          ${state.examFinished ? `
            <div class="p-4 rounded-2xl border-2 border-orange-400 ${passed?'bg-emerald-50 text-emerald-800':'bg-rose-50 text-rose-800'} space-y-1">
              <div class="text-lg font-extrabold">${passed ? '🎉 CHÚC MỪNG BẠN ĐẬU KỲ THI THỬ!' : '📚 CẦN ÔN THÊM ĐỂ ĐẠT CHUẨN!'}</div>
              <div class="text-sm font-bold">Điểm quy đổi ${targetInfo.code}: ${scaledScore} / ${targetInfo.examInfo.totalScore} điểm (Chuẩn đậu: ${targetInfo.examInfo.passScore}) · Đúng ${okCount}/${state.examQuestions.length} câu.</div>
            </div>
          ` : ""}

          <div class="space-y-3">
            ${state.examQuestions.map((q, i) => `
              <div class="p-3.5 rounded-2xl border-2 border-orange-300 bg-white space-y-2">
                <div class="flex justify-between items-center gap-2">
                  <span class="text-[11px] font-extrabold px-2 py-0.5 rounded bg-orange-100 text-orange-700">${q.section}</span>
                  ${q.audio ? `<button type="button" onclick="speakChinese('${q.audio}')" class="px-3 py-1 rounded-lg bg-orange-500 text-white text-xs font-bold">🎧 Phát âm thanh đề</button>` : ""}
                </div>
                <div class="font-bold text-xs sm:text-sm text-slate-900">Câu ${i + 1}: ${q.q}</div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                  ${q.options.map((o, oi) => {
                    let cls = state.examAnswers[i]===oi ? "border-orange-500 bg-orange-50" : "border-orange-200";
                    if (state.examFinished) {
                      if (oi === q.answer) cls = "border-emerald-500 bg-emerald-50 font-bold";
                      else if (state.examAnswers[i]===oi) cls = "border-rose-500 bg-rose-50";
                    }
                    return `<label class="flex items-center gap-2 p-2.5 rounded-xl border-2 cursor-pointer text-xs sm:text-sm ${cls}"><input type="radio" name="exam-${i}" ${state.examAnswers[i]===oi?'checked':''} onchange="state.examAnswers[${i}]=${oi}" class="accent-orange-600"/><span>${o}</span></label>`;
                  }).join("")}
                </div>
              </div>
            `).join("")}
          </div>
        </div>
      `;
    }

    function startMockExam(level) {
      if (examInterval) clearInterval(examInterval);
      const lesson = HSK_DATA.find(x => x.level === level) || HSK_DATA[0];
      const baseQs = buildLevelQuiz(level).slice(0, 12);
      state.examQuestions = baseQs.map((q, idx) => ({
        ...q,
        section: idx < 4 ? "Phần 1: Nghe hiểu 🎧" : idx < 8 ? "Phần 2: Đọc hiểu 📖" : "Phần 3: Ngữ pháp & Điền từ ✍️",
        q: idx < 4 ? "Nghe audio tiếng Trung và chọn đáp án đúng:" : q.q
      }));
      state.examAnswers = {};
      state.examStarted = true;
      state.examFinished = false;
      state.examTimeLeft = 600;
      renderLessonContent();
      examInterval = setInterval(() => {
        state.examTimeLeft--;
        const clk = document.getElementById("exam-clock");
        if (clk) clk.textContent = `⏱️ ${String(Math.floor(state.examTimeLeft/60)).padStart(2,"0")}:${String(state.examTimeLeft%60).padStart(2,"0")}`;
        if (state.examTimeLeft <= 0) finishMockExam();
      }, 1000);
    }
    function finishMockExam() { if (examInterval) clearInterval(examInterval); state.examFinished = true; renderLessonContent(); }
    function exitMockExam() { if (examInterval) clearInterval(examInterval); state.examStarted = false; state.examFinished = false; renderLessonContent(); }

    // ==================== 11. ĐỌC DỊCH, TẬP VIẾT, ĐỀ HÔM NAY ====================
    function toggleReadingViet(k) { state.showAllReadingViet[k] = !state.showAllReadingViet[k]; renderLessonContent(); }
    function toggleSentenceViet(k) { state.shownSentences[k] = !state.shownSentences[k]; renderLessonContent(); }
    function speakReadingFull(l, p) { const x = HSK_DATA.find(d=>d.level===l)?.reading?.[p]; if(x) speakChinese(x.sentences.map(s=>s.cn).join(" ")); }
    function speakReadingSentence(l, p, s) { const x = HSK_DATA.find(d=>d.level===l)?.reading?.[p]?.sentences?.[s]; if(x) speakChinese(x.cn); }
    function speakVocab(l, i) { const v = HSK_DATA.find(d=>d.level===l)?.vocab[i]; if(v) speakChinese(v.hanzi); }
    function speakVocabExample(l, i) { const v = HSK_DATA.find(d=>d.level===l)?.vocab[i]; if(v) speakChinese(v.example); }
    function speakWriteChar(l, i) { const w = HSK_DATA.find(d=>d.level===l)?.writing[i]; if(w) speakChinese(w.char); }
    function askAIVocab(l, i) { const v = HSK_DATA.find(d=>d.level===l)?.vocab[i]; if(v) { sendQuickAI(`Giải thích từ ${v.hanzi}`); document.getElementById("ai-tutor-panel").scrollIntoView({behavior:"smooth"}); } }

    function initWritingCanvas() {
      const canvas = document.getElementById("writing-canvas"); if (!canvas) return;
      const ctx = canvas.getContext("2d"); ctx.lineWidth = 7; ctx.lineCap = "round"; ctx.lineJoin = "round";
      ctx.strokeStyle = state.theme === "dark" ? "#F8FAFC" : "#1E293B";
      let draw = false;
      const pos = e => { const r = canvas.getBoundingClientRect(); return { x:(e.clientX-r.left)*(canvas.width/r.width), y:(e.clientY-r.top)*(canvas.height/r.height) }; };
      canvas.onpointerdown = e => { draw = true; canvas.setPointerCapture(e.pointerId); const p = pos(e); ctx.beginPath(); ctx.moveTo(p.x, p.y); };
      canvas.onpointermove = e => { if(!draw) return; const p = pos(e); ctx.lineTo(p.x, p.y); ctx.stroke(); };
      canvas.onpointerup = () => { draw = false; }; canvas.onpointercancel = () => { draw = false; };
    }
    function clearWritingCanvas() { const c = document.getElementById("writing-canvas"); if(c) c.getContext("2d").clearRect(0,0,c.width,c.height); }

    function getDailyQuestions() {
      let seed = 0; for (let i=0; i<todayKey.length; i++) seed += todayKey.charCodeAt(i)*(i+1);
      const allV = HSK_DATA.flatMap(x => x.vocab), pool = [];
      HSK_DATA.forEach(l => l.vocab.forEach(v => {
        const w = allV.filter(x=>x.hanzi!==v.hanzi).map(x=>x.meaning);
        const pos = (seed + v.hanzi.charCodeAt(0)) % 4;
        const opts = [w[(seed+l.level)%w.length], w[(seed+l.level*3+5)%w.length], w[(seed+l.level*7+11)%w.length]];
        opts.splice(pos, 0, v.meaning);
        pool.push({ hsk: l.code, q: `Từ "${v.hanzi}" (${v.pinyin}) nghĩa là gì?`, options: opts, answer: pos, hanzi: v.hanzi });
      }));
      return [0,1,2,3,4].map(i => pool[(seed*(i+2)+i*7)%pool.length]);
    }
    function speakDailyItem(qi) { const q = getDailyQuestions()[qi]; if(q) speakChinese(q.hanzi); }
    function submitDailyQuiz(e) {
      e.preventDefault();
      const qs = getDailyQuestions(); let ok = 0;
      qs.forEach((q,i) => { const c = document.querySelector(`input[name="daily-${i}"]:checked`); if(c && Number(c.value)===q.answer) ok++; });
      const box = document.getElementById("daily-result-box"); box.classList.remove("hidden");
      if (ok >= 4) {
        if (state.lastDailyDate !== todayKey) { state.streak++; state.lastDailyDate = todayKey; saveState(); updateStatsUI(); }
        box.className = "p-3.5 rounded-xl text-xs sm:text-sm font-bold bg-emerald-50 text-emerald-700 border border-orange-300";
        box.textContent = `🔥 Xuất sắc! Đúng ${ok}/${qs.length} câu ngày ${todayKey}. Chuỗi: ${state.streak} ngày!`;
      } else {
        box.className = "p-3.5 rounded-xl text-xs sm:text-sm font-bold bg-amber-50 text-amber-800 border border-orange-300";
        box.textContent = `Đạt ${ok}/${qs.length} câu. Đạt từ 4/5 câu để cộng chuỗi ngày học!`;
      }
    }
    function updateStatsUI() {
      document.getElementById("stat-streak").textContent = `🔥 ${state.streak} ngày`;
      document.getElementById("stat-today-date").textContent = `Đề mới: ${todayKey}`;
    }

    // ==================== 12. VOICE CHAT + GIA SƯ AI PRO ====================
    function toggleAIAutoVoice() {
      state.aiAutoVoice = !state.aiAutoVoice;
      document.getElementById("ai-auto-voice-btn").textContent = state.aiAutoVoice ? "🔊 Bật" : "🔇 Tắt";
      showToast(state.aiAutoVoice ? "Đã bật tự động đọc giọng AI" : "Đã tắt tự động đọc", "info");
    }

    function startAIVoiceInput() {
      const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
      if (!SR) return showToast("Trình duyệt chưa hỗ trợ Voice Chat. Dùng Chrome/Edge để nói nhé!", "warning");
      const lang = document.getElementById("voice-lang-select").value;
      const micBtn = document.getElementById("ai-mic-btn");
      const rec = new SR();
      rec.lang = lang;
      micBtn.classList.add("animate-pulse", "bg-rose-500", "text-white");
      showToast(lang === "zh-CN" ? "🎙️ Hãy nói tiếng Trung..." : "🎙️ Hãy nói câu hỏi tiếng Việt...", "info");
      rec.onresult = ev => {
        const transcript = ev.results[0][0].transcript;
        document.getElementById("ai-chat-input").value = transcript;
        micBtn.classList.remove("animate-pulse", "bg-rose-500", "text-white");
        handleSendAI(new Event("submit"));
      };
      rec.onerror = () => { micBtn.classList.remove("animate-pulse", "bg-rose-500", "text-white"); showToast("Chưa nghe rõ, hãy thử nói lại!", "warning"); };
      rec.onend = () => micBtn.classList.remove("animate-pulse", "bg-rose-500", "text-white");
      rec.start();
    }

    function renderChatMessages() {
      const box = document.getElementById("ai-chat-messages");
      document.getElementById("ai-mode-status").textContent = state.geminiKey
        ? `AI Pro: ${state.geminiModel}`
        : "AI Pro Nội bộ + Voice Chat 2 chiều";
      box.innerHTML = state.chatHistory.map((m, idx) => {
        const formatted = m.text.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>').replace(/\n/g, '<br/>');
        if (m.role === "user") return `<div class="flex justify-end"><div class="max-w-[85%] px-3.5 py-2 rounded-2xl rounded-tr-xs bg-orange-500 text-white text-xs sm:text-sm">${formatted}</div></div>`;
        return `
          <div class="flex justify-start gap-2">
            <div class="w-7 h-7 rounded-full bg-orange-500 text-white flex items-center justify-center text-xs font-bold shrink-0 mt-1">AI</div>
            <div class="max-w-[88%] px-3.5 py-2.5 rounded-2xl rounded-tl-xs bg-white border border-orange-300 text-slate-800 text-xs sm:text-sm space-y-1.5">
              <div>${formatted}</div>
              <button onclick="speakAIMessage(${idx})" class="text-[11px] font-bold text-orange-600 hover:underline">🔊 Nghe tiếng Trung</button>
            </div>
          </div>`;
      }).join("");
      box.scrollTop = box.scrollHeight;
    }

    function speakAIMessage(idx) {
      const txt = state.chatHistory[idx]?.text || "";
      const chineseOnly = (txt.match(/[\u4e00-\u9fff，。！？、]+/g) || []).join(" ");
      if (chineseOnly) speakChinese(chineseOnly, 0.9);
      else showToast("Tin nhắn này không có đoạn tiếng Trung để đọc.", "info");
    }

    function sendQuickAI(text) { document.getElementById("ai-chat-input").value = text; handleSendAI(new Event("submit")); }

    async function handleSendAI(e) {
      e.preventDefault();
      const inp = document.getElementById("ai-chat-input"), text = inp.value.trim();
      if (!text) return;
      inp.value = ""; state.chatHistory.push({ role: "user", text }); renderChatMessages();
      const btn = document.getElementById("ai-send-btn"); btn.disabled = true; btn.textContent = "...";
      try {
        const reply = state.geminiKey ? await callRealGeminiAPI(text) : (await new Promise(r => setTimeout(r, 250)), generateSmartLocalReply(text));
        state.chatHistory.push({ role: "ai", text: reply });
        if (state.aiAutoVoice) {
          const zh = (reply.match(/[\u4e00-\u9fff，。！？、]+/g) || []).join(" ");
          if (zh) speakChinese(zh, 0.92);
        }
      } catch (err) {
        state.chatHistory.push({ role: "ai", text: `⚠️ *(Chuyển sang AI nội bộ do: ${err.message})*\n\n${generateSmartLocalReply(text)}` });
      } finally { btn.disabled = false; btn.textContent = "Gửi"; renderChatMessages(); }
    }

    async function callRealGeminiAPI(userPrompt) {
      const lesson = HSK_DATA.find(x => x.level === state.activeLevel);
      const sys = `Bạn là Cô Tiểu Hoa AI Pro — chuyên gia ngôn ngữ Trung Quốc hạng nhất tại Tiếng Trung Quang Phú (học viên đang học ${lesson.code}). Luôn trả lời chuyên sâu, dễ hiểu, hài hước nhẹ nhàng bằng tiếng Việt; mọi câu tiếng Trung đều kèm (Pinyin chuẩn dấu thanh) + Nghĩa tiếng Việt + Mẹo ghi nhớ.`;
      const models = [...new Set([state.geminiModel, "gemini-3.8-flash", "gemini-pro-latest", "gemini-flash-latest"])];
      let lastErr = null;
      for (const model of models) {
        const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent?key=${encodeURIComponent(state.geminiKey)}`, {
          method: "POST", headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ systemInstruction: { parts: [{ text: sys }] }, contents: [{ role: "user", parts: [{ text: userPrompt }] }] })
        });
        const data = await res.json();
        if (res.ok) return data.candidates?.[0]?.content?.parts?.[0]?.text || "Xin lỗi, chưa có phản hồi.";
        lastErr = new Error(data.error?.message || `HTTP ${res.status}`);
        if (res.status === 400 || res.status === 403) throw lastErr;
      }
      throw lastErr || new Error("Lỗi kết nối.");
    }

    function generateSmartLocalReply(q) {
      const nq = normalizeText(q);
      const allV = HSK_DATA.flatMap(l => l.vocab.map(v => ({ ...v, hsk: l.code })));
      const found = allV.filter(v => q.includes(v.hanzi) || nq.includes(normalizeText(v.meaning)) || nq.includes(normalizeText(v.pinyin)));
      if (found.length > 0 && !nq.includes("hoi thoai") && !nq.includes("meo thi")) {
        return found.slice(0, 2).map(v =>
          `${v.emoji} **${v.hanzi} (${v.pinyin}) — [${v.hsk}]:**\n• **Nghĩa:** ${v.meaning} | **Bộ thủ:** ${v.radical}\n• **Mẹo nhớ vui:** ${v.funTip}\n• **Ví dụ:** ${v.example} *(${v.exPinyin})*\n  👉 ${v.exViet}`
        ).join("\n\n");
      }
      if (/[\u4e00-\u9fff]/.test(q)) {
        const notes = [];
        if (q.includes("把")) notes.push("• **Câu chữ 把**: Đưa đối tượng chịu tác động lên trước động từ.");
        if (q.includes("只要") || q.includes("只有")) notes.push("• **Điều kiện**: Phân biệt `只要...就...` (chỉ cần) & `只有...才...` (chỉ có... mới...).");
        if (q.includes("虽然") || q.includes("但是")) notes.push("• **Tương phản 虽然...但是...**: Tuy... nhưng...");
        if (!notes.length) notes.push("• Câu tự nhiên theo cấu trúc **Chủ ngữ + Động từ + Tân ngữ**.");
        return `✏️ **Phân tích câu chuyên sâu:**\n${notes.join("\n")}\n\n💬 Thử bấm 🎙️ đọc lại câu này để luyện phản xạ phát âm nhé!`;
      }
      if (nq.includes("meo thi")) {
        return `🎓 **3 Bí kíp ăn điểm HSK:**\n1. **Nghe:** Nghe từ phủ định \`不 / 没\` và từ chuyển ý \`但是 / 可是\` (đáp án hay nằm sau \`但是\`).\n2. **Đọc:** Nhìn đáp án tìm từ khóa Hán tự giống trong bài.\n3. **Thi thử:** Vào ngay tab **🎓 Ôn thi HSK** bên trái để bấm giờ thi thật!`;
      }
      if (nq.includes("hoi thoai") || nq.includes("phan xa")) {
        return `💬 **Luyện phản xạ ngay nào!**\n👩 Cô AI: **你好！今天你想练习哪一课？**\n*(Nǐ hǎo! Jīntiān nǐ xiǎng liànxí nǎ yí kè?)* — Chào bạn! Hôm nay bạn muốn luyện bài nào?\n\n👉 Bấm **🎙️** và trả lời: **我想练习口语！** *(Tôi muốn luyện khẩu ngữ!)*`;
      }
      const cur = HSK_DATA.find(x => x.level === state.activeLevel) || HSK_DATA[0];
      return `🎨 **Mẹo nhớ vui cho ${cur.code}:**\n${cur.vocab.slice(0,3).map(v => `${v.emoji} **${v.hanzi}** (${v.pinyin}) — ${v.meaning}: *${v.funTip}*`).join("\n")}`;
    }

    function openGeminiKeyModal() {
      document.getElementById("gemini-key-input").value = state.geminiKey;
      document.getElementById("gemini-model-select").value = state.geminiModel;
      document.getElementById("gemini-modal").classList.remove("hidden");
    }
    function saveGeminiKey() {
      state.geminiKey = document.getElementById("gemini-key-input").value.trim();
      state.geminiModel = document.getElementById("gemini-model-select").value;
      localStorage.setItem("quangphu_gemini_key", state.geminiKey);
      localStorage.setItem("quangphu_gemini_model", state.geminiModel);
      closeModal("gemini-modal"); renderChatMessages(); showToast("Đã kích hoạt AI Pro!", "success");
    }
    function clearGeminiKey() { state.geminiKey = ""; localStorage.removeItem("quangphu_gemini_key"); closeModal("gemini-modal"); renderChatMessages(); }

    // ==================== 13. BÁO CÁO, ĐÁNH GIÁ, TÀI KHOẢN & 2FA ====================
    function prefillReportForm() { if (state.user.isLoggedIn) { document.getElementById("rep-name").value = state.user.name; document.getElementById("rep-phone").value = state.user.phone; document.getElementById("rep-email").value = state.user.email; document.getElementById("rev-name").value = state.user.name; } }
    function buildProgressSummary() { return HSK_DATA.map(l => `${l.code}:${state.progress[l.level]||0}%`).join(", "); }
    async function submitStudentReport(e) {
      e.preventDefault();
      const report = { id: Date.now(), time: new Date().toLocaleString("vi-VN"), name: document.getElementById("rep-name").value.trim(), phone: document.getElementById("rep-phone").value.trim(), email: document.getElementById("rep-email").value.trim(), target: document.getElementById("rep-target").value, note: document.getElementById("rep-note").value.trim(), streak: state.streak, reflexScore: state.reflexScore, progressSummary: buildProgressSummary() };
      state.reports.unshift(report); saveState(); renderSubmittedReports();
      const wh = document.getElementById("admin-webhook-url").value.trim();
      if (wh) { try { const r = await fetch(wh, { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify(report) }); if (r.ok) return showToast("✅ Đã gửi lên Webhook!", "success"); } catch {} }
      showToast("✅ Đã ghi nhận thông tin & điểm học viên!", "success");
    }
    function sendViaEmailApp() {
      const to = document.getElementById("admin-email-target").value.trim() || "quangphu.center@gmail.com";
      const name = document.getElementById("rep-name").value.trim() || state.user.name;
      window.location.href = `mailto:${to}?subject=${encodeURIComponent(`[Quang Phú] Học viên: ${name}`)}&body=${encodeURIComponent(`Họ tên: ${name}\nSĐT: ${document.getElementById("rep-phone").value}\nTiến độ: ${buildProgressSummary()}\nĐiểm phản xạ: ${state.reflexScore}\nGhi chú: ${document.getElementById("rep-note").value}`)}`;
    }
    function exportReportsCSV() {
      if (!state.reports.length) return showToast("Chưa có báo cáo!", "warning");
      const rows = state.reports.map(r => [r.time, r.name, r.phone, r.email, r.target, r.reflexScore, r.progressSummary, r.note].map(v => `"${String(v||"").replace(/"/g,'""')}"`).join(","));
      const a = document.createElement("a"); a.href = URL.createObjectURL(new Blob(["\uFEFFThoi gian,Ho ten,SDT,Email,Muc tieu,Diem phan xa,Tien do,Ghi chu\n" + rows.join("\n")], { type: "text/csv;charset=utf-8;" })); a.download = `bao-cao-quang-phu-${todayKey}.csv`; a.click();
    }
    function renderSubmittedReports() {
      document.getElementById("reports-count").textContent = state.reports.length;
      document.getElementById("submitted-reports-list").innerHTML = state.reports.length ? state.reports.map(r => `<div class="p-2.5 rounded-xl border border-orange-300 bg-orange-50/40 text-xs"><div class="flex justify-between font-bold"><span>👤 ${r.name} (${r.phone})</span><span class="text-slate-400 font-normal">${r.time}</span></div><div class="text-slate-600">📊 ${r.progressSummary} · ⚡ ${r.reflexScore||0}đ</div></div>`).join("") : `<div class="text-xs text-slate-400 italic">Chưa có báo cáo nào.</div>`;
    }
    function setRating(n) { state.selectedRating = n; const b = document.getElementById("star-rating-picker").children; for (let i=0; i<b.length; i++) b[i].className = i < n ? "text-amber-400" : "text-slate-300"; }
    function submitReview(e) { e.preventDefault(); state.reviews.unshift({ id: Date.now(), name: document.getElementById("rev-name").value.trim(), category: document.getElementById("rev-category").value, rating: state.selectedRating, comment: document.getElementById("rev-comment").value.trim(), date: "Vừa xong" }); saveState(); document.getElementById("rev-comment").value = ""; renderReviews(); showToast("Cảm ơn đánh giá của bạn!", "success"); }
    function renderReviews() {
      const avg = (state.reviews.reduce((s, r) => s + r.rating, 0) / state.reviews.length).toFixed(1);
      document.getElementById("avg-rating-score").textContent = `${avg} ★`;
      document.getElementById("total-reviews-count").textContent = `${state.reviews.length} đánh giá`;
      document.getElementById("reviews-list").innerHTML = state.reviews.map(r => `<div class="p-3 rounded-2xl border border-orange-300 bg-orange-50/30 space-y-1"><div class="flex justify-between text-xs"><span class="font-extrabold">${r.name} · <span class="font-normal text-slate-500">${r.category}</span></span><span class="text-amber-500 font-bold">${"★".repeat(r.rating)}${"☆".repeat(5-r.rating)}</span></div><p class="text-xs text-slate-700">${r.comment}</p></div>`).join("");
    }

    function openAuthModal(m="login") { switchAuthMode(m); document.getElementById("auth-modal").classList.remove("hidden"); }
    function closeModal(id) { document.getElementById(id).classList.add("hidden"); }
    function switchAuthMode(m) {
      state.authMode = m; const r = m === "register";
      document.getElementById("auth-modal-title").textContent = r ? "Tạo tài khoản mới" : "Đăng nhập Tiếng Trung Quang Phú";
      document.getElementById("auth-submit-btn").textContent = r ? "Đăng ký & Xác thực" : "Đăng nhập an toàn";
      document.getElementById("auth-tab-login").className = !r ? "py-2 rounded-lg bg-white text-slate-900 shadow-xs" : "py-2 rounded-lg text-slate-600";
      document.getElementById("auth-tab-register").className = r ? "py-2 rounded-lg bg-white text-slate-900 shadow-xs" : "py-2 rounded-lg text-slate-600";
      document.getElementById("register-name-group").classList.toggle("hidden", !r);
      document.getElementById("register-phone-group").classList.toggle("hidden", !r);
      document.getElementById("password-strength-box").classList.toggle("hidden", !r);
      const t = document.getElementById("register-terms-group"); t.classList.toggle("hidden", !r); t.classList.toggle("flex", r);
    }
    function togglePasswordVisibility(id, btn) { const i = document.getElementById(id); i.type = i.type === "password" ? "text" : "password"; btn.textContent = i.type === "password" ? "Hiện" : "Ẩn"; }
    function evaluatePasswordStrength(pw) {
      const b = document.getElementById("password-strength-bar"), t = document.getElementById("password-strength-text");
      let s = 0; if (pw.length>=8) s++; if (/[A-Z]/.test(pw)) s++; if (/[0-9]/.test(pw)) s++; if (/[^A-Za-z0-9]/.test(pw)) s++;
      const st = [{w:"25%",c:"bg-rose-500",l:"Yếu"},{w:"50%",c:"bg-amber-500",l:"Trung bình"},{w:"75%",c:"bg-blue-500",l:"Khá mạnh"},{w:"100%",c:"bg-emerald-500",l:"Rất mạnh"}][Math.max(0,s-1)];
      b.style.width = pw?st.w:"0%"; b.className = `h-full ${st.c}`; t.textContent = pw?st.l:"Gồm chữ hoa, thường, số & ký tự đặc biệt";
    }
    function handleAuthSubmit(e) {
      e.preventDefault();
      if (state.authMode === "register") {
        if (!document.getElementById("auth-terms").checked) return showToast("Hãy đồng ý Điều khoản & Chính sách bảo mật!", "error");
        state.user.name = document.getElementById("auth-name").value.trim() || "Học viên mới";
        state.user.phone = document.getElementById("auth-phone").value.trim() || "0987654321";
      }
      state.user.email = document.getElementById("auth-email").value.trim();
      if (state.authMode === "login" && state.user.mfaEnabled) { closeModal("auth-modal"); document.getElementById("mfa-challenge-modal").classList.remove("hidden"); }
      else { state.user.isLoggedIn = true; saveState(); closeModal("auth-modal"); renderHeaderAuth(); prefillReportForm(); showToast("Đăng nhập thành công!", "success"); }
    }
    function verifyLogin2FA(e) {
      e.preventDefault(); const c = document.getElementById("mfa-login-code").value.trim();
      if (c === "123456" || state.user.backupCodes.includes(c)) { state.user.isLoggedIn = true; saveState(); closeModal("mfa-challenge-modal"); renderHeaderAuth(); prefillReportForm(); showToast("2FA OK!", "success"); }
      else showToast("Sai mã (thử 123456)!", "error");
    }
    function handleSocialLogin(p) { state.user.linkedSocials[p] = true; state.user.isLoggedIn = true; saveState(); closeModal("auth-modal"); renderHeaderAuth(); prefillReportForm(); showToast(`Đã vào bằng ${p}!`, "success"); }
    function logoutUser() { state.user.isLoggedIn = false; saveState(); renderHeaderAuth(); showToast("Đã đăng xuất.", "info"); }
    function openSecurityModal(t="profile") { if(!state.user.isLoggedIn) return openAuthModal("login"); switchSecurityTab(t); document.getElementById("security-modal").classList.remove("hidden"); }
    function switchSecurityTab(tab) {
      state.securityTab = tab;
      ["profile","security","sessions"].forEach(t => document.getElementById(`sec-tab-${t}`).className = t===tab ? "shrink-0 px-3.5 py-2 rounded-t-xl bg-white border border-b-0 border-orange-300 text-orange-600" : "shrink-0 px-3.5 py-2 rounded-t-xl text-slate-600");
      renderSecurityModalBody();
    }
    function renderSecurityModalBody() {
      const b = document.getElementById("security-modal-body"), u = state.user;
      if (state.securityTab === "profile") {
        b.innerHTML = `<div class="grid sm:grid-cols-2 gap-4"><div class="p-4 rounded-2xl border-2 border-orange-300 space-y-2.5"><div class="font-bold text-sm">Hồ sơ</div><input id="prof-name" value="${u.name}" class="w-full px-3 py-2 rounded-xl border border-orange-300 text-sm"/><input id="prof-email" value="${u.email}" class="w-full px-3 py-2 rounded-xl border border-orange-300 text-sm"/><input id="prof-phone" value="${u.phone}" class="w-full px-3 py-2 rounded-xl border border-orange-300 text-sm"/><button onclick="saveProfileChanges()" class="w-full py-2 rounded-xl bg-orange-500 text-white font-bold text-xs">Lưu</button></div><div class="p-4 rounded-2xl border-2 border-orange-300 space-y-2"><div class="font-bold text-sm">Liên kết MXH</div>${["Google","Facebook","Zalo","Apple"].map(s=>`<div class="flex justify-between items-center p-2 rounded-xl border border-orange-200 text-xs font-bold"><span>${s}</span><button onclick="toggleSocialLink('${s}')" class="px-2.5 py-1 rounded-lg ${u.linkedSocials[s]?'bg-rose-50 text-rose-600':'bg-orange-500 text-white'}">${u.linkedSocials[s]?'Hủy':'Liên kết'}</button></div>`).join("")}</div></div>`;
      } else if (state.securityTab === "security") {
        b.innerHTML = `<div class="p-4 rounded-2xl border-2 border-orange-300 space-y-3"><div class="flex justify-between items-center"><h4 class="font-bold text-sm">Bảo mật 2 lớp (2FA)</h4><button onclick="toggle2FAStatus()" class="px-3 py-1.5 rounded-xl text-xs font-bold ${u.mfaEnabled?'bg-rose-50 text-rose-600':'bg-orange-500 text-white'}">${u.mfaEnabled?'Tắt 2FA':'Bật 2FA'}</button></div><div class="flex flex-wrap gap-2"><input id="setup-2fa-otp" maxlength="6" placeholder="Nhập 123456" class="px-3 py-2 rounded-xl border border-orange-300 text-sm font-bold w-36"/><button onclick="confirmEnable2FA()" class="px-4 py-2 rounded-xl bg-orange-500 text-white text-xs font-bold">Kích hoạt</button><button onclick="downloadBackupCodes()" class="px-3 py-2 rounded-xl border border-orange-300 text-xs font-bold">⬇️ Mã dự phòng</button></div></div>`;
      } else {
        b.innerHTML = `<div class="space-y-2">${u.sessions.map(s=>`<div class="p-3 rounded-xl border border-orange-300 text-xs font-bold">${s.device} · ${s.location} · ${s.time}</div>`).join("")}</div>`;
      }
    }
    function saveProfileChanges() { state.user.name = document.getElementById("prof-name").value; state.user.email = document.getElementById("prof-email").value; state.user.phone = document.getElementById("prof-phone").value; saveState(); renderHeaderAuth(); prefillReportForm(); showToast("Đã lưu!", "success"); }
    function toggleSocialLink(p) { state.user.linkedSocials[p] = !state.user.linkedSocials[p]; saveState(); renderSecurityModalBody(); }
    function toggle2FAStatus() { if (state.user.mfaEnabled) { state.user.mfaEnabled = false; saveState(); renderSecurityModalBody(); } else showToast("Nhập 123456 rồi bấm Kích hoạt!", "info"); }
    function confirmEnable2FA() { if (document.getElementById("setup-2fa-otp").value.trim()==="123456") { state.user.mfaEnabled = true; saveState(); renderSecurityModalBody(); showToast("🛡️ Đã bật 2FA!", "success"); } else showToast("Nhập 123456!", "error"); }
    function downloadBackupCodes() { const a=document.createElement("a"); a.href=URL.createObjectURL(new Blob([state.user.backupCodes.join("\n")],{type:"text/plain"})); a.download="quang-phu-2fa-codes.txt"; a.click(); }

    // KHỞI CHẠY
    applyTheme(); renderHeaderAuth(); renderHSKCards(); renderLessonContent(); renderChatMessages(); updateStatsUI(); prefillReportForm(); renderSubmittedReports(); renderReviews(); setRating(5);
  </script>
</body>
</html>
