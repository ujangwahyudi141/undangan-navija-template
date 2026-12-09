# Prompt: Implementasi Tema "Hijau Krem" — Navija Undangan

## Ringkasan tema

| | |
|---|---|
| Nama tema | Hijau Krem |
| Slug tema | `syukuran-hijau-krem` |
| Kategori acara utama | **Syukuran** |
| Deskripsi kartu landing | Hangat & asri · hijau daun & krem |
| Warna kartu landing | latar `#EEF1DD`, nama `#2F6B2B`, label kategori `#3F6A33` |
| Undangan demo | `/u/syukuran-keluarga?to=Tamu+Undangan` |

## Konteks project

Navija Undangan (undangan.navija.id): Laravel 13 + Livewire 4 (Alpine CSP build), Blade, MySQL, Docker Compose. Desain untuk HP lebar 390px; di layar lebar satu kolom `max-width: 430px` di tengah, latar luar polos. **Tidak boleh ada warna ungu.**

Tema "Sunda Biru" sudah ada dan menjadi **contoh acuan**. Baca dulu sebelum menulis kode:
- `resources/views/themes/sunda-biru/` (index + `partials/` + `livewire/`)
- `resources/css/themes/sunda-biru.css`, `resources/js/themes/sunda-biru.js`
- README bagian "Undangan publik & tema Sunda Biru"

## Langkah 0: ambil bahan desain

    git clone --depth 1 https://github.com/ujangwahyudi141/undangan-navija-template /tmp/navija-template
    mkdir -p referensi/syukuran-hijau-krem public/themes/syukuran-hijau-krem
    cp -r /tmp/navija-template/tema-syukuran-hijau-krem/referensi/. referensi/syukuran-hijau-krem/
    cp -r /tmp/navija-template/tema-syukuran-hijau-krem/assets/. public/themes/syukuran-hijau-krem/
    rm -rf /tmp/navija-template

Kalau clone gagal, berhenti dan minta saya menjalankan `gh auth login`. Lihat semua file di `referensi/syukuran-hijau-krem/`, termasuk screenshot PNG, sebelum menulis kode.

## Bahan desain

- `referensi/syukuran-hijau-krem/tema-syukuran-hijau-krem.dc.html`: sumber desain (markup, CSS, animasi, logika).
- `referensi/syukuran-hijau-krem/screenshot-*.png`:
  - `screenshot-cover-tertutup.png` dan `screenshot-cover-dibuka.png`: cover sebelum dan sesudah Buka Undangan (cahaya lentera berdenyut lebih cepat).
  - `screenshot-navigasi.png`: navigasi bawah + tombol musik.
  - `screenshot-halaman-penuh.png`: seluruh halaman, fitur kado aktif.
  - `screenshot-halaman-penuh-tanpa-kado.png`: seluruh halaman, fitur kado nonaktif.
- `public/themes/syukuran-hijau-krem/` (semua WebP, latar memudar ke krem):
  - `masjid.webp` (190×332): masjid putih berkubah emas, tepi kanan dan bawah memudar. Dipakai di sisi kiri cover.
  - `lentera.webp` (110×232): lentera emas fotorealistis, latar transparan. Dipakai dua kali di cover (kanan dicerminkan `scaleX(-1)`).
  - `sudut-kiri.webp` (345×336): papan kayu "Terima kasih atas kehadirannya" + lentera di tunggul + bunga melati. Teks papan **menyatu di gambar** (bukan teks HTML), pojok kiri bawah cover.
  - `sudut-kanan.webp` (334×496): vas bunga melati + pagar + tudung saji anyaman + meja kayu. Pojok kanan bawah cover.
  - Semua gambar ini bro buat sendiri dengan bantuan AI, jadi bebas dipakai. Ornamen lain (daun sudut, bingkai lengkung emas, pita, pembatas, bukit di penutup) adalah SVG inline buatan sendiri.

Terjemahan sintaks `.dc.html`:

| Di referensi | Jadikan |
|---|---|
| `{{namaVariabel}}` | `{{ $variabel }}` di Blade, atau state Alpine/Livewire |
| `<sc-for list="{{x}}" as="y">` | `@foreach($x as $y)` |
| `onClick="{{fungsi}}"` | `x-on:click` ke method komponen `Alpine.data()` |
| `class Component extends DCLogic` | komponen `Alpine.data()` di `resources/js/themes/syukuran-hijau-krem.js` |
| `<helmet><style>` | `resources/css/themes/syukuran-hijau-krem.css` |
| `style="…"` (inline) | **kelas CSS** (lihat Aturan proyek) |
| `style="{{kadoStyle}}"` | `@if` di Blade (bagian yang nonaktif tidak dirender sama sekali) |
| `/_blob/423fdb7bcf2c8386aba4f94c40a81013` | `/themes/syukuran-hijau-krem/masjid.webp` |
| `/_blob/fd62417afdcd2e03d58c1d7d8be97fae` | `/themes/syukuran-hijau-krem/lentera.webp` |
| `/_blob/905e67faa4436c7f656cc30f36a1b914` | `/themes/syukuran-hijau-krem/sudut-kiri.webp` |
| `/_blob/20164fa01486f7046eeffd9088baafb5` | `/themes/syukuran-hijau-krem/sudut-kanan.webp` |
| `data-props='{"$preview":…}'` | abaikan |

Salin persis semua SVG inline (defs bintang, daun, daisy; sudut daun kiri-kanan dan ranting samping; bingkai lengkung emas; pita krem; coretan di bawah judul; pembatas ikon masjid, belah ketupat, dan bunga; tepi awan bergelombang antarbagian; bukit hijau di penutup; ikon), `@keyframes`, dan nilai warna. Pertahankan awalan kelas `k1-` atau ganti konsisten ke `s1-` di seluruh CSS dan Blade (jangan campur).

## Spesifikasi desain

Gaya: poster syukuran hangat dan asri, langit biru tipis memudar ke krem hangat, lentera emas menggantung di kiri-kanan atas, daun di sudut, judul "Syukuran" skrip besar hijau tua berpinggir putih, pita krem berisi kalimat syukur, masjid putih samar di kiri, tiga kartu info bersudut membulat dengan garis emas ganda, dan pojok bawah berisi papan terima kasih (kiri) serta bunga + tudung saji (kanan).

**Palet:** krem `#FDF5E8` (latar), krem kartu `#FFFCF2`, langit `#E4EEF1` (bagian atas cover), hijau pucat `#EEF1DD` dan `#D9E5C6` (bagian selang-seling), hijau `#3A6B35` (judul bagian, tombol), hijau judul cover dan pil `#2F6B2B`, hijau tua `#2B5A2B` (pita penutup, footer), daun `#6E9B52` `#8DB66F` `#B2CF95` `#4F8040`, emas `#C99A3B`, emas muda `#F2D48A`, pita `#EBD6A4` (teks `#3B3320`), garis kartu `#D9BE72`, teks `#2F3B2C`, teks isi `#4D5A47`, label kecil `#3F6A33`, nav tidak aktif `#56624A`. Kontras sudah dihitung (semua teks ≥ 4,5:1; angka rekening emas muda di atas hijau 4,37:1 dan itu teks besar tebal, jadi lolos 3:1).

**Font:** Pacifico 400 (judul skrip), Nunito 400/600/700/800 (teks), Amiri 400 (Arab). Semua di-host sendiri (lihat Aturan proyek).

**Urutan bagian** (pemisah antarbagian: tepi awan bergelombang):
1. Cover (kanvas tinggi tetap 1090px, tanpa `id`): latar langit→krem, bingkai lengkung emas, daun sudut dan ranting samping, 2 lentera menggantung, bintang berkelip, basmalah + pembatas ikon masjid, dua kalimat pembuka, "Syukuran" skrip 68px + coretan, pita krem "Sebagai ungkapan rasa syukur…", masjid di kiri (96×168, di belakang pita), kalimat kehadiran, **tiga kartu info** (hari/tanggal, waktu, tempat) dengan ikon kalender/jam/rumah, kartu nama tamu, tombol Buka Undangan, pembatas bunga, kalimat doa penutup, pil hijau "Kami yang berbahagia,", "Keluarga Besar" skrip, papan terima kasih (kiri bawah 150×146) dan bunga + tudung saji (kanan bawah 108×160). Kedua gambar pojok memakai `mask-image` linear supaya sisi dalamnya memudar.
2. Doa `#k1-doa` (hijau pucat): QS. Ibrahim: 7 "لَئِنْ شَكَرْتُمْ لَأَزِيدَنَّكُمْ" (Arab + terjemahan), diapit pembatas.
3. Syukur `#k1-syukur`: salam, judul "Syukuran Keluarga", paragraf, 3 kotak (Doa Bersama, Silaturahmi, Santap), "Tuan rumah" + nama.
4. Hitung mundur `#k1-acara` (hijau pucat): "Insya Allah", 4 kotak, tanggal, tombol Simpan ke Kalender.
5. Waktu & Tempat `#k1-lokasi`: kartu per acara + Lihat Lokasi.
6. Galeri `#k1-galeri` (hijau pucat): 4 foto, dua berbentuk lengkung atas.
7. RSVP.
8. Tanda Kasih `#k1-kado` (**opsional**, lihat Data, hijau pucat): kartu rekening hijau + tombol salin, alamat kado fisik.
9. Ucapan & Doa `#k1-ucapan`.
10. Penutup (hijau pucat): "جَزَاكُمُ اللّٰهُ خَيْرًا", "Jazakumullahu Khairan", kalimat terima kasih, pil hijau tua "Wassalamu'alaikum…", "Keluarga Besar …", bukit, footer Navija.

Ayat QS. Ibrahim: 7 harus memakai **Amiri Quran**. Salin teks ayat lengkap (potongan di desain hanya bagian "لَئِنْ شَكَرْتُمْ لَأَزِيدَنَّكُمْ") dari mushaf resmi Kemenag, jangan diketik ulang.

Navigasi bawah: Syukur (ikon bulan) → `#k1-syukur`, Acara → `#k1-acara`, Lokasi → `#k1-lokasi`, Galeri → `#k1-galeri`, Doa → `#k1-ucapan`. Menu aktif: pil hijau pucat `#D9E5C6` dengan teks `#2B5A2B`.

**Perilaku khusus tema ini:**
- Cover masuk: lentera turun (`k1-drop` 1,4 detik), teks muncul berurutan (`k1-in`, delay 0,5–2,2 detik), tombol 1,9 detik.
- Terus-menerus: lentera berayun dari titik gantung atasnya (`k1-swing` 4,2 detik, `transform-origin: 50% 0`) + cahaya radial di belakangnya berdenyut (`k1-glowp` 3 detik), bintang berkelip (`k1-tw`), daun bergoyang (`k1-breeze` 7 detik), tombol Buka berdenyut (`k1-pulse`).
- Klik Buka: kelas `open` di cover → cahaya lentera berdenyut lebih cepat (1,4 detik). Musik mulai, setelah 1,4 detik meluncur ke `#k1-doa`, navigasi bawah naik (delay 1 detik), tombol musik muncul (delay 1,3 detik).
- Hitung mundur ke acara pertama, zona Asia/Jakarta.

## Data

Tabel `invitations` saat ini khusus pernikahan (`nama_pria`, `nama_wanita`, …). Tambahkan lewat **migrasi baru** (jangan ubah migrasi lama):
- `jenis_acara` (default `pernikahan`; tema ini `syukuran`). Kalau migrasi tema Aqiqah atau Khitan sudah ada di project, **jangan duplikat** kolom yang sama (`jenis_acara`, `nama_ayah`, `nama_ibu`, `fitur_kado`, `alamat_kado`); pakai ulang dan hanya tambah kolom yang belum ada;
- data tuan rumah: `nama_tuan_rumah` (teks bebas, mis. "Bapak Budi Santoso & Ibu Ratna Dewi"; dipakai di bagian Syukur dan "Keluarga Besar"), `tujuan_syukuran` (nullable, teks bebas, bila diisi menggantikan paragraf bawaan di bagian Syukur);
- **`fitur_kado`** (boolean, default `true`) dan `alamat_kado` (nullable).

Tema ini **tidak punya foto utama** (tidak ada ilustrasi anak/pasangan). Galeri memakai foto klien lewat `InvitationPhotos` kalau ada, kalau tidak, tampilkan kotak placeholder seperti di desain. Jangan membuat kolom foto baru.

Tambah factory state `syukuran()` dan sesuaikan teks yang masih menganggap pernikahan (judul halaman, deskripsi WhatsApp, file kalender) supaya mengikuti `jenis_acara`.

**Fitur kado opsional:** klien memilih lewat sakelar "Tampilkan bagian kado/amplop digital?" saat mengisi data. Kalau `false`, bagian `#k1-kado` **tidak dirender** (`@if`) dan nomor rekening tidak ada di HTML. Kolom rekening dan alamat kado hanya tampil dan divalidasi kalau sakelar aktif. Kalau aktif tapi salah satunya kosong, sembunyikan kartu yang kosong saja. Rekening memakai data/komponen amplop yang sudah ada di Sunda Biru kalau ada.

Data demo (seeder `HijauKremSeeder`, dipanggil dari `DatabaseSeeder`, status `published`, slug `syukuran-keluarga`):
- Tuan rumah: Bapak Budi Santoso & Ibu Ratna Dewi.
- Acara Sabtu 20 Desember 2026 di Kediaman Keluarga Bapak Budi Santoso, Jl. Melati No. 123, Jakarta Selatan: Doa Bersama 16.00–17.00 WIB; Ramah Tamah & Santap 17.00 WIB–selesai.
- Kado aktif: Bank Syariah Indonesia 7234 5678 90 a.n. Budi Santoso, plus alamat kado yang sama dengan lokasi acara (penerima Ratna Dewi).
- Tambahkan juga undangan kedua `syukuran-keluarga-tanpa-kado` (`fitur_kado = false`, status `published`) untuk pengecekan, tapi jangan dipasang di landing page.

## Pasang di landing page (wajib)

Di `App\Support\LandingContent::themes()`, ganti/tambah entri:

```php
[
    'slug' => 'syukuran-hijau-krem',
    'name' => 'Hijau Krem',
    'event' => 'Syukuran',
    'description' => 'Hangat & asri · hijau daun & krem',
    'tone' => 'syukuran-hijau-krem',
    'demo' => 'syukuran-keluarga',
],
```

- Kalau sudah ada entri contoh dengan slug yang sama yang bertanda "Segera" (`'demo' => null`), **ganti entri itu**, jangan menambah duplikat.
- Tambah tone `'syukuran-hijau-krem'` di `$tones` pada `resources/views/components/landing/themes.blade.php` dengan warna kartu dari Ringkasan tema.
- Urutan kartu: tema yang sudah punya demo di depan, yang "Segera" di belakang.
- Update `LandingPageTest` (jumlah "Lihat →" dan "Segera").

## Aturan proyek (wajib, jangan dilanggar)

1. **CSP ketat** (`app/Http/Middleware/SecurityHeaders.php`): tidak boleh ada atribut `style="…"`, `<style>` atau `<script>` inline tanpa nonce, dan font atau CDN dari luar. Ubah semua inline style desain jadi kelas. Nilai per-elemen (posisi kelopak, delay) pakai `:nth-child` di CSS. Skrip inline hanya jika benar-benar harus jalan sebelum tampil, dengan `nonce="{{ Vite::cspNonce() }}"`.
2. **Alpine CSP build:** semua perilaku dalam `Alpine.data('…')` di `resources/js/themes/syukuran-hijau-krem.js`, didaftarkan di event `alpine:init`. Ekspresi di atribut cukup memanggil method/properti.
3. **Font:** unduh woff2 dari paket Fontsource (lewat container `node`: `npm pack @fontsource/{font}`) ke `resources/fonts/`, daftarkan di `resources/css/invitation/fonts.css`. Untuk ayat Al-Qur'an pakai **Amiri Quran** (Amiri biasa tidak punya tanda waqaf). Tanda waqaf (mis. ۗ) harus menempel di akhir kata, bukan setelah spasi.
4. **Pakai ulang yang sudah ada, jangan buat ulang:**
   - layout `<x-layouts::invitation theme="syukuran-hijau-krem" …>`;
   - navigasi bawah `<x-invitation.bottom-nav :items="…">` (warna lewat variabel `--inv-bnav-*`), tombol musik sebagai slot-nya;
   - reveal on scroll: kelas `.rv` + `resources/js/invitation/reveal.js`. Jangan taruh `.rv` di dalam komponen Livewire, bungkus dari luar;
   - Livewire `<livewire:rsvp>` dan `<livewire:wishes>` dengan `:theme="'syukuran-hijau-krem'"`; buat view-nya di `resources/views/themes/syukuran-hijau-krem/livewire/rsvp.blade.php` dan `wishes.blade.php` (salin dari Sunda Biru, ganti tampilannya saja);
   - foto: `App\Support\InvitationPhotos` dan `$invitation->photoUrl()`; fallback ke ilustrasi tema;
   - musik: `$invitation->musicUrl()`; tombol musik disembunyikan kalau kosong.
5. **Cover dengan scroll terkunci** harus muat di layar: tombol "Buka Undangan" wajib terlihat di layar 360×640 sampai 430×932. Desain ini kanvas tinggi tetap (1090px), jadi pakai pola skala `--k` / `--cvh` seperti Sunda Biru.
6. **Kontras teks** minimal 4,5:1 (teks besar 3:1). Kalau warna desain kurang, gelapkan sedikit khusus untuk teks dan catat di laporan. Ornamen dekoratif diberi `aria-hidden="true"`.
7. **Gambar** di bawah cover pakai `loading="lazy"` dan `width`/`height`.
8. Semua teks dari pengguna di-escape `{{ }}`; nama tamu dari `?to=` maks 80 karakter (sudah ditangani `InvitationController`).
9. Ikuti `prefers-reduced-motion: reduce`: semua animasi mati dan konten `.rv` tetap terlihat.

## Kriteria selesai

- [ ] Tampilan di 390px cocok dengan `referensi/syukuran-hijau-krem/screenshot-*.png`; dicek juga di 360, 430, dan desktop.
- [ ] Alur: cover terkunci → klik Buka → musik main → meluncur ke bagian pertama → navigasi bawah aktif mengikuti scroll.
- [ ] Galeri: placeholder tampil kalau klien belum upload foto; foto klien tampil kalau ada.
- [ ] `fitur_kado = false` cocok dengan `screenshot-halaman-penuh-tanpa-kado.png` dan HTML-nya tidak memuat nomor rekening.
- [ ] RSVP dan ucapan tersimpan, tampil, dan terkena rate limit.
- [ ] Kartu tema muncul di landing page pada kategori **Syukuran**, dan "Lihat →" membuka demo `/u/syukuran-keluarga`.
- [ ] Test baru `HijauKremPageTest` (contoh: `tests/Feature/InvitationPageTest.php`), termasuk "tidak ada `style=`", escape teks, dan kado tidak dirender saat `fitur_kado = false`; `make check` lulus.
- [ ] Tidak ada ungu, tidak ada error console atau pelanggaran CSP, `npm run build` berhasil.
- [ ] Lighthouse mobile: Performance ≥ 85, Accessibility ≥ 90 (kalau tidak bisa dijalankan, katakan, jangan dikira-kira).

Kerjakan bertahap dan laporkan tiap tahap: (1) data + seeder demo, (2) route/Blade per bagian, (3) CSS + animasi, (4) interaksi Alpine, (5) Livewire RSVP/ucapan + fitur kado opsional, (6) galeri + placeholder, (7) landing page + test.
