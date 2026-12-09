# Prompt: Implementasi Tema "Hijau Emas" — Navija Undangan

## Ringkasan tema

| | |
|---|---|
| Nama tema | Hijau Emas |
| Slug tema | `khitan-hijau-emas` |
| Kategori acara utama | **Khitan** |
| Deskripsi kartu landing | Islami megah · hijau tua & emas |
| Warna kartu landing | latar `#E9EFDC`, nama `#2B5A2B`, label kategori `#3F6A33` |
| Undangan demo | `/u/haidar-khitan?to=Tamu+Undangan` |

## Konteks project

Navija Undangan (undangan.navija.id): Laravel 13 + Livewire 4 (Alpine CSP build), Blade, MySQL, Docker Compose. Desain untuk HP lebar 390px; di layar lebar satu kolom `max-width: 430px` di tengah, latar luar polos. **Tidak boleh ada warna ungu.**

Tema "Sunda Biru" sudah ada dan menjadi **contoh acuan**. Baca dulu sebelum menulis kode:
- `resources/views/themes/sunda-biru/` (index + `partials/` + `livewire/`)
- `resources/css/themes/sunda-biru.css`, `resources/js/themes/sunda-biru.js`
- README bagian "Undangan publik & tema Sunda Biru"

## Langkah 0: ambil bahan desain

    git clone --depth 1 https://github.com/ujangwahyudi141/undangan-navija-template /tmp/navija-template
    mkdir -p referensi/khitan-hijau-emas public/themes/khitan-hijau-emas
    cp -r /tmp/navija-template/tema-khitan-hijau-emas/referensi/. referensi/khitan-hijau-emas/
    cp -r /tmp/navija-template/tema-khitan-hijau-emas/assets/. public/themes/khitan-hijau-emas/
    rm -rf /tmp/navija-template

Kalau clone gagal, berhenti dan minta saya menjalankan `gh auth login`. Lihat semua file di `referensi/khitan-hijau-emas/`, termasuk screenshot PNG, sebelum menulis kode.

## Bahan desain

- `referensi/khitan-hijau-emas/tema-khitan-hijau-emas.dc.html`: sumber desain (markup, CSS, animasi, logika).
- `referensi/khitan-hijau-emas/screenshot-*.png`:
  - `screenshot-cover-tertutup.png` dan `screenshot-cover-dibuka.png`: cover sebelum dan sesudah Buka Undangan (lentera dan bintang lebih terang, anak membesar pelan).
  - `screenshot-navigasi.png`: navigasi bawah + tombol musik.
  - `screenshot-halaman-penuh.png`: seluruh halaman, fitur kado aktif.
  - `screenshot-halaman-penuh-tanpa-kado.png`: seluruh halaman, fitur kado nonaktif.
- `public/themes/khitan-hijau-emas/anak-khitan.webp`: ilustrasi anak laki-laki berpeci hitam dan baju koko putih memeluk Al-Qur'an (400×880, latar transparan, tepi bawah dan kanan sudah memudar). Dipakai di cover dan di bagian Ananda (fallback kalau klien tidak upload foto). Gambar ini milik bro sendiri (dibuat dengan bantuan AI, dipotong dari latar); semua ornamen lain (daun, lentera, masjid, bukit) adalah SVG inline buatan sendiri.

Terjemahan sintaks `.dc.html`:

| Di referensi | Jadikan |
|---|---|
| `{{namaVariabel}}` | `{{ $variabel }}` di Blade, atau state Alpine/Livewire |
| `<sc-for list="{{x}}" as="y">` | `@foreach($x as $y)` |
| `onClick="{{fungsi}}"` | `x-on:click` ke method komponen `Alpine.data()` |
| `class Component extends DCLogic` | komponen `Alpine.data()` di `resources/js/themes/khitan-hijau-emas.js` |
| `<helmet><style>` | `resources/css/themes/khitan-hijau-emas.css` |
| `style="…"` (inline) | **kelas CSS** (lihat Aturan proyek) |
| `style="{{kadoStyle}}"` | `@if` di Blade (bagian yang nonaktif tidak dirender sama sekali) |
| `src="{{fotoAnak}}"` (default `/_blob/bc2011cf82575261abced6dee6d93b64`) | foto klien kalau ada, kalau tidak `/themes/khitan-hijau-emas/anak-khitan.webp` |
| `data-props='{"$preview":…}'` | abaikan |

Salin persis semua SVG inline (defs bintang, daun, cahaya lentera; sudut daun kiri-kanan; lentera; bingkai lengkung emas; pita; masjid besar dan masjid kecil; bukit hijau + garis emas + semak; tepi awan bergelombang antarbagian; pembatas ikon masjid dan belah ketupat; ikon), `@keyframes`, dan nilai warna. Pertahankan awalan kelas `k1-`.

## Spesifikasi desain

Gaya: poster khitan formal dan megah, langit biru muda tipis memudar ke krem, bingkai lengkung emas di atas basmalah, lentera emas, masjid berkubah emas di belakang anak, tulisan "Khitanan" skrip besar hijau tua, pita hijau "Ananda Kami", nama anak skrip, kartu info bergaris putus-putus, bukit hijau tua dengan garis emas dan masjid di dasar.

**Palet:** krem `#FBF6E8` (latar), krem terang `#FFFDF4` (kartu), langit `#DCEBF2` (hanya bagian atas cover), hijau pucat `#E9EFDC` dan `#D9E5C6` (bagian selang-seling), hijau `#3A6B35` (judul, tombol), hijau tua `#2B5A2B` (pita, pil, footer), daun `#6E9B52` `#8DB66F` `#B2CF95` `#4F8040`, emas `#C99A3B`, emas muda `#F2D48A`, kubah `#E4C77A`, dinding masjid `#F3EBD0`, garis kartu `#D9BE72`, teks `#2F3B2C`, teks isi `#4D5A47`, label kecil `#3F6A33`, nav tidak aktif `#56624A`. Kontras sudah dihitung (semua teks ≥ 4,5:1; teks besar emas muda di atas hijau ≥ 3:1).

**Font:** Pacifico 400 (judul skrip), Nunito 400/600/700/800 (teks), Amiri 400 (Arab). Semua di-host sendiri (lihat Aturan proyek).

**Urutan bagian** (pemisah antarbagian: tepi awan bergelombang):
1. Cover (kanvas tinggi tetap 1000px, tanpa `id`): latar langit, bingkai lengkung emas, daun sudut, 3 lentera, bintang berkelip, basmalah + pembatas ikon masjid, salam, kalimat pembuka, masjid besar samar di belakang anak, anak di kiri (214×471), "Khitanan" skrip + pita "Ananda Kami" + nama pendek skrip + pembatas belah ketupat + paragraf di kanan, kalimat terima kasih, kartu info 3 kolom (hari/tanggal, waktu, tempat) bergaris putus-putus, kartu nama tamu, tombol Buka Undangan, bukit + masjid + semak di dasar.
2. Doa `#k1-doa` (hijau pucat): QS. Ibrahim: 40 (Arab + terjemahan), diapit pembatas.
3. Ananda `#k1-anak`: salam, anak (270×320, bagian atas dipotong dengan memudar ke bawah), nama lengkap skrip, arti nama, 3 kotak (usia, kelas, anak ke-), "Putra dari" + orang tua.
4. Hitung mundur `#k1-acara` (hijau pucat): "Insya Allah", 4 kotak, tanggal, tombol Simpan ke Kalender.
5. Waktu & Tempat `#k1-lokasi`: kartu per acara + Lihat Lokasi.
6. Galeri `#k1-galeri` (hijau pucat): 4 foto, dua berbentuk lengkung atas.
7. RSVP.
8. Tanda Kasih `#k1-kado` (**opsional**, lihat Data, hijau pucat): kartu rekening hijau + tombol salin, alamat kado fisik.
9. Ucapan & Doa `#k1-ucapan`.
10. Penutup (hijau pucat): "جَزَاكُمُ اللّٰهُ خَيْرًا", "Jazakumullahu Khairan", kalimat terima kasih, pil hijau tua "Wassalamu'alaikum…", "Keluarga Besar …", bukit + masjid, footer Navija.

Ayat QS. Ibrahim: 40 harus memakai **Amiri Quran** dan memuat tanda waqaf ۚ setelah kata "ذُرِّيَّتِي" (di desain memakai Amiri biasa tanpa tanda itu). Salin teks ayat dari mushaf resmi Kemenag, jangan diketik ulang.

Navigasi bawah: Ananda (ikon bulan) → `#k1-anak`, Acara → `#k1-acara`, Lokasi → `#k1-lokasi`, Galeri → `#k1-galeri`, Doa → `#k1-ucapan`. Menu aktif: pil hijau pucat `#D9E5C6` dengan teks `#2B5A2B`.

**Perilaku khusus tema ini:**
- Cover masuk: daun dan lentera turun (`k1-drop` 1,4 detik), teks muncul berurutan (`k1-in`, delay 0,5–2 detik), tombol 2 detik.
- Terus-menerus: lentera bergoyang (`k1-swing` 4 detik) + cahaya berdenyut (`k1-glowp` 3 detik), bintang berkelip (`k1-tw`), anak melayang pelan (`k1-float` 6 detik), daun bergoyang (`k1-breeze` 7 detik), tombol Buka berdenyut (`k1-pulse`).
- Klik Buka: kelas `open` di cover → cahaya lentera dan bintang berdenyut lebih cepat (1,4 dan 1,2 detik), anak membesar pelan (scale 1,05 dalam 6 detik). Musik mulai, setelah 1,4 detik meluncur ke `#k1-doa`, navigasi bawah naik (delay 1 detik), tombol musik muncul (delay 1,3 detik).
- Hitung mundur ke acara pertama, zona Asia/Jakarta.

## Data

Tabel `invitations` saat ini khusus pernikahan (`nama_pria`, `nama_wanita`, …). Tambahkan lewat **migrasi baru** (jangan ubah migrasi lama):
- `jenis_acara` (default `pernikahan`; tema ini `khitan`). Kalau migrasi tema Aqiqah sudah ada di project, **jangan duplikat** kolom yang sama (`jenis_acara`, `nama_anak`, `jenis_kelamin`, `anak_ke`, `nama_ayah`, `nama_ibu`, `arti_nama`, `fitur_kado`, `alamat_kado`); pakai ulang dan hanya tambah kolom yang belum ada;
- data anak: `nama_anak` (lengkap), `nama_panggilan` (nullable, dipakai di cover dan ucapan), `arti_nama` (nullable), `jenis_kelamin` (`L`/`P`, menentukan "Putra"/"Putri"), `usia_tahun` (nullable), `kelas` (nullable, teks bebas mis. "Kelas 3 SD"), `anak_ke`, `jumlah_saudara` (nullable), `nama_ayah`, `nama_ibu`;
- **`fitur_kado`** (boolean, default `true`) dan `alamat_kado` (nullable).

Tambah factory state `khitan()` dan sesuaikan teks yang masih menganggap pernikahan (judul halaman, deskripsi WhatsApp, file kalender) supaya mengikuti `jenis_acara`.

**Fitur kado opsional:** klien memilih lewat sakelar "Tampilkan bagian kado/amplop digital?" saat mengisi data. Kalau `false`, bagian `#k1-kado` **tidak dirender** (`@if`) dan nomor rekening tidak ada di HTML. Kolom rekening dan alamat kado hanya tampil dan divalidasi kalau sakelar aktif. Kalau aktif tapi salah satunya kosong, sembunyikan kartu yang kosong saja. Rekening memakai data/komponen amplop yang sudah ada di Sunda Biru kalau ada.

**Foto:** satu foto opsional (foto anak) lewat `InvitationPhotos`. Ada foto: tampil di cover dan di Ananda; sarankan klien foto berlatar polos terang, dan sediakan pemotong latar atau minimal efek pudar bawah (`mask-image` linear) seperti di desain. Tidak ada: `anak-khitan.webp` di kedua tempat. Teks alt memakai nama anak.

Data demo (seeder `HijauEmasSeeder`, dipanggil dari `DatabaseSeeder`, status `published`, slug `haidar-khitan`):
- Anak: Muhammad Haidar Al-Fatih (L), panggilan Haidar, arti "singa yang gagah dan sang pembuka, semoga kelak menjadi anak yang saleh, berani, dan berilmu", 8 tahun, Kelas 3 SD, anak ke-2 dari 3 bersaudara.
- Orang tua: Bapak Ahmad Fauzi & Ibu Siti Nurhaliza.
- Acara Minggu 14 Februari 2027 di Kediaman Keluarga Bapak Ahmad Fauzi, Jl. Cigadung Raya No. 21, Kota Bandung: Doa Bersama 09.00–10.00 WIB; Syukuran & Jamuan 10.00–13.00 WIB.
- Kado aktif: Bank Syariah Indonesia 7234 5678 90 a.n. Ahmad Fauzi, plus alamat kado yang sama dengan lokasi acara.
- Tanpa foto (supaya demo memperlihatkan ilustrasi anak).
- Tambahkan juga undangan kedua `haidar-khitan-tanpa-kado` (`fitur_kado = false`, status `published`) untuk pengecekan, tapi jangan dipasang di landing page.

## Pasang di landing page (wajib)

Di `App\Support\LandingContent::themes()`, ganti/tambah entri:

```php
[
    'slug' => 'khitan-hijau-emas',
    'name' => 'Hijau Emas',
    'event' => 'Khitan',
    'description' => 'Islami megah · hijau tua & emas',
    'tone' => 'khitan-hijau-emas',
    'demo' => 'haidar-khitan',
],
```

- Kalau sudah ada entri contoh dengan slug yang sama yang bertanda "Segera" (`'demo' => null`), **ganti entri itu**, jangan menambah duplikat.
- Tambah tone `'khitan-hijau-emas'` di `$tones` pada `resources/views/components/landing/themes.blade.php` dengan warna kartu dari Ringkasan tema.
- Urutan kartu: tema yang sudah punya demo di depan, yang "Segera" di belakang.
- Update `LandingPageTest` (jumlah "Lihat →" dan "Segera").

## Aturan proyek (wajib, jangan dilanggar)

1. **CSP ketat** (`app/Http/Middleware/SecurityHeaders.php`): tidak boleh ada atribut `style="…"`, `<style>` atau `<script>` inline tanpa nonce, dan font atau CDN dari luar. Ubah semua inline style desain jadi kelas. Nilai per-elemen (posisi kelopak, delay) pakai `:nth-child` di CSS. Skrip inline hanya jika benar-benar harus jalan sebelum tampil, dengan `nonce="{{ Vite::cspNonce() }}"`.
2. **Alpine CSP build:** semua perilaku dalam `Alpine.data('…')` di `resources/js/themes/khitan-hijau-emas.js`, didaftarkan di event `alpine:init`. Ekspresi di atribut cukup memanggil method/properti.
3. **Font:** unduh woff2 dari paket Fontsource (lewat container `node`: `npm pack @fontsource/{font}`) ke `resources/fonts/`, daftarkan di `resources/css/invitation/fonts.css`. Untuk ayat Al-Qur'an pakai **Amiri Quran** (Amiri biasa tidak punya tanda waqaf). Tanda waqaf (mis. ۗ) harus menempel di akhir kata, bukan setelah spasi.
4. **Pakai ulang yang sudah ada, jangan buat ulang:**
   - layout `<x-layouts::invitation theme="khitan-hijau-emas" …>`;
   - navigasi bawah `<x-invitation.bottom-nav :items="…">` (warna lewat variabel `--inv-bnav-*`), tombol musik sebagai slot-nya;
   - reveal on scroll: kelas `.rv` + `resources/js/invitation/reveal.js`. Jangan taruh `.rv` di dalam komponen Livewire, bungkus dari luar;
   - Livewire `<livewire:rsvp>` dan `<livewire:wishes>` dengan `:theme="'khitan-hijau-emas'"`; buat view-nya di `resources/views/themes/khitan-hijau-emas/livewire/rsvp.blade.php` dan `wishes.blade.php` (salin dari Sunda Biru, ganti tampilannya saja);
   - foto: `App\Support\InvitationPhotos` dan `$invitation->photoUrl()`; fallback ke ilustrasi tema;
   - musik: `$invitation->musicUrl()`; tombol musik disembunyikan kalau kosong.
5. **Cover dengan scroll terkunci** harus muat di layar: tombol "Buka Undangan" wajib terlihat di layar 360×640 sampai 430×932. Desain ini kanvas tinggi tetap (1000px), jadi pakai pola skala `--k` / `--cvh` seperti Sunda Biru.
6. **Kontras teks** minimal 4,5:1 (teks besar 3:1). Kalau warna desain kurang, gelapkan sedikit khusus untuk teks dan catat di laporan. Ornamen dekoratif diberi `aria-hidden="true"`.
7. **Gambar** di bawah cover pakai `loading="lazy"` dan `width`/`height`.
8. Semua teks dari pengguna di-escape `{{ }}`; nama tamu dari `?to=` maks 80 karakter (sudah ditangani `InvitationController`).
9. Ikuti `prefers-reduced-motion: reduce`: semua animasi mati dan konten `.rv` tetap terlihat.

## Kriteria selesai

- [ ] Tampilan di 390px cocok dengan `referensi/khitan-hijau-emas/screenshot-*.png`; dicek juga di 360, 430, dan desktop.
- [ ] Alur: cover terkunci → klik Buka → musik main → meluncur ke bagian pertama → navigasi bawah aktif mengikuti scroll.
- [ ] Fallback foto berfungsi untuk semua kombinasi foto yang ada di tema ini (ada foto anak / tidak ada), teks Putra/Putri mengikuti jenis kelamin.
- [ ] `fitur_kado = false` cocok dengan `screenshot-halaman-penuh-tanpa-kado.png` dan HTML-nya tidak memuat nomor rekening.
- [ ] RSVP dan ucapan tersimpan, tampil, dan terkena rate limit.
- [ ] Kartu tema muncul di landing page pada kategori **Khitan**, dan "Lihat →" membuka demo `/u/haidar-khitan`.
- [ ] Test baru `HijauEmasPageTest` (contoh: `tests/Feature/InvitationPageTest.php`), termasuk "tidak ada `style=`", escape teks, dan kado tidak dirender saat `fitur_kado = false`; `make check` lulus.
- [ ] Tidak ada ungu, tidak ada error console atau pelanggaran CSP, `npm run build` berhasil.
- [ ] Lighthouse mobile: Performance ≥ 85, Accessibility ≥ 90 (kalau tidak bisa dijalankan, katakan, jangan dikira-kira).

Kerjakan bertahap dan laporkan tiap tahap: (1) data + seeder demo, (2) route/Blade per bagian, (3) CSS + animasi, (4) interaksi Alpine, (5) Livewire RSVP/ucapan + fitur kado opsional, (6) foto + fallback, (7) landing page + test.
