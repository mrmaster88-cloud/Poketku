```html
<!DOCTYPE html>
<html lang="ms">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="theme-color" content="#0f766e" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="PoketKu" />
  <title>PoketKu — Perbelanjaan & Komitmen Bulanan</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    /* Reka bentuk mesra ibu jari & zon selamat skrin telefon */
    :root {
      --safe-bottom: env(safe-area-inset-bottom, 0px);
    }

    html, body {
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background-color: #f8fafc;
      color: #0f172a;
      -webkit-tap-highlight-color: transparent;
    }

    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }

    .mobile-bottom-nav {
      padding-bottom: calc(0.45rem + var(--safe-bottom));
    }

    .mobile-fab {
      bottom: calc(4.95rem + var(--safe-bottom));
    }

    @keyframes slideUpFade {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .anim-enter {
      animation: slideUpFade 0.2s ease-out forwards;
    }
  </style>
</head>
<body class="min-h-screen pb-28">
  <!-- Kontena Notifikasi Toast -->
  <div id="toast-host" class="fixed top-3 inset-x-3 z-50 flex flex-col items-center gap-2 pointer-events-none"></div>

  <!-- Input Kamera Belakang Terus (Akses Pantas) -->
  <input
    id="quick-camera-input"
    type="file"
    accept="image/*"
    capture="environment"
    class="hidden"
    onchange="handleQuickCameraCapture(event)"
  />

  <!-- Header Ringkas Mudah Alih -->
  <header class="sticky top-0 z-30 bg-white/95 backdrop-blur border-b border-slate-200/90">
    <div class="max-w-3xl mx-auto px-4 py-3 flex items-center justify-between gap-2.5">
      <div class="flex items-center gap-2.5 min-w-0">
        <div class="w-10 h-10 rounded-2xl bg-emerald-600 text-white flex items-center justify-center shrink-0 shadow-xs">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 10h18M7 15h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H6a3 3 0 00-3 3v8a3 3 0 003 3z" />
          </svg>
        </div>
        <div class="min-w-0">
          <h1 class="text-base font-extrabold tracking-tight text-slate-900 truncate">
            PoketKu — Perbelanjaan & Komitmen Bulanan
          </h1>
          <p class="text-[11px] text-slate-500 truncate">
            Rekod resit, duit masuk & reminder Telegram Azri
          </p>
        </div>
      </div>

      <div class="flex items-center gap-1.5 shrink-0">
        <!-- Penapis Bulan -->
        <div class="flex items-center bg-slate-100 border border-slate-200 rounded-xl px-2 py-1.5">
          <label for="month-filter" class="sr-only">Pilih Bulan</label>
          <select
            id="month-filter"
            aria-label="Penapis Bulan"
            class="bg-transparent text-xs font-bold text-slate-800 focus:outline-none cursor-pointer"
          ></select>
        </div>

        <!-- Butang Tetapan / Sandaran -->
        <button
          type="button"
          onclick="openSettingsSheet()"
          aria-label="Tetapan dan Sandaran"
          class="p-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 border border-slate-200 transition cursor-pointer"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
          </svg>
        </button>
      </div>
    </div>
  </header>

  <!-- Kandungan Utama -->
  <main class="max-w-3xl mx-auto px-4 pt-4 space-y-5">
    <!-- TAB 1: UTAMA -->
    <section id="tab-utama" class="app-tab space-y-5 anim-enter">
      <!-- Peringatan Komitmen Belum Bayar + Tindakan Telegram -->
      <div id="utama-reminder-panel" class="rounded-2xl border p-4 transition"></div>

      <!-- Kad KPI -->
      <div id="utama-kpi-cards" class="grid grid-cols-2 gap-3"></div>

      <!-- Pecahan Kategori Perbelanjaan -->
      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs space-y-3.5">
        <div class="flex items-center justify-between gap-2">
          <div>
            <h2 class="text-sm font-bold text-slate-900">Pecahan Belanja Mengikut Kategori</h2>
            <p class="text-[11px] text-slate-500">Perbelanjaan resit berbanding had bajet</p>
          </div>
          <button
            type="button"
            onclick="openBudgetSheet()"
            class="px-3 py-1.5 rounded-xl bg-emerald-50 hover:bg-emerald-100 text-emerald-800 text-xs font-semibold transition cursor-pointer"
          >
            Laras Bajet
          </button>
        </div>
        <div id="utama-category-bars" class="space-y-3"></div>
      </div>

      <!-- Ringkasan Aliran Tunai Bulanan -->
      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs space-y-2.5">
        <h2 class="text-sm font-bold text-slate-900">Ringkasan Aliran Tunai</h2>
        <div class="space-y-2 text-xs sm:text-sm">
          <div class="flex justify-between items-center">
            <span class="text-slate-600">Pendapatan / Duit Masuk</span>
            <span id="cf-income" class="font-bold text-slate-900 tabular-nums">RM 0.00</span>
          </div>
          <div class="flex justify-between items-center">
            <span class="text-slate-600">Komitmen Tetap (16 Item)</span>
            <span id="cf-commitments" class="font-bold text-amber-700 tabular-nums">- RM 3,410.80</span>
          </div>
          <div class="flex justify-between items-center">
            <span class="text-slate-600">Belanja Resit</span>
            <span id="cf-expenses" class="font-bold text-rose-700 tabular-nums">- RM 0.00</span>
          </div>
          <div class="pt-2 border-t border-slate-100 flex justify-between items-center">
            <span class="font-extrabold text-slate-900">Baki Bersih</span>
            <span id="cf-net" class="text-base font-extrabold tabular-nums">RM 0.00</span>
          </div>
        </div>
      </div>

      <!-- Aktiviti Terkini -->
      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs space-y-3">
        <div class="flex items-center justify-between">
          <h2 class="text-sm font-bold text-slate-900">Transaksi Terkini</h2>
          <button type="button" onclick="navigateTab('rekod')" class="text-xs font-bold text-emerald-700 cursor-pointer">
            Semua Rekod →
          </button>
        </div>
        <div id="utama-recent-activity" class="divide-y divide-slate-100"></div>
      </div>
    </section>

    <!-- TAB 2: RESIT (KAMERA, GEMINI AI & BORANG MANUAL) -->
    <section id="tab-resit" class="app-tab hidden space-y-5 anim-enter">
      <!-- Blok Kamera & Pratonton -->
      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs space-y-4">
        <div>
          <h2 class="text-base font-bold text-slate-900">Ambil Gambar & Imbas Resit</h2>
          <p class="text-xs text-slate-500 mt-0.5">
            Buka kamera belakang telefon atau pilih gambar resit, kemudian baca menggunakan Gemini AI atau isi borang di bawah.
          </p>
        </div>

        <div class="grid grid-cols-2 gap-2.5">
          <label class="flex items-center justify-center gap-2 py-3 px-3 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-bold cursor-pointer transition shadow-2xs">
            <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
            <span>Kamera Belakang</span>
            <input
              id="resit-camera-input"
              type="file"
              accept="image/*"
              capture="environment"
              class="hidden"
              onchange="handleReceiptFileChange(event)"
            />
          </label>

          <label class="flex items-center justify-center gap-2 py-3 px-3 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs sm:text-sm font-bold border border-slate-200 cursor-pointer transition">
            <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
            </svg>
            <span>Galeri / Fail</span>
            <input
              id="resit-gallery-input"
              type="file"
              accept="image/*"
              class="hidden"
              onchange="handleReceiptFileChange(event)"
            />
          </label>
        </div>

        <!-- Pratonton Gambar Resit -->
        <div id="resit-preview-frame" class="rounded-2xl border-2 border-dashed border-slate-200 bg-slate-50 min-h-[180px] flex flex-col items-center justify-center p-3 text-center">
          <div id="resit-empty-state" class="space-y-1.5">
            <p class="text-xs font-semibold text-slate-600">Pratonton gambar resit akan dipaparkan di sini</p>
            <p class="text-[11px] text-slate-400">Pastikan jumlah & nama kedai kelihatan jelas</p>
          </div>
          <img id="resit-preview-image" src="" alt="Pratonton resit" class="hidden max-h-60 w-auto rounded-xl object-contain" />
          <button
            id="resit-remove-btn"
            type="button"
            onclick="clearReceiptPreview()"
            class="hidden mt-2.5 px-3 py-1 rounded-lg text-xs font-semibold text-rose-700 bg-rose-50 hover:bg-rose-100 border border-rose-200 cursor-pointer"
          >
            Buang Gambar
          </button>
        </div>

        <!-- Kunci Gemini API & Butang Analisis AI -->
        <div class="rounded-2xl bg-slate-50 border border-slate-200 p-3.5 space-y-2.5">
          <div class="flex items-center justify-between gap-2">
            <label for="gemini-key-field" class="text-xs font-bold text-slate-800">
              Gemini API Key (Tersimpan di localStorage)
            </label>
            <span id="gemini-key-pill" class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-slate-200 text-slate-700">
              Tiada Kunci
            </span>
          </div>
          <div class="flex gap-1.5">
            <input
              id="gemini-key-field"
              type="password"
              autocomplete="off"
              spellcheck="false"
              placeholder="Masukkan Gemini API Key (AIza...)"
              oninput="persistGeminiKey(this.value)"
              class="flex-1 min-w-0 rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs sm:text-sm font-mono text-slate-800 focus:outline-none focus:ring-2 focus:ring-emerald-500"
            />
            <button
              type="button"
              id="toggle-gemini-key-btn"
              onclick="toggleGeminiKeyVisibility()"
              title="Tunjuk atau sorok kunci API"
              class="px-2.5 py-2 rounded-xl bg-white hover:bg-slate-100 text-slate-700 border border-slate-300 text-xs font-semibold transition cursor-pointer"
            >
              Tunjuk
            </button>
            <button
              type="button"
              onclick="clearStoredGeminiKey()"
              title="Padam kunci API tersimpan"
              class="px-2.5 py-2 rounded-xl bg-white hover:bg-rose-50 text-rose-700 border border-slate-300 text-xs font-semibold transition cursor-pointer"
            >
              Padam
            </button>
          </div>

          <button
            type="button"
            id="analyze-receipt-btn"
            onclick="analyzeReceiptImage()"
            class="w-full py-2.5 px-4 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs sm:text-sm font-bold transition cursor-pointer disabled:opacity-50 shadow-2xs"
          >
            Analisis Gambar Resit dengan Gemini AI
          </button>

          <!-- Amaran Format Kunci API (cth. AQ. bukan AIza...) -->
          <div id="gemini-key-format-warning" class="hidden rounded-xl bg-amber-50 border border-amber-300 p-2.5 text-[11px] text-amber-900 leading-relaxed"></div>

          <!-- Kotak Diagnostik Ralat / Status Gemini API -->
          <div id="gemini-diagnostic-box" class="hidden rounded-xl border p-3 text-xs leading-relaxed space-y-1.5"></div>
        </div>
      </div>

      <!-- Borang Tambah / Sunting Resit Manual -->
      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs space-y-3.5">
        <div class="flex items-center justify-between">
          <div>
            <h2 id="receipt-form-heading" class="text-base font-bold text-slate-900">Borang Resit Perbelanjaan</h2>
            <p class="text-[11px] text-slate-500">Isi secara manual atau semak hasil analisis Gemini AI</p>
          </div>
          <button
            type="button"
            onclick="resetReceiptForm()"
            class="text-xs font-semibold text-slate-600 hover:text-slate-900 px-2.5 py-1 rounded-lg bg-slate-100 cursor-pointer"
          >
            Borang Baharu
          </button>
        </div>

        <form id="receipt-entry-form" onsubmit="saveReceiptForm(event)" class="space-y-3">
          <input id="receipt-edit-id" type="hidden" value="" />
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label for="receipt-date" class="block text-xs font-semibold text-slate-700 mb-1">Tarikh</label>
              <input id="receipt-date" type="date" required class="w-full rounded-xl border border-slate-300 px-3 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            </div>
            <div>
              <label for="receipt-amount" class="block text-xs font-semibold text-slate-700 mb-1">Jumlah (RM)</label>
              <input id="receipt-amount" type="number" step="0.01" min="0.01" placeholder="0.00" required class="w-full rounded-xl border border-slate-300 px-3 py-2.5 text-sm text-slate-900 tabular-nums focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            </div>
          </div>

          <div>
            <label for="receipt-merchant" class="block text-xs font-semibold text-slate-700 mb-1">Kedai / Peniaga</label>
            <input id="receipt-merchant" type="text" placeholder="Contoh: ZUS Coffee, Petronas, Lotus's" required class="w-full rounded-xl border border-slate-300 px-3 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
          </div>

          <div>
            <label for="receipt-category" class="block text-xs font-semibold text-slate-700 mb-1">Kategori</label>
            <select id="receipt-category" class="w-full rounded-xl border border-slate-300 px-3 py-2.5 text-sm text-slate-900 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500">
              <option value="Makanan & Minuman">Makanan & Minuman</option>
              <option value="Minyak & Tol">Minyak & Tol</option>
              <option value="Barang Dapur">Barang Dapur</option>
              <option value="Utiliti">Utiliti</option>
              <option value="Lain-lain">Lain-lain</option>
            </select>
          </div>

          <div>
            <label for="receipt-note" class="block text-xs font-semibold text-slate-700 mb-1">Nota</label>
            <input id="receipt-note" type="text" placeholder="Catatan ringkas item resit" class="w-full rounded-xl border border-slate-300 px-3 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
          </div>

          <button
            type="submit"
            id="receipt-submit-btn"
            class="w-full py-3.5 px-4 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold shadow-xs transition cursor-pointer"
          >
            Simpan Rekod Resit
          </button>
        </form>
      </div>
    </section>

    <!-- TAB 3: REKOD (PERBELANJAAN & DUIT MASUK) -->
    <section id="tab-rekod" class="app-tab hidden space-y-5 anim-enter">
      <!-- Kad Pendapatan Asas Bulanan -->
      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs flex items-center justify-between gap-3">
        <div>
          <p class="text-[11px] font-bold uppercase tracking-wide text-slate-500">Pendapatan Asas Bulanan</p>
          <p class="text-xs text-slate-500">Rujukan lalai: RM 6,500.00</p>
        </div>
        <div class="flex items-center gap-1.5">
          <span class="text-xs font-bold text-slate-500">RM</span>
          <input
            id="base-income-field"
            type="number"
            step="50"
            min="0"
            onchange="updateBaseIncomeValue(this.value)"
            class="w-28 rounded-xl border border-slate-300 px-2.5 py-2 text-sm font-extrabold text-slate-900 tabular-nums text-right focus:outline-none focus:ring-2 focus:ring-emerald-500"
          />
        </div>
      </div>

      <!-- Bahagian Duit Masuk -->
      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs space-y-3">
        <div class="flex items-center justify-between gap-2">
          <div>
            <h2 class="text-sm font-bold text-slate-900">Duit Masuk</h2>
            <p class="text-[11px] text-slate-500">Gaji, bonus atau bayaran masuk tambahan</p>
          </div>
          <button
            type="button"
            onclick="openIncomeModal()"
            class="px-3 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition cursor-pointer"
          >
            + Duit Masuk
          </button>
        </div>
        <div id="rekod-income-list" class="space-y-2"></div>
      </div>

      <!-- Bahagian Rekod Perbelanjaan -->
      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs space-y-3">
        <div class="flex items-center justify-between gap-2">
          <div>
            <h2 class="text-sm font-bold text-slate-900">Rekod Perbelanjaan</h2>
            <p id="rekod-expense-subtotal" class="text-[11px] font-semibold text-rose-700 tabular-nums">Jumlah: RM 0.00</p>
          </div>
          <button
            type="button"
            onclick="navigateTab('resit')"
            class="px-3 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold transition cursor-pointer"
          >
            + Resit Baharu
          </button>
        </div>

        <select
          id="rekod-category-filter"
          onchange="renderRekodTab()"
          class="w-full rounded-xl border border-slate-300 bg-slate-50 px-3 py-2 text-xs font-semibold text-slate-800 focus:outline-none"
        >
          <option value="ALL">Semua Kategori</option>
          <option value="Makanan & Minuman">Makanan & Minuman</option>
          <option value="Minyak & Tol">Minyak & Tol</option>
          <option value="Barang Dapur">Barang Dapur</option>
          <option value="Utiliti">Utiliti</option>
          <option value="Lain-lain">Lain-lain</option>
        </select>

        <div id="rekod-expense-list" class="space-y-2.5"></div>
      </div>
    </section>

    <!-- TAB 4: KOMITMEN (16 KOMITMEN BULANAN & TELEGRAM REMINDER) -->
    <section id="tab-komitmen" class="app-tab hidden space-y-5 anim-enter">
      <!-- Modul Peringatan Bot Telegram -->
      <div class="bg-white rounded-2xl border border-sky-200 p-4 shadow-2xs space-y-3.5">
        <div class="flex items-start justify-between gap-2">
          <div>
            <div class="inline-flex items-center gap-1.5 text-[11px] font-extrabold uppercase tracking-wide text-sky-700">
              <span>Telegram Bot Reminder</span>
            </div>
            <h2 class="text-base font-bold text-slate-900 mt-0.5">Tetapan Peringatan Bil Telegram</h2>
            <p class="text-[11px] text-slate-500">Hantar senarai komitmen belum bayar terus ke Telegram anda.</p>
          </div>
          <span id="tg-status-badge" class="shrink-0 text-[10px] font-bold px-2.5 py-1 rounded-full bg-amber-100 text-amber-800">
            Semak Chat ID
          </span>
        </div>

        <div class="space-y-2.5">
          <div>
            <label for="tg-bot-token-input" class="block text-xs font-semibold text-slate-700 mb-1">Bot Token</label>
            <input
              id="tg-bot-token-input"
              type="text"
              oninput="updateTelegramConfigFields()"
              class="w-full rounded-xl border border-slate-300 bg-slate-50 px-3 py-2 text-xs font-mono text-slate-800 focus:outline-none focus:ring-2 focus:ring-sky-500"
            />
          </div>

          <div>
            <label for="tg-chat-id-input" class="block text-xs font-semibold text-slate-700 mb-1">Telegram Chat ID</label>
            <div class="flex gap-2">
              <input
                id="tg-chat-id-input"
                type="text"
                placeholder="Contoh: 123456789"
                oninput="updateTelegramConfigFields()"
                class="flex-1 min-w-0 rounded-xl border border-slate-300 bg-white px-3 py-2 text-xs sm:text-sm font-mono text-slate-900 focus:outline-none focus:ring-2 focus:ring-sky-500"
              />
              <button
                type="button"
                id="detect-chat-id-btn"
                onclick="detectTelegramChatId()"
                class="px-3 py-2 rounded-xl bg-sky-50 hover:bg-sky-100 text-sky-800 border border-sky-200 text-xs font-bold whitespace-nowrap transition cursor-pointer"
              >
                Dapatkan Chat ID Automatik
              </button>
            </div>
            <p class="text-[11px] text-slate-500 mt-1">
              Tip: Buka bot Telegram anda, hantar mesej <code class="font-mono bg-slate-100 px-1 py-0.5 rounded">/start</code> atau apa-apa teks, kemudian tekan <strong>Dapatkan Chat ID Automatik</strong>.
            </p>
          </div>

          <div class="flex items-center justify-between pt-1">
            <label class="inline-flex items-center gap-2 text-xs font-semibold text-slate-700 cursor-pointer">
              <input
                id="tg-auto-daily-checkbox"
                type="checkbox"
                onchange="toggleAutoDailyReminder(this.checked)"
                class="w-4 h-4 rounded border-slate-300 text-sky-600 focus:ring-sky-500"
              />
              <span>Auto-peringatan sekali sehari semasa buka app</span>
            </label>
          </div>

          <div class="grid grid-cols-2 gap-2 pt-1">
            <button
              type="button"
              id="send-all-tg-btn"
              onclick="sendUnpaidCommitmentsTelegram()"
              class="py-2.5 px-3 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold transition cursor-pointer"
            >
              Hantar Peringatan Sekarang
            </button>
            <button
              type="button"
              onclick="copyTelegramReminderText()"
              class="py-2.5 px-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 border border-slate-200 text-xs font-bold transition cursor-pointer"
            >
              Salin Teks Peringatan
            </button>
          </div>

          <div id="tg-feedback-box" class="hidden rounded-xl border p-3 text-xs leading-relaxed"></div>
        </div>
      </div>

      <!-- Ringkasan 16 Komitmen -->
      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs space-y-3">
        <div class="flex items-center justify-between gap-2">
          <div>
            <h2 class="text-base font-bold text-slate-900">16 Komitmen Bulanan</h2>
            <p class="text-[11px] text-slate-500">Jumlah bulanan: <strong class="text-slate-800 tabular-nums">RM 3,410.80</strong></p>
          </div>
          <button
            type="button"
            onclick="resetAllCommitmentsUnpaid()"
            class="px-3 py-2 rounded-xl bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-200 text-xs font-bold transition cursor-pointer"
          >
            Reset Bulan Ini
          </button>
        </div>

        <div class="grid grid-cols-2 gap-2.5 pt-1">
          <div class="rounded-xl bg-emerald-50 border border-emerald-200 p-3">
            <p class="text-[11px] font-semibold text-emerald-800">Dah Bayar</p>
            <p id="komitmen-paid-sum" class="text-base font-extrabold text-emerald-950 tabular-nums mt-0.5">RM 0.00</p>
          </div>
          <div class="rounded-xl bg-rose-50 border border-rose-200 p-3">
            <p class="text-[11px] font-semibold text-rose-800">Belum Bayar</p>
            <p id="komitmen-unpaid-sum" class="text-base font-extrabold text-rose-950 tabular-nums mt-0.5">RM 3,410.80</p>
          </div>
        </div>
      </div>

      <!-- Penapis Status -->
      <div class="grid grid-cols-3 gap-2">
        <button type="button" data-cfilter="ALL" onclick="changeCommitmentFilter('ALL')" class="cfilter-btn py-2.5 rounded-xl text-xs font-bold transition cursor-pointer">
          Semua (16)
        </button>
        <button type="button" data-cfilter="Belum Bayar" onclick="changeCommitmentFilter('Belum Bayar')" class="cfilter-btn py-2.5 rounded-xl text-xs font-bold transition cursor-pointer">
          Belum Bayar
        </button>
        <button type="button" data-cfilter="Dah Bayar" onclick="changeCommitmentFilter('Dah Bayar')" class="cfilter-btn py-2.5 rounded-xl text-xs font-bold transition cursor-pointer">
          Dah Bayar
        </button>
      </div>

      <!-- Senarai 16 Komitmen -->
      <div id="komitmen-items-list" class="space-y-2.5"></div>
    </section>
  </main>

  <!-- Butang Terapung / Akses Pantas "Ambil Gambar Resit" -->
  <button
    type="button"
    id="fab-camera-btn"
    onclick="triggerQuickCamera()"
    class="mobile-fab fixed right-4 z-30 inline-flex items-center gap-2 px-4 py-3.5 rounded-full bg-emerald-600 hover:bg-emerald-700 active:scale-95 text-white text-xs sm:text-sm font-bold shadow-lg transition cursor-pointer"
  >
    <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z" />
      <path stroke-linecap="round" stroke-linejoin="round" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z" />
    </svg>
    <span>Ambil Gambar Resit</span>
  </button>

  <!-- Bar Navigasi Bawah Mesra Ibu Jari (4 Tab) -->
  <nav aria-label="Navigasi Utama" class="mobile-bottom-nav fixed bottom-0 inset-x-0 z-30 bg-white/95 backdrop-blur border-t border-slate-200 px-2 pt-1.5">
    <div class="max-w-3xl mx-auto grid grid-cols-4 gap-1">
      <button type="button" data-nav="utama" onclick="navigateTab('utama')" class="bottom-nav-btn flex flex-col items-center justify-center py-2 rounded-2xl text-[11px] font-bold transition cursor-pointer">
        <svg class="w-5 h-5 mb-0.5" fill="none" stroke="currentColor" stroke-width="2.1" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6" />
        </svg>
        <span>Utama</span>
      </button>

      <button type="button" data-nav="resit" onclick="navigateTab('resit')" class="bottom-nav-btn flex flex-col items-center justify-center py-2 rounded-2xl text-[11px] font-bold transition cursor-pointer">
        <svg class="w-5 h-5 mb-0.5" fill="none" stroke="currentColor" stroke-width="2.1" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z" />
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z" />
        </svg>
        <span>Resit</span>
      </button>

      <button type="button" data-nav="rekod" onclick="navigateTab('rekod')" class="bottom-nav-btn flex flex-col items-center justify-center py-2 rounded-2xl text-[11px] font-bold transition cursor-pointer">
        <svg class="w-5 h-5 mb-0.5" fill="none" stroke="currentColor" stroke-width="2.1" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2" />
        </svg>
        <span>Rekod</span>
      </button>

      <button type="button" data-nav="komitmen" onclick="navigateTab('komitmen')" class="bottom-nav-btn flex flex-col items-center justify-center py-2 rounded-2xl text-[11px] font-bold transition cursor-pointer">
        <svg class="w-5 h-5 mb-0.5" fill="none" stroke="currentColor" stroke-width="2.1" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
        </svg>
        <span>Komitmen</span>
      </button>
    </div>
  </nav>

  <!-- Modal / Bottom Sheet -->
  <div id="sheet-backdrop" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-2xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div id="sheet-panel" class="bg-white w-full sm:max-w-md rounded-t-3xl sm:rounded-2xl border border-slate-200 max-h-[88vh] overflow-y-auto p-5 shadow-2xl anim-enter">
      <div class="flex items-center justify-between pb-3 border-b border-slate-100">
        <h3 id="sheet-title" class="text-base font-extrabold text-slate-900"></h3>
        <button type="button" onclick="closeSheet()" aria-label="Tutup" class="p-1.5 rounded-xl text-slate-400 hover:text-slate-700 hover:bg-slate-100 cursor-pointer">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div id="sheet-content" class="pt-4"></div>
    </div>
  </div>

  <script>
    const POKETKU_STORAGE_KEY = 'poketku_azri_v2';
    const GEMINI_API_STORAGE_KEY = 'poketku_gemini_api_key_v1';
    const DEFAULT_TELEGRAM_BOT_TOKEN = '7448772251:AAG_3QmxfMD9EQAmBCwHHre2fEzExts-3RE';

    const EXPENSE_CATEGORIES = [
      'Makanan & Minuman',
      'Minyak & Tol',
      'Barang Dapur',
      'Utiliti',
      'Lain-lain'
    ];

    /**
     * Pengurusan Kunci Gemini API di localStorage & Diagnostik Ralat
     */
    function persistGeminiKey(val) {
      const trimmed = (val || '').replace(/\s+/g, '').trim();
      localStorage.setItem(GEMINI_API_STORAGE_KEY, trimmed);
      refreshGeminiKeyBadge();
    }

    function toggleGeminiKeyVisibility() {
      const field = document.getElementById('gemini-key-field');
      const btn = document.getElementById('toggle-gemini-key-btn');
      if (!field || !btn) return;
      const isHidden = field.type === 'password';
      field.type = isHidden ? 'text' : 'password';
      btn.textContent = isHidden ? 'Sorok' : 'Tunjuk';
    }

    function clearStoredGeminiKey() {
      localStorage.removeItem(GEMINI_API_STORAGE_KEY);
      const field = document.getElementById('gemini-key-field');
      if (field) field.value = '';
      hideGeminiDiagnosticBox();
      refreshGeminiKeyBadge();
      showToast('Kunci Gemini API dipadam.', 'info');
    }

    function refreshGeminiKeyBadge() {
      const key = (localStorage.getItem(GEMINI_API_STORAGE_KEY) || '').replace(/\s+/g, '').trim();
      const field = document.getElementById('gemini-key-field');
      const pill = document.getElementById('gemini-key-pill');
      const warnBox = document.getElementById('gemini-key-format-warning');

      if (field && field.value !== key) field.value = key;

      if (!key) {
        pill.textContent = 'Tiada Kunci';
        pill.className = 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-slate-200 text-slate-700';
        if (warnBox) warnBox.classList.add('hidden');
        return;
      }

      if (!key.startsWith('AIza')) {
        pill.textContent = 'Format Tidak Sah';
        pill.className = 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-amber-100 text-amber-800';
        if (warnBox) {
          const prefixHint = key.startsWith('AQ.')
            ? 'Kunci yang bermula dengan <code class="font-mono font-bold">AQ.</code> bukan Gemini API Key yang sah daripada Google AI Studio.'
            : 'Format kunci ini tidak bermula dengan <code class="font-mono font-bold">AIza...</code>.';
          warnBox.innerHTML = `<strong>Amaran Format API Key:</strong> ${prefixHint} Sila dapatkan kunci API standard Google AI Studio yang bermula dengan <code class="font-mono font-bold">AIza...</code> di <span class="underline">aistudio.google.com</span>.`;
          warnBox.classList.remove('hidden');
        }
      } else {
        pill.textContent = 'Tersimpan (AIza...)';
        pill.className = 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-800';
        if (warnBox) warnBox.classList.add('hidden');
      }
    }

    function showGeminiDiagnosticBox(htmlContent, variant = 'error') {
      const box = document.getElementById('gemini-diagnostic-box');
      if (!box) return;
      const styles = {
        error: 'bg-rose-50 border-rose-300 text-rose-950',
        success: 'bg-emerald-50 border-emerald-300 text-emerald-950',
        info: 'bg-sky-50 border-sky-300 text-sky-950'
      };
      box.className = `rounded-xl border p-3 text-xs leading-relaxed space-y-1.5 ${styles[variant] || styles.info}`;
      box.innerHTML = htmlContent;
      box.classList.remove('hidden');
    }

    function hideGeminiDiagnosticBox() {
      const box = document.getElementById('gemini-diagnostic-box');
      if (box) {
        box.classList.add('hidden');
        box.innerHTML = '';
      }
    }

    /**
     * Panggil Endpoint Gemini API dengan header x-goog-api-key & lapor ralat terperinci
     */
    async function requestGeminiGenerateContent(modelName, apiKey, payload) {
      const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(modelName)}:generateContent`;
      const response = await fetch(endpoint, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'x-goog-api-key': apiKey
        },
        body: JSON.stringify(payload)
      });

      const rawBody = await response.text();
      let parsedBody = null;
      try {
        parsedBody = JSON.parse(rawBody);
      } catch (_) {
        parsedBody = null;
      }

      if (!response.ok) {
        const apiErr = parsedBody?.error || {};
        const err = new Error(apiErr.message || rawBody || `Permintaan gagal dengan status HTTP ${response.status}`);
        err.httpStatus = response.status;
        err.apiStatus = apiErr.status || response.statusText || 'HTTP_ERROR';
        err.modelName = modelName;
        err.rawResponse = rawBody;
        throw err;
      }

      return { data: parsedBody, modelName };
    }

    /**
     * Analisis Imej Resit Menggunakan Gemini API (dengan diagnostik ralat penuh)
     */
    async function analyzeReceiptImage() {
      const rawInput = document.getElementById('gemini-key-field').value || localStorage.getItem(GEMINI_API_STORAGE_KEY) || '';
      const apiKey = rawInput.replace(/\s+/g, '').trim();
      persistGeminiKey(apiKey);

      if (!apiKey) {
        showGeminiDiagnosticBox(
          '<strong>Tiada Gemini API Key:</strong> Sila masukkan kunci API anda daripada Google AI Studio (bermula dengan <code class="font-mono">AIza...</code>) dahulu.',
          'error'
        );
        showToast('Sila masukkan Gemini API Key dahulu.', 'error');
        return;
      }

      if (!receiptBase64Data) {
        showGeminiDiagnosticBox(
          '<strong>Tiada Gambar Resit:</strong> Sila tekan <em>Kamera Belakang</em> atau <em>Galeri / Fail</em> untuk memilih gambar resit sebelum menekan analisis.',
          'error'
        );
        showToast('Sila ambil atau pilih gambar resit dahulu.', 'error');
        return;
      }

      const btn = document.getElementById('analyze-receipt-btn');
      const oldLabel = btn.textContent;
      btn.disabled = true;
      btn.textContent = 'Menganalisis resit dengan Gemini AI...';
      hideGeminiDiagnosticBox();

      try {
        const prompt = `Baca gambar resit atau butiran pesanan ini dan pulangkan objek JSON sah sahaja tanpa tanda markdown.
Format JSON:
{
  "tarikh": "YYYY-MM-DD",
  "kedai": "Nama kedai atau penjual",
  "kategori": "Makanan & Minuman | Minyak & Tol | Barang Dapur | Utiliti | Lain-lain",
  "jumlah": 0.00,
  "nota": "Ringkasan ringkas item"
}
Jika tarikh tiada, guna "${todayISO()}".`;

        const payload = {
          contents: [
            {
              parts: [
                { text: prompt },
                {
                  inlineData: {
                    mimeType: receiptMimeType,
                    data: receiptBase64Data
                  }
                }
              ]
            }
          ]
        };

        let result;
        try {
          result = await requestGeminiGenerateContent('gemini-2.5-flash', apiKey, payload);
        } catch (primaryErr) {
          // Cuba fallback ke gemini-flash-latest hanya jika model tidak ditemui (404)
          if (primaryErr.httpStatus === 404) {
            result = await requestGeminiGenerateContent('gemini-flash-latest', apiKey, payload);
          } else {
            throw primaryErr;
          }
        }

        const raw = result.data?.candidates?.[0]?.content?.parts?.[0]?.text || '';
        if (!raw) {
          const finishReason = result.data?.candidates?.[0]?.finishReason || 'TIADA_OUTPUT';
          const blockErr = new Error(`Model tidak memulangkan teks analisis (finishReason: ${finishReason}).`);
          blockErr.httpStatus = 200;
          blockErr.apiStatus = finishReason;
          blockErr.modelName = result.modelName;
          throw blockErr;
        }

        const cleaned = raw.replace(/```json\s*/gi, '').replace(/```\s*/g, '').trim();
        let parsed;
        try {
          parsed = JSON.parse(cleaned);
        } catch (jsonErr) {
          const parseErr = new Error(`Output AI bukan JSON sah: ${cleaned.slice(0, 180)}`);
          parseErr.httpStatus = 200;
          parseErr.apiStatus = 'JSON_PARSE_ERROR';
          parseErr.modelName = result.modelName;
          throw parseErr;
        }

        document.getElementById('receipt-date').value = parsed.tarikh || todayISO();
        document.getElementById('receipt-merchant').value = parsed.kedai || '';
        document.getElementById('receipt-category').value = EXPENSE_CATEGORIES.includes(parsed.kategori)
          ? parsed.kategori
          : 'Lain-lain';
        document.getElementById('receipt-amount').value = Number(parsed.jumlah) > 0
          ? Number(parsed.jumlah).toFixed(2)
          : '';
        document.getElementById('receipt-note').value = parsed.nota || '';

        showGeminiDiagnosticBox(
          `<strong>Berjaya dianalisis (${escapeText(result.modelName)}):</strong> Butiran resit telah diisi ke dalam borang di bawah. Semak jumlah & kategori sebelum menekan <em>Simpan Rekod Resit</em>.`,
          'success'
        );
        showToast('Resit berjaya dianalisis oleh Gemini AI!', 'success');
      } catch (err) {
        const isNetworkError = !err.httpStatus;
        const statusLabel = isNetworkError
          ? 'RALAT RANGKAIAN / CORS (Tiada respons pelayan)'
          : `HTTP ${escapeText(err.httpStatus)} (${escapeText(err.apiStatus || 'ERROR')})`;

        const formatHint = !apiKey.startsWith('AIza')
          ? `<p class="pt-1 text-amber-900 bg-amber-100/80 border border-amber-300 rounded-lg px-2.5 py-1.5"><strong>Punca Dikesan:</strong> Kunci anda bermula dengan <code class="font-mono font-bold">${escapeText(apiKey.slice(0, 4))}</code>, bukan <code class="font-mono font-bold">AIza...</code>. Kunci seperti <code class="font-mono">AQ....</code> bukan Gemini API Key yang sah daripada Google AI Studio.</p>`
          : isNetworkError
            ? `<p class="pt-1 text-rose-900"><strong>Petunjuk:</strong> Pastikan sambungan internet aktif atau cuba buka aplikasi melalui pelayar Chrome (bukan paparan pratonton terhad yang menyekat sambungan luar).</p>`
            : '';

        showGeminiDiagnosticBox(
          `
            <div class="flex items-center justify-between gap-2">
              <strong class="text-rose-950">Diagnostik Ralat Gemini API</strong>
              <span class="text-[10px] font-mono font-bold px-2 py-0.5 rounded bg-rose-200/80 text-rose-950">${statusLabel}</span>
            </div>
            <p class="font-mono text-[11px] bg-white/80 border border-rose-200 rounded-lg p-2 break-words text-rose-950">${escapeText(err.message || 'Ralat tidak diketahui')}</p>
            ${formatHint}
          `,
          'error'
        );
        showToast(isNetworkError ? 'Ralat rangkaian/CORS semasa hubungi Gemini.' : `Ralat Gemini API: HTTP ${err.httpStatus}`, 'error');
      } finally {
        btn.disabled = false;
        btn.textContent = oldLabel;
      }
    }

    /**
     * Borang Tambah / Sunting Resit
     */
    function resetReceiptForm() {
      document.getElementById('receipt-edit-id').value = '';
      document.getElementById('receipt-form-heading').textContent = 'Borang Resit Perbelanjaan';
      document.getElementById('receipt-submit-btn').textContent = 'Simpan Rekod Resit';
      document.getElementById('receipt-date').value = `${appState.selectedMonth}-03`;
      document.getElementById('receipt-amount').value = '';
      document.getElementById('receipt-merchant').value = '';
      document.getElementById('receipt-category').value = 'Makanan & Minuman';
      document.getElementById('receipt-note').value = '';
    }

    function startEditReceipt(id) {
      const target = appState.expenses.find((e) => e.id === id);
      if (!target) return;
      navigateTab('resit');
      document.getElementById('receipt-edit-id').value = target.id;
      document.getElementById('receipt-form-heading').textContent = 'Sunting Rekod Resit';
      document.getElementById('receipt-submit-btn').textContent = 'Kemas Kini Resit';
      document.getElementById('receipt-date').value = target.date;
      document.getElementById('receipt-amount').value = Number(target.amount).toFixed(2);
      document.getElementById('receipt-merchant').value = target.merchant;
      document.getElementById('receipt-category').value = EXPENSE_CATEGORIES.includes(target.category)
        ? target.category
        : 'Lain-lain';
      document.getElementById('receipt-note').value = target.note || '';
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function saveReceiptForm(event) {
      event.preventDefault();
      const editId = document.getElementById('receipt-edit-id').value.trim();
      const date = document.getElementById('receipt-date').value;
      const amount = parseFloat(document.getElementById('receipt-amount').value);
      const merchant = document.getElementById('receipt-merchant').value.trim();
      const category = document.getElementById('receipt-category').value;
      const note = document.getElementById('receipt-note').value.trim();

      if (!date || isNaN(amount) || amount <= 0 || !merchant) {
        showToast('Sila lengkapkan tarikh, jumlah dan nama kedai.', 'error');
        return;
      }

      const item = {
        id: editId || `exp-${Date.now()}`,
        date,
        amount: Number(amount.toFixed(2)),
        merchant,
        category,
        note
      };

      if (editId) {
        appState.expenses = appState.expenses.map((e) => (e.id === editId ? item : e));
        showToast('Rekod resit dikemas kini.', 'success');
      } else {
        appState.expenses.unshift(item);
        showToast(`Resit ${merchant} (${formatMYR(item.amount)}) disimpan!`, 'success');
      }

      const mKey = extractMonthKey(date);
      if (mKey) appState.selectedMonth = mKey;
      persistAppState();
      resetReceiptForm();
      clearReceiptPreview();
      navigateTab('utama');
    }

    function removeExpenseItem(id) {
      appState.expenses = appState.expenses.filter((e) => e.id !== id);
      persistAppState();
      renderScreen();
      showToast('Rekod perbelanjaan dipadam.', 'info');
    }

    /**
     * Pengurusan Duit Masuk
     */
    function updateBaseIncomeValue(val) {
      const n = parseFloat(val);
      if (isNaN(n) || n < 0) return;
      appState.baseIncome = Number(n.toFixed(2));
      persistAppState();
      renderScreen();
      showToast('Pendapatan asas bulanan dikemas kini.', 'success');
    }

    function openIncomeModal(id = null) {
      const existing = id ? appState.incomes.find((i) => i.id === id) : null;
      openSheet(existing ? 'Sunting Duit Masuk' : 'Tambah Duit Masuk', `
        <form onsubmit="submitIncomeForm(event, '${existing ? existing.id : ''}')" class="space-y-3.5">
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Tarikh</label>
              <input name="date" type="date" required value="${existing ? existing.date : `${appState.selectedMonth}-01`}" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Jumlah (RM)</label>
              <input name="amount" type="number" step="0.01" min="0.01" required value="${existing ? existing.amount : ''}" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm tabular-nums" />
            </div>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Sumber Duit Masuk</label>
            <input name="source" type="text" required placeholder="Contoh: Gaji, Bonus, Komisen" value="${escapeText(existing ? existing.source : '')}" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Nota</label>
            <input name="note" type="text" value="${escapeText(existing ? existing.note : '')}" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm" />
          </div>
          <button type="submit" class="w-full py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold cursor-pointer">
            Simpan Duit Masuk
          </button>
        </form>
      `);
    }

    function submitIncomeForm(event, id) {
      event.preventDefault();
      const fd = new FormData(event.target);
      const record = {
        id: id || `inc-${Date.now()}`,
        date: fd.get('date'),
        amount: Number(parseFloat(fd.get('amount')).toFixed(2)),
        source: String(fd.get('source') || '').trim(),
        note: String(fd.get('note') || '').trim()
      };
      if (!record.date || isNaN(record.amount) || record.amount <= 0 || !record.source) return;

      if (id) {
        appState.incomes = appState.incomes.map((i) => (i.id === id ? record : i));
      } else {
        appState.incomes.unshift(record);
      }
      persistAppState();
      closeSheet();
      renderScreen();
      showToast('Duit masuk berjaya disimpan.', 'success');
    }

    function removeIncomeItem(id) {
      appState.incomes = appState.incomes.filter((i) => i.id !== id);
      persistAppState();
      renderScreen();
      showToast('Rekod duit masuk dipadam.', 'info');
    }

    /**
     * Pengurusan 16 Komitmen Tetap
     */
    function changeCommitmentFilter(filterName) {
      currentCommitmentFilter = filterName;
      renderScreen();
    }

    function toggleCommitmentPaidStatus(id) {
      appState.commitments = appState.commitments.map((c) => {
        if (c.id !== id) return c;
        const willBePaid = c.status !== 'Dah Bayar';
        return {
          ...c,
          status: willBePaid ? 'Dah Bayar' : 'Belum Bayar',
          paidDate: willBePaid ? todayISO() : ''
        };
      });
      persistAppState();
      renderScreen();
      showToast('Status komitmen dikemas kini.', 'success');
    }

    function markSingleCommitmentPaid(id) {
      appState.commitments = appState.commitments.map((c) =>
        c.id === id ? { ...c, status: 'Dah Bayar', paidDate: todayISO() } : c
      );
      persistAppState();
      renderScreen();
      showToast('Komitmen ditandakan Dah Bayar!', 'success');
    }

    function resetAllCommitmentsUnpaid() {
      appState.commitments = appState.commitments.map((c) => ({
        ...c,
        status: 'Belum Bayar',
        paidDate: ''
      }));
      persistAppState();
      renderScreen();
      showToast('Semua 16 komitmen direset ke Belum Bayar.', 'info');
    }

    /**
     * Kiraan Bulanan & Render Paparan
     */
    function buildMonthSelector() {
      const select = document.getElementById('month-filter');
      const months = new Set(['2026-11', '2026-12', '2027-01', appState.selectedMonth]);
      appState.expenses.forEach((e) => {
        const k = extractMonthKey(e.date);
        if (k) months.add(k);
      });
      appState.incomes.forEach((i) => {
        const k = extractMonthKey(i.date);
        if (k) months.add(k);
      });

      const sorted = Array.from(months).sort().reverse();
      if (!sorted.includes(appState.selectedMonth)) {
        appState.selectedMonth = sorted[0] || '2026-12';
      }

      select.innerHTML = sorted
        .map((m) => `<option value="${m}" ${m === appState.selectedMonth ? 'selected' : ''}>${m}</option>`)
        .join('');

      select.onchange = (e) => {
        appState.selectedMonth = e.target.value;
        persistAppState();
        renderScreen();
      };
    }

    function calculateMonthSummary(month) {
      const monthExpenses = appState.expenses.filter((e) => extractMonthKey(e.date) === month);
      const monthIncomes = appState.incomes.filter((i) => extractMonthKey(i.date) === month);

      const incomeSum = monthIncomes.length > 0
        ? monthIncomes.reduce((acc, item) => acc + (Number(item.amount) || 0), 0)
        : (Number(appState.baseIncome) || 0);

      const totalCommitment = appState.commitments.reduce(
        (acc, c) => acc + (Number(c.monthlyAmount) || 0),
        0
      );

      const paidList = appState.commitments.filter((c) => c.status === 'Dah Bayar');
      const unpaidList = appState.commitments.filter((c) => c.status !== 'Dah Bayar');

      const paidCommitmentSum = paidList.reduce((acc, c) => acc + (Number(c.monthlyAmount) || 0), 0);
      const unpaidCommitmentSum = unpaidList.reduce((acc, c) => acc + (Number(c.monthlyAmount) || 0), 0);

      const expenseSum = monthExpenses.reduce((acc, e) => acc + (Number(e.amount) || 0), 0);
      const netBalance = incomeSum - totalCommitment - expenseSum;

      return {
        monthExpenses,
        monthIncomes,
        incomeSum,
        totalCommitment,
        paidList,
        unpaidList,
        paidCommitmentSum,
        unpaidCommitmentSum,
        expenseSum,
        netBalance
      };
    }

    function renderScreen() {
      buildMonthSelector();
      syncTelegramInputs();
      const summary = calculateMonthSummary(appState.selectedMonth);
      renderUtamaTab(summary);
      renderRekodTab(summary);
      renderKomitmenTab(summary);
    }

    function renderUtamaTab(summary) {
      const reminderEl = document.getElementById('utama-reminder-panel');
      if (summary.unpaidList.length === 0) {
        reminderEl.className = 'rounded-2xl border border-emerald-200 bg-emerald-50 p-4 flex items-center justify-between gap-3';
        reminderEl.innerHTML = `
          <div>
            <p class="text-xs font-extrabold text-emerald-950">Semua 16 Komitmen Telah Dibayar</p>
            <p class="text-[11px] text-emerald-800">Tiada bil komitmen berstatus Belum Bayar.</p>
          </div>
          <span class="px-2.5 py-1 rounded-xl bg-emerald-600 text-white text-[11px] font-bold">Selesai</span>
        `;
      } else {
        const topUnpaid = summary.unpaidList.slice(0, 4);
        const extra = summary.unpaidList.length - topUnpaid.length;
        reminderEl.className = 'rounded-2xl border border-rose-200 bg-rose-50/90 p-4 space-y-3';
        reminderEl.innerHTML = `
          <div class="flex items-start justify-between gap-2">
            <div>
              <p class="text-xs font-extrabold text-rose-950">
                Peringatan Komitmen Belum Bayar (${summary.unpaidList.length} item)
              </p>
              <p class="text-[11px] text-rose-800 tabular-nums">
                Jumlah belum bayar: <strong>${formatMYR(summary.unpaidCommitmentSum)}</strong>
              </p>
            </div>
            <button
              type="button"
              onclick="sendUnpaidCommitmentsTelegram()"
              class="shrink-0 px-3 py-1.5 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-[11px] font-bold shadow-2xs cursor-pointer"
            >
              Hantar Reminder Telegram
            </button>
          </div>
          <div class="space-y-2">
            ${topUnpaid.map((c) => `
              <div class="bg-white rounded-xl border border-rose-200/80 p-2.5 flex items-center justify-between gap-2">
                <div class="min-w-0">
                  <div class="flex items-center gap-1.5 flex-wrap">
                    <span class="text-[10px] font-bold px-1.5 py-0.5 rounded-md bg-rose-100 text-rose-800">Akhir: ${c.dueDay}hb</span>
                    <span class="text-xs font-bold text-slate-900 truncate">${escapeText(c.name)}</span>
                  </div>
                  <p class="text-[11px] font-bold text-slate-700 tabular-nums mt-0.5">${formatMYR(c.monthlyAmount)}/bln</p>
                </div>
                <div class="flex items-center gap-1.5 shrink-0">
                  <button
                    type="button"
                    onclick="sendSingleCommitmentTelegram('${c.id}')"
                    class="px-2 py-1.5 rounded-lg bg-sky-50 hover:bg-sky-100 text-sky-800 border border-sky-200 text-[10px] font-bold cursor-pointer"
                  >
                    Telegram
                  </button>
                  <button
                    type="button"
                    onclick="markSingleCommitmentPaid('${c.id}')"
                    class="px-2.5 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-[10px] font-bold cursor-pointer"
                  >
                    Tandakan Dah Bayar
                  </button>
                </div>
              </div>
            `).join('')}
          </div>
          <div class="flex items-center justify-between text-[11px]">
            <span class="font-semibold text-rose-800">${extra > 0 ? `+ ${extra} lagi komitmen belum dibayar` : 'Semua komitmen belum bayar dipaparkan'}</span>
            <button type="button" onclick="navigateTab('komitmen')" class="font-bold text-rose-950 underline cursor-pointer">
              Lihat Semua 16 →
            </button>
          </div>
        `;
      }

      const netClass = summary.netBalance >= 0 ? 'text-emerald-700' : 'text-rose-700';
      document.getElementById('utama-kpi-cards').innerHTML = `
        <div class="bg-white rounded-2xl border border-slate-200 p-3.5 shadow-2xs">
          <p class="text-[11px] font-semibold text-slate-500">Duit Masuk</p>
          <p class="text-base sm:text-lg font-extrabold text-slate-900 tabular-nums mt-1">${formatMYR(summary.incomeSum)}</p>
          <p class="text-[10px] text-slate-400 mt-0.5">${escapeText(appState.selectedMonth)}</p>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-3.5 shadow-2xs">
          <p class="text-[11px] font-semibold text-slate-500">Komitmen Tetap</p>
          <p class="text-base sm:text-lg font-extrabold text-amber-700 tabular-nums mt-1">${formatMYR(summary.totalCommitment)}</p>
          <p class="text-[10px] text-slate-500 mt-0.5">${summary.paidList.length}/16 dah bayar</p>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-3.5 shadow-2xs">
          <p class="text-[11px] font-semibold text-slate-500">Belanja Resit</p>
          <p class="text-base sm:text-lg font-extrabold text-rose-700 tabular-nums mt-1">${formatMYR(summary.expenseSum)}</p>
          <p class="text-[10px] text-slate-500 mt-0.5">${summary.monthExpenses.length} resit</p>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-3.5 shadow-2xs">
          <p class="text-[11px] font-semibold text-slate-500">Baki Bersih</p>
          <p class="text-base sm:text-lg font-extrabold ${netClass} tabular-nums mt-1">${formatMYR(summary.netBalance)}</p>
          <p class="text-[10px] text-slate-500 mt-0.5">Aliran tunai</p>
        </div>
      `;

      document.getElementById('utama-category-bars').innerHTML = EXPENSE_CATEGORIES.map((cat) => {
        const spent = summary.monthExpenses
          .filter((e) => e.category === cat)
          .reduce((acc, e) => acc + (Number(e.amount) || 0), 0);
        const cap = Number(appState.categoryBudgets[cat]) || 1;
        const pct = Math.min(100, Math.round((spent / cap) * 100));
        const over = spent > cap;
        const color = over ? 'bg-rose-600' : pct >= 80 ? 'bg-amber-500' : 'bg-emerald-600';

        return `
          <div class="space-y-1">
            <div class="flex justify-between text-xs">
              <span class="font-semibold text-slate-800">${escapeText(cat)}</span>
              <span class="tabular-nums font-bold ${over ? 'text-rose-700' : 'text-slate-700'}">
                ${formatMYR(spent)} <span class="font-normal text-slate-400">/ ${formatMYR(cap)}</span>
              </span>
            </div>
            <div class="w-full h-2 rounded-full bg-slate-100 overflow-hidden">
              <div class="h-full rounded-full ${color}" style="width: ${pct}%"></div>
            </div>
          </div>
        `;
      }).join('');

      document.getElementById('cf-income').textContent = formatMYR(summary.incomeSum);
      document.getElementById('cf-commitments').textContent = `- ${formatMYR(summary.totalCommitment)}`;
      document.getElementById('cf-expenses').textContent = `- ${formatMYR(summary.expenseSum)}`;
      const cfNet = document.getElementById('cf-net');
      cfNet.textContent = formatMYR(summary.netBalance);
      cfNet.className = `text-base font-extrabold tabular-nums ${netClass}`;

      const feed = [
        ...summary.monthExpenses.map((e) => ({
          date: e.date,
          title: e.merchant,
          sub: e.category,
          val: -Math.abs(Number(e.amount) || 0)
        })),
        ...summary.monthIncomes.map((i) => ({
          date: i.date,
          title: i.source,
          sub: 'Duit Masuk',
          val: Math.abs(Number(i.amount) || 0)
        }))
      ].sort((a, b) => (b.date || '').localeCompare(a.date || '')).slice(0, 5);

      const recentHost = document.getElementById('utama-recent-activity');
      if (feed.length === 0) {
        recentHost.innerHTML = `<p class="py-5 text-center text-xs text-slate-400">Tiada transaksi bulan ini.</p>`;
      } else {
        recentHost.innerHTML = feed.map((row) => {
          const pos = row.val >= 0;
          return `
            <div class="py-2.5 flex items-center justify-between gap-2">
              <div class="min-w-0">
                <p class="text-xs sm:text-sm font-bold text-slate-900 truncate">${escapeText(row.title)}</p>
                <p class="text-[11px] text-slate-500">${escapeText(row.date)} • ${escapeText(row.sub)}</p>
              </div>
              <span class="text-xs sm:text-sm font-extrabold tabular-nums shrink-0 ${pos ? 'text-emerald-700' : 'text-rose-700'}">
                ${pos ? '+' : '-'} ${formatMYR(Math.abs(row.val))}
              </span>
            </div>
          `;
        }).join('');
      }
    }

    function renderRekodTab(summaryArg = null) {
      const summary = summaryArg || calculateMonthSummary(appState.selectedMonth);
      document.getElementById('base-income-field').value = appState.baseIncome;

      const incList = document.getElementById('rekod-income-list');
      if (summary.monthIncomes.length === 0) {
        incList.innerHTML = `
          <div class="rounded-xl bg-emerald-50/70 border border-emerald-200 p-3 flex items-center justify-between">
            <div>
              <p class="text-xs font-bold text-emerald-950">Gaji Asas Bulanan</p>
              <p class="text-[11px] text-emerald-700">Lalai bulanan aktif</p>
            </div>
            <span class="text-xs sm:text-sm font-extrabold text-emerald-900 tabular-nums">+ ${formatMYR(appState.baseIncome)}</span>
          </div>
        `;
      } else {
        incList.innerHTML = summary.monthIncomes.map((inc) => `
          <div class="rounded-xl border border-slate-200 p-3 flex items-center justify-between gap-2">
            <div class="min-w-0">
              <p class="text-xs sm:text-sm font-bold text-slate-900 truncate">${escapeText(inc.source)}</p>
              <p class="text-[11px] text-slate-500 truncate">${escapeText(inc.date)}${inc.note ? ' • ' + escapeText(inc.note) : ''}</p>
            </div>
            <div class="flex items-center gap-1.5 shrink-0">
              <span class="text-xs sm:text-sm font-extrabold text-emerald-700 tabular-nums">+ ${formatMYR(inc.amount)}</span>
              <button type="button" onclick="openIncomeModal('${inc.id}')" class="p-1.5 rounded-lg text-slate-500 hover:bg-slate-100 cursor-pointer" aria-label="Sunting Duit Masuk">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
                </svg>
              </button>
              <button type="button" onclick="removeIncomeItem('${inc.id}')" class="p-1.5 rounded-lg text-rose-600 hover:bg-rose-50 cursor-pointer" aria-label="Padam Duit Masuk">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                </svg>
              </button>
            </div>
          </div>
        `).join('');
      }

      const catSelected = document.getElementById('rekod-category-filter').value;
      const rows = summary.monthExpenses.filter((e) => catSelected === 'ALL' || e.category === catSelected);
      const subSum = rows.reduce((acc, e) => acc + (Number(e.amount) || 0), 0);
      document.getElementById('rekod-expense-subtotal').textContent = `Jumlah: ${formatMYR(subSum)}`;

      const expList = document.getElementById('rekod-expense-list');
      if (rows.length === 0) {
        expList.innerHTML = `<div class="rounded-xl border border-dashed border-slate-200 p-5 text-center text-xs text-slate-400">Tiada rekod perbelanjaan dipaparkan.</div>`;
      } else {
        expList.innerHTML = rows.map((exp) => `
          <div class="rounded-xl border border-slate-200 p-3 flex items-center justify-between gap-2">
            <div class="min-w-0">
              <div class="flex items-center gap-1.5 flex-wrap">
                <span class="text-xs sm:text-sm font-bold text-slate-900 truncate">${escapeText(exp.merchant)}</span>
                <span class="text-[10px] font-semibold px-2 py-0.5 rounded-full bg-slate-100 text-slate-700">${escapeText(exp.category)}</span>
              </div>
              <p class="text-[11px] text-slate-500 mt-0.5 truncate">${escapeText(exp.date)}${exp.note ? ' • ' + escapeText(exp.note) : ''}</p>
            </div>
            <div class="flex items-center gap-1.5 shrink-0">
              <span class="text-xs sm:text-sm font-extrabold text-rose-700 tabular-nums">${formatMYR(exp.amount)}</span>
              <button type="button" onclick="startEditReceipt('${exp.id}')" class="p-1.5 rounded-lg text-slate-500 hover:bg-slate-100 cursor-pointer" aria-label="Sunting Resit">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
                </svg>
              </button>
              <button type="button" onclick="removeExpenseItem('${exp.id}')" class="p-1.5 rounded-lg text-rose-600 hover:bg-rose-50 cursor-pointer" aria-label="Padam Resit">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                </svg>
              </button>
            </div>
          </div>
        `).join('');
      }
    }

    function renderKomitmenTab(summary) {
      document.querySelectorAll('.cfilter-btn').forEach((btn) => {
        const isSel = btn.dataset.cfilter === currentCommitmentFilter;
        btn.className = `cfilter-btn py-2.5 rounded-xl text-xs font-bold transition cursor-pointer ${
          isSel ? 'bg-slate-900 text-white' : 'bg-white text-slate-600 border border-slate-200'
        }`;
      });

      document.getElementById('komitmen-paid-sum').textContent = formatMYR(summary.paidCommitmentSum);
      document.getElementById('komitmen-unpaid-sum').textContent = formatMYR(summary.unpaidCommitmentSum);

      const list = appState.commitments.filter((c) => {
        if (currentCommitmentFilter === 'ALL') return true;
        return c.status === currentCommitmentFilter;
      });

      const host = document.getElementById('komitmen-items-list');
      if (list.length === 0) {
        host.innerHTML = `<div class="bg-white rounded-2xl border border-slate-200 p-6 text-center text-xs text-slate-400">Tiada komitmen dalam tapisan ini.</div>`;
        return;
      }

      host.innerHTML = list.map((item, idx) => {
        const paid = item.status === 'Dah Bayar';
        const cycleInfo = item.cycle === '6 Bulan Sekali'
          ? `6 Bulan Sekali (Bil: ${formatMYR(item.billingAmount)}) • Tarikh akhir: ${item.dueDay}hb`
          : `${item.cycle} • Tarikh akhir: ${item.dueDay}hb`;

        return `
          <div class="bg-white rounded-2xl border ${paid ? 'border-emerald-200' : 'border-slate-200'} p-3.5 shadow-2xs space-y-2.5">
            <div class="flex items-start justify-between gap-2">
              <div class="min-w-0">
                <div class="flex items-center gap-1.5 flex-wrap">
                  <span class="text-[10px] font-bold px-2 py-0.5 rounded-full ${paid ? 'bg-emerald-100 text-emerald-800' : 'bg-rose-100 text-rose-800'}">
                    ${escapeText(item.status)}
                  </span>
                  <span class="text-[10px] text-slate-500">${escapeText(cycleInfo)}</span>
                </div>
                <p class="text-xs sm:text-sm font-bold text-slate-900 mt-1">${idx + 1}. ${escapeText(item.name)}</p>
                ${paid && item.paidDate ? `<p class="text-[10px] text-emerald-700 font-semibold">Tarikh bayar: ${escapeText(item.paidDate)}</p>` : ''}
              </div>
              <span class="text-sm font-extrabold text-slate-900 tabular-nums shrink-0">${formatMYR(item.monthlyAmount)}/bln</span>
            </div>

            <div class="grid grid-cols-2 gap-2">
              <button
                type="button"
                onclick="toggleCommitmentPaidStatus('${item.id}')"
                class="py-2.5 px-3 rounded-xl text-xs font-bold transition cursor-pointer ${
                  paid
                    ? 'bg-slate-100 hover:bg-slate-200 text-slate-700'
                    : 'bg-emerald-600 hover:bg-emerald-700 text-white'
                }"
              >
                ${paid ? 'Tukar ke Belum Bayar' : 'Tandakan Dah Bayar'}
              </button>

              <button
                type="button"
                onclick="sendSingleCommitmentTelegram('${item.id}')"
                class="py-2.5 px-3 rounded-xl bg-sky-50 hover:bg-sky-100 text-sky-800 border border-sky-200 text-xs font-bold transition cursor-pointer"
              >
                Reminder Telegram
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    /**
     * Modal Laras Bajet & Tetapan / Sandaran JSON & CSV
     */
    function openBudgetSheet() {
      openSheet('Laras Had Bajet Bulanan', `
        <form onsubmit="saveBudgetSheet(event)" class="space-y-3">
          ${EXPENSE_CATEGORIES.map((cat) => `
            <div class="flex items-center justify-between gap-3">
              <label class="text-xs sm:text-sm font-semibold text-slate-700">${escapeText(cat)}</label>
              <input name="b_${encodeURIComponent(cat)}" type="number" step="10" min="0" required value="${appState.categoryBudgets[cat] || 0}" class="w-28 rounded-xl border border-slate-300 px-3 py-2 text-sm font-bold tabular-nums text-right" />
            </div>
          `).join('')}
          <button type="submit" class="w-full py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold cursor-pointer">
            Simpan Bajet
          </button>
        </form>
      `);
    }

    function saveBudgetSheet(event) {
      event.preventDefault();
      const fd = new FormData(event.target);
      EXPENSE_CATEGORIES.forEach((cat) => {
        const v = parseFloat(fd.get(`b_${encodeURIComponent(cat)}`));
        if (!isNaN(v) && v >= 0) appState.categoryBudgets[cat] = Number(v.toFixed(2));
      });
      persistAppState();
      closeSheet();
      renderScreen();
      showToast('Had bajet kategori dikemas kini.', 'success');
    }

    function openSettingsSheet() {
      const currentKey = (localStorage.getItem(GEMINI_API_STORAGE_KEY) || '').trim();
      openSheet('Tetapan & Sandaran Data', `
        <div class="space-y-4">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Gemini API Key</label>
            <input id="sheet-gemini-key" type="password" value="${escapeText(currentKey)}" placeholder="AIzaSy..." class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm" />
          </div>
          <button type="button" onclick="saveSettingsSheet()" class="w-full py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold cursor-pointer">
            Simpan Kunci API
          </button>

          <div class="pt-3 border-t border-slate-200 space-y-2">
            <p class="text-xs font-bold text-slate-800">Eksport & Import Sandaran</p>
            <div class="grid grid-cols-2 gap-2">
              <button type="button" onclick="downloadBackupJSON()" class="py-2.5 px-3 rounded-xl bg-emerald-50 hover:bg-emerald-100 text-emerald-900 border border-emerald-200 text-xs font-bold cursor-pointer">
                Eksport JSON
              </button>
              <button type="button" onclick="downloadExpensesCSV()" class="py-2.5 px-3 rounded-xl bg-sky-50 hover:bg-sky-100 text-sky-900 border border-sky-200 text-xs font-bold cursor-pointer">
                Eksport CSV
              </button>
            </div>
            <label class="block w-full text-center py-2.5 px-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 border border-slate-200 text-xs font-bold cursor-pointer">
              Import Sandaran JSON
              <input type="file" accept=".json,application/json" class="hidden" onchange="uploadBackupJSON(event)" />
            </label>
          </div>

          <div class="pt-3 border-t border-slate-200">
            <button type="button" onclick="restoreDefaultData()" class="w-full py-2.5 px-3 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-800 border border-rose-200 text-xs font-bold cursor-pointer">
              Reset Data Lalai (RM 6,500 & 16 Komitmen)
            </button>
          </div>
        </div>
      `);
    }

    function saveSettingsSheet() {
      const k = (document.getElementById('sheet-gemini-key').value || '').trim();
      localStorage.setItem(GEMINI_API_STORAGE_KEY, k);
      refreshGeminiKeyBadge();
      closeSheet();
      showToast('Kunci Gemini API disimpan.', 'success');
    }

    function downloadBackupJSON() {
      const blob = new Blob([JSON.stringify(appState, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `poketku-sandaran-${appState.selectedMonth}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('Sandaran JSON dimuat turun.', 'success');
    }

    function downloadExpensesCSV() {
      const header = ['Tarikh', 'Kedai', 'Kategori', 'Jumlah (RM)', 'Nota'];
      const lines = [
        header,
        ...appState.expenses.map((e) => [
          e.date,
          e.merchant,
          e.category,
          Number(e.amount || 0).toFixed(2),
          e.note || ''
        ])
      ];
      const csv = lines
        .map((row) => row.map((cell) => `"${String(cell).replace(/"/g, '""')}"`).join(','))
        .join('\n');
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `poketku-perbelanjaan-${appState.selectedMonth}.csv`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('Fail CSV dimuat turun.', 'success');
    }

    function uploadBackupJSON(event) {
      const file = event.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(String(reader.result || '{}'));
          const def = createInitialState();
          appState = {
            ...def,
            ...parsed,
            categoryBudgets: { ...def.categoryBudgets, ...(parsed.categoryBudgets || {}) },
            expenses: Array.isArray(parsed.expenses) ? parsed.expenses : def.expenses,
            incomes: Array.isArray(parsed.incomes) ? parsed.incomes : def.incomes,
            commitments: Array.isArray(parsed.commitments) && parsed.commitments.length > 0
              ? parsed.commitments
              : def.commitments,
            telegram: {
              ...def.telegram,
              ...(parsed.telegram || {}),
              botToken: (parsed.telegram && parsed.telegram.botToken)
                ? parsed.telegram.botToken
                : DEFAULT_TELEGRAM_BOT_TOKEN
            }
          };
          persistAppState();
          closeSheet();
          renderScreen();
          showToast('Data JSON berjaya diimport!', 'success');
        } catch (err) {
          showToast('Fail JSON tidak sah.', 'error');
        }
      };
      reader.readAsText(file);
      event.target.value = '';
    }

    function restoreDefaultData() {
      appState = createInitialState();
      persistAppState();
      closeSheet();
      renderScreen();
      showToast('Data lalai dipulihkan.', 'info');
    }

    function openSheet(title, html) {
      document.getElementById('sheet-title').textContent = title;
      document.getElementById('sheet-content').innerHTML = html;
      document.getElementById('sheet-backdrop').classList.remove('hidden');
    }

    function closeSheet() {
      document.getElementById('sheet-backdrop').classList.add('hidden');
      document.getElementById('sheet-content').innerHTML = '';
    }

    document.getElementById('sheet-backdrop').addEventListener('click', (e) => {
      if (e.target.id === 'sheet-backdrop') closeSheet();
    });

    /**
     * Pendaftaran Manifest PWA Dinamik (Untuk Add to Home Screen di Android Chrome)
     */
    function setupDynamicPWAManifest() {
      try {
        const iconSvg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><rect width="512" height="512" rx="112" fill="#0f766e"/><rect x="96" y="156" width="320" height="200" rx="36" fill="none" stroke="#ffffff" stroke-width="28"/><path d="M96 224h320" stroke="#ffffff" stroke-width="28"/><circle cx="352" cy="292" r="20" fill="#a7f3d0"/><text x="148" y="302" font-family="Arial,sans-serif" font-weight="bold" font-size="44" fill="#ffffff">RM</text></svg>`;
        const iconDataUri = `data:image/svg+xml;charset=utf-8,${encodeURIComponent(iconSvg)}`;

        const appleIcon = document.createElement('link');
        appleIcon.rel = 'apple-touch-icon';
        appleIcon.href = iconDataUri;
        document.head.appendChild(appleIcon);

        const manifestObj = {
          name: 'PoketKu — Perbelanjaan & Komitmen Bulanan',
          short_name: 'PoketKu',
          description: 'Aplikasi rekod perbelanjaan resit, duit masuk, dan peringatan 16 komitmen bulanan.',
          start_url: './',
          scope: './',
          display: 'standalone',
          orientation: 'portrait',
          background_color: '#f8fafc',
          theme_color: '#0f766e',
          icons: [
            {
              src: iconDataUri,
              sizes: '192x192',
              type: 'image/svg+xml',
              purpose: 'any maskable'
            },
            {
              src: iconDataUri,
              sizes: '512x512',
              type: 'image/svg+xml',
              purpose: 'any maskable'
            }
          ]
        };

        const blob = new Blob([JSON.stringify(manifestObj)], { type: 'application/manifest+json' });
        const manifestUrl = URL.createObjectURL(blob);
        const linkEl = document.createElement('link');
        linkEl.rel = 'manifest';
        linkEl.href = manifestUrl;
        document.head.appendChild(linkEl);
      } catch (_) {
        // Abaikan jika persekitaran sandbox menyekat Blob manifest
      }
    }

    // Mulakan aplikasi mudah alih PoketKu
    (function bootstrapPoketKu() {
      setupDynamicPWAManifest();
      resetReceiptForm();
      refreshGeminiKeyBadge();
      navigateTab('utama');
      runDailyAutoReminderIfNeeded();
    })();
  </script>
</body>
</html>
```
