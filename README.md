# UniSub Translator

**UniSub Translator** adalah ekstensi browser desktop berbasis **Manifest V3** untuk menerjemahkan subtitle video secara *real-time* di hampir semua website pemutar video (Chrome, Microsoft Edge, Brave, Opera, dan Vivaldi).

Ekstensi ini menggabungkan **pre-translation timeline** dengan **L1/L2 cache** agar terjemahan muncul tepat waktu mengikuti dialog asli tanpa delay jaringan.

---

## Download

- **[Download UniSub Translator v1.1.0 (ZIP)](https://github.com/mansuu29_/unisub-translator/releases/latest/download/unisub-translator.zip)**
- [Lihat halaman rilis & catatan versi](https://github.com/mansuu29_/unisub-translator/releases/latest)

---

## Fitur Utama

- **Sinkronisasi Real-Time Tanpa Delay:** Menyadap file subtitle (`.vtt`, `.srt`, YouTube `json3`/XML `timedtext`, Netflix/TTML, dan HTML5 `<track>`) lalu menerjemahkan **25 baris ke depan** secara *batch* sebelum dialognya diucapkan. Tampilan disinkronkan per-frame menggunakan `requestAnimationFrame` ke waktu pemutaran video dengan pembacaan cache `<1ms`.
- **Deteksi Otomatis Lintas Website:** Mendukung YouTube, Netflix, Video.js, JW Player, Plyr, Shaka Player, Coursera/VTT, video di dalam `<iframe>`, mode layar penuh (*fullscreen*), serta detektor DOM generik berbasis kedekatan posisi dengan elemen `<video>`.
- **3 Sumber Terjemahan Gratis (Tanpa API Key):**
  - **Auto (Disarankan):** Google Translate sebagai mesin utama dengan cadangan otomatis ke MyMemory jika terjadi *rate limit*.
  - **Google Translate:** Endpoint gratis `translate.googleapis.com` dengan dukungan *batch* hingga 18 baris per permintaan.
  - **AI Lokal Browser:** Menggunakan `Translator` dan `LanguageDetector` API bawaan perangkat di **Chrome 138+** dan **Edge 148+** tanpa kuota jaringan setelah model bahasa terunduh.
  - **MyMemory API:** Kuota gratis 5.000 karakter/hari (anonim), atau hingga 50.000 karakter/hari jika memasukkan email opsional.
- **20 Bahasa + Deteksi Otomatis:** Indonesia, Inggris, Jepang, Korea, Mandarin (Sederhana), Mandarin (Tradisional), Spanyol, Prancis, Jerman, Italia, Portugis, Rusia, Arab, Hindi, Thailand, Vietnam, Belanda, Turki, Polandia, dan Ibrani.
- **2 Mode Tampilan Subtitle:**
  - **Subtitle Ganda:** Menampilkan terjemahan dan teks asli secara bersamaan.
  - **Ganti Asli:** Menyembunyikan teks subtitle bawaan secara aman sehingga hanya terjemahan yang terlihat.
- **Slider Sinkronisasi Waktu & Keterbacaan:** Koreksi offset **`-1.50s` hingga `+1.50s`** (kelipatan `0.05s`) jika timestamp subtitle bawaan situs sedikit lebih cepat atau lambat, ditambah pengaturan ukuran teks (`14px`–`34px`) dan opasitas latar (`0%`–`100%`).

---

## Cara Instalasi

1. Download **`unisub-translator.zip`** dari tautan di atas.
2. **Extract** file ZIP tersebut ke satu folder permanen di komputer (jangan hapus foldernya selama ekstensi masih dipakai).
3. Buka browser desktop berbasis Chromium, lalu ketik alamat:
   - Chrome / Brave / Opera / Vivaldi: `chrome://extensions`
   - Microsoft Edge: `edge://extensions`
4. Aktifkan sakelar **Developer mode** di pojok kanan atas.
5. Klik tombol **Load unpacked**, lalu pilih folder **`unisub-translator`** hasil extract (folder yang langsung berisi `manifest.json`).
6. Muat ulang (*refresh*) tab video yang sedang terbuka agar ekstensi langsung aktif sejak awal pemuatan halaman.

> **Tips Windows:** Jika menyalin file secara manual, aktifkan **View → Show → File name extensions** di File Explorer untuk memastikan tidak ada file `.js`, `.css`, `.html`, atau `.json` yang tersimpan dengan akhiran `.txt` tersembunyi.

---

## Cara Penggunaan

1. **Buka video & nyalakan subtitle asli (CC):** Pastikan tombol CC/subtitle bawaan situs dalam posisi menyala agar ekstensi bisa membaca teks atau menyadap file subtitle-nya.
2. **Klik ikon UniSub Translator di toolbar browser:** Pastikan sakelar utama di kanan atas dalam posisi aktif.
3. **Cek kotak Status:**
   - Pada situs yang mendukung penyadapan file/track, akan muncul label seperti **`YouTube (json3) (Synced)`** atau **`HTML5 Track (Synced)`** beserta indikator **`Buffer siap: X/Y baris (0ms delay)`**.
   - Pada situs lain, ekstensi otomatis beralih ke mode **`DOM`** tanpa *debounce*.
4. **Atur bahasa & sumber terjemahan:** Pilih **Bahasa Asal** (atau biarkan `Otomatis`), **Terjemahkan ke**, serta **Sumber Terjemahan** sesuai kebutuhan.
5. **Jika memilih AI Lokal Browser (opsional):**
   - Pilih **Bahasa Asal** spesifik (bukan `Otomatis`).
   - Klik **Siapkan Model AI Lokal** dan tunggu unduhan model selesai.
   - Jika browser belum mendukung pasangan bahasa tersebut, ekstensi otomatis kembali memakai Google Translate.
6. **Jika ingin memakai MyMemory dengan kuota lebih besar (opsional):** Isi kolom email opsional pada panel **MyMemory** agar batas harian naik hingga 50.000 karakter/hari.
7. **Sesuaikan Sinkronisasi Waktu & Tampilan (jika perlu):** Geser slider **Sinkronisasi Waktu** ke arah **`+`** bila ingin terjemahan muncul lebih cepat atau ke **`-`** bila terlalu cepat, lalu atur ukuran teks dan opasitas latar sesuai kenyamanan layar.
8. **Bersihkan Cache (jika perlu):** Klik **Bersihkan Cache Terjemahan** di bagian bawah popup apabila ingin memaksa terjemahan ulang dari awal.

---

## Cara Update ke Versi Baru

1. Download dan **Extract** file `unisub-translator.zip` terbaru, lalu timpa isi folder lama.
2. Buka `chrome://extensions` (atau `edge://extensions`).
3. Klik ikon **Reload (↻)** pada kartu **UniSub Translator**, lalu *refresh* tab video.

---

## Struktur Proyek

```text
unisub-translator/
├── manifest.json   # Konfigurasi Manifest V3 dan izin ekstensi
├── page_hook.js    # Penyadap pasif respons subtitle (.vtt/.srt/json3/TTML)
├── background.js   # Service worker terjemahan batch, fallback & cache L2
├── content.js      # Mesin sinkronisasi timeline, cache L1, detektor DOM & overlay
├── styles.css      # Gaya overlay subtitle & penyembunyian subtitle bawaan
├── popup.html      # Antarmuka popup pengaturan ekstensi
└── popup.js        # Logika pengaturan, status tab & inisialisasi AI lokal
```

---

## Batasan & Catatan Privasi

- **Subtitle *hard-sub*:** Ekstensi hanya membaca subtitle berbasis teks (`textTracks`, respons file subtitle, dan elemen DOM), bukan teks yang sudah menyatu ke dalam piksel gambar video.
- **Dukungan browser:** Berjalan optimal di browser Chromium desktop. Fitur **AI Lokal Browser** saat ini tersedia di Chrome 138+ dan Edge 148+; Firefox dan Safari tidak didukung langsung oleh paket Manifest V3 ini.
- **Privasi & data:** Tidak ada riwayat penelusuran, data akun, maupun analitik yang dikumpulkan. Teks subtitle yang sedang diputar dikirim ke Google Translate atau MyMemory (sesuai pilihan mesin) untuk diterjemahkan, sementara pengaturan pengguna disimpan melalui `chrome.storage.sync`. Jika Anda mengisi email opsional MyMemory, alamat tersebut hanya diteruskan ke API MyMemory.
