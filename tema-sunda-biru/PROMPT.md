# Prompt: Implementasi Tema "Sunda Biru" — Navija Undangan

> Tempel seluruh isi file ini ke AI coding (misalnya Claude Code) di root project Laravel. Folder `referensi/` dan `assets/` dari paket ini taruh di root project juga.

---

## Konteks project

Kamu membantu saya membangun **Navija Undangan** (undangan.navija.id), aplikasi web undangan digital (pernikahan, aqiqah, khitan, lamaran, syukuran).

- **Stack:** Laravel + Livewire, Blade, Alpine.js (bawaan Livewire), MySQL, dijalankan dengan Docker Compose (app, nginx, mysql, mailhog).
- **Prioritas tampilan HP (handphone):** desain dibuat untuk lebar 390 px. Di layar lebar, konten tetap satu kolom dengan `max-width: 430px` di tengah, latar luar polos.
- **Larangan warna:** jangan pakai ungu di mana pun.
- Undangan dibuka publik lewat URL seperti `/u/{slug}?to=Nama+Tamu`.

## Tugas

Implementasikan **tema undangan "Sunda Biru"** sebagai tema pertama, sesuai desain berikut.

- **Link desain:** https://claude.ai/artifact/4zrGocqDCT4neCRyH1pEm9 (board "Tema Sunda Biru (HP)").
  Link ini privat dan hanya bisa dibuka pemiliknya. Jadi **acuan utama kamu adalah file di folder `referensi/`.**
- `referensi/tema-sunda-biru.dc.html`: sumber desain lengkap (markup, CSS, animasi, logika). Formatnya bukan HTML biasa, lihat bagian "Cara membaca file referensi".
- `referensi/screenshot-*.png`: tampilan yang harus dicapai (cover tertutup, setelah dibuka, versi foto prewedding, navigasi bawah, halaman penuh).
- `assets/`: gambar tema.
  - `pengantin-pria.webp`, `pengantin-wanita.webp`: ilustrasi kartun default.
  - `bunga-band.webp`: rangkaian bunga di bawah cover dan penutup.

### Cara membaca file referensi (`.dc.html`)

File itu dibuat dengan alat desain. Terjemahkan sintaksnya ke Laravel:

| Di referensi | Jadikan |
|---|---|
| `{{namaVariabel}}` | `{{ $variabel }}` di Blade, atau state Alpine/Livewire kalau dinamis |
| `<sc-for list="{{events}}" as="ev">` | `@foreach($events as $ev)` |
| `onClick="{{fungsi}}"` | `@click` (Alpine) atau `wire:click` (Livewire) |
| `class Component extends DCLogic { ... }` di `<script>` | logika Alpine.js (`x-data`) dan/atau komponen Livewire |
| `<helmet><style>...</style></helmet>` | file CSS tema (`resources/css/themes/sunda-biru.css`) |
| `src="/_blob/9453da27..."` | `assets/pengantin-pria.webp` |
| `src="/_blob/9b271666..."` | `assets/pengantin-wanita.webp` |
| `src="/_blob/446da4e3..."` | `assets/bunga-band.webp` |
| `data-props='{"$preview":...}'` | abaikan (hanya untuk pratinjau desain) |

**Salin persis** semua SVG inline: gapura, motif kawung, ikon, pembatas, awan, ronce melati. Salin juga semua `@keyframes` dan nilai warna. Jangan ganti dengan library ikon atau gambar lain.

## Spesifikasi desain

**Palet:**
- Navy `#2C4669`, navy gelap `#1F3554`, biru `#3A5A86`, slate `#5F7FA6`
- Emas `#C9A55C`, emas muda `#EBD29A`
- Krem `#F6F3EC`, biru kabut `#E6EDF5`, teks `#24324A`

**Font (Google Fonts):**
- Great Vibes: nama dan judul skrip
- Cormorant Garamond: tanggal dan serif
- Plus Jakarta Sans: teks utama
- Amiri: ayat Arab

**Urutan bagian:**
1. **Cover** (tinggi 860 px):
   - Gapura khas Sunda sebagai bingkai: atap dua susun, segitiga tengah, capit gunting emas di puncak, dua tiang di tepi kiri-kanan, ronce melati bergoyang.
   - Di dalamnya: "Undangan Pernikahan", dua kartu ilustrasi pengantin miring dengan lencana "&", nama, dan tanggal.
   - Di bawah: rangkaian bunga, kartu "Kepada Yth." berisi nama tamu, dan tombol **Buka Undangan**.
2. **Ayat** (`id="ayat"`, navy): QS Ar-Rum 21, Arab dan terjemahan.
3. **Mempelai** (`id="mempelai"`): potret, nama, orang tua, Instagram, masing-masing untuk pria dan wanita.
4. **Hitung mundur** (`id="acara"`): Save the Date, hari/jam/menit/detik live.
5. **Acara dan lokasi** (`id="lokasi"`): kartu Akad dan Resepsi. Tiap kartu berisi tanggal, jam, tempat, alamat, dan tombol peta ke Google Maps.
6. **Galeri** (`id="galeri"`, navy).
7. **RSVP:** pilih Hadir / Tidak hadir, jumlah tamu 1–5 (tombol − dan +), kirim.
8. **Amplop digital:** kartu rekening dengan tombol "Salin nomor rekening" (Clipboard API, label berubah jadi "Nomor disalin ✓").
9. **Ucapan** (`id="ucapan"`): form dan daftar ucapan tamu.
10. **Penutup** (navy): "Hatur Nuhun", kelopak jatuh, bunga, footer "dibuat dengan Navija Undangan".

## Perilaku (wajib)

1. **Kunci scroll di cover.** Sebelum tombol "Buka Undangan" diklik, `body` di-`overflow: hidden`, jadi tamu tidak bisa menggulir. Navigasi bawah dan tombol musik belum tampil.
2. **Klik "Buka Undangan"**, berurutan:
   - Lepas kunci scroll.
   - Tambah class `open` di cover. Dua kartu pengantin bergeser mendekat dan jadi tegak, lencana "&" berdenyut. Versi foto: foto membesar pelan.
   - Putar musik latar (mulai di event klik, supaya lolos autoplay policy browser).
   - Setelah **1,4 detik**, `scrollIntoView({behavior:'smooth'})` ke `#ayat`.
   - Navigasi bawah naik dari bawah (delay ±1 detik), lalu tombol musik muncul di kanan bawah, di atas navigasi.
3. **Navigasi bawah ala aplikasi HP:**
   - `position: sticky; bottom: 0` di dalam wrapper setinggi 0. Wrapper parent pakai `overflow-x: clip`, **bukan** `overflow: hidden`, karena hidden bikin sticky rusak.
   - Lima menu: Mempelai, Acara, Lokasi, Galeri, Ucapan, berisi ikon dan label. Menu aktif berwarna emas. Tambah padding `env(safe-area-inset-bottom)`.
   - Klik menu menggulir halus ke bagian terkait.
   - Menu aktif ikut berpindah saat menggulir (IntersectionObserver, `rootMargin: '-45% 0px -50% 0px'`).
4. **Tombol musik:** toggle putar/jeda, ikon berputar saat main, `aria-label` berubah sesuai kondisi.
5. **Hitung mundur:** update tiap 1 detik ke tanggal acara pertama, dihitung dengan zona waktu Asia/Jakarta. Interval dibersihkan saat komponen dilepas.
6. **Animasi masuk saat digulir:** class `.rv` pakai `animation-timeline: view()` dengan `@supports`. Tambah fallback IntersectionObserver untuk browser yang belum mendukung.
7. **`prefers-reduced-motion: reduce`** mematikan semua animasi.

## Foto: prewedding dengan fallback kartun

Data foto per undangan: `foto_prewed`, `foto_pria`, `foto_wanita` (semua opsional).

- **Cover:** kalau `foto_prewed` ada, tampilkan **satu foto** dalam bingkai lengkung putih (`border-radius: 150px 150px 18px 18px`) dan sembunyikan dua kartu kartun. Kalau kosong, tampilkan dua kartu kartun default.
- **Mempelai:** `foto_pria` / `foto_wanita`. Kalau kosong, pakai ilustrasi kartun default.
- **Upload:**
  - Validasi `image|mimes:jpg,jpeg,png,webp|max:5120`.
  - Konversi ke WebP dengan sisi terpanjang 1200 px, buang metadata EXIF.
  - Simpan di storage publik dengan nama acak.

## Data (model dan migrasi)

Buat atau sesuaikan migrasi. Usulan field (`invitations`):
- `slug`, `theme` (`sunda-biru`), `status` (draft/published)
- `nama_pria`, `nama_panggilan_pria`, `ortu_pria`, `ig_pria`
- `nama_wanita`, `nama_panggilan_wanita`, `ortu_wanita`, `ig_wanita`
- `foto_prewed`, `foto_pria`, `foto_wanita`, `musik_url`

Tabel terkait:
- `events`: `invitation_id`, `nama`, `mulai`, `selesai`, `tempat`, `alamat`, `maps_url`
- `gallery_photos`
- `gift_accounts`: bank, nomor, atas nama
- `rsvps`: `nama`, `hadir`, `jumlah`, `ip_hash`
- `wishes`: `nama`, `kota`, `pesan`, `approved`

Isi seeder dengan data contoh dari referensi:
- Rizky Pratama & Salsa Nabila
- Akad: Masjid Raya Al-Ikhlas, Bandung
- Resepsi: Gedung Sabilulungan, Soreang
- Tanggal: Sabtu, 20 Maret 2027

## Struktur kode yang diharapkan

- `resources/views/themes/sunda-biru/index.blade.php` dipecah jadi partial per bagian (`cover`, `ayat`, `mempelai`, ...).
- `resources/css/themes/sunda-biru.css` dan `resources/js/themes/sunda-biru.js` lewat Vite.
- Komponen Livewire `Rsvp` dan `Wishes`. Navigasi bawah dibuat sebagai komponen Blade `<x-invitation.bottom-nav>` yang bisa dipakai ulang tema lain (warna lewat CSS variables).
- Route publik `GET /u/{slug}` hanya melayani undangan berstatus `published`.

## Keamanan

- Nama tamu dari `?to=` **wajib di-escape** (`{{ }}`, jangan `{!! !!}`), maksimal 80 karakter.
- RSVP dan ucapan: validasi server, `RateLimiter` (misalnya 5 kiriman per 10 menit per IP), honeypot anti-bot, dan simpan hash IP, bukan IP mentah.
- Semua teks dari pengguna di-escape. Jangan pernah render HTML mentah dari input.
- Header keamanan dasar (CSP, X-Content-Type-Options) di nginx atau middleware.

## Kriteria selesai

- [ ] Tampilan di lebar 390 px cocok dengan `referensi/screenshot-*.png` (warna, posisi, font, ornamen).
- [ ] Alur: cover terkunci → klik Buka → musik main → meluncur ke ayat → navigasi bawah muncul dan aktif mengikuti scroll.
- [ ] Fallback foto berfungsi untuk 4 kombinasi: ada/tidak prewed × ada/tidak foto mempelai.
- [ ] RSVP dan ucapan tersimpan, tampil, dan terkena rate limit.
- [ ] Lighthouse mobile: Performance ≥ 85, Accessibility ≥ 90. Gambar di bawah cover di-`loading="lazy"`.
- [ ] Tidak ada warna ungu, dan tidak ada error di console.

Kerjakan bertahap, setiap tahap bisa saya cek di browser:
1. Migrasi, model, dan seeder
2. Route dan Blade statis per bagian
3. CSS dan animasi
4. Interaksi Alpine (buka, musik, nav, countdown)
5. Livewire RSVP dan ucapan
6. Upload foto dan fallback
7. Keamanan dan rate limit
