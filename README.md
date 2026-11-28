<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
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
      --bg-page: #F8FAFC;
      --bg-card: #FFFFFF;
      --bg-soft: #F1F5F9;
      --text-main: #1E293B;
      --text-sub: #475569;
      --border-col: #E2E8F0;
    }
    html.dark {
      --bg-page: #0F172A;
      --bg-card: #1E293B;
      --bg-soft: #283548;
      --text-main: #F8FAFC;
      --text-sub: #CBD5E1;
      --border-col: #334155;
    }
    html, body {
      background-color: var(--bg-page) !important;
      color: var(--text-main) !important;
      scroll-behavior: smooth;
      transition: background-color 0.25s ease, color 0.25s ease;
    }
    /* Tự động chuyển màu cho các thẻ khi bật Dark Mode */
    html.dark .bg-white, html.dark .bg-white\/95 { background-color: var(--bg-card) !important; }
    html.dark .bg-slate-50, html.dark .bg-slate-50\/60, html.dark .bg-slate-50\/50, html.dark .bg-slate-100 { background-color: var(--bg-soft) !important; }
    html.dark .text-slate-900, html.dark .text-slate-800 { color: var(--text-main) !important; }
    html.dark .text-slate-700, html.dark .text-slate-600, html.dark .text-slate-500 { color: var(--text-sub) !important; }
    html.dark .border-slate-200, html.dark .border-slate-100, html.dark .border-slate-200\/80 { border-color: var(--border-col) !important; }
    html.dark input, html.dark select, html.dark textarea {
      background-color: #0F172A !important;
      color: #F8FAFC !important;
      border-color: #475569 !important;
    }
    html.dark .from-white { --tw-gradient-from: #1E293B !important; }
    html.dark .via-rose-50\/40 { --tw-gradient-via: #1E293B !important; }
    html.dark .to-slate-50 { --tw-gradient-to: #0F172A !important; }
    html.dark .from-slate-50 { --tw-gradient-from: #283548 !important; }
    html.dark .to-white { --tw-gradient-to: #1E293B !important; }

    .hanzi { font-family: "Noto Sans SC", "PingFang SC", "Microsoft YaHei", sans-serif; }
    /* Màu phân biệt 4 thanh điệu */
    .tone-1 { color: #E11D48; }
    .tone-2 { color: #D97706; }
    .tone-3 { color: #059669; }
    .tone-4 { color: #2563EB; }
    .tone-0 { color: #64748B; }
    html.dark .tone-1 { color: #FB7185; }
    html.dark .tone-2 { color: #FBBF24; }
    html.dark .tone-3 { color: #34D399; }
    html.dark .tone-4 { color: #60A5FA; }

    /* Bảng tập viết Điền Tự Cách */
    .tianzige {
      background-image:
        linear-gradient(to right, transparent 49.5%, rgba(225, 29, 72, 0.28) 49.5%, rgba(225, 29, 72, 0.28) 50.5%, transparent 50.5%),
        linear-gradient(to bottom, transparent 49.5%, rgba(225, 29, 72, 0.28) 49.5%, rgba(225, 29, 72, 0.28) 50.5%, transparent 50.5%),
        linear-gradient(45deg, transparent 49.6%, rgba(225, 29, 72, 0.14) 49.6%, rgba(225, 29, 72, 0.14) 50.4%, transparent 50.4%),
        linear-gradient(-45deg, transparent 49.6%, rgba(225, 29, 72, 0.14) 49.6%, rgba(225, 29, 72, 0.14) 50.4%, transparent 50.4%);
      touch-action: none;
    }

    ::-webkit-scrollbar { width: 7px; height: 7px; }
    ::-webkit-scrollbar-track { background: var(--bg-soft); }
    ::-webkit-scrollbar-thumb { background: #94A3B8; border-radius: 999px; }
  </style>
</head>
<body class="font-sans antialiased selection:bg-rose-100 selection:text-rose-700">

  <!-- TOAST -->
  <div id="toast-container" class="fixed top-20 right-4 z-[100] flex flex-col gap-2 max-w-sm"></div>

  <!-- HEADER -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-slate-200 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
      <a href="#top" class="flex items-center gap-2.5 shrink-0">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-rose-600 to-amber-500 flex items-center justify-center text-white font-hanzi text-xl font-bold shadow-sm">
          中
        </div>
        <div>
          <span class="font-extrabold text-sm sm:text-lg tracking-tight text-slate-900">Tiếng Trung <span class="text-rose-600">Quang Phú</span></span>
          <span class="hidden sm:block text-[11px] font-medium text-slate-500 -mt-1">HSK 1–6 Toàn diện · AI 1-1 · Bảo mật 2FA</span>
        </div>
      </a>

      <nav class="hidden lg:flex items-center gap-5 text-sm font-semibold text-slate-600">
        <a href="#roadmap" class="hover:text-rose-600 transition">HSK 1–6</a>
        <a href="#workspace" class="hover:text-rose-600 transition">Học & Tập viết</a>
        <a href="#ai-tutor-panel" class="hover:text-rose-600 transition flex items-center gap-1">
          <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span> Gia sư AI
        </a>
        <a href="#student-hub" class="hover:text-rose-600 transition">Báo cáo & Đánh giá</a>
        <button onclick="openSecurityModal('security')" class="hover:text-teal-600 transition text-teal-600">🛡️ Bảo mật 2FA</button>
      </nav>

      <div class="flex items-center gap-2">
        <!-- Nút chỉnh Sáng / Tối -->
        <button id="theme-toggle-btn" onclick="toggleTheme()" title="Đổi giao diện Sáng / Tối" class="px-2.5 py-2 rounded-xl border border-slate-200 bg-slate-50 hover:bg-slate-100 text-xs font-bold text-slate-700 transition flex items-center gap-1">
          🌙 <span class="hidden sm:inline">Tối</span>
        </button>
        <div id="header-auth-area" class="flex items-center gap-2"></div>
      </div>
    </div>
  </header>

  <!-- HERO SECTION -->
  <section id="top" class="bg-gradient-to-b from-white via-rose-50/40 to-slate-50 border-b border-slate-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-8 lg:py-12">
      <div class="grid lg:grid-cols-12 gap-8 items-center">
        <div class="lg:col-span-7 space-y-4">
          <div class="inline-flex flex-wrap items-center gap-2 px-3.5 py-1.5 rounded-full bg-rose-50 border border-rose-200 text-rose-700 text-xs font-bold">
            ✨ Tiếng Trung Quang Phú · Đầy đủ HSK 1–6 · Cập nhật bài tập mỗi ngày
          </div>
          <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold text-slate-900 leading-tight">
            Học Tiếng Trung bài bản cùng <span class="text-rose-600">Gia Sư AI 1-1</span>
          </h1>
          <p class="text-slate-600 text-sm sm:text-base leading-relaxed max-w-2xl">
            Tích hợp đầy đủ Từ vựng theo cấp bậc, Ngữ pháp chi tiết, Bảng tập viết chữ Hán tương tác, Bài tập cập nhật hàng ngày, Gia sư AI thông minh và Báo cáo kết quả học viên.
          </p>

          <!-- Thanh tra cứu nhanh -->
          <div class="relative max-w-xl">
            <div class="flex items-center bg-white border-2 border-slate-200 focus-within:border-rose-500 rounded-2xl p-1.5 shadow-sm transition">
              <span class="pl-3 pr-2 text-slate-400">🔍</span>
              <input id="quick-search-input" type="text" oninput="handleQuickSearch(this.value)" placeholder="Tra từ điển HSK 1–6 (VD: 你好, xie, hiệu suất, 坚持...)" class="w-full py-2 text-sm text-slate-800 placeholder:text-slate-400 focus:outline-none bg-transparent" />
              <button onclick="document.getElementById('quick-search-input').value=''; handleQuickSearch('');" class="px-3 py-1.5 text-xs font-semibold text-slate-500 hover:text-rose-600">Xóa</button>
            </div>
            <div id="quick-search-results" class="hidden absolute left-0 right-0 mt-2 bg-white border border-slate-200 rounded-2xl shadow-xl z-30 max-h-72 overflow-y-auto divide-y divide-slate-100"></div>
          </div>
        </div>

        <div class="lg:col-span-5 grid grid-cols-2 gap-3.5">
          <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm">
            <div class="text-[11px] font-bold uppercase text-slate-400">Kho bài học HSK 1–6</div>
            <div class="text-2xl font-extrabold text-slate-900 mt-1" id="stat-total-vocab">41+ Từ lõi</div>
            <p class="text-xs text-slate-500 mt-0.5">18 Ngữ pháp · 19 Chữ tập viết</p>
          </div>
          <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm">
            <div class="text-[11px] font-bold uppercase text-slate-400">Chuỗi luyện tập ngày</div>
            <div class="text-2xl font-extrabold text-amber-500 mt-1" id="stat-streak">🔥 0 ngày</div>
            <p class="text-xs text-slate-500 mt-0.5" id="stat-today-date">Cập nhật mỗi ngày</p>
          </div>
          <div class="col-span-2 bg-white p-4 rounded-2xl border border-slate-200 shadow-sm">
            <div class="flex items-center justify-between mb-2">
              <span class="text-xs font-bold uppercase tracking-wider text-slate-500">4 Thanh điệu Pinyin</span>
              <span class="text-[11px] px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 font-semibold">Chuẩn Phổ Thông</span>
            </div>
            <div class="grid grid-cols-4 gap-2 text-center text-xs font-bold">
              <div class="p-2 rounded-xl bg-rose-500/10 tone-1">1. Ngang (mā)</div>
              <div class="p-2 rounded-xl bg-amber-500/10 tone-2">2. Sắc (má)</div>
              <div class="p-2 rounded-xl bg-emerald-500/10 tone-3">3. Hỏi (mǎ)</div>
              <div class="p-2 rounded-xl bg-blue-500/10 tone-4">4. Nặng (mà)</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- PHÂN CẤP BẬC HỌC HSK 1 - HSK 6 -->
  <section id="roadmap" class="max-w-7xl mx-auto px-4 sm:px-6 py-8">
    <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-5">
      <div>
        <span class="text-xs font-bold uppercase tracking-wider text-rose-600">Lộ trình chuẩn quốc tế</span>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">Phân cấp bậc học Tiếng Trung (HSK 1 – HSK 6)</h2>
      </div>
      <div class="inline-flex bg-white p-1 rounded-xl border border-slate-200 shadow-sm text-xs font-bold self-start">
        <button onclick="filterLevels('all')" id="filter-all" class="px-3.5 py-2 rounded-lg bg-rose-600 text-white transition">Tất cả</button>
        <button onclick="filterLevels('beginner')" id="filter-beginner" class="px-3.5 py-2 rounded-lg text-slate-600 hover:text-slate-900 transition">Sơ cấp (1-2)</button>
        <button onclick="filterLevels('intermediate')" id="filter-intermediate" class="px-3.5 py-2 rounded-lg text-slate-600 hover:text-slate-900 transition">Trung cấp (3-4)</button>
        <button onclick="filterLevels('advanced')" id="filter-advanced" class="px-3.5 py-2 rounded-lg text-slate-600 hover:text-slate-900 transition">Cao cấp (5-6)</button>
      </div>
    </div>
    <div id="hsk-cards-grid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-4"></div>
  </section>

  <!-- KHU VỰC HỌC TẬP CHI TIẾT + GIA SƯ AI -->
  <section id="workspace" class="max-w-7xl mx-auto px-4 sm:px-6 pb-12">
    <div class="grid lg:grid-cols-12 gap-6 items-start">

      <!-- CỘT TRÁI (7/12): BÀI HỌC, TẬP VIẾT & BÀI TẬP HÀNG NGÀY -->
      <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="p-5 sm:p-6 bg-gradient-to-r from-slate-50 to-white border-b border-slate-200">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div>
              <div class="flex items-center gap-2">
                <span id="active-level-badge" class="px-2.5 py-1 rounded-lg bg-rose-100 text-rose-700 text-xs font-extrabold">HSK 1</span>
                <span id="active-tier-badge" class="px-2.5 py-1 rounded-lg bg-amber-100 text-amber-800 text-xs font-bold">Sơ cấp</span>
              </div>
              <h3 id="active-lesson-title" class="text-xl sm:text-2xl font-extrabold text-slate-900 mt-2"></h3>
              <p id="active-lesson-desc" class="text-sm text-slate-600 mt-1"></p>
            </div>
            <label class="inline-flex items-center gap-2 cursor-pointer bg-white px-3 py-2 rounded-xl border border-slate-200 text-xs font-bold text-slate-700">
              <input type="checkbox" id="toggle-pinyin" checked onchange="renderLessonContent()" class="accent-rose-600 w-4 h-4" />
              Hiện Pinyin
            </label>
          </div>

          <!-- 5 Tabs học tập -->
          <div class="flex flex-wrap gap-2 mt-5">
            <button onclick="switchLessonTab('vocab')" id="tab-btn-vocab" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-rose-600 text-white transition">📖 Từ vựng</button>
            <button onclick="switchLessonTab('grammar')" id="tab-btn-grammar" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-slate-100 text-slate-700 transition">📐 Ngữ pháp</button>
            <button onclick="switchLessonTab('writing')" id="tab-btn-writing" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-slate-100 text-slate-700 transition">✍️ Tập viết</button>
            <button onclick="switchLessonTab('quiz')" id="tab-btn-quiz" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-slate-100 text-slate-700 transition">✅ Bài tập cấp độ</button>
            <button onclick="switchLessonTab('daily')" id="tab-btn-daily" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-amber-100 text-amber-800 transition">🔥 Đề hôm nay</button>
          </div>
        </div>

        <div id="lesson-tab-content" class="p-5 sm:p-6 min-h-[500px]"></div>
      </div>

      <!-- CỘT PHẢI (5/12): GIA SƯ AI -->
      <div id="ai-tutor-panel" class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col lg:sticky lg:top-20" style="height: 700px;">
        <div class="p-4 bg-gradient-to-r from-teal-600 to-emerald-600 text-white flex items-center justify-between gap-2">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-full bg-white text-teal-700 flex items-center justify-center font-extrabold text-lg shadow-sm">老</div>
            <div>
              <div class="font-bold text-sm sm:text-base flex items-center gap-1.5">
                Cô Tiểu Hoa (Gia sư AI)
                <span class="w-2 h-2 rounded-full bg-lime-300"></span>
              </div>
              <div id="ai-mode-status" class="text-[11px] text-teal-50">Chế độ: Gia sư AI thông minh (Hoạt động ngay)</div>
            </div>
          </div>
          <button onclick="openGeminiKeyModal()" class="px-3 py-1.5 rounded-xl bg-white/20 hover:bg-white/30 text-white text-xs font-bold transition">🔑 Gemini Key</button>
        </div>

        <div class="p-2.5 bg-slate-50 border-b border-slate-200 flex flex-wrap gap-1.5">
          <button onclick="sendQuickAI('Giải thích bộ thủ và cách nhớ chữ 坚持')" class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 hover:border-teal-500 text-[11px] font-semibold text-slate-700">🧩 Chiết tự 坚持</button>
          <button onclick="sendQuickAI('Luyện hội thoại giao tiếp tình huống gọi món ăn')" class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 hover:border-teal-500 text-[11px] font-semibold text-slate-700">💬 Hội thoại</button>
          <button onclick="sendQuickAI('Phân tích ngữ pháp câu: 我每天把作业做完。')" class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 hover:border-teal-500 text-[11px] font-semibold text-slate-700">✏️ Phân tích câu</button>
          <button onclick="sendQuickAI('Cho tôi 3 từ vựng quan trọng của cấp độ hiện tại')" class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 hover:border-teal-500 text-[11px] font-semibold text-slate-700">📚 Gợi ý từ vựng</button>
        </div>

        <div id="ai-chat-messages" class="flex-1 overflow-y-auto p-4 space-y-3 bg-slate-50/50"></div>

        <form onsubmit="handleSendAI(event)" class="p-3 bg-white border-t border-slate-200 flex items-center gap-2">
          <input id="ai-chat-input" type="text" placeholder="Nhập chữ Hán, Pinyin hoặc câu hỏi bất kỳ..." class="flex-1 px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-200 focus:border-teal-500 text-sm text-slate-800 focus:outline-none" />
          <button type="submit" id="ai-send-btn" class="px-4 py-2.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-sm font-bold transition shrink-0">Gửi</button>
        </form>
      </div>
    </div>
  </section>

  <!-- KHU VỰC: GỬI THÔNG TIN HỌC VIÊN & PHẢN HỒI ĐÁNH GIÁ -->
  <section id="student-hub" class="max-w-7xl mx-auto px-4 sm:px-6 pb-16">
    <div class="grid lg:grid-cols-12 gap-6 items-start">

      <!-- GỬI THÔNG TIN HỌC VIÊN VỀ TRUNG TÂM / GIÁO VIÊN -->
      <div class="lg:col-span-6 bg-white rounded-2xl border border-slate-200 shadow-sm p-6 space-y-5">
        <div class="flex items-start justify-between gap-3">
          <div>
            <span class="text-xs font-bold uppercase text-teal-600">Đồng bộ & Báo cáo kết quả</span>
            <h3 class="text-xl font-extrabold text-slate-900 mt-1">📩 Gửi thông tin học viên về Trung tâm</h3>
            <p class="text-xs text-slate-600 mt-1">Tự động đính kèm tiến độ HSK, điểm bài tập và chuỗi ngày học gửi về Giáo viên/Admin.</p>
          </div>
          <button onclick="exportReportsCSV()" class="shrink-0 px-3 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-xs font-bold text-slate-700">⬇️ Xuất CSV</button>
        </div>

        <form onsubmit="submitStudentReport(event)" class="space-y-3">
          <div class="grid sm:grid-cols-2 gap-3">
            <div>
              <label class="text-xs font-bold text-slate-700">Họ tên học viên *</label>
              <input id="rep-name" type="text" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 text-sm" placeholder="Nguyễn Văn A" />
            </div>
            <div>
              <label class="text-xs font-bold text-slate-700">Số điện thoại / Zalo *</label>
              <input id="rep-phone" type="tel" required class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 text-sm" placeholder="0987654321" />
            </div>
          </div>
          <div class="grid sm:grid-cols-2 gap-3">
            <div>
              <label class="text-xs font-bold text-slate-700">Email học viên</label>
              <input id="rep-email" type="email" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 text-sm" placeholder="hocvien@gmail.com" />
            </div>
            <div>
              <label class="text-xs font-bold text-slate-700">Mục tiêu HSK</label>
              <select id="rep-target" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 text-sm">
                <option value="HSK 1">HSK 1 (Sơ cấp)</option>
                <option value="HSK 2">HSK 2 (Sơ cấp)</option>
                <option value="HSK 3">HSK 3 (Trung cấp)</option>
                <option value="HSK 4" selected>HSK 4 (Trung cấp)</option>
                <option value="HSK 5">HSK 5 (Cao cấp)</option>
                <option value="HSK 6">HSK 6 (Cao cấp)</option>
              </select>
            </div>
          </div>

          <div>
            <label class="text-xs font-bold text-slate-700">Ghi chú / Lịch học mong muốn gửi giáo viên</label>
            <textarea id="rep-note" rows="2" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 text-sm" placeholder="VD: Em muốn cô Quang Phú kiểm tra giúp phát âm thanh 3 và bài tập HSK 2..."></textarea>
          </div>

          <!-- Cấu hình nơi nhận (Email & Webhook tùy chọn) -->
          <details class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs">
            <summary class="font-bold text-slate-700 cursor-pointer">⚙️ Cấu hình địa chỉ nhận của Giáo viên / Webhook (tùy chọn)</summary>
            <div class="grid sm:grid-cols-2 gap-2.5 mt-3">
              <div>
                <label class="font-semibold text-slate-600">Email nhận báo cáo</label>
                <input id="admin-email-target" type="email" value="quangphu.center@gmail.com" class="w-full mt-1 px-2.5 py-1.5 rounded-lg border border-slate-200 text-xs" />
              </div>
              <div>
                <label class="font-semibold text-slate-600">Webhook / Google Sheet URL</label>
                <input id="admin-webhook-url" type="url" placeholder="https://formspree.io/f/..." class="w-full mt-1 px-2.5 py-1.5 rounded-lg border border-slate-200 text-xs" />
              </div>
            </div>
          </details>

          <div class="flex flex-wrap gap-2">
            <button type="submit" class="flex-1 py-2.5 px-4 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-sm transition">
              📤 Gửi thông tin & Tiến độ học
            </button>
            <button type="button" onclick="sendViaEmailApp()" class="px-4 py-2.5 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 font-bold text-xs transition">
              ✉️ Mở app Email gửi
            </button>
          </div>
        </form>

        <!-- Bảng lịch sử hồ sơ đã gửi -->
        <div class="pt-3 border-t border-slate-200">
          <div class="text-xs font-extrabold text-slate-700 mb-2">📋 Danh sách thông tin học viên đã ghi nhận (<span id="reports-count">0</span>)</div>
          <div id="submitted-reports-list" class="space-y-2 max-h-44 overflow-y-auto"></div>
        </div>
      </div>

      <!-- PHẢN HỒI & ĐÁNH GIÁ -->
      <div class="lg:col-span-6 bg-white rounded-2xl border border-slate-200 shadow-sm p-6 space-y-5">
        <div class="flex items-center justify-between gap-3">
          <div>
            <span class="text-xs font-bold uppercase text-amber-600">Cộng đồng học viên</span>
            <h3 class="text-xl font-extrabold text-slate-900 mt-1">⭐ Phản hồi & Đánh giá trang web</h3>
          </div>
          <div class="text-right bg-amber-50 border border-amber-200 px-3.5 py-2 rounded-2xl">
            <div class="text-lg font-extrabold text-amber-600" id="avg-rating-score">4.9 ★</div>
            <div class="text-[10px] font-bold text-slate-600" id="total-reviews-count">3 đánh giá</div>
          </div>
        </div>

        <form onsubmit="submitReview(event)" class="p-4 rounded-2xl bg-slate-50 border border-slate-200 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span class="text-xs font-bold text-slate-700">Chấm điểm trải nghiệm của bạn:</span>
            <div id="star-rating-picker" class="flex items-center gap-1 text-2xl cursor-pointer select-none">
              <button type="button" onclick="setRating(1)" class="text-amber-400">★</button>
              <button type="button" onclick="setRating(2)" class="text-amber-400">★</button>
              <button type="button" onclick="setRating(3)" class="text-amber-400">★</button>
              <button type="button" onclick="setRating(4)" class="text-amber-400">★</button>
              <button type="button" onclick="setRating(5)" class="text-amber-400">★</button>
            </div>
          </div>
          <div class="grid sm:grid-cols-2 gap-2.5">
            <input id="rev-name" type="text" required placeholder="Tên của bạn (VD: Minh Anh)" class="px-3 py-2 rounded-xl border border-slate-200 text-sm" />
            <select id="rev-category" class="px-3 py-2 rounded-xl border border-slate-200 text-sm">
              <option value="Nội dung HSK & Từ vựng">Nội dung HSK & Từ vựng</option>
              <option value="Gia sư AI 1-1">Gia sư AI 1-1</option>
              <option value="Bảng tập viết chữ Hán">Bảng tập viết chữ Hán</option>
              <option value="Giao diện & Bảo mật 2FA">Giao diện & Bảo mật 2FA</option>
            </select>
          </div>
          <textarea id="rev-comment" rows="2" required placeholder="Chia sẻ cảm nhận hoặc góp ý để Tiếng Trung Quang Phú cải thiện tốt hơn..." class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm"></textarea>
          <button type="submit" class="w-full py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm transition">
            Gửi đánh giá & Phản hồi
          </button>
        </form>

        <!-- Danh sách đánh giá -->
        <div id="reviews-list" class="space-y-3 max-h-64 overflow-y-auto"></div>
      </div>

    </div>
  </section>

  <!-- FOOTER -->
  <footer class="bg-white border-t border-slate-200 py-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
      <div><strong class="text-slate-800">Tiếng Trung Quang Phú</strong> — Nền tảng học tiếng Trung HSK 1–6 toàn diện · AI Gia Sư · Bảo mật 2FA.</div>
      <div class="flex items-center gap-4 font-semibold">
        <button onclick="openSecurityModal('profile')" class="hover:text-rose-600">Hồ sơ</button>
        <button onclick="openSecurityModal('security')" class="hover:text-rose-600">Bảo mật 2FA</button>
        <a href="#student-hub" class="hover:text-rose-600">Gửi báo cáo & Đánh giá</a>
      </div>
    </div>
  </footer>

  <!-- MODAL 1: ĐĂNG NHẬP / ĐĂNG KÝ -->
  <div id="auth-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-md rounded-2xl border border-slate-200 shadow-2xl overflow-hidden max-h-[92vh] overflow-y-auto">
      <div class="px-6 py-4 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
        <div>
          <h3 id="auth-modal-title" class="font-extrabold text-lg text-slate-900">Đăng nhập Tiếng Trung Quang Phú</h3>
          <p class="text-xs text-slate-500">Kết nối an toàn · Mã hóa phiên đăng nhập</p>
        </div>
        <button onclick="closeModal('auth-modal')" class="w-8 h-8 rounded-lg hover:bg-slate-200 text-slate-500 font-bold">✕</button>
      </div>
      <div class="p-6 space-y-4">
        <div class="grid grid-cols-2 bg-slate-100 p-1 rounded-xl text-xs font-bold">
          <button onclick="switchAuthMode('login')" id="auth-tab-login" class="py-2 rounded-lg bg-white text-slate-900 shadow-xs">Đăng nhập</button>
          <button onclick="switchAuthMode('register')" id="auth-tab-register" class="py-2 rounded-lg text-slate-600">Đăng ký mới</button>
        </div>
        <form onsubmit="handleAuthSubmit(event)" class="space-y-3.5">
          <div id="register-name-group" class="hidden">
            <label class="block text-xs font-bold text-slate-700 mb-1">Họ và tên</label>
            <input id="auth-name" type="text" placeholder="Nguyễn Minh Anh" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Địa chỉ Email</label>
            <input id="auth-email" type="email" required value="hocvien@quangphu.vn" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm" />
          </div>
          <div id="register-phone-group" class="hidden">
            <label class="block text-xs font-bold text-slate-700 mb-1">Số điện thoại (+84)</label>
            <input id="auth-phone" type="tel" placeholder="0987654321" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm" />
          </div>
          <div>
            <div class="flex justify-between items-center mb-1">
              <label class="text-xs font-bold text-slate-700">Mật khẩu</label>
              <button type="button" onclick="showToast('Đã gửi mã khôi phục mật khẩu qua Email/OTP!', 'info')" class="text-[11px] font-semibold text-rose-600 hover:underline">Quên mật khẩu?</button>
            </div>
            <div class="relative">
              <input id="auth-password" type="password" required oninput="evaluatePasswordStrength(this.value)" value="QuangPhu@2026" class="w-full px-3.5 py-2.5 pr-16 rounded-xl border border-slate-200 text-sm" />
              <button type="button" onclick="togglePasswordVisibility('auth-password', this)" class="absolute right-3 top-2.5 text-xs font-bold text-slate-500">Hiện</button>
            </div>
            <div id="password-strength-box" class="hidden mt-2">
              <div class="h-1.5 w-full bg-slate-100 rounded-full overflow-hidden"><div id="password-strength-bar" class="h-full w-0 transition-all"></div></div>
              <p id="password-strength-text" class="text-[11px] text-slate-500 mt-1">Gồm chữ hoa, chữ thường, số & ký tự đặc biệt</p>
            </div>
          </div>
          <label id="register-terms-group" class="hidden items-start gap-2 text-xs text-slate-600 cursor-pointer">
            <input id="auth-terms" type="checkbox" class="mt-0.5 accent-rose-600 w-4 h-4 rounded" />
            <span>Tôi đồng ý với <strong>Điều khoản sử dụng</strong> và <strong>Chính sách bảo mật dữ liệu cá nhân</strong>.</span>
          </label>
          <button type="submit" id="auth-submit-btn" class="w-full py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm">Đăng nhập an toàn</button>
        </form>
        <div class="relative py-1">
          <div class="absolute inset-0 flex items-center"><div class="w-full border-t border-slate-200"></div></div>
          <div class="relative flex justify-center text-xs"><span class="bg-white px-3 text-slate-400 font-semibold">Liên kết nhanh Mạng xã hội</span></div>
        </div>
        <div class="grid grid-cols-2 gap-2.5 text-xs font-bold">
          <button onclick="handleSocialLogin('Google')" class="py-2.5 px-3 rounded-xl border border-slate-200 hover:bg-slate-50 text-slate-700"><span class="text-rose-600">G</span> Google</button>
          <button onclick="handleSocialLogin('Facebook')" class="py-2.5 px-3 rounded-xl border border-slate-200 hover:bg-blue-50 text-blue-700">f Facebook</button>
          <button onclick="handleSocialLogin('Zalo')" class="py-2.5 px-3 rounded-xl border border-slate-200 hover:bg-sky-50 text-sky-600">Z Zalo</button>
          <button onclick="handleSocialLogin('Apple')" class="py-2.5 px-3 rounded-xl border border-slate-200 hover:bg-slate-100 text-slate-900"> Apple</button>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL 2: XÁC THỰC 2 LỚP (2FA CHALLENGE) -->
  <div id="mfa-challenge-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-sm rounded-2xl border border-slate-200 shadow-2xl p-6 space-y-4">
      <div class="w-12 h-12 rounded-2xl bg-teal-50 text-teal-600 flex items-center justify-center text-2xl mx-auto">🛡️</div>
      <div class="text-center">
        <h3 class="font-extrabold text-lg text-slate-900">Xác thực bảo mật 2 lớp (2FA)</h3>
        <p class="text-xs text-slate-600 mt-1">Nhập mã 6 số để xác minh danh tính.</p>
        <p class="text-[11px] font-bold text-teal-700 bg-teal-50 rounded-lg py-1 px-2 mt-2 inline-block">Mã dùng thử: 123456</p>
      </div>
      <form onsubmit="verifyLogin2FA(event)" class="space-y-3">
        <input id="mfa-login-code" type="text" maxlength="6" required placeholder="123456" class="w-full text-center tracking-[0.4em] font-extrabold text-lg px-4 py-3 rounded-xl border-2 border-slate-200" />
        <button type="submit" class="w-full py-2.5 rounded-xl bg-teal-600 text-white font-bold text-sm">Xác nhận đăng nhập</button>
        <button type="button" onclick="closeModal('mfa-challenge-modal')" class="w-full py-2 text-xs font-semibold text-slate-500">Hủy</button>
      </form>
    </div>
  </div>

  <!-- MODAL 3: TRUNG TÂM TÀI KHOẢN & BẢO MẬT -->
  <div id="security-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-3xl rounded-2xl border border-slate-200 shadow-2xl overflow-hidden max-h-[90vh] flex flex-col">
      <div class="px-6 py-4 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold">🛡️</div>
          <div>
            <h3 class="font-extrabold text-lg text-slate-900">Tài khoản & Trung tâm Bảo mật</h3>
            <p class="text-xs text-slate-500">Email, Số điện thoại, Liên kết MXH & Bảo mật 2 lớp (2FA)</p>
          </div>
        </div>
        <button onclick="closeModal('security-modal')" class="w-8 h-8 rounded-lg hover:bg-slate-200 text-slate-500 font-bold">✕</button>
      </div>
      <div class="px-6 pt-3 bg-slate-50 border-b border-slate-200 flex gap-2 overflow-x-auto text-xs font-bold">
        <button onclick="switchSecurityTab('profile')" id="sec-tab-profile" class="px-4 py-2.5 rounded-t-xl bg-white border border-b-0 border-slate-200 text-rose-600">👤 Hồ sơ & MXH</button>
        <button onclick="switchSecurityTab('security')" id="sec-tab-security" class="px-4 py-2.5 rounded-t-xl text-slate-600">🔐 Bảo mật 2 lớp (2FA)</button>
        <button onclick="switchSecurityTab('sessions')" id="sec-tab-sessions" class="px-4 py-2.5 rounded-t-xl text-slate-600">📱 Thiết bị đăng nhập</button>
      </div>
      <div id="security-modal-body" class="p-6 overflow-y-auto space-y-6"></div>
    </div>
  </div>

  <!-- MODAL 4: GEMINI KEY -->
  <div id="gemini-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-md rounded-2xl border border-slate-200 shadow-2xl p-6 space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="font-extrabold text-lg text-slate-900">🔑 Kết nối Google Gemini AI thật</h3>
        <button onclick="closeModal('gemini-modal')" class="text-slate-400 font-bold">✕</button>
      </div>
      <p class="text-xs text-slate-600">Dán API Key miễn phí từ <strong>aistudio.google.com</strong> để nâng cấp Cô Tiểu Hoa sang trí tuệ nhân tạo Gemini thế hệ mới (vẫn hoạt động tốt ngay cả khi không gắn Key).</p>
      <input id="gemini-key-input" type="password" placeholder="AIzaSy..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm" />
      <div class="flex gap-2">
        <button onclick="saveGeminiKey()" class="flex-1 py-2.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-sm">Lưu & Kích hoạt</button>
        <button onclick="clearGeminiKey()" class="px-4 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-bold text-xs">Xóa Key</button>
      </div>
    </div>
  </div>

  <script>
    // ==================== 1. KHO DỮ LIỆU TIẾNG TRUNG ĐẦY ĐỦ HSK 1 - HSK 6 ====================
    const HSK_DATA = [
      {
        level: 1, code: "HSK 1", tier: "beginner", tierName: "Sơ cấp",
        wordsCount: "150 từ", lessonsCount: "15 bài", duration: "4–6 tuần",
        goal: "Phát âm Pinyin, thanh điệu, chào hỏi, số đếm, thời gian và giao tiếp sinh hoạt cơ bản.",
        lessonTitle: "HSK 1: Giao tiếp nhập môn & Từ vựng thiết yếu",
        lessonDesc: "Nắm chắc 8 từ khóa cốt lõi, 3 mẫu câu nền tảng và luyện viết 4 chữ cơ bản.",
        vocab: [
          { hanzi: "你好", pinyin: "nǐ hǎo", tones: [3,3], radical: "亻(Nhân) + 女(Nữ)", meaning: "Xin chào", example: "你好！很高兴认识你。", exPinyin: "Nǐ hǎo! Hěn gāoxìng rènshi nǐ.", exViet: "Xin chào! Rất vui được quen bạn." },
          { hanzi: "谢谢", pinyin: "xiè xie", tones: [4,0], radical: "讠(Ngôn) + 身(Thân)", meaning: "Cảm ơn", example: "谢谢你的帮助！", exPinyin: "Xièxie nǐ de bāngzhù!", exViet: "Cảm ơn sự giúp đỡ của bạn!" },
          { hanzi: "老师", pinyin: "lǎo shī", tones: [3,1], radical: "耂(Lão) + 巾(Cân)", meaning: "Giáo viên, thầy cô", example: "王老师教我们汉语。", exPinyin: "Wáng lǎoshī jiāo wǒmen Hànyǔ.", exViet: "Thầy Vương dạy chúng tôi tiếng Trung." },
          { hanzi: "学习", pinyin: "xué xí", tones: [2,2], radical: "子(Tử) + 习(Tập)", meaning: "Học tập", example: "我每天学习汉语。", exPinyin: "Wǒ měitiān xuéxí Hànyǔ.", exViet: "Mỗi ngày tôi đều học tiếng Trung." },
          { hanzi: "中国", pinyin: "Zhōng guó", tones: [1,2], radical: "丨(Cổn) + 囗(Vi)", meaning: "Trung Quốc", example: "我想去中国旅游。", exPinyin: "Wǒ xiǎng qù Zhōngguó lǚyóu.", exViet: "Tôi muốn đi Trung Quốc du lịch." },
          { hanzi: "朋友", pinyin: "péng you", tones: [2,0], radical: "月(Nguyệt) + 又(Hựu)", meaning: "Bạn bè", example: "他是我的好朋友。", exPinyin: "Tā shì wǒ de hǎo péngyou.", exViet: "Anh ấy là bạn tốt của tôi." },
          { hanzi: "喝茶", pinyin: "hē chá", tones: [1,2], radical: "口(Khẩu) + 艹(Thảo)", meaning: "Uống trà", example: "请进来喝茶吧！", exPinyin: "Qǐng jìnlái hē chá ba!", exViet: "Mời vào trong uống trà nhé!" },
          { hanzi: "再见", pinyin: "zài jiàn", tones: [4,4], radical: "冂 + 见(Kiến)", meaning: "Tạm biệt", example: "老师再见，明天见！", exPinyin: "Lǎoshī zàijiàn, míngtiān jiàn!", exViet: "Chào tạm biệt thầy, hẹn ngày mai gặp!" }
        ],
        grammar: [
          { formula: "Chủ ngữ + 很 (hěn) + Tính từ", explain: "Tính từ làm vị ngữ thường đi kèm 很 để câu cân bằng tự nhiên.", example: "我很好。(Wǒ hěn hǎo.) — Tôi rất khỏe.", note: "Khi phủ định dùng 不 (bù): 我不忙 (Tôi không bận)." },
          { formula: "Câu hỏi Có/Không với 吗 (ma)", explain: "Thêm 吗 vào cuối câu trần thuật để đặt câu hỏi.", example: "你学习汉语吗？— Bạn có học tiếng Trung không?", note: "Không kết hợp 吗 với các từ hỏi như 什么, 谁, 哪儿." },
          { formula: "Đại từ nghi vấn: 什么 (Cái gì) / 谁 (Ai) / 哪 (Nào)", explain: "Giữ nguyên trật tự câu trần thuật, đặt từ hỏi vào đúng vị trí thông tin cần hỏi.", example: "你叫什么名字？— Bạn tên là gì?", note: "Không đảo từ để hỏi lên đầu câu như tiếng Anh." }
        ],
        writing: [
          { char: "你", pinyin: "nǐ", strokes: "7 nét", tip: "Bộ Nhân đứng (亻) chỉ người ở bên trái.", order: "Phẩy → Sổ → Phẩy → Ngang móc → Sổ móc → Phẩy → Chấm" },
          { char: "好", pinyin: "hǎo", strokes: "6 nét", tip: "Nữ (女 - mẹ) bên cạnh Tử (子 - con) mang nghĩa 'tốt lành'.", order: "Phẩy chấm → Phẩy → Ngang → Ngang phẩy → Cong móc → Ngang" },
          { char: "中", pinyin: "zhōng", strokes: "4 nét", tip: "Hình chữ nhật bị một nét Sổ chia chính giữa → Trung tâm.", order: "Sổ → Ngang gập → Ngang → Sổ" },
          { char: "学", pinyin: "xué", strokes: "8 nét", tip: "Đứa trẻ (子) học dưới mái nhà có 3 nét chấm sáng trí tuệ.", order: "Chấm → Chấm → Phẩy → Chấm → Ngang móc → Ngang phẩy → Cong móc → Ngang" }
        ],
        quiz: [
          { q: "Từ '谢谢 (xièxie)' có nghĩa là gì?", options: ["Xin lỗi", "Cảm ơn", "Tạm biệt", "Uống trà"], answer: 1 },
          { q: "Câu nào hỏi đúng: 'Bạn tên là gì?'", options: ["你叫什么名字？", "你什么名字吗？", "什么你叫名字？", "你好名字吗？"], answer: 0 },
          { q: "Từ '朋友 (péngyou)' nghĩa là gì?", options: ["Giáo viên", "Bạn bè", "Trung Quốc", "Học sinh"], answer: 1 },
          { q: "Chữ Hán nào có nghĩa là 'Học tập'?", options: ["喝茶", "再见", "学习", "老师"], answer: 2 }
        ]
      },
      {
        level: 2, code: "HSK 2", tier: "beginner", tierName: "Sơ cấp",
        wordsCount: "300 từ", lessonsCount: "15 bài", duration: "6–8 tuần",
        goal: "Giao tiếp sinh hoạt hàng ngày: thời tiết, mua sắm, hỏi đường, sở thích, sức khỏe.",
        lessonTitle: "HSK 2: Diễn đạt nguyên nhân, sở thích & thời tiết",
        lessonDesc: "Thành thạo liên từ cặp đôi và thì tiếp diễn trong hội thoại đời sống.",
        vocab: [
          { hanzi: "天气", pinyin: "tiān qì", tones: [1,4], radical: "大(Đại) + 气(Khí)", meaning: "Thời tiết", example: "今天的天气真好。", exPinyin: "Jīntiān de tiānqì zhēn hǎo.", exViet: "Thời tiết hôm nay thật đẹp." },
          { hanzi: "准备", pinyin: "zhǔn bèi", tones: [3,4], radical: "冫(Băng) + 亻(Nhân)", meaning: "Chuẩn bị", example: "我准备去北京旅游。", exPinyin: "Wǒ zhǔnbèi qù Běijīng lǚyóu.", exViet: "Tôi chuẩn bị đi Bắc Kinh du lịch." },
          { hanzi: "因为", pinyin: "yīn wèi", tones: [1,4], radical: "囗(Vi) + 丶", meaning: "Bởi vì", example: "因为下雨，我不去了。", exPinyin: "Yīnwèi xiàyǔ, wǒ bú qù le.", exViet: "Vì trời mưa nên tôi không đi nữa." },
          { hanzi: "所以", pinyin: "suǒ yǐ", tones: [3,3], radical: "户(Hộ) + 人(Nhân)", meaning: "Cho nên", example: "所以我们要早点出发。", exPinyin: "Suǒyǐ wǒmen yào zǎodiǎn chūfā.", exViet: "Cho nên chúng ta cần xuất phát sớm một chút." },
          { hanzi: "运动", pinyin: "yùn dòng", tones: [4,4], radical: "辶(Sước) + 力(Lực)", meaning: "Vận động, thể thao", example: "你喜欢什么运动？", exPinyin: "Nǐ xǐhuan shénme yùndòng?", exViet: "Bạn thích môn thể thao nào?" },
          { hanzi: "帮助", pinyin: "bāng zhù", tones: [1,4], radical: "巾(Cân) + 力(Lực)", meaning: "Giúp đỡ", example: "我经常帮助同学。", exPinyin: "Wǒ jīngcháng bāngzhù tóngxué.", exViet: "Tôi thường xuyên giúp đỡ bạn học." },
          { hanzi: "快乐", pinyin: "kuài lè", tones: [4,4], radical: "忄(Tâm) + 乐(Lạc)", meaning: "Vui vẻ, hạnh phúc", example: "祝你生日快乐！", exPinyin: "Zhù nǐ shēngrì kuàilè!", exViet: "Chúc bạn sinh nhật vui vẻ!" }
        ],
        grammar: [
          { formula: "因为 ... 所以 ... (Bởi vì ... cho nên ...)", explain: "Diễn tả quan hệ nhân quả rõ ràng.", example: "因为我很忙，所以不能去。— Vì tôi rất bận nên không đi được.", note: "Có thể lược bỏ một trong hai vế nhưng dùng đủ sẽ chuẩn hơn." },
          { formula: "虽然 ... 但是 ... (Tuy rằng ... nhưng ...)", explain: "Liên từ biểu thị sự tương phản.", example: "虽然汉字很难，但是很有意思。— Tuy chữ Hán khó nhưng rất thú vị.", note: "Trong tiếng Trung KHÔNG dùng '因为...但是...' chung một câu." },
          { formula: "正在 + Động từ + (呢) — Đang làm gì", explain: "Diễn tả hành động đang diễn ra tại thời điểm nói.", example: "我正在听音乐呢。— Tôi đang nghe nhạc đây.", note: "Phủ định dùng 没(有) ở trước động từ, không dùng 不." }
        ],
        writing: [
          { char: "天", pinyin: "tiān", strokes: "4 nét", tip: "Nét Ngang nằm trên chữ Đại (大) chỉ bầu trời cao rộng.", order: "Ngang → Ngang → Phẩy → Mác" },
          { char: "气", pinyin: "qì", strokes: "4 nét", tip: "Luồng không khí bốc lên uốn lượn.", order: "Phẩy → Ngang → Ngang → Ngang cong móc" },
          { char: "乐", pinyin: "lè", strokes: "5 nét", tip: "Hình dáng giống nhạc cụ cổ, mang nghĩa âm nhạc & niềm vui.", order: "Phẩy → Sổ gập → Sổ móc → Phẩy → Chấm" }
        ],
        quiz: [
          { q: "Cặp liên từ nào diễn tả sự đối lập 'Tuy... nhưng...'?", options: ["因为...所以...", "虽然...但是...", "只要...就...", "如果...就..."], answer: 1 },
          { q: "Từ '帮助 (bāngzhù)' nghĩa là gì?", options: ["Chuẩn bị", "Giúp đỡ", "Vận động", "Thời tiết"], answer: 1 },
          { q: "Câu chúc 'Sinh nhật vui vẻ' viết thế nào?", options: ["生日快乐", "天气真好", "准备出发", "正在运动"], answer: 0 },
          { q: "Chọn từ đúng: 我 ___ 在看中文书呢。", options: ["很", "正", "最", "被"], answer: 1 }
        ]
      },
      {
        level: 3, code: "HSK 3", tier: "intermediate", tierName: "Trung cấp",
        wordsCount: "600 từ", lessonsCount: "20 bài", duration: "8–10 tuần",
        goal: "Giao tiếp tự tin trong công việc, học tập, diễn đạt chi tiết sự việc và so sánh.",
        lessonTitle: "HSK 3: Câu chữ 把, Câu bị động 被 & Từ vựng công việc",
        lessonDesc: "Bước ngoặt quan trọng từ sơ cấp lên trung cấp với 2 cấu trúc đặc trưng nhất.",
        vocab: [
          { hanzi: "解决", pinyin: "jiě jué", tones: [3,2], radical: "角(Giác) + 冫(Băng)", meaning: "Giải quyết", example: "我们把这个问题解决了。", exPinyin: "Wǒmen bǎ zhège wèntí jiějué le.", exViet: "Chúng tôi đã giải quyết xong vấn đề này rồi." },
          { hanzi: "认真", pinyin: "rèn zhēn", tones: [4,1], radical: "讠(Ngôn) + 目(Mục)", meaning: "Nghiêm túc, chăm chỉ", example: "他做事非常认真。", exPinyin: "Tā zuòshì fēicháng rènzhēn.", exViet: "Anh ấy làm việc vô cùng nghiêm túc." },
          { hanzi: "习惯", pinyin: "xí guàn", tones: [2,4], radical: "习(Tập) + 忄(Tâm)", meaning: "Thói quen / Quen với", example: "我已经习惯早起了。", exPinyin: "Wǒ yǐjīng xíguàn zǎoqǐ le.", exViet: "Tôi đã quen dậy sớm rồi." },
          { hanzi: "决定", pinyin: "jué dìng", tones: [2,4], radical: "冫(Băng) + 宀(Miên)", meaning: "Quyết định", example: "我决定去上海工作。", exPinyin: "Wǒ juédìng qù Shànghǎi gōngzuò.", exViet: "Tôi quyết định đi Thượng Hải làm việc." },
          { hanzi: "环境", pinyin: "huán jìng", tones: [2,4], radical: "王(Ngọc) + 土(Thổ)", meaning: "Môi trường", example: "这里的学习环境很好。", exPinyin: "Zhèlǐ de xuéxí huánjìng hěn hǎo.", exViet: "Môi trường học tập ở đây rất tốt." },
          { hanzi: "关心", pinyin: "guān xīn", tones: [1,1], radical: "丷 + 心(Tâm)", meaning: "Quan tâm", example: "父母非常关心我的健康。", exPinyin: "Fùmǔ fēicháng guānxīn wǒ de jiànkāng.", exViet: "Bố mẹ rất quan tâm đến sức khỏe của tôi." },
          { hanzi: "提高", pinyin: "tí gāo", tones: [2,1], radical: "扌(Thủ) + 高(Cao)", meaning: "Nâng cao, cải thiện", example: "多说能提高口语水平。", exPinyin: "Duō shuō néng tígāo kǒuyǔ shuǐpíng.", exViet: "Nói nhiều giúp nâng cao trình độ khẩu ngữ." }
        ],
        grammar: [
          { formula: "Chủ ngữ + 把 + Tân ngữ + Động từ + Thành phần khác", explain: "Nhấn mạnh tác động làm thay đổi trạng thái/vị trí của tân ngữ.", example: "请把书放在桌子上。— Xin hãy đặt sách lên bàn.", note: "Động từ bắt buộc có thành phần phụ đi kèm (了, 完, 到, 上...)." },
          { formula: "Chủ ngữ + 被 + (Tác nhân) + Động từ + Thành phần khác", explain: "Câu bị động diễn tả chủ ngữ chịu tác động (thường là việc ngoài ý muốn).", example: "我的手机被弟弟拿走了。— Điện thoại của tôi bị em trai cầm đi rồi.", note: "Trạng từ phủ định 没 hoặc phó từ thời gian đặt trước 被." },
          { formula: "A 比 B + Tính từ + (一点儿 / 得多)", explain: "So sánh hơn kèm mức độ chênh lệch.", example: "今天比昨天冷得多。— Hôm nay lạnh hơn hôm qua nhiều.", note: "Tuyệt đối KHÔNG dùng 很 trong câu so sánh chữ 比." }
        ],
        writing: [
          { char: "解", pinyin: "jiě", strokes: "13 nét", tip: "Giác (角) + Đao (刀) + Ngưu (牛) → dùng dao tách sừng trâu = tháo gỡ.", order: "Trái sang phải: 角 → 刀 → 牛" },
          { char: "习", pinyin: "xí", strokes: "3 nét", tip: "Hình cánh chim non vỗ cánh luyện bay nhiều lần → Luyện tập.", order: "Ngang gập móc → Chấm → Hất" },
          { char: "心", pinyin: "xīn", strokes: "4 nét", tip: "Hình trái tim và mạch máu → Tâm trạng, tấm lòng.", order: "Chấm trái → Nằm móc → Chấm giữa → Chấm phải" }
        ],
        quiz: [
          { q: "Câu nào dùng ĐÚNG cấu trúc câu chữ 把?", options: ["我把茶喝。", "请把门关上。", "我茶把喝了。", "把我看电影。"], answer: 1 },
          { q: "Từ '提高 (tígāo)' nghĩa là gì?", options: ["Từ bỏ", "Nâng cao", "Quyết định", "Thói quen"], answer: 1 },
          { q: "Chọn câu so sánh ĐÚNG:", options: ["他比我很高。", "他比我高得多。", "他很比我高。", "他比不高我。"], answer: 1 },
          { q: "Từ nào nghĩa là 'Môi trường'?", options: ["习惯", "环境", "关心", "解决"], answer: 1 }
        ]
      },
      {
        level: 4, code: "HSK 4", tier: "intermediate", tierName: "Trung cấp",
        wordsCount: "1.200 từ", lessonsCount: "20 bài", duration: "10–12 tuần",
        goal: "Phỏng vấn xin việc, thuyết trình ý kiến cá nhân, đọc hiểu tin tức và văn bản dài.",
        lessonTitle: "HSK 4: Câu điều kiện & Từ vựng công sở chuyên nghiệp",
        lessonDesc: "Phân biệt chuẩn xác các cặp liên từ điều kiện hay gây nhầm lẫn trong đề thi HSK 4.",
        vocab: [
          { hanzi: "效率", pinyin: "xiào lǜ", tones: [4,4], radical: "攵(Phộc) + 玄(Huyền)", meaning: "Hiệu suất, hiệu quả", example: "我们要提高工作效率。", exPinyin: "Wǒmen yào tígāo gōngzuò xiàolǜ.", exViet: "Chúng ta cần nâng cao hiệu suất công việc." },
          { hanzi: "坚持", pinyin: "jiān chí", tones: [1,2], radical: "土(Thổ) + 扌(Thủ)", meaning: "Kiên trì", example: "只要坚持，一定会成功。", exPinyin: "Zhǐyào jiānchí, yídìng huì chénggōng.", exViet: "Chỉ cần kiên trì, nhất định sẽ thành công." },
          { hanzi: "经验", pinyin: "jīng yàn", tones: [1,4], radical: "纟(Mịch) + 马(Mã)", meaning: "Kinh nghiệm", example: "他有五年的工作经验。", exPinyin: "Tā yǒu wǔ nián de gōngzuò jīngyàn.", exViet: "Anh ấy có 5 năm kinh nghiệm làm việc." },
          { hanzi: "负责", pinyin: "fù zé", tones: [4,2], radical: "贝(Bối) + 责", meaning: "Phụ trách, có trách nhiệm", example: "小王负责这个项目。", exPinyin: "Xiǎo Wáng fùzé zhège xiàngmù.", exViet: "Tiểu Vương phụ trách dự án này." },
          { hanzi: "鼓励", pinyin: "gǔ lì", tones: [3,4], radical: "鼓 + 力(Lực)", meaning: "Khích lệ, cổ vũ", example: "老师经常鼓励我多说汉语。", exPinyin: "Lǎoshī jīngcháng gǔlì wǒ duō shuō Hànyǔ.", exViet: "Thầy giáo thường xuyên khích lệ tôi nói nhiều tiếng Trung." },
          { hanzi: "改变", pinyin: "gǎi biàn", tones: [3,4], radical: "攵(Phộc) + 亦", meaning: "Thay đổi", example: "科技改变了我们的生活。", exPinyin: "Kējì gǎibiàn le wǒmen de shēnghuó.", exViet: "Khoa học công nghệ đã thay đổi cuộc sống của chúng ta." },
          { hanzi: "尊重", pinyin: "zūn zhòng", tones: [1,4], radical: "酉 + 寸(Thốn)", meaning: "Tôn trọng", example: "我们要学会尊重别人。", exPinyin: "Wǒmen yào xuéhuì zūnzhòng biérén.", exViet: "Chúng ta cần học cách tôn trọng người khác." }
        ],
        grammar: [
          { formula: "只要 A，就 B (Chỉ cần A thì B)", explain: "Điều kiện đủ: hễ có A là sẽ đạt B.", example: "只要努力学习，成绩就会提高。— Chỉ cần chăm học thì điểm sẽ tăng.", note: "Phía sau luôn đi với 就." },
          { formula: "只有 A，才 B (Chỉ có A mới B)", explain: "Điều kiện cần và duy nhất: không có A thì không có B.", example: "只有坚持练习，才能说好汉语。— Chỉ có kiên trì luyện tập mới nói tốt được tiếng Trung.", note: "Phía sau bắt buộc đi với 才 (không dùng 就)." },
          { formula: "不仅 A，而且 B (Không những A mà còn B)", explain: "Biểu thị tầng nghĩa tăng tiến.", example: "他不仅聪明，而且非常努力。— Anh ấy không những thông minh mà còn rất nỗ lực.", note: "Nếu hai vế cùng chủ ngữ, 不仅 đặt sau chủ ngữ." }
        ],
        writing: [
          { char: "坚", pinyin: "jiān", strokes: "7 nét", tip: "Dưới là bộ Thổ (土) → nền đất vững chãi, kiên định.", order: "Sổ → Sổ → Ngang phẩy → Chấm → Ngang → Sổ → Ngang" },
          { char: "持", pinyin: "chí", strokes: "9 nét", tip: "Bộ Tài gẩy (扌) chỉ bàn tay nắm giữ bền bỉ → Duy trì, kiên trì.", order: "Ngang → Sổ móc → Hất → Ngang → Sổ → Ngang → Ngang → Sổ móc → Chấm" },
          { char: "改", pinyin: "gǎi", strokes: "7 nét", tip: "Chữ 己 + bộ Phộc (攵 - gõ nhẹ) → sửa chữa, thay đổi.", order: "Ngang gập → Ngang → Sổ cong móc → Phẩy → Ngang → Phẩy → Mác" }
        ],
        quiz: [
          { q: "Điền đúng cặp liên từ: 只有多听多说，___ 能学好外语。", options: ["就", "才", "却", "也"], answer: 1 },
          { q: "Từ '经验 (jīngyàn)' có nghĩa là gì?", options: ["Hiệu suất", "Kinh nghiệm", "Khích lệ", "Phụ trách"], answer: 1 },
          { q: "Cụm '负责项目' nghĩa là gì?", options: ["Thay đổi dự án", "Phụ trách dự án", "Tôn trọng dự án", "Hoàn thành dự án"], answer: 1 },
          { q: "Chọn từ thích hợp: 他不仅会说英语，___ 会说汉语。", options: ["但是", "所以", "而且", "虽然"], answer: 2 }
        ]
      },
      {
        level: 5, code: "HSK 5", tier: "advanced", tierName: "Cao cấp",
        wordsCount: "2.500 từ", lessonsCount: "36 bài", duration: "14–16 tuần",
        goal: "Đọc báo chí Trung Quốc, xem phim không phụ đề, sử dụng thành ngữ 4 chữ và viết luận.",
        lessonTitle: "HSK 5: Thành ngữ 4 chữ & Cấu trúc văn viết sắc bén",
        lessonDesc: "Nâng tầm diễn đạt học thuật và tự nhiên như người bản xứ trình độ cao.",
        vocab: [
          { hanzi: "体会", pinyin: "tǐ huì", tones: [3,4], radical: "亻(Nhân) + 人", meaning: "Thấu hiểu, chiêm nghiệm", example: "读完这本书，我深有体会。", exPinyin: "Dú wán zhè běn shū, wǒ shēn yǒu tǐhuì.", exViet: "Đọc xong cuốn sách này, tôi thấm thía sâu sắc." },
          { hanzi: "专心致志", pinyin: "zhuān xīn zhì zhì", tones: [1,1,4,4], radical: "Thành ngữ", meaning: "Chuyên tâm nhất trí", example: "做事要专心致志。", exPinyin: "Zuòshì yào zhuānxīn-zhìzhì.", exViet: "Làm việc phải chuyên tâm nhất trí." },
          { hanzi: "启发", pinyin: "qǐ fā", tones: [3,1], radical: "口(Khẩu) + 癶", meaning: "Gợi mở, truyền cảm hứng", example: "他的演讲给了我很大启发。", exPinyin: "Tā de yǎnjiǎng gěi le wǒ hěn dà qǐfā.", exViet: "Bài diễn thuyết của anh ấy đã gợi mở cho tôi rất nhiều." },
          { hanzi: "趋势", pinyin: "qū shì", tones: [1,4], radical: "走(Tẩu) + 力(Lực)", meaning: "Xu hướng, xu thế", example: "线上学习已经成为一种趋势。", exPinyin: "Xiànshàng xuéxí yǐjīng chéngwéi yì zhǒng qūshì.", exViet: "Học trực tuyến đã trở thành một xu thế." },
          { hanzi: "克服", pinyin: "kè fú", tones: [4,2], radical: "十 + 月(Nguyệt)", meaning: "Khắc phục, vượt qua", example: "我们要勇敢克服困难。", exPinyin: "Wǒmen yào yǒnggǎn kèfú kùnnan.", exViet: "Chúng ta cần dũng cảm vượt qua khó khăn." },
          { hanzi: "珍惜", pinyin: "zhēn xī", tones: [1,1], radical: "王(Ngọc) + 忄(Tâm)", meaning: "Trân trọng, quý trọng", example: "请珍惜眼前的机会。", exPinyin: "Qǐng zhēnxī yǎnqián de jīhuì.", exViet: "Hãy trân trọng cơ hội trước mắt." }
        ],
        grammar: [
          { formula: "与其 A，不如 B (Thà A chi bằng B)", explain: "So sánh hai phương án và khẳng định phương án B tốt hơn hẳn.", example: "与其抱怨，不如立刻行动。— Thay vì than vãn, chi bằng lập tức hành động.", note: "Rất đắt giá trong bài thi viết HSK 5." },
          { formula: "无论 + Từ hỏi ... 都 ... (Bất kể ... đều ...)", explain: "Khẳng định kết quả không đổi trong mọi tình huống.", example: "无论遇到什么困难，我都不会放弃。— Bất kể gặp khó khăn gì, tôi cũng không bỏ cuộc.", note: "Mệnh đề sau无论 phải chứa từ phiếm chỉ hoặc lựa chọn A还是B." },
          { formula: "连 + A + 也/都 + Không/Có (Ngay cả A cũng...)", explain: "Cấu trúc đảo ngữ nhấn mạnh mức độ cực đoan.", example: "这个问题太简单了，连小孩儿都知道。— Câu này dễ quá, đến trẻ con cũng biết.", note: "Thường mang sắc thái nhấn mạnh ngạc nhiên." }
        ],
        writing: [
          { char: "体", pinyin: "tǐ", strokes: "7 nét", tip: "Người (亻) dựa vào gốc (本) → cơ thể, bản thể.", order: "Phẩy → Sổ → Ngang → Sổ → Phẩy → Mác → Ngang" },
          { char: "会", pinyin: "huì", strokes: "6 nét", tip: "Mái nhà (人) hội tụ mây (云) → Hội họp, thấu hiểu, biết làm.", order: "Phẩy → Mác → Ngang → Ngang → Phẩy gập → Chấm" },
          { char: "志", pinyin: "zhì", strokes: "7 nét", tip: "Kẻ sĩ (士) mang tấm lòng (心) → Ý chí, chí hướng.", order: "Ngang → Sổ → Ngang → Chấm → Nằm móc → Chấm → Chấm" }
        ],
        quiz: [
          { q: "Thành ngữ '专心致志' diễn tả điều gì?", options: ["Mất tập trung", "Tập trung cao độ, hết lòng", "Nản chí", "Vội vã"], answer: 1 },
          { q: "Hoàn thành câu: 与其在这里等，___ 自己想办法。", options: ["不如", "但是", "所以", "而且"], answer: 0 },
          { q: "Từ '克服 (kèfú)' nghĩa là gì?", options: ["Trân trọng", "Khắc phục", "Xu hướng", "Gợi mở"], answer: 1 },
          { q: "Điền từ đúng: 无论天气多冷，他 ___ 坚持跑步。", options: ["就", "都", "才", "而"], answer: 1 }
        ]
      },
      {
        level: 6, code: "HSK 6", tier: "advanced", tierName: "Cao cấp",
        wordsCount: "5.000+ từ", lessonsCount: "40 bài", duration: "16–20 tuần",
        goal: "Đàm phán thương mại, đọc văn học/kinh tế chuyên sâu và biểu đạt tinh tế bậc nhất.",
        lessonTitle: "HSK 6: Ngôn ngữ kinh tế, đổi mới & Thành ngữ tinh hoa",
        lessonDesc: "Làm chủ từ vựng trừu tượng và các liên từ lập luận cấp độ C1-C2.",
        vocab: [
          { hanzi: "与时俱进", pinyin: "yǔ shí jù jìn", tones: [3,2,4,4], radical: "Thành ngữ", meaning: "Tiến bộ cùng thời đại", example: "企业必须与时俱进。", exPinyin: "Qǐyè bìxū yǔshí-jùjìn.", exViet: "Doanh nghiệp bắt buộc phải bắt kịp thời đại." },
          { hanzi: "潜移默化", pinyin: "qián yí mò huà", tones: [2,2,4,4], radical: "Thành ngữ", meaning: "Mưa dầm thấm lâu (ảnh hưởng âm thầm)", example: "环境能潜移默化地影响人。", exPinyin: "Huánjìng néng qiányí-mòhuà de yǐngxiǎng rén.", exViet: "Môi trường có thể ảnh hưởng âm thầm tới con người." },
          { hanzi: "精益求精", pinyin: "jīng yì qiú jīng", tones: [1,4,2,1], radical: "Thành ngữ", meaning: "Đã tốt lại càng muốn tốt hơn", example: "工匠精神就是精益求精。", exPinyin: "Gōngjiàng jīngshén jiùshì jīngyì-qiújīng.", exViet: "Tinh thần nghệ nhân chính là không ngừng hoàn thiện." },
          { hanzi: "统筹", pinyin: "tǒng chóu", tones: [3,2], radical: "纟(Mịch) + 竹(Trúc)", meaning: "Điều phối tổng thể, hoạch định", example: "我们需要统筹全局资源。", exPinyin: "Wǒmen xūyào tǒngchóu quánjú zīyuán.", exViet: "Chúng ta cần điều phối tổng thể nguồn lực." },
          { hanzi: "突破", pinyin: "tū pò", tones: [1,4], radical: "穴(Huyệt) + 石(Thạch)", meaning: "Đột phá", example: "人工智能取得了重大突破。", exPinyin: "Réngōng zhìnéng qǔdé le zhòngdà tūpò.", exViet: "Trí tuệ nhân tạo đã đạt được bước đột phá lớn." },
          { hanzi: "韧性", pinyin: "rèn xìng", tones: [4,4], radical: "韦(Vi) + 忄(Tâm)", meaning: "Sự bền bỉ, dẻo dai (resilience)", example: "面对危机时，韧性至关重要。", exPinyin: "Miànduì wēijī shí, rènxìng zhìguān zhòngyào.", exViet: "Khi đối mặt khủng hoảng, sự bền bỉ là tối quan trọng." }
        ],
        grammar: [
          { formula: "不仅如此，... (Không chỉ dừng lại ở đó, ...)", explain: "Mở rộng luận điểm trong văn viết trang trọng hoặc thuyết trình.", example: "AI能纠正发音，不仅如此，它还能模拟真实对话。", note: "Thường đứng đầu vế câu thứ hai sau dấu phẩy." },
          { formula: "鉴于 + Nguyên nhân/Bối cảnh，... (Xét thấy...)", explain: "Văn phong hành chính/học thuật chỉ căn cứ đưa ra quyết định.", example: "鉴于市场变化，公司决定调整战略。— Xét thấy thị trường biến động, công ty quyết định điều chỉnh chiến lược.", note: "Mang sắc thái trang trọng cao." },
          { formula: "归根结底 (Quy căn kết để — Suy cho cùng)", explain: "Chốt lại bản chất cốt lõi của một vấn đề phức tạp.", example: "成功归根结底在于坚持。— Thành công suy cho cùng nằm ở sự kiên trì.", note: "Rất hay dùng để kết bài luận HSK 6." }
        ],
        writing: [
          { char: "潜", pinyin: "qián", strokes: "15 nét", tip: "Bộ Thủy (氵) chỉ nước + chữ 替 → lặn sâu dưới nước, ẩn tàng.", order: "Ba chấm thủy → Phần 替 từ trên xuống" },
          { char: "破", pinyin: "pò", strokes: "10 nét", tip: "Bộ Thạch (石 - đá) + chữ Bì (皮 - da) → đập vỡ đá, đột phá.", order: "Ngang → Phẩy → Khẩu → Phần 皮" },
          { char: "韧", pinyin: "rèn", strokes: "7 nét", tip: "Bộ Vi (韦 - da thuộc mềm) + Đao (刀) → da mềm dai cắt không đứt = bền bỉ.", order: "Phần 韦 → Phần 刃" }
        ],
        quiz: [
          { q: "Thành ngữ '精益求精' mang ý nghĩa gì?", options: ["Làm qua loa cho xong", "Đã giỏi lại càng muốn tinh thông hơn", "Bỏ dở giữa chừng", "Thích khoe khoang"], answer: 1 },
          { q: "Cụm từ '归根结底' dùng khi nào?", options: ["Khi bắt đầu chào hỏi", "Khi chốt lại bản chất cốt lõi vấn đề", "Khi xin lỗi", "Khi hỏi đường"], answer: 1 },
          { q: "Từ '突破 (tūpò)' nghĩa là gì?", options: ["Điều phối", "Đột phá", "Bền bỉ", "Thất bại"], answer: 1 },
          { q: "Chọn liên từ trang trọng: ___ 目前情况特殊，会议改期举行。", options: ["鉴于", "与其", "哪怕", "尽管"], answer: 0 }
        ]
      }
    ];

    // ==================== 2. TRẠNG THÁI & LOCALSTORAGE ====================
    const DEFAULT_USER = {
      isLoggedIn: false,
      name: "Nguyễn Minh Anh",
      email: "hocvien@quangphu.vn",
      emailVerified: true,
      phone: "0987654321",
      phoneVerified: false,
      linkedSocials: { Google: true, Facebook: false, Zalo: false, Apple: false },
      mfaEnabled: false,
      mfaMethod: "totp",
      backupCodes: ["QP84-2910", "QP31-7742", "QP90-5518", "QP12-6034"],
      sessions: [
        { id: 1, device: "Chrome trên Windows 11", location: "Hà Nội, Việt Nam", time: "Đang hoạt động", current: true },
        { id: 2, device: "Safari trên iPhone 15", location: "TP.HCM, Việt Nam", time: "2 giờ trước", current: false }
      ]
    };

    const DEFAULT_REVIEWS = [
      { id: 1, name: "Trần Bảo Ngọc", category: "Nội dung HSK & Từ vựng", rating: 5, comment: "Từ vựng phân cấp từ HSK 1 đến 6 rất rõ ràng, có màu phân biệt 4 thanh điệu nên đọc Pinyin cực kỳ dễ nhớ!", date: "Hôm qua" },
      { id: 2, name: "Lê Hoàng Nam", category: "Bảng tập viết chữ Hán", rating: 5, comment: "Thích nhất phần tập viết trên ô Điền tự cách và có cô Tiểu Hoa AI giải thích bộ thủ ngay bên cạnh.", date: "2 ngày trước" },
      { id: 3, name: "Phạm Thu Hà", category: "Giao diện & Bảo mật 2FA", rating: 5, comment: "Bật tắt sáng tối linh hoạt, học ban đêm không bị chói mắt. Lại có bảo mật 2FA rất yên tâm.", date: "3 ngày trước" }
    ];

    const todayKey = new Date().toISOString().slice(0, 10);

    let state = {
      activeLevel: 1,
      activeTab: "vocab",
      activeWriteIdx: 0,
      showWriteGuide: true,
      filterTier: "all",
      theme: localStorage.getItem("quangphu_theme") || "light",
      user: JSON.parse(localStorage.getItem("quangphu_user")) || DEFAULT_USER,
      progress: JSON.parse(localStorage.getItem("quangphu_progress")) || { 1: 45, 2: 20, 3: 10, 4: 0, 5: 0, 6: 0 },
      streak: Number(localStorage.getItem("quangphu_streak")) || 1,
      lastDailyDate: localStorage.getItem("quangphu_daily_date") || "",
      geminiKey: localStorage.getItem("quangphu_gemini_key") || "",
      reports: JSON.parse(localStorage.getItem("quangphu_reports")) || [],
      reviews: JSON.parse(localStorage.getItem("quangphu_reviews")) || DEFAULT_REVIEWS,
      selectedRating: 5,
      authMode: "login",
      securityTab: "profile",
      chatHistory: [
        { role: "ai", text: "你好 (Nǐ hǎo)! Chào mừng bạn đến với **Tiếng Trung Quang Phú**!\nMình là **Cô Tiểu Hoa (Gia sư AI)**. Bạn có thể hỏi nghĩa hoặc bộ thủ của bất kỳ từ nào, gửi câu tiếng Trung để mình phân tích ngữ pháp, hoặc luyện hội thoại ngay nhé!" }
      ]
    };

    function saveState() {
      localStorage.setItem("quangphu_user", JSON.stringify(state.user));
      localStorage.setItem("quangphu_progress", JSON.stringify(state.progress));
      localStorage.setItem("quangphu_reports", JSON.stringify(state.reports));
      localStorage.setItem("quangphu_reviews", JSON.stringify(state.reviews));
      localStorage.setItem("quangphu_streak", String(state.streak));
      localStorage.setItem("quangphu_daily_date", state.lastDailyDate);
    }

    // ==================== 3. SÁNG / TỐI & TIỆN ÍCH ====================
    function applyTheme() {
      const htmlEl = document.documentElement;
      const btn = document.getElementById("theme-toggle-btn");
      if (state.theme === "dark") {
        htmlEl.classList.add("dark");
        btn.innerHTML = `☀️ <span class="hidden sm:inline">Sáng</span>`;
      } else {
        htmlEl.classList.remove("dark");
        btn.innerHTML = `🌙 <span class="hidden sm:inline">Tối</span>`;
      }
      const canvas = document.getElementById("writing-canvas");
      if (canvas) {
        canvas.getContext("2d").strokeStyle = state.theme === "dark" ? "#F8FAFC" : "#1E293B";
      }
    }

    function toggleTheme() {
      state.theme = state.theme === "light" ? "dark" : "light";
      localStorage.setItem("quangphu_theme", state.theme);
      applyTheme();
      showToast(state.theme === "dark" ? "Đã chuyển sang chế độ Tối dịu mắt" : "Đã chuyển sang chế độ Sáng tươi mới", "info");
    }

    function showToast(message, type = "success") {
      const container = document.getElementById("toast-container");
      const colors = { success: "bg-emerald-600 text-white", error: "bg-rose-600 text-white", info: "bg-slate-800 text-white", warning: "bg-amber-500 text-white" };
      const el = document.createElement("div");
      el.className = `${colors[type] || colors.info} px-4 py-3 rounded-xl shadow-lg text-xs sm:text-sm font-semibold`;
      el.textContent = message;
      container.appendChild(el);
      setTimeout(() => el.remove(), 3400);
    }

    function speakChinese(text) {
      if (!("speechSynthesis" in window)) return showToast("Trình duyệt không hỗ trợ đọc giọng nói.", "warning");
      window.speechSynthesis.cancel();
      const utter = new SpeechSynthesisUtterance(text);
      utter.lang = "zh-CN";
      utter.rate = 0.85;
      window.speechSynthesis.speak(utter);
    }

    function renderColoredPinyin(pinyin, tones) {
      if (!pinyin) return "";
      return pinyin.split(" ").map((p, idx) => {
        const t = (tones && tones[idx] !== undefined) ? tones[idx] : 0;
        return `<span class="tone-${t} font-semibold">${p}</span>`;
      }).join(" ");
    }

    function maskEmail(e) { const [u, d] = e.split("@"); return d ? u.slice(0,2) + "***@" + d : e; }
    function maskPhone(p) { return (!p || p.length < 7) ? "Chưa có" : p.slice(0,3) + "****" + p.slice(-3); }

    // ==================== 4. HEADER & LỘ TRÌNH HSK ====================
    function renderHeaderAuth() {
      const container = document.getElementById("header-auth-area");
      if (state.user.isLoggedIn) {
        container.innerHTML = `
          <button onclick="openSecurityModal('profile')" class="flex items-center gap-2 pl-1.5 pr-3 py-1 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 transition">
            <div class="w-7 h-7 rounded-lg bg-rose-600 text-white font-bold text-xs flex items-center justify-center">${state.user.name.trim().slice(-1).toUpperCase()}</div>
            <span class="text-xs font-bold text-slate-800 max-w-[90px] truncate">${state.user.name}</span>
          </button>
          <button onclick="logoutUser()" class="px-2.5 py-2 rounded-xl text-xs font-bold text-slate-500 hover:text-rose-600">Thoát</button>
        `;
      } else {
        container.innerHTML = `
          <button onclick="openAuthModal('login')" class="px-3 py-2 rounded-xl text-xs font-bold text-slate-700 hover:bg-slate-100">Đăng nhập</button>
          <button onclick="openAuthModal('register')" class="px-3.5 py-2 rounded-xl text-xs font-bold bg-rose-600 hover:bg-rose-700 text-white">Đăng ký</button>
        `;
      }
    }

    function filterLevels(tier) {
      state.filterTier = tier;
      ["all", "beginner", "intermediate", "advanced"].forEach(t => {
        document.getElementById(`filter-${t}`).className = t === tier
          ? "px-3.5 py-2 rounded-lg bg-rose-600 text-white transition"
          : "px-3.5 py-2 rounded-lg text-slate-600 hover:text-slate-900 transition";
      });
      renderHSKCards();
    }

    function renderHSKCards() {
      const grid = document.getElementById("hsk-cards-grid");
      const items = HSK_DATA.filter(x => state.filterTier === "all" || x.tier === state.filterTier);
      grid.innerHTML = items.map(item => {
        const isActive = item.level === state.activeLevel;
        const pct = state.progress[item.level] || 0;
        const badge = item.tier === "beginner" ? "bg-amber-500/10 text-amber-600 border-amber-300" : item.tier === "intermediate" ? "bg-teal-500/10 text-teal-600 border-teal-300" : "bg-indigo-500/10 text-indigo-600 border-indigo-300";
        return `
          <div onclick="selectLevel(${item.level})" class="cursor-pointer bg-white rounded-2xl p-5 border-2 ${isActive ? 'border-rose-500 ring-4 ring-rose-500/10' : 'border-slate-200 hover:border-slate-300'} shadow-sm transition flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between gap-2 mb-2.5">
                <span class="px-3 py-1 rounded-xl bg-slate-900 text-white text-xs font-extrabold">${item.code}</span>
                <span class="px-2.5 py-1 rounded-full border text-[11px] font-bold ${badge}">${item.tierName}</span>
              </div>
              <h3 class="font-bold text-slate-900 text-base">${item.lessonTitle}</h3>
              <p class="text-xs text-slate-600 mt-1.5">${item.goal}</p>
              <div class="grid grid-cols-3 gap-2 mt-3.5 py-2 px-2.5 bg-slate-50 rounded-xl text-[11px] font-semibold text-slate-700">
                <div>📚 ${item.wordsCount}</div>
                <div>✍️ ${item.writing.length} chữ</div>
                <div>⏱️ ${item.duration}</div>
              </div>
            </div>
            <div class="mt-3.5">
              <div class="flex justify-between text-[11px] font-bold text-slate-500 mb-1"><span>Tiến độ</span><span class="text-rose-600">${pct}%</span></div>
              <div class="h-2 bg-slate-100 rounded-full overflow-hidden"><div class="h-full bg-gradient-to-r from-rose-500 to-amber-400 rounded-full" style="width:${pct}%"></div></div>
            </div>
          </div>
        `;
      }).join("");
    }

    function selectLevel(level) {
      state.activeLevel = level;
      state.activeWriteIdx = 0;
      renderHSKCards();
      renderLessonContent();
      document.getElementById("workspace").scrollIntoView({ behavior: "smooth", block: "start" });
    }

    function handleQuickSearch(query) {
      const box = document.getElementById("quick-search-results");
      const q = query.trim().toLowerCase();
      if (!q) { box.classList.add("hidden"); return; }
      const matches = [];
      HSK_DATA.forEach(lvl => lvl.vocab.forEach(v => {
        if (v.hanzi.includes(q) || v.pinyin.toLowerCase().includes(q) || v.meaning.toLowerCase().includes(q)) {
          matches.push({ ...v, hsk: lvl.code, levelNum: lvl.level });
        }
      }));
      box.classList.remove("hidden");
      if (!matches.length) {
        box.innerHTML = `<div class="p-4 text-xs text-slate-500">Chưa có trong từ điển nhanh. Bấm hỏi <strong>Cô Tiểu Hoa AI</strong> ở khung bên dưới!</div>`;
        return;
      }
      box.innerHTML = matches.map(m => `
        <div class="p-3 hover:bg-rose-500/10 flex items-center justify-between gap-3 cursor-pointer" onclick="selectLevel(${m.levelNum}); document.getElementById('quick-search-results').classList.add('hidden');">
          <div>
            <div class="flex items-center gap-2"><span class="hanzi text-xl font-bold text-slate-900">${m.hanzi}</span><span class="text-xs font-bold text-rose-600">[${m.pinyin}]</span><span class="text-[10px] px-2 py-0.5 rounded bg-slate-100 font-bold">${m.hsk}</span></div>
            <div class="text-xs text-slate-600">${m.meaning} · Bộ: ${m.radical}</div>
          </div>
          <button type="button" onclick="event.stopPropagation(); speakChinese('${m.hanzi}')" class="px-2.5 py-1.5 rounded-lg bg-slate-100 text-xs font-bold">🔊</button>
        </div>
      `).join("");
    }

    // ==================== 5. NỘI DUNG BÀI HỌC + TẬP VIẾT + BÀI TẬP MỖI NGÀY ====================
    function switchLessonTab(tab) {
      state.activeTab = tab;
      ["vocab", "grammar", "writing", "quiz", "daily"].forEach(t => {
        const btn = document.getElementById(`tab-btn-${t}`);
        if (t === tab) {
          btn.className = t === "daily"
            ? "px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-amber-500 text-white transition"
            : "px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-rose-600 text-white transition";
        } else {
          btn.className = t === "daily"
            ? "px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-amber-500/15 text-amber-600 transition"
            : "px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-slate-100 text-slate-700 transition";
        }
      });
      renderLessonContent();
    }

    function getDailyQuestions() {
      let seed = 0;
      for (let i = 0; i < todayKey.length; i++) seed += todayKey.charCodeAt(i) * (i + 1);
      const pool = [];
      HSK_DATA.forEach(lvl => {
        lvl.vocab.forEach(v => {
          const wrongOpts = HSK_DATA.flatMap(x => x.vocab).filter(w => w.hanzi !== v.hanzi).map(w => w.meaning);
          const pick3 = [
            wrongOpts[(seed + lvl.level) % wrongOpts.length],
            wrongOpts[(seed + lvl.level * 3 + 5) % wrongOpts.length],
            wrongOpts[(seed + lvl.level * 7 + 11) % wrongOpts.length]
          ];
          const pos = (seed + v.hanzi.charCodeAt(0)) % 4;
          const opts = [...pick3];
          opts.splice(pos, 0, v.meaning);
          pool.push({
            hsk: lvl.code,
            q: `Từ "${v.hanzi}" (${v.pinyin}) có nghĩa tiếng Việt là gì?`,
            options: opts,
            answer: pos,
            hanzi: v.hanzi
          });
        });
      });
      const daily = [];
      for (let i = 0; i < 5; i++) {
        daily.push(pool[(seed * (i + 2) + i * 7) % pool.length]);
      }
      return daily;
    }

    function renderLessonContent() {
      const lesson = HSK_DATA.find(x => x.level === state.activeLevel) || HSK_DATA[0];
      const showPinyin = document.getElementById("toggle-pinyin").checked;
      document.getElementById("active-level-badge").textContent = lesson.code;
      document.getElementById("active-tier-badge").textContent = lesson.tierName;
      document.getElementById("active-lesson-title").textContent = lesson.lessonTitle;
      document.getElementById("active-lesson-desc").textContent = lesson.lessonDesc;

      const container = document.getElementById("lesson-tab-content");

      if (state.activeTab === "vocab") {
        container.innerHTML = `<div class="space-y-3.5">` + lesson.vocab.map((v, idx) => `
          <div class="p-4 rounded-2xl border border-slate-200 bg-slate-50/60 hover:shadow-sm transition">
            <div class="flex flex-wrap items-start justify-between gap-2">
              <div>
                <div class="flex items-baseline gap-3">
                  <span class="hanzi text-3xl font-bold text-slate-900">${v.hanzi}</span>
                  ${showPinyin ? `<span class="text-base">${renderColoredPinyin(v.pinyin, v.tones)}</span>` : ""}
                </div>
                <div class="text-sm font-bold text-slate-800 mt-1">${v.meaning}</div>
                <div class="text-xs text-slate-500">Bộ thủ: <span class="font-semibold text-slate-700">${v.radical}</span></div>
              </div>
              <div class="flex gap-1.5">
                <button onclick="speakVocab(${lesson.level}, ${idx})" class="px-3 py-1.5 rounded-xl bg-white border border-slate-200 text-xs font-bold text-slate-700">🔊 Nghe</button>
                <button onclick="askAIVocab(${lesson.level}, ${idx})" class="px-3 py-1.5 rounded-xl bg-teal-500/15 text-xs font-bold text-teal-600">🤖 Hỏi AI</button>
              </div>
            </div>
            <div class="mt-2.5 pt-2.5 border-t border-slate-200 flex items-center justify-between gap-2">
              <div class="text-xs space-y-0.5">
                <div class="hanzi font-semibold text-slate-900 text-sm">${v.example}</div>
                ${showPinyin ? `<div class="text-rose-600 font-medium">${v.exPinyin}</div>` : ""}
                <div class="text-slate-600">👉 ${v.exViet}</div>
              </div>
              <button onclick="speakVocabExample(${lesson.level}, ${idx})" class="shrink-0 px-2.5 py-1.5 rounded-lg bg-slate-100 text-xs font-bold text-slate-700">🔊 Câu</button>
            </div>
          </div>
        `).join("") + `</div>`;
      } else if (state.activeTab === "grammar") {
        container.innerHTML = `<div class="space-y-4">` + lesson.grammar.map((g, i) => `
          <div class="p-5 rounded-2xl border border-slate-200 bg-slate-50/60 space-y-2.5">
            <span class="inline-block px-3 py-1 rounded-lg bg-amber-500/15 text-amber-600 text-xs font-extrabold">Ngữ pháp ${i + 1}</span>
            <div class="text-base sm:text-lg font-extrabold text-slate-900">${g.formula}</div>
            <p class="text-sm text-slate-700">${g.explain}</p>
            <div class="p-3 rounded-xl bg-white border border-slate-200 text-sm font-semibold text-slate-900">💡 Ví dụ: ${g.example}</div>
            <div class="text-xs text-rose-600 bg-rose-500/10 px-3 py-2 rounded-xl">⚠️ <strong>Lưu ý:</strong> ${g.note}</div>
          </div>
        `).join("") + `</div>`;
      } else if (state.activeTab === "writing") {
        const wList = lesson.writing;
        const w = wList[state.activeWriteIdx] || wList[0];
        container.innerHTML = `
          <div class="space-y-4">
            <div class="flex flex-wrap items-center gap-2">
              <span class="text-xs font-bold text-slate-500">Chọn chữ tập viết (${lesson.code}):</span>
              ${wList.map((item, idx) => `
                <button onclick="state.activeWriteIdx=${idx}; renderLessonContent();" class="hanzi px-3.5 py-1.5 rounded-xl text-lg font-bold border-2 ${idx === state.activeWriteIdx ? 'border-rose-500 bg-rose-500/10 text-rose-600' : 'border-slate-200 bg-white text-slate-800'}">${item.char}</button>
              `).join("")}
            </div>
            <div class="grid sm:grid-cols-12 gap-5 items-center p-4 rounded-2xl border border-slate-200 bg-slate-50/60">
              <div class="sm:col-span-5 flex flex-col items-center gap-2">
                <div class="relative w-[220px] h-[220px] rounded-2xl border-2 border-rose-400 bg-white tianzige overflow-hidden shadow-xs">
                  <div id="canvas-watermark" class="${state.showWriteGuide ? '' : 'hidden'} absolute inset-0 flex items-center justify-center hanzi text-[145px] font-bold text-slate-400/25 pointer-events-none select-none">${w.char}</div>
                  <canvas id="writing-canvas" width="220" height="220" class="relative z-10 cursor-crosshair w-full h-full"></canvas>
                </div>
                <div class="flex flex-wrap justify-center gap-1.5 text-xs font-bold">
                  <button type="button" onclick="clearWritingCanvas()" class="px-3 py-1.5 rounded-lg bg-rose-600 text-white">Xóa viết lại</button>
                  <button type="button" onclick="state.showWriteGuide=!state.showWriteGuide; renderLessonContent();" class="px-3 py-1.5 rounded-lg bg-slate-200 text-slate-800">${state.showWriteGuide ? 'Ẩn chữ mờ' : 'Hiện chữ mờ'}</button>
                </div>
              </div>
              <div class="sm:col-span-7 space-y-2.5 text-sm">
                <div class="flex items-center gap-2.5">
                  <span class="hanzi text-4xl font-bold text-slate-900">${w.char}</span>
                  <span class="text-base font-bold text-rose-600">(${w.pinyin})</span>
                  <span class="px-2.5 py-0.5 rounded-lg bg-slate-200 text-xs font-bold text-slate-800">${w.strokes}</span>
                  <button type="button" onclick="speakChinese('${w.char}')" class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 text-xs font-bold">🔊 Nghe</button>
                </div>
                <div class="p-3 rounded-xl bg-white border border-slate-200 text-xs sm:text-sm">
                  <strong class="text-teal-600">🧩 Mẹo chiết tự nhớ lâu:</strong><br/>${w.tip}
                </div>
                <div class="p-3 rounded-xl bg-white border border-slate-200 text-xs">
                  <strong>✍️ Thứ tự viết nét chuẩn:</strong><br/>${w.order}
                </div>
                <p class="text-[11px] text-slate-500">* Dùng chuột hoặc ngón tay vẽ trực tiếp vào ô vuông bên trái để luyện nét!</p>
              </div>
            </div>
          </div>
        `;
        initWritingCanvas();
      } else if (state.activeTab === "quiz") {
        container.innerHTML = `
          <form onsubmit="submitLessonQuiz(event)" class="space-y-3.5">
            ${lesson.quiz.map((q, qi) => `
              <div class="p-4 rounded-2xl border border-slate-200 bg-slate-50/50 space-y-2">
                <div class="font-bold text-sm text-slate-900">Câu ${qi + 1}: ${q.q}</div>
                <div class="grid sm:grid-cols-2 gap-2">
                  ${q.options.map((opt, oi) => `
                    <label class="flex items-center gap-2 p-2.5 rounded-xl bg-white border border-slate-200 hover:border-rose-400 cursor-pointer text-xs sm:text-sm font-medium">
                      <input type="radio" name="quiz-${qi}" value="${oi}" required class="accent-rose-600" />
                      <span>${opt}</span>
                    </label>
                  `).join("")}
                </div>
              </div>
            `).join("")}
            <button type="submit" class="px-5 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm">Chấm điểm ${lesson.code}</button>
            <div id="quiz-result-box" class="hidden p-4 rounded-xl text-sm font-bold"></div>
          </form>
        `;
      } else if (state.activeTab === "daily") {
        const dailyQs = getDailyQuestions();
        const doneToday = state.lastDailyDate === todayKey;
        container.innerHTML = `
          <div class="space-y-4">
            <div class="p-4 rounded-2xl bg-amber-500/10 border border-amber-300 flex flex-wrap items-center justify-between gap-2">
              <div>
                <div class="font-extrabold text-sm text-amber-700">🔥 Thử thách Tiếng Trung ngày ${todayKey}</div>
                <div class="text-xs text-slate-600">Bộ câu hỏi tự động làm mới mỗi ngày từ toàn bộ kho HSK 1–6.</div>
              </div>
              <span class="px-3 py-1 rounded-full text-xs font-extrabold ${doneToday ? 'bg-emerald-600 text-white' : 'bg-amber-500 text-white'}">
                ${doneToday ? '✓ Đã hoàn thành hôm nay' : 'Chưa làm hôm nay'}
              </span>
            </div>
            <form onsubmit="submitDailyQuiz(event)" class="space-y-3">
              ${dailyQs.map((q, qi) => `
                <div class="p-3.5 rounded-2xl border border-slate-200 bg-slate-50/50 space-y-2">
                  <div class="flex items-center justify-between gap-2">
                    <span class="font-bold text-sm text-slate-900">Câu ${qi + 1} [${q.hsk}]: ${q.q}</span>
                    <button type="button" onclick="speakChinese('${q.hanzi}')" class="px-2 py-1 rounded-lg bg-white border border-slate-200 text-xs font-bold">🔊</button>
                  </div>
                  <div class="grid sm:grid-cols-2 gap-2">
                    ${q.options.map((opt, oi) => `
                      <label class="flex items-center gap-2 p-2.5 rounded-xl bg-white border border-slate-200 cursor-pointer text-xs sm:text-sm font-medium">
                        <input type="radio" name="daily-${qi}" value="${oi}" required class="accent-amber-500" />
                        <span>${opt}</span>
                      </label>
                    `).join("")}
                  </div>
                </div>
              `).join("")}
              <button type="submit" class="px-5 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-white font-bold text-sm">Nộp bài tập hôm nay</button>
              <div id="daily-result-box" class="hidden p-4 rounded-xl text-sm font-bold"></div>
            </form>
          </div>
        `;
      }
    }

    function speakVocab(lvl, idx) { const v = HSK_DATA.find(x => x.level === lvl)?.vocab[idx]; if (v) speakChinese(v.hanzi); }
    function speakVocabExample(lvl, idx) { const v = HSK_DATA.find(x => x.level === lvl)?.vocab[idx]; if (v) speakChinese(v.example); }
    function askAIVocab(lvl, idx) {
      const v = HSK_DATA.find(x => x.level === lvl)?.vocab[idx];
      if (v) sendQuickAI(`Giải thích chi tiết từ ${v.hanzi}`);
    }

    function initWritingCanvas() {
      const canvas = document.getElementById("writing-canvas");
      if (!canvas) return;
      const ctx = canvas.getContext("2d");
      ctx.lineWidth = 7;
      ctx.lineCap = "round";
      ctx.lineJoin = "round";
      ctx.strokeStyle = state.theme === "dark" ? "#F8FAFC" : "#1E293B";

      let drawing = false;
      function getPos(e) {
        const r = canvas.getBoundingClientRect();
        return { x: (e.clientX - r.left) * (canvas.width / r.width), y: (e.clientY - r.top) * (canvas.height / r.height) };
      }
      canvas.onpointerdown = e => {
        drawing = true;
        canvas.setPointerCapture(e.pointerId);
        const p = getPos(e);
        ctx.beginPath();
        ctx.moveTo(p.x, p.y);
      };
      canvas.onpointermove = e => {
        if (!drawing) return;
        const p = getPos(e);
        ctx.lineTo(p.x, p.y);
        ctx.stroke();
      };
      canvas.onpointerup = () => { drawing = false; };
      canvas.onpointercancel = () => { drawing = false; };
    }

    function clearWritingCanvas() {
      const canvas = document.getElementById("writing-canvas");
      if (canvas) canvas.getContext("2d").clearRect(0, 0, canvas.width, canvas.height);
    }

    function submitLessonQuiz(e) {
      e.preventDefault();
      const lesson = HSK_DATA.find(x => x.level === state.activeLevel);
      let correct = 0;
      lesson.quiz.forEach((q, qi) => {
        const chosen = document.querySelector(`input[name="quiz-${qi}"]:checked`);
        if (chosen && Number(chosen.value) === q.answer) correct++;
      });
      const box = document.getElementById("quiz-result-box");
      box.classList.remove("hidden");
      if (correct === lesson.quiz.length) {
        box.className = "p-4 rounded-xl text-sm font-bold bg-emerald-500/15 text-emerald-600 border border-emerald-300";
        box.textContent = `🎉 Tuyệt vời! Bạn đúng ${correct}/${lesson.quiz.length} câu! (+25% tiến độ ${lesson.code})`;
        state.progress[lesson.level] = Math.min(100, (state.progress[lesson.level] || 0) + 25);
        saveState();
        renderHSKCards();
      } else {
        box.className = "p-4 rounded-xl text-sm font-bold bg-amber-500/15 text-amber-600 border border-amber-300";
        box.textContent = `Bạn đúng ${correct}/${lesson.quiz.length} câu. Ôn lại từ vựng & ngữ pháp rồi làm lại nhé!`;
      }
    }

    function submitDailyQuiz(e) {
      e.preventDefault();
      const qs = getDailyQuestions();
      let correct = 0;
      qs.forEach((q, qi) => {
        const chosen = document.querySelector(`input[name="daily-${qi}"]:checked`);
        if (chosen && Number(chosen.value) === q.answer) correct++;
      });
      const box = document.getElementById("daily-result-box");
      box.classList.remove("hidden");
      if (correct >= 4) {
        if (state.lastDailyDate !== todayKey) {
          state.streak = (state.streak || 0) + 1;
          state.lastDailyDate = todayKey;
          saveState();
          updateStatsUI();
        }
        box.className = "p-4 rounded-xl text-sm font-bold bg-emerald-500/15 text-emerald-600 border border-emerald-300";
        box.textContent = `🔥 Xuất sắc! Bạn đạt ${correct}/${qs.length} câu ngày ${todayKey}! Chuỗi học hiện tại: ${state.streak} ngày.`;
      } else {
        box.className = "p-4 rounded-xl text-sm font-bold bg-amber-500/15 text-amber-600 border border-amber-300";
        box.textContent = `Bạn đạt ${correct}/${qs.length} câu. Đạt từ 4/5 câu trở lên để cộng chuỗi ngày học nhé!`;
      }
    }

    function updateStatsUI() {
      const totalV = HSK_DATA.reduce((sum, l) => sum + l.vocab.length, 0);
      document.getElementById("stat-total-vocab").textContent = `${totalV} Từ lõi`;
      document.getElementById("stat-streak").textContent = `🔥 ${state.streak} ngày`;
      document.getElementById("stat-today-date").textContent = `Đề mới: ${todayKey}`;
    }

    // ==================== 6. GIA SƯ AI THÔNG MINH (CHẠY NGAY + GEMINI THẬT) ====================
    function renderChatMessages() {
      const box = document.getElementById("ai-chat-messages");
      document.getElementById("ai-mode-status").textContent = state.geminiKey
        ? "Chế độ: Kết nối thật Gemini 3.8 Flash"
        : "Chế độ: Gia sư AI thông minh (Hoạt động ngay)";

      box.innerHTML = state.chatHistory.map(m => {
        const formatted = m.text.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>').replace(/\n/g, '<br/>');
        if (m.role === "user") {
          return `<div class="flex justify-end"><div class="max-w-[85%] px-4 py-2.5 rounded-2xl rounded-tr-xs bg-rose-600 text-white text-xs sm:text-sm leading-relaxed">${formatted}</div></div>`;
        }
        return `<div class="flex justify-start gap-2"><div class="w-7 h-7 rounded-full bg-teal-600 text-white flex items-center justify-center text-xs font-bold shrink-0 mt-1">AI</div><div class="max-w-[88%] px-4 py-3 rounded-2xl rounded-tl-xs bg-white border border-slate-200 text-slate-800 text-xs sm:text-sm leading-relaxed">${formatted}</div></div>`;
      }).join("");
      box.scrollTop = box.scrollHeight;
    }

    function sendQuickAI(text) {
      document.getElementById("ai-chat-input").value = text;
      handleSendAI(new Event("submit"));
    }

    async function handleSendAI(e) {
      e.preventDefault();
      const input = document.getElementById("ai-chat-input");
      const text = input.value.trim();
      if (!text) return;
      input.value = "";
      state.chatHistory.push({ role: "user", text });
      renderChatMessages();

      const btn = document.getElementById("ai-send-btn");
      btn.disabled = true; btn.textContent = "...";
      try {
        let reply = "";
        if (state.geminiKey) {
          reply = await callRealGeminiAPI(text);
        } else {
          await new Promise(r => setTimeout(r, 320));
          reply = generateSmartLocalReply(text);
        }
        state.chatHistory.push({ role: "ai", text: reply });
      } catch (err) {
        const fallback = generateSmartLocalReply(text);
        state.chatHistory.push({
          role: "ai",
          text: `⚠️ *(Lỗi kết nối Gemini Key: ${err.message} — Tự động chuyển về Gia sư nội bộ)*\n\n${fallback}`
        });
      } finally {
        btn.disabled = false; btn.textContent = "Gửi";
        renderChatMessages();
      }
    }

    async function callRealGeminiAPI(userPrompt) {
      const lesson = HSK_DATA.find(x => x.level === state.activeLevel);
      const sys = `Bạn là Cô Tiểu Hoa, gia sư tiếng Trung 1-1 tại Tiếng Trung Quang Phú (học viên đang xem ${lesson.code}). Luôn trả lời bằng tiếng Việt rõ ràng, mọi chữ/câu tiếng Trung phải kèm Pinyin có dấu thanh và dịch nghĩa tiếng Việt.`;
      const models = ["gemini-3.8-flash", "gemini-flash-latest"];
      let lastErr = null;
      for (const model of models) {
        const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent?key=${encodeURIComponent(state.geminiKey)}`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ systemInstruction: { parts: [{ text: sys }] }, contents: [{ role: "user", parts: [{ text: userPrompt }] }] })
        });
        const data = await res.json();
        if (res.ok) return data.candidates?.[0]?.content?.parts?.[0]?.text || "Xin lỗi, chưa có phản hồi.";
        lastErr = new Error(data.error?.message || `HTTP ${res.status}`);
      }
      throw lastErr;
    }

    function generateSmartLocalReply(q) {
      const lower = q.toLowerCase();
      const allVocab = HSK_DATA.flatMap(l => l.vocab.map(v => ({ ...v, hsk: l.code })));
      const foundWords = allVocab.filter(v => q.includes(v.hanzi) || lower.includes(v.meaning.toLowerCase()) || lower.includes(v.pinyin.replace(/\s+/g, "").toLowerCase()));

      if (foundWords.length > 0 && !lower.includes("hội thoại") && !lower.includes("phân tích")) {
        const top = foundWords.slice(0, 2);
        return top.map(v =>
          `📖 **Phân tích từ ${v.hanzi} (${v.pinyin}) — [${v.hsk}]:**\n• **Nghĩa tiếng Việt:** ${v.meaning}\n• **Bộ thủ cấu tạo:** ${v.radical}\n• **Ví dụ:** ${v.example}\n  *(${v.exPinyin})*\n  👉 ${v.exViet}`
        ).join("\n\n");
      }

      if (/[\u4e00-\u9fff]/.test(q)) {
        const notes = [];
        if (q.includes("把")) notes.push("• Có **cấu trúc câu chữ 把**: Nhấn mạnh đối tượng bị tác động và làm thay đổi vị trí/trạng thái.");
        if (q.includes("被")) notes.push("• Có **câu bị động 被**: Chủ ngữ chịu tác động từ chủ thể phía sau.");
        if (q.includes("很")) notes.push("• Có **phó từ 很**: Đứng trước tính từ để câu cân bằng tự nhiên.");
        if (q.includes("吗")) notes.push("• Có **trợ từ nghi vấn 吗**: Đặt cuối câu để hỏi Có/Không.");
        if (q.includes("每天") || q.includes("都")) notes.push("• Có **每天 / 都**: Diễn tả thói quen lặp lại đều đặn hàng ngày.");
        if (q.includes("了")) notes.push("• Có **trợ từ động thái 了**: Chỉ hành động đã hoàn thành hoặc có sự thay đổi trạng thái.");
        if (notes.length === 0) notes.push("• Câu sử dụng cấu trúc **Chủ ngữ + Động từ + Tân ngữ** rõ ràng, tự nhiên.");
        const matchedVocab = foundWords.map(v => `${v.hanzi} (${v.pinyin}: ${v.meaning})`).join(" | ");
        return `✏️ **Phân tích câu tiếng Trung của bạn:**\n${notes.join("\n")}${matchedVocab ? `\n\n**Từ vựng nhận diện được:** ${matchedVocab}` : ""}\n\n💡 Bạn có thể bấm biểu tượng **🔊 Nghe** ở các thẻ bài học để đối chiếu phát âm nhé!`;
      }

      if (lower.includes("hội thoại") || lower.includes("gọi món") || lower.includes("giao tiếp")) {
        return `💬 **Thực hành hội thoại Nhà hàng (HSK 1–3):**\n👩 Cô AI (Phục vụ): **你好！请问你今天想吃点儿什么？**\n*(Nǐ hǎo! Qǐngwèn nǐ jīntiān xiǎng chī diǎnr shénme?)* — Xin chào! Hôm nay bạn muốn dùng món gì ạ?\n\n👉 **Gợi ý bạn trả lời:**\n1. **我要一碗牛肉面和一杯茶。** *(Cho tôi một tô mì bò và một ly trà.)*\n2. **请问多少钱？** *(Xin hỏi bao nhiêu tiền ạ?)*`;
      }

      const cur = HSK_DATA.find(x => x.level === state.activeLevel) || HSK_DATA[0];
      const sample = cur.vocab.slice(0, 3).map(v => `• **${v.hanzi}** (${v.pinyin}) — ${v.meaning}`).join("\n");
      return `📚 **Gợi ý ôn tập trọng tâm ${cur.code}:**\n${sample}\n\n💡 Mẹo: Bạn hãy gõ bất kỳ **chữ Hán** nào (VD: \`坚持\`, \`效率\`, \`你\`) hoặc dán **một câu tiếng Trung** để mình phân tích ngay nhé!`;
    }

    function openGeminiKeyModal() {
      document.getElementById("gemini-key-input").value = state.geminiKey;
      document.getElementById("gemini-modal").classList.remove("hidden");
    }
    function saveGeminiKey() {
      state.geminiKey = document.getElementById("gemini-key-input").value.trim();
      localStorage.setItem("quangphu_gemini_key", state.geminiKey);
      closeModal("gemini-modal");
      renderChatMessages();
      showToast("Đã lưu Gemini API Key!", "success");
    }
    function clearGeminiKey() {
      state.geminiKey = "";
      localStorage.removeItem("quangphu_gemini_key");
      document.getElementById("gemini-key-input").value = "";
      closeModal("gemini-modal");
      renderChatMessages();
      showToast("Đã chuyển về Gia sư AI nội bộ.", "info");
    }

    // ==================== 7. GỬI THÔNG TIN HỌC VIÊN & PHẢN HỒI ĐÁNH GIÁ ====================
    function prefillReportForm() {
      if (state.user.isLoggedIn) {
        document.getElementById("rep-name").value = state.user.name || "";
        document.getElementById("rep-phone").value = state.user.phone || "";
        document.getElementById("rep-email").value = state.user.email || "";
        document.getElementById("rev-name").value = state.user.name || "";
      }
    }

    function buildProgressSummary() {
      return HSK_DATA.map(l => `${l.code}: ${state.progress[l.level] || 0}%`).join(", ");
    }

    async function submitStudentReport(e) {
      e.preventDefault();
      const report = {
        id: Date.now(),
        time: new Date().toLocaleString("vi-VN"),
        name: document.getElementById("rep-name").value.trim(),
        phone: document.getElementById("rep-phone").value.trim(),
        email: document.getElementById("rep-email").value.trim(),
        target: document.getElementById("rep-target").value,
        note: document.getElementById("rep-note").value.trim(),
        streak: state.streak,
        progressSummary: buildProgressSummary()
      };

      state.reports.unshift(report);
      saveState();
      renderSubmittedReports();

      const webhook = document.getElementById("admin-webhook-url").value.trim();
      if (webhook) {
        try {
          const res = await fetch(webhook, {
            method: "POST",
            headers: { "Content-Type": "application/json", "Accept": "application/json" },
            body: JSON.stringify(report)
          });
          if (res.ok) {
            showToast("✅ Đã gửi thông tin học viên lên máy chủ / Webhook thành công!", "success");
            return;
          }
        } catch (err) {
          showToast("Đã lưu cục bộ (Webhook chưa phản hồi). Bạn có thể bấm 'Mở app Email gửi' hoặc 'Xuất CSV'.", "warning");
          return;
        }
      }
      showToast("✅ Đã ghi nhận thông tin học viên & tiến độ học! Bấm 'Mở app Email gửi' nếu muốn gửi qua mail.", "success");
    }

    function sendViaEmailApp() {
      const to = document.getElementById("admin-email-target").value.trim() || "quangphu.center@gmail.com";
      const name = document.getElementById("rep-name").value.trim() || state.user.name;
      const phone = document.getElementById("rep-phone").value.trim() || state.user.phone;
      const email = document.getElementById("rep-email").value.trim() || state.user.email;
      const target = document.getElementById("rep-target").value;
      const note = document.getElementById("rep-note").value.trim();
      const subject = encodeURIComponent(`[Tiếng Trung Quang Phú] Báo cáo học viên: ${name}`);
      const body = encodeURIComponent(
        `THÔNG TIN HỌC VIÊN\n- Họ tên: ${name}\n- SĐT/Zalo: ${phone}\n- Email: ${email}\n- Mục tiêu: ${target}\n- Chuỗi ngày học: ${state.streak} ngày\n- Tiến độ chi tiết: ${buildProgressSummary()}\n- Ghi chú: ${note || "Không có"}`
      );
      window.location.href = `mailto:${to}?subject=${subject}&body=${body}`;
    }

    function exportReportsCSV() {
      if (state.reports.length === 0) {
        showToast("Chưa có báo cáo nào. Hãy bấm 'Gửi thông tin & Tiến độ học' trước!", "warning");
        return;
      }
      const header = ["Thoi gian", "Ho ten", "SDT", "Email", "Muc tieu", "Chuoi ngay", "Tien do", "Ghi chu"];
      const rows = state.reports.map(r => [r.time, r.name, r.phone, r.email, r.target, r.streak, r.progressSummary, r.note].map(v => `"${String(v || "").replace(/"/g, '""')}"`).join(","));
      const csv = "\uFEFF" + [header.join(","), ...rows].join("\n");
      const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = `bao-cao-hoc-vien-${todayKey}.csv`;
      a.click();
      showToast("Đã tải file Excel báo cáo học viên (.csv)!", "success");
    }

    function renderSubmittedReports() {
      document.getElementById("reports-count").textContent = state.reports.length;
      const list = document.getElementById("submitted-reports-list");
      if (!state.reports.length) {
        list.innerHTML = `<div class="text-xs text-slate-400 italic">Chưa có học viên nào gửi báo cáo trong phiên này.</div>`;
        return;
      }
      list.innerHTML = state.reports.map(r => `
        <div class="p-3 rounded-xl border border-slate-200 bg-slate-50/60 text-xs space-y-1">
          <div class="flex justify-between font-bold text-slate-900">
            <span>👤 ${r.name} (${r.phone}) — ${r.target}</span>
            <span class="text-slate-400 font-normal">${r.time}</span>
          </div>
          <div class="text-slate-600">📊 ${r.progressSummary} · 🔥 ${r.streak} ngày</div>
          ${r.note ? `<div class="text-slate-500 italic">“${r.note}”</div>` : ""}
        </div>
      `).join("");
    }

    function setRating(n) {
      state.selectedRating = n;
      const btns = document.getElementById("star-rating-picker").children;
      for (let i = 0; i < btns.length; i++) {
        btns[i].className = i < n ? "text-amber-400 transition transform hover:scale-110" : "text-slate-300 transition transform hover:scale-110";
      }
    }

    function submitReview(e) {
      e.preventDefault();
      const rev = {
        id: Date.now(),
        name: document.getElementById("rev-name").value.trim(),
        category: document.getElementById("rev-category").value,
        rating: state.selectedRating,
        comment: document.getElementById("rev-comment").value.trim(),
        date: "Vừa xong"
      };
      state.reviews.unshift(rev);
      saveState();
      document.getElementById("rev-comment").value = "";
      renderReviews();
      showToast("Cảm ơn bạn đã gửi đánh giá & phản hồi!", "success");
    }

    function renderReviews() {
      const avg = (state.reviews.reduce((s, r) => s + r.rating, 0) / state.reviews.length).toFixed(1);
      document.getElementById("avg-rating-score").textContent = `${avg} ★`;
      document.getElementById("total-reviews-count").textContent = `${state.reviews.length} đánh giá`;
      document.getElementById("reviews-list").innerHTML = state.reviews.map(r => `
        <div class="p-3.5 rounded-2xl border border-slate-200 bg-slate-50/50 space-y-1">
          <div class="flex items-center justify-between gap-2">
            <div class="text-xs font-extrabold text-slate-900">${r.name} <span class="font-normal text-slate-500">· ${r.category}</span></div>
            <div class="text-xs font-bold text-amber-500">${"★".repeat(r.rating)}${"☆".repeat(5 - r.rating)}</div>
          </div>
          <p class="text-xs text-slate-700 leading-relaxed">${r.comment}</p>
          <div class="text-[10px] text-slate-400">${r.date}</div>
        </div>
      `).join("");
    }

    // ==================== 8. TÀI KHOẢN, MXH & BẢO MẬT 2FA ====================
    function openAuthModal(mode = "login") { switchAuthMode(mode); document.getElementById("auth-modal").classList.remove("hidden"); }
    function closeModal(id) { document.getElementById(id).classList.add("hidden"); }

    function switchAuthMode(mode) {
      state.authMode = mode;
      const isReg = mode === "register";
      document.getElementById("auth-modal-title").textContent = isReg ? "Tạo tài khoản mới" : "Đăng nhập Tiếng Trung Quang Phú";
      document.getElementById("auth-submit-btn").textContent = isReg ? "Đăng ký & Xác thực" : "Đăng nhập an toàn";
      document.getElementById("auth-tab-login").className = !isReg ? "py-2 rounded-lg bg-white text-slate-900 shadow-xs" : "py-2 rounded-lg text-slate-600";
      document.getElementById("auth-tab-register").className = isReg ? "py-2 rounded-lg bg-white text-slate-900 shadow-xs" : "py-2 rounded-lg text-slate-600";
      document.getElementById("register-name-group").classList.toggle("hidden", !isReg);
      document.getElementById("register-phone-group").classList.toggle("hidden", !isReg);
      document.getElementById("password-strength-box").classList.toggle("hidden", !isReg);
      const t = document.getElementById("register-terms-group");
      t.classList.toggle("hidden", !isReg);
      t.classList.toggle("flex", isReg);
    }

    function togglePasswordVisibility(id, btn) {
      const i = document.getElementById(id);
      i.type = i.type === "password" ? "text" : "password";
      btn.textContent = i.type === "password" ? "Hiện" : "Ẩn";
    }

    function evaluatePasswordStrength(pw) {
      const bar = document.getElementById("password-strength-bar");
      const txt = document.getElementById("password-strength-text");
      let s = 0;
      if (pw.length >= 8) s++; if (/[A-Z]/.test(pw)) s++; if (/[0-9]/.test(pw)) s++; if (/[^A-Za-z0-9]/.test(pw)) s++;
      const st = [
        { w: "25%", c: "bg-rose-500", l: "Yếu — Cần >= 8 ký tự" },
        { w: "50%", c: "bg-amber-500", l: "Trung bình — Thêm chữ hoa & số" },
        { w: "75%", c: "bg-blue-500", l: "Khá mạnh — Thêm ký tự đặc biệt" },
        { w: "100%", c: "bg-emerald-500", l: "Rất mạnh — Đạt chuẩn an toàn!" }
      ][Math.max(0, s - 1)];
      bar.style.width = pw ? st.w : "0%";
      bar.className = `h-full transition-all ${st.c}`;
      txt.textContent = pw ? st.l : "Gồm chữ hoa, chữ thường, số & ký tự đặc biệt";
    }

    function handleAuthSubmit(e) {
      e.preventDefault();
      const email = document.getElementById("auth-email").value.trim();
      if (state.authMode === "register") {
        if (!document.getElementById("auth-terms").checked) return showToast("Vui lòng đồng ý Điều khoản & Chính sách bảo mật!", "error");
        state.user.name = document.getElementById("auth-name").value.trim() || "Học viên mới";
        state.user.phone = document.getElementById("auth-phone").value.trim() || "0987654321";
        state.user.email = email;
        state.user.isLoggedIn = true;
        saveState(); closeModal("auth-modal"); renderHeaderAuth(); prefillReportForm();
        return showToast("Đăng ký thành công!", "success");
      }
      state.user.email = email;
      if (state.user.mfaEnabled) {
        closeModal("auth-modal");
        document.getElementById("mfa-login-code").value = "";
        document.getElementById("mfa-challenge-modal").classList.remove("hidden");
      } else {
        state.user.isLoggedIn = true;
        saveState(); closeModal("auth-modal"); renderHeaderAuth(); prefillReportForm();
        showToast("Đăng nhập thành công!", "success");
      }
    }

    function verifyLogin2FA(e) {
      e.preventDefault();
      const code = document.getElementById("mfa-login-code").value.trim();
      if (code === "123456" || state.user.backupCodes.includes(code)) {
        state.user.isLoggedIn = true;
        saveState(); closeModal("mfa-challenge-modal"); renderHeaderAuth(); prefillReportForm();
        showToast("Xác thực 2FA thành công!", "success");
      } else {
        showToast("Mã chưa đúng! (Thử nhập 123456)", "error");
      }
    }

    function handleSocialLogin(p) {
      state.user.linkedSocials[p] = true;
      if (state.user.mfaEnabled) {
        closeModal("auth-modal");
        document.getElementById("mfa-challenge-modal").classList.remove("hidden");
      } else {
        state.user.isLoggedIn = true;
        saveState(); closeModal("auth-modal"); renderHeaderAuth(); prefillReportForm();
        showToast(`Đăng nhập qua ${p} thành công!`, "success");
      }
    }

    function logoutUser() { state.user.isLoggedIn = false; saveState(); renderHeaderAuth(); showToast("Đã đăng xuất an toàn.", "info"); }

    function openSecurityModal(tab = "profile") {
      if (!state.user.isLoggedIn) { showToast("Hãy đăng nhập trước để mở Bảo mật 2FA.", "info"); return openAuthModal("login"); }
      switchSecurityTab(tab);
      document.getElementById("security-modal").classList.remove("hidden");
    }

    function switchSecurityTab(tab) {
      state.securityTab = tab;
      ["profile", "security", "sessions"].forEach(t => {
        document.getElementById(`sec-tab-${t}`).className = t === tab
          ? "px-4 py-2.5 rounded-t-xl bg-white border border-b-0 border-slate-200 text-rose-600"
          : "px-4 py-2.5 rounded-t-xl text-slate-600";
      });
      renderSecurityModalBody();
    }

    function renderSecurityModalBody() {
      const body = document.getElementById("security-modal-body");
      const u = state.user;
      if (state.securityTab === "profile") {
        body.innerHTML = `
          <div class="grid sm:grid-cols-2 gap-4">
            <div class="p-4 rounded-2xl border border-slate-200 bg-slate-50/50 space-y-3">
              <div class="font-bold text-sm text-slate-900">Thông tin tài khoản</div>
              <div><label class="text-[11px] font-bold text-slate-500">Họ tên</label><input id="prof-name" type="text" value="${u.name}" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 text-sm" /></div>
              <div>
                <div class="flex justify-between text-[11px] font-bold"><span class="text-slate-500">Email (${maskEmail(u.email)})</span><span class="${u.emailVerified ? 'text-emerald-600' : 'text-amber-600'}">${u.emailVerified ? '✓ Đã xác thực' : 'Chưa xác thực'}</span></div>
                <input id="prof-email" type="email" value="${u.email}" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 text-sm" />
              </div>
              <div>
                <div class="flex justify-between text-[11px] font-bold"><span class="text-slate-500">SĐT (${maskPhone(u.phone)})</span><button type="button" onclick="verifyPhoneOTP()" class="text-rose-600">${u.phoneVerified ? '✓ Đã xác thực' : 'Gửi OTP xác minh'}</button></div>
                <input id="prof-phone" type="tel" value="${u.phone}" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 text-sm" />
              </div>
              <button onclick="saveProfileChanges()" class="w-full py-2 rounded-xl bg-rose-600 text-white font-bold text-xs">Lưu hồ sơ</button>
            </div>
            <div class="p-4 rounded-2xl border border-slate-200 bg-white space-y-2.5">
              <div class="font-bold text-sm text-slate-900">Liên kết Mạng xã hội</div>
              ${["Google", "Facebook", "Zalo", "Apple"].map(s => {
                const l = u.linkedSocials[s];
                return `<div class="flex items-center justify-between p-2.5 rounded-xl border border-slate-200 bg-slate-50/50"><span class="text-xs font-bold">${s} <span class="${l ? 'text-emerald-600' : 'text-slate-400'}">(${l ? 'Đã liên kết' : 'Chưa'})</span></span><button onclick="toggleSocialLink('${s}')" class="px-3 py-1 rounded-lg text-xs font-bold ${l ? 'bg-rose-500/15 text-rose-600' : 'bg-teal-600 text-white'}">${l ? 'Hủy' : 'Liên kết'}</button></div>`;
              }).join("")}
            </div>
          </div>`;
      } else if (state.securityTab === "security") {
        let score = 40 + (u.emailVerified ? 20 : 0) + (u.phoneVerified ? 15 : 0) + (u.mfaEnabled ? 25 : 0);
        body.innerHTML = `
          <div class="p-4 rounded-2xl border ${u.mfaEnabled ? 'border-emerald-300 bg-emerald-500/10' : 'border-amber-300 bg-amber-500/10'}">
            <div class="flex justify-between items-center mb-2"><span class="text-sm font-extrabold">Điểm an toàn: ${score}/100</span><span class="text-xs font-bold px-2.5 py-1 rounded-full ${u.mfaEnabled ? 'bg-emerald-600 text-white' : 'bg-amber-500 text-white'}">${u.mfaEnabled ? '🛡️ 2FA Bật' : '⚠️ Chưa bật 2FA'}</span></div>
            <div class="h-2 bg-white rounded-full overflow-hidden"><div class="h-full ${u.mfaEnabled ? 'bg-emerald-500' : 'bg-amber-500'}" style="width:${score}%"></div></div>
          </div>
          <div class="p-4 rounded-2xl border border-slate-200 space-y-3">
            <div class="flex justify-between items-center"><h4 class="font-extrabold text-sm">Bảo mật 2 lớp (2FA) chống đánh cắp tài khoản</h4><button onclick="toggle2FAStatus()" class="px-3.5 py-1.5 rounded-xl text-xs font-bold ${u.mfaEnabled ? 'bg-rose-500/15 text-rose-600' : 'bg-teal-600 text-white'}">${u.mfaEnabled ? 'Tắt 2FA' : 'Bật 2FA'}</button></div>
            <div class="flex gap-2">
              <input id="setup-2fa-otp" type="text" maxlength="6" placeholder="Nhập mã 123456" class="px-3 py-2 rounded-xl border border-slate-200 text-sm font-bold w-40" />
              <button onclick="confirmEnable2FA()" class="px-4 py-2 rounded-xl bg-teal-600 text-white text-xs font-bold">Xác nhận kích hoạt</button>
              <button onclick="downloadBackupCodes()" class="px-3 py-2 rounded-xl bg-slate-100 text-slate-700 text-xs font-bold">⬇️ Mã dự phòng</button>
            </div>
          </div>`;
      } else {
        body.innerHTML = `
          <div class="space-y-3">
            <div class="flex justify-between items-center"><h4 class="font-bold text-sm">Thiết bị đang đăng nhập</h4><button onclick="signOutAllOtherDevices()" class="px-3 py-1.5 rounded-xl bg-rose-500/15 text-rose-600 text-xs font-bold">Đăng xuất tất cả thiết bị khác</button></div>
            ${u.sessions.map(s => `<div class="p-3.5 rounded-xl border border-slate-200 bg-slate-50/50 text-xs"><div class="font-bold">${s.device} ${s.current ? '<span class="text-emerald-600">(Hiện tại)</span>' : ''}</div><div class="text-slate-500">${s.location} · ${s.time}</div></div>`).join("")}
          </div>`;
      }
    }

    function saveProfileChanges() {
      state.user.name = document.getElementById("prof-name").value.trim() || state.user.name;
      state.user.email = document.getElementById("prof-email").value.trim();
      state.user.phone = document.getElementById("prof-phone").value.trim();
      saveState(); renderHeaderAuth(); renderSecurityModalBody(); prefillReportForm();
      showToast("Đã cập nhật hồ sơ!", "success");
    }
    function verifyPhoneOTP() { state.user.phoneVerified = true; saveState(); renderSecurityModalBody(); showToast("Đã xác thực SĐT!", "success"); }
    function toggleSocialLink(p) { state.user.linkedSocials[p] = !state.user.linkedSocials[p]; saveState(); renderSecurityModalBody(); showToast(`Đã cập nhật liên kết ${p}.`, "info"); }
    function toggle2FAStatus() { if (state.user.mfaEnabled) { state.user.mfaEnabled = false; saveState(); renderSecurityModalBody(); showToast("Đã tắt 2FA.", "warning"); } else { showToast("Nhập 123456 rồi bấm Xác nhận kích hoạt!", "info"); } }
    function confirmEnable2FA() {
      if (document.getElementById("setup-2fa-otp").value.trim() === "123456") {
        state.user.mfaEnabled = true; saveState(); renderSecurityModalBody(); showToast("🛡️ Đã bật Bảo mật 2 lớp (2FA)!", "success");
      } else { showToast("Nhập đúng mã 123456!", "error"); }
    }
    function downloadBackupCodes() {
      const b = new Blob(["MÃ DỰ PHÒNG 2FA - TIẾNG TRUNG QUANG PHÚ\n" + state.user.backupCodes.join("\n")], { type: "text/plain;charset=utf-8" });
      const a = document.createElement("a"); a.href = URL.createObjectURL(b); a.download = "quang-phu-backup-codes.txt"; a.click();
    }
    function signOutAllOtherDevices() { state.user.sessions = state.user.sessions.filter(s => s.current); saveState(); renderSecurityModalBody(); showToast("Đã đăng xuất các thiết bị khác!", "success"); }

    // ==================== KHỞI CHẠY ====================
    applyTheme();
    renderHeaderAuth();
    renderHSKCards();
    renderLessonContent();
    renderChatMessages();
    updateStatsUI();
    prefillReportForm();
    renderSubmittedReports();
    renderReviews();
    setRating(5);
  </script>
</body>
</html>

