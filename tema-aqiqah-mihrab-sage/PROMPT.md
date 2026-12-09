# Prompt: Implementasi Tema Aqiqah "Mihrab Sage" — Navija Undangan

## 1. Konteks project

Kamu membantu saya membangun **Navija Undangan** (undangan.navija.id), aplikasi web undangan digital untuk pernikahan, aqiqah, khitan, lamaran, dan syukuran.

- **Stack:** Laravel + Livewire, Blade, Alpine.js (bawaan Livewire), MySQL, Docker Compose (app, nginx, mysql, mailhog).
- **Prioritas tampilan HP (handphone):** desain dibuat untuk lebar 390 px. Di layar lebar, konten tetap satu kolom `max-width: 430px` di tengah, latar luar polos.
- **Larangan warna:** jangan pakai ungu di mana pun.
- Undangan dibuka publik lewat URL `/u/{slug}?to=Nama+Tamu`.
- Kalau di project sudah ada tema lain (misalnya `sunda-biru`), **pakai ulang** komponen bersama yang sudah ada: navigasi bawah, RSVP, ucapan, amplop digital, tabel `events`/`rsvps`/`wishes`/`gift_accounts`. Jangan bikin duplikat. Kalau belum ada, buat sebagai komponen bersama supaya bisa dipakai tema lain.

## 2. Langkah 0: ambil bahan desain (kerjakan dulu)

Bahan desain ada di repo GitHub publik **https://github.com/ujangwahyudi141/undangan-navija-template**, folder `tema-aqiqah-mihrab-sage/`. Jalankan dari root project Laravel:

    git clone --depth 1 https://github.com/ujangwahyudi141/undangan-navija-template /tmp/navija-template
    mkdir -p referensi/aqiqah-mihrab-sage
    cp -r /tmp/navija-template/tema-aqiqah-mihrab-sage/referensi/. referensi/aqiqah-mihrab-sage/
    mkdir -p public/themes/aqiqah-mihrab-sage
    cp -r /tmp/navija-template/tema-aqiqah-mihrab-sage/assets/. public/themes/aqiqah-mihrab-sage/
    rm -rf /tmp/navija-template

Pastikan `referensi/` ada di `.gitignore`. Folder ini cuma bahan acuan, bukan bagian aplikasi.

Tema ini cuma punya **satu file gambar**: `public/themes/aqiqah-mihrab-sage/muka-bayi.webp` (muka bayi kartun berpeci, latar transparan), yang dipasang sebagai `<image>` di dalam SVG ilustrasi bayi. Semua ornamen lain (mihrab, lentera, bintang, bulan sabit, bedong, daun) berupa SVG inline di file referensi.

Kalau clone gagal (misalnya repo sudah dijadikan private), berhenti dan minta saya menjalankan `gh auth login` dulu. Jangan menebak desain tanpa file referensi.

Sebelum menulis kode, **baca dan lihat dulu** semua file di `referensi/aqiqah-mihrab-sage/`, termasuk screenshot PNG.

## 3. Tugas

Implementasikan **tema aqiqah "Mihrab Sage"** (slug `aqiqah-mihrab-sage`, jenis acara `aqiqah`) sesuai desain.

- **Link desain (untuk saya, privat):** https://claude.ai/artifact/4zrGocqDCT4neCRyH1pEm9, board "Tema Aqiqah Mihrab Sage (HP)". Kamu tidak bisa membukanya, jadi **acuan kamu adalah file hasil Langkah 0.**
- **File referensi:**
  - `referensi/aqiqah-mihrab-sage/tema-aqiqah-mihrab-sage.dc.html`: sumber desain lengkap (markup, CSS, animasi, logika).
  - `referensi/aqiqah-mihrab-sage/screenshot-cover-tertutup-dan-dibuka.png`
  - `referensi/aqiqah-mihrab-sage/screenshot-halaman-penuh.png`: fitur kado aktif.
  - `referensi/aqiqah-mihrab-sage/screenshot-halaman-penuh-tanpa-kado.png`: fitur kado nonaktif.
- **Aset:** `public/themes/aqiqah-mihrab-sage/muka-bayi.webp`.

## 4. Cara membaca file referensi (`.dc.html`)

File itu dibuat dengan alat desain. Terjemahkan sintaksnya ke Laravel:

| Di referensi | Jadikan |
|---|---|
| `{{namaVariabel}}` | `{{ $variabel }}` di Blade, atau state Alpine/Livewire kalau dinamis |
| `<sc-for list="{{events}}" as="ev">` | `@foreach($events as $ev)` |
| `onClick="{{fungsi}}"` | `@click` (Alpine) atau `wire:click` (Livewire) |
| `class Component extends DCLogic { ... }` di `<script>` | logika Alpine.js (`x-data`) dan/atau komponen Livewire |
| `<helmet><style>...</style></helmet>` | file CSS tema `resources/css/themes/aqiqah-mihrab-sage.css` |
| `style="{{kadoStyle}}"` dan sejenisnya | `@if` di Blade (jangan render bagiannya sama sekali kalau nonaktif) |
| `/_blob/146c3684529d59a784328d776001c6c5` | `asset('themes/aqiqah-mihrab-sage/muka-bayi.webp')` |
| `data-props='{"$preview":...}'` | abaikan (hanya untuk pratinjau desain) |

**Salin persis** semua SVG inline (blok `<defs>`, mihrab, lentera, bintang, ilustrasi bayi, daun eucalyptus, deretan lengkung serambi, pembatas), semua `@keyframes`, dan nilai warna. Jangan ganti dengan library ikon atau gambar lain.

Semua class dan id berawalan `a1-`. Pertahankan awalan itu supaya tidak bentrok dengan tema lain.

## 5. Spesifikasi desain

**Palet:**
- Hijau hutan `#3E5A47`, hijau gelap `#2F4637`, sage tua `#5F7A62`, sage `#8EA58C`, sage muda `#DCE6D8`
- Mint `#EEF3EA`, krem `#FAF8F2`
- Emas `#C9A55C`, emas muda `#E8D3A0`
- Teks `#2E3A31`, teks isi `#4A564C`

**Font (Google Fonts):**
- Cormorant Garamond 500/600/700: judul dan nama
- Plus Jakarta Sans 400–800: teks utama
- Amiri: teks Arab

**Urutan bagian:**
1. **Cover** (tinggi 860 px, bukan section ber-id):
   - Bingkai lengkung mihrab hijau dengan pola bintang delapan emas, bulan sabit dan bintang di puncak.
   - Tiga lentera menggantung, bintang berkelip.
   - Ilustrasi bayi berbedong tidur di bulan sabit (muka kartun berpeci), atau foto bayi dalam bingkai lengkung putih bergaris emas kalau klien upload.
   - Teks: "مَا شَاءَ اللّٰهُ تَبَارَكَ اللّٰهُ", "Tasyakuran Aqiqah", nama bayi, tanggal.
   - Daun eucalyptus + baby's breath, kartu "Kepada Yth." berisi nama tamu, tombol **Buka Undangan**.
2. **Doa** (`id="a1-doa"`, hijau hutan): doa perlindungan untuk anak (HR. Bukhari), Arab dan terjemahan.
3. **Si Kecil** (`id="a1-bayi"`):
   - Salam pembuka dan foto/ilustrasi dalam bingkai mihrab.
   - Nama bayi, arti nama.
   - 3 kotak data lahir: jam + tanggal lahir, berat, panjang.
   - "Putra/Putri ke-… dari" + nama ayah dan ibu.
4. **Hitung mundur** (`id="a1-acara"`): "Insya Allah", 4 kotak berbentuk lengkung (hari/jam/menit/detik), tombol "Simpan ke Kalender".
5. **Waktu & Tempat** (`id="a1-lokasi"`): kartu berbentuk mihrab per acara (contoh: Cukur Rambut & Doa, Tasyakuran), masing-masing dengan tombol "Lihat Lokasi" ke Google Maps.
6. **Galeri** (`id="a1-galeri"`, hijau hutan).
7. **RSVP:** Hadir / Tidak hadir, jumlah tamu 1–5, kirim.
8. **Kado untuk Si Kecil** (`id="a1-kado"`, **opsional**, lihat bagian 7): kartu rekening dengan tombol salin, plus alamat kirim kado fisik.
9. **Ucapan & Doa** (`id="a1-ucapan"`): form doa dan daftar doa tamu.
10. **Penutup** (hijau hutan): "جَزَاكُمُ اللّٰهُ خَيْرًا", "Jazakumullahu Khairan" berkilau, nama orang tua, daun, footer "Dibuat dengan Navija Undangan".

Pemisah antarbagian berupa deretan lengkung kecil ala serambi masjid (SVG `arcade`) di tepi atas section, sesuai referensi.

## 6. Perilaku (wajib)

1. **Animasi masuk cover:**
   - Mihrab dan lentera turun dari atas (`a1-drop`, 1,4 detik; lentera delay 0,4 detik).
   - Teks muncul berurutan (`a1-in`, delay 0,6 s.d. 1,35 detik).
   - Kartu tamu delay 1,7 detik, tombol delay 1,9 detik.
2. **Animasi terus-menerus:**
   - Lentera bergoyang (`a1-swing`, 4 detik) dengan cahaya berdenyut (`a1-glowp`, 3 detik).
   - Bintang berkelip (`a1-tw`, 2,6 detik, delay berbeda-beda).
   - Bayi melayang naik-turun (`a1-float`, 5 detik), "z z" naik memudar.
   - Daun bergoyang (`a1-breeze`, 8 detik), tombol Buka berdenyut.
3. **Kunci scroll di cover:** sebelum "Buka Undangan" diklik, `body` di-`overflow: hidden`, navigasi bawah dan tombol musik belum tampil.
4. **Klik "Buka Undangan"**, berurutan:
   - Lepas kunci scroll.
   - Tambah class `open` di cover: bagian dalam mihrab jadi terang keemasan (`.a1-light` opacity 0 → 0,85 dalam 1,6 detik), lentera dan bintang berdenyut lebih cepat (1,4 dan 1,2 detik). Versi foto: foto membesar pelan (scale 1,08 dalam 6 detik).
   - Putar musik latar (mulai di event klik, supaya lolos autoplay policy).
   - Setelah **1,4 detik**, `scrollIntoView({behavior:'smooth'})` ke `#a1-doa`.
   - Navigasi bawah naik (delay 1 detik), lalu tombol musik muncul di kanan bawah (delay 1,3 detik).
5. **Navigasi bawah:**
   - `position: sticky; bottom: 0` dalam wrapper setinggi 0. Pembungkus `.a1` pakai `overflow-x: clip`, **bukan** `overflow: hidden`.
   - Menu: Si Kecil, Acara, Lokasi, Galeri, Doa (ikon + label). Menu aktif berwarna emas muda.
   - Klik menu menggulir halus ke bagiannya.
   - Menu aktif mengikuti scroll (IntersectionObserver, `rootMargin: '-45% 0px -50% 0px'`).
   - Padding `env(safe-area-inset-bottom)`.
6. **Tombol musik:** toggle putar/jeda, ikon berputar saat main, `aria-label` berubah.
7. **Hitung mundur:** update tiap 1 detik ke waktu acara pertama, zona waktu Asia/Jakarta. Interval dibersihkan saat komponen dilepas.
8. **Animasi masuk saat digulir:** class `.rv` pakai `animation-timeline: view()` dalam `@supports`, ditambah fallback IntersectionObserver.
9. **`prefers-reduced-motion: reduce`** mematikan semua animasi dan transisi.

## 7. Data dinamis dan fallback

- **Foto bayi** (`foto_bayi`, opsional):
  - Kalau ada: tampil di cover dalam bingkai lengkung putih bergaris emas (`.a1-foto`), dan di bagian Si Kecil di dalam bingkai mihrab (di-clip bentuk mihrab).
  - Kalau kosong: tampilkan **ilustrasi bayi SVG** bawaan tema (bedong + bulan sabit + `muka-bayi.webp`) di kedua tempat.
  - Upload: validasi `image|mimes:jpg,jpeg,png,webp|max:5120`, konversi ke WebP sisi terpanjang 1200 px, buang EXIF, nama file acak.
- **Fitur Kado/Amplop digital** (`fitur_kado`, boolean, **dipilih klien saat mengisi data**, default `true`):
  - `true`: bagian 8 "Kado untuk Si Kecil" tampil.
  - `false`: bagian 8 **tidak dirender sama sekali** (`@if`, bukan sekadar disembunyikan CSS), dan tidak ada data rekening yang terkirim ke halaman.
  - Rekening (`gift_accounts`) dan alamat kado (`alamat_kado`) masing-masing opsional. Kalau fitur aktif tapi salah satunya kosong, sembunyikan kartu yang kosong saja.
  - Di form isi data, tampilkan sebagai sakelar "Tampilkan bagian kado/amplop digital?". Field rekening dan alamat kado hanya muncul (dan hanya divalidasi wajib) kalau sakelar aktif.
- **Jenis kelamin bayi** (`jenis_kelamin`: `L`/`P`): menentukan teks "Putra"/"Putri" di semua tempat.
- **Teks lain yang diisi klien:** nama bayi, arti nama (opsional, sembunyikan kalau kosong), tanggal + jam lahir, berat, panjang (opsional per kotak), anak ke-, nama ayah, nama ibu, daftar acara, musik.

## 8. Data (model dan migrasi)

Sesuaikan dengan skema yang sudah ada. Usulan:

- `invitations` (umum untuk semua jenis acara): `slug`, `event_type` (`aqiqah`), `theme` (`aqiqah-mihrab-sage`), `status` (draft/published), `musik_url`, **`fitur_kado` (boolean, default true)**, `alamat_kado` (nullable).
- `invitation_babies` (detail khusus aqiqah/khitan, 1:1 dengan invitation):
  - `invitation_id`, `nama`, `arti_nama`, `jenis_kelamin`
  - `lahir_pada` (datetime), `berat_gram`, `panjang_cm`, `anak_ke`
  - `nama_ayah`, `nama_ibu`, `foto_bayi`
- Pakai ulang tabel bersama: `events`, `gallery_photos`, `gift_accounts`, `rsvps`, `wishes`.

**Seeder data contoh (sesuai referensi):**
- **Bayi:** Muhammad Al Fatih (L), arti "sang pembuka", lahir Senin 1 Februari 2027 04.30 WIB, 3,2 kg, 49 cm, anak pertama.
- **Orang tua:** Bapak Fajar Nugraha & Ibu Rina Lestari.
- **Acara:** Minggu, 7 Februari 2027, di Kediaman Keluarga Bapak Fajar Nugraha, Jl. Ciumbuleuit No. 88, Kota Bandung.
  - Cukur Rambut & Doa: 09.00–10.00 WIB
  - Tasyakuran: 10.00–13.00 WIB
- **Kado:** Bank Syariah Indonesia, 7123 4567 89 a.n. Fajar Nugraha.
- Buat **dua** undangan contoh: satu `fitur_kado = true`, satu `false`, supaya keduanya bisa dicek.

## 9. Struktur kode

- `resources/views/themes/aqiqah-mihrab-sage/index.blade.php`, dipecah jadi partial per bagian (`cover`, `doa`, `bayi`, `hitung-mundur`, `acara`, `galeri`, `rsvp`, `kado`, `ucapan`, `penutup`).
- SVG besar (defs, mihrab, lentera, ilustrasi bayi, daun) jadi partial Blade sendiri di `themes/aqiqah-mihrab-sage/svg/`.
- `resources/css/themes/aqiqah-mihrab-sage.css` dan `resources/js/themes/aqiqah-mihrab-sage.js` lewat Vite.
- Komponen bersama antar-tema (buat kalau belum ada, pakai ulang kalau sudah):
  - `<x-invitation.bottom-nav>`: daftar menu dan warna lewat props/CSS variables.
  - Livewire `Rsvp`, `Wishes`.
  - `<x-invitation.gift>`: menerima flag `fitur_kado`.
- Route publik `GET /u/{slug}` hanya melayani undangan `published` dan memilih view sesuai kolom `theme`.

## 10. Keamanan

- Nama tamu dari `?to=` **wajib di-escape** (`{{ }}`, jangan `{!! !!}`), maksimal 80 karakter.
- RSVP dan doa tamu: validasi server, `RateLimiter` (misalnya 5 kiriman per 10 menit per IP), honeypot anti-bot, simpan hash IP, bukan IP mentah.
- Semua teks dari pengguna di-escape. Jangan pernah render HTML mentah dari input.
- Kalau `fitur_kado = false`, data rekening tidak boleh ikut ter-render atau terkirim ke browser.
- Header keamanan dasar (CSP, X-Content-Type-Options) di nginx atau middleware.

## 11. Kriteria selesai

- [ ] Tampilan di lebar 390 px cocok dengan screenshot di `referensi/aqiqah-mihrab-sage/` (warna, posisi, font, ornamen, animasi).
- [ ] Alur: cover terkunci → klik Buka → mihrab menyala, musik main → meluncur ke doa → navigasi bawah muncul dan aktif mengikuti scroll.
- [ ] Undangan dengan `fitur_kado = false` cocok dengan `screenshot-halaman-penuh-tanpa-kado.png`, dan HTML-nya tidak memuat nomor rekening.
- [ ] Fallback foto bayi berfungsi (ada foto / tanpa foto → ilustrasi bayi SVG dengan `muka-bayi.webp`), teks Putra/Putri mengikuti jenis kelamin.
- [ ] RSVP dan doa tamu tersimpan, tampil, dan terkena rate limit.
- [ ] Lighthouse mobile: Performance ≥ 85, Accessibility ≥ 90.
- [ ] Tidak ada warna ungu, dan tidak ada error di console.

Kerjakan bertahap, setiap tahap bisa saya cek di browser:
1. Migrasi, model, dan seeder (2 undangan contoh)
2. Route dan Blade statis per bagian
3. CSS, SVG, dan animasi
4. Interaksi Alpine (buka, musik, nav, countdown)
5. Livewire RSVP, doa tamu, dan fitur kado opsional (termasuk sakelar di form isi data)
6. Upload foto bayi dan fallback
7. Keamanan dan rate limit
