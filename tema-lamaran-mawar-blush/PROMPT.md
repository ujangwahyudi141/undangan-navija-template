# Prompt: Implementasi Tema "Mawar Blush" — Navija Undangan

## Ringkasan tema

| | |
|---|---|
| Nama tema | Mawar Blush |
| Slug tema | `lamaran-mawar-blush` |
| Kategori acara utama | **Lamaran** |
| Deskripsi kartu landing | Romantis · mawar krem & emas lembut |
| Warna kartu landing | latar `#F7E6DF`, nama `#8A6A2C`, label kategori `#7A5F28` |
| Undangan demo | `/u/rian-amira-lamaran?to=Tamu+Undangan` |

## Konteks project

Navija Undangan (undangan.navija.id): Laravel 13 + Livewire 4 (Alpine CSP build), Blade, MySQL, Docker Compose. Desain untuk HP lebar 390px; di layar lebar satu kolom `max-width: 430px` di tengah, latar luar polos. **Tidak boleh ada warna ungu.**

Tema "Sunda Biru" sudah ada dan menjadi **contoh acuan**. Baca dulu sebelum menulis kode:
- `resources/views/themes/sunda-biru/` (index + `partials/` + `livewire/`)
- `resources/css/themes/sunda-biru.css`, `resources/js/themes/sunda-biru.js`
- README bagian "Undangan publik & tema Sunda Biru"

## Langkah 0: ambil bahan desain

    git clone --depth 1 https://github.com/ujangwahyudi141/undangan-navija-template /tmp/navija-template
    mkdir -p referensi/lamaran-mawar-blush public/themes/lamaran-mawar-blush
    cp -r /tmp/navija-template/tema-lamaran-mawar-blush/referensi/. referensi/lamaran-mawar-blush/
    cp -r /tmp/navija-template/tema-lamaran-mawar-blush/assets/. public/themes/lamaran-mawar-blush/
    rm -rf /tmp/navija-template

Kalau clone gagal, berhenti dan minta saya menjalankan `gh auth login`. Lihat semua file di `referensi/lamaran-mawar-blush/`, termasuk screenshot PNG, sebelum menulis kode.

## Bahan desain

- `referensi/lamaran-mawar-blush/tema-lamaran-mawar-blush.dc.html`: sumber desain (markup, CSS, animasi, logika).
- `referensi/lamaran-mawar-blush/screenshot-*.png`:
  - `screenshot-cover-tertutup.png` dan `screenshot-cover-dibuka.png`: cover sebelum dan sesudah Buka Undangan (kelopak jatuh, bintang berkelip lebih cepat).
  - `screenshot-navigasi.png`: navigasi bawah + tombol musik.
  - `screenshot-halaman-penuh.png`: seluruh halaman, fitur kado aktif.
  - `screenshot-halaman-penuh-tanpa-kado.png`: seluruh halaman, fitur kado nonaktif.
- `public/themes/lamaran-mawar-blush/` (semua WebP, tepi memudar ke latar blush):
  - `sudut-kanan.webp` (276×460): mawar krem + daun eucalyptus + ranting emas, pojok kanan atas cover (tampil 196×326).
  - `sudut-kiri.webp` (340×454): mawar krem + daun + ranting emas, pojok kiri bawah cover (tampil 176×235).
  - `wreath.webp` (236×188): lingkaran daun + mawar kecil, di atas cover (tampil 170×135).
  - Gambar ini bro buat sendiri dengan bantuan AI (dipotong dari poster referensi), jadi bebas dipakai. Ornamen lain (garis emas melengkung, bintang kecil, pembatas bunga, kelopak jatuh, daun sudut) adalah SVG/CSS buatan sendiri.

Terjemahan sintaks `.dc.html`:

| Di referensi | Jadikan |
|---|---|
| `{{namaVariabel}}` | `{{ $variabel }}` di Blade, atau state Alpine/Livewire |
| `<sc-for list="{{x}}" as="y">` | `@foreach($x as $y)` |
| `onClick="{{fungsi}}"` | `x-on:click` ke method komponen `Alpine.data()` |
| `class Component extends DCLogic` | komponen `Alpine.data()` di `resources/js/themes/lamaran-mawar-blush.js` |
| `<helmet><style>` | `resources/css/themes/lamaran-mawar-blush.css` |
| `style="…"` (inline) | **kelas CSS** (lihat Aturan proyek) |
| `style="{{kadoStyle}}"` | `@if` di Blade (bagian yang nonaktif tidak dirender sama sekali) |
| `/_blob/7041a247b3ee3e8cf150ea56c2bbd46e` | `/themes/lamaran-mawar-blush/sudut-kanan.webp` |
| `/_blob/2b9b7f30432ab03ba56eadcbc4f8a987` | `/themes/lamaran-mawar-blush/sudut-kiri.webp` |
| `/_blob/a9f7fe0d5f279cba25c4379efe05b74b` | `/themes/lamaran-mawar-blush/wreath.webp` |
| `data-props='{"$preview":…}'` | abaikan |

Salin persis semua SVG inline (garis emas atas-kiri dan bawah-kanan yang "tergambar" lewat `stroke-dashoffset`, bintang 4 titik, pembatas bunga, daun sudut sage, tepi awan bergelombang antarbagian, ikon), `@keyframes`, dan nilai warna. Pertahankan awalan kelas `k1-` atau ganti konsisten ke `l1-` di seluruh CSS dan Blade (jangan campur).

## Spesifikasi desain

Gaya: poster lamaran romantis dan lembut, latar krem blush bercorak cat air (gradien radial merah muda tipis di keempat pojok), mawar krem + daun eucalyptus hijau sage di pojok kanan atas dan kiri bawah, garis emas melengkung, lingkaran daun di atas, "THE ENGAGEMENT OF" huruf kapital berjarak, nama mempelai skrip emas besar, "Lamaran" serif tebal.

**Palet:** krem `#FBF3EF` (latar), blush pucat `#F7E6DF` (bagian selang-seling), kartu `#FFFBF8`, emas tua `#8A6A2C` (nama, judul besar, tombol), emas gelap `#7A5F28` (teks kecil emas, label, tombol utama), emas gelap sekali `#6B5120` (footer, teks nav aktif), emas garis `#B8923F` dan `#C9A55A`, garis kartu `#E0C69A`, blush nav aktif `#EBD3C8`, sage `#7FA592` `#9DBBAB` `#BFD3C7` `#5F8575` (daun), teks `#3B2F2C`, teks isi `#5E4E4A`, nav tidak aktif `#6A5A55`. Kontras sudah dihitung: teks kecil ≥ 4,5:1; judul skrip besar (`#8A6A2C` di atas blush) 4,15:1 lolos sebagai teks besar; angka rekening `#F2D9A0` di atas gradien emas 3,6–4,3:1 (teks besar tebal).

**Font:** Allura 400 (nama, judul skrip), Cormorant Garamond 500/600/700 (cover, paragraf `.txt`), Nunito 400/600/700/800 (UI, label, tombol), Amiri 400 (Arab). Semua di-host sendiri (lihat Aturan proyek). Allura dipilih karena huruf A dan R tetap terbaca jelas (Great Vibes membuat "Amira" terbaca "Cmira").

**Urutan bagian** (pemisah antarbagian: tepi awan bergelombang):
1. Cover (kanvas tinggi tetap 940px, tanpa `id`): latar blush, garis emas, lingkaran daun, mawar kanan atas, "THE ENGAGEMENT OF", nama pria (Allura 92px), "&", nama wanita, "Lamaran", blok tanggal/jam/tempat, kalimat undangan, pembatas bunga, kartu nama tamu, tombol Buka Undangan, mawar kiri bawah, "Kami yang berbahagia, Keluarga Besar … & …".
2. Doa `#k1-doa` (blush pucat): QS. Ar-Rum: 21 (Arab + terjemahan), diapit pembatas.
3. Mempelai `#k1-mempelai`: salam, kalimat pembuka, dua kartu (monogram huruf awal dalam lingkaran, nama lengkap skrip, "Putra dari"/"Putri dari" + orang tua) dipisah "&".
4. Hitung mundur `#k1-acara` (blush pucat): "Insya Allah", 4 kotak, tanggal, tombol Simpan ke Kalender.
5. Waktu & Tempat `#k1-lokasi`: kartu acara + Lihat Lokasi.
6. Galeri `#k1-galeri` (blush pucat): 4 foto, dua berbentuk lengkung atas.
7. RSVP.
8. Tanda Kasih `#k1-kado` (**opsional**, lihat Data, blush pucat): kartu rekening emas + tombol salin, alamat kado fisik.
9. Ucapan & Doa `#k1-ucapan`.
10. Penutup (blush pucat): "جَزَاكُمُ اللّٰهُ خَيْرًا", "Jazakumullahu Khairan", kalimat terima kasih, pil emas gelap "Wassalamu'alaikum…", "Keluarga Besar …", footer Navija.

Ayat QS. Ar-Rum: 21 harus memakai **Amiri Quran**. Desain hanya memuat potongan "وَمِنْ آيَاتِهِ … مَوَدَّةً وَرَحْمَةً"; salin teks ayat lengkap dengan tanda baca dari mushaf resmi Kemenag, jangan diketik ulang.

Navigasi bawah: Mempelai (ikon bulan) → `#k1-mempelai`, Acara → `#k1-acara`, Lokasi → `#k1-lokasi`, Galeri → `#k1-galeri`, Doa → `#k1-ucapan`. Menu aktif: pil blush `#EBD3C8` dengan teks `#6B5120`.

**Perilaku khusus tema ini:**
- Cover masuk: garis emas "tergambar" pelan (`k1-draw` 3,2 detik, delay 0,4 detik), mawar dan lingkaran daun muncul (`k1-in`), teks berurutan (delay 0,8–2,2 detik), tombol 2,1 detik.
- Terus-menerus: mawar kanan atas bergoyang pelan (`k1-breeze-r` 7 detik), bintang emas kecil berkelip (`k1-tw`), tombol Buka berdenyut (`k1-pulse`).
- Klik Buka: kelas `open` di cover → 6 kelopak merah muda jatuh perlahan (`k1-fall` 7 detik, berulang, delay berbeda tiap kelopak) dan bintang berkelip lebih cepat (1,2 detik). Musik mulai, setelah 1,4 detik meluncur ke `#k1-doa`, navigasi bawah naik (delay 1 detik), tombol musik muncul (delay 1,3 detik).
- Hitung mundur ke acara pertama, zona Asia/Jakarta.

## Data

Tabel `invitations` sudah punya kolom pernikahan (`nama_pria`, `nama_wanita`, …). Pakai ulang yang sudah ada, tambahkan lewat **migrasi baru** (jangan ubah migrasi lama) hanya yang belum ada:
- `jenis_acara` (default `pernikahan`; tema ini `lamaran`). Kalau migrasi tema lain (Aqiqah, Khitan, Syukuran) sudah ada di project, **jangan duplikat** kolom yang sama (`jenis_acara`, `fitur_kado`, `alamat_kado`);
- data mempelai: `nama_pria`, `nama_wanita` (lengkap), `nama_panggilan_pria`, `nama_panggilan_wanita` (dipakai di cover dan huruf monogram), `nama_ayah_pria`, `nama_ibu_pria`, `nama_ayah_wanita`, `nama_ibu_wanita`;
- **`fitur_kado`** (boolean, default `true`) dan `alamat_kado` (nullable).

Tema ini **tidak menampilkan foto mempelai** (monogram huruf awal saja). Galeri memakai foto klien lewat `InvitationPhotos` kalau ada, kalau tidak, tampilkan kotak placeholder seperti di desain. Jangan membuat kolom foto baru.

Tambah factory state `lamaran()` dan sesuaikan teks yang masih menganggap pernikahan (judul halaman, deskripsi WhatsApp, file kalender) supaya mengikuti `jenis_acara`. Kalimat di cover ("THE ENGAGEMENT OF", "acara lamaran kami") dan label "Putra dari/Putri dari" ikut `jenis_acara = lamaran`.

**Fitur kado opsional:** klien memilih lewat sakelar "Tampilkan bagian kado/amplop digital?" saat mengisi data. Kalau `false`, bagian `#k1-kado` **tidak dirender** (`@if`) dan nomor rekening tidak ada di HTML. Kolom rekening dan alamat kado hanya tampil dan divalidasi kalau sakelar aktif. Kalau aktif tapi salah satunya kosong, sembunyikan kartu yang kosong saja. Rekening memakai data/komponen amplop yang sudah ada di Sunda Biru kalau ada.

Data demo (seeder `MawarBlushSeeder`, dipanggil dari `DatabaseSeeder`, status `published`, slug `rian-amira-lamaran`):
- Mempelai: Rian Pratama (putra Bapak Hendra Pratama & Ibu Lestari Wulandari) dan Amira Salsabila (putri Bapak Dedi Kurniawan & Ibu Nurhayati).
- Acara Minggu 17 Januari 2027, 09.00 WIB–selesai, di Kediaman Mempelai Wanita, Bandung, Jawa Barat.
- Kado aktif: Bank Syariah Indonesia 7234 5678 90 a.n. Dedi Kurniawan, plus alamat kado di kediaman mempelai wanita (penerima Nurhayati).
- Tambahkan juga undangan kedua `rian-amira-lamaran-tanpa-kado` (`fitur_kado = false`, status `published`) untuk pengecekan, tapi jangan dipasang di landing page.

## Pasang di landing page (wajib)

Di `App\Support\LandingContent::themes()`, ganti/tambah entri:

```php
[
    'slug' => 'lamaran-mawar-blush',
    'name' => 'Mawar Blush',
    'event' => 'Lamaran',
    'description' => 'Romantis · mawar krem & emas lembut',
    'tone' => 'lamaran-mawar-blush',
    'demo' => 'rian-amira-lamaran',
],
```

- Kalau sudah ada entri contoh dengan slug yang sama yang bertanda "Segera" (`'demo' => null`), **ganti entri itu**, jangan menambah duplikat.
- Tambah tone `'lamaran-mawar-blush'` di `$tones` pada `resources/views/components/landing/themes.blade.php` dengan warna kartu dari Ringkasan tema.
- Urutan kartu: tema yang sudah punya demo di depan, yang "Segera" di belakang.
- Update `LandingPageTest` (jumlah "Lihat →" dan "Segera").

## Aturan proyek (wajib, jangan dilanggar)

1. **CSP ketat** (`app/Http/Middleware/SecurityHeaders.php`): tidak boleh ada atribut `style="…"`, `<style>` atau `<script>` inline tanpa nonce, dan font atau CDN dari luar. Ubah semua inline style desain jadi kelas. Nilai per-elemen (posisi kelopak, delay) pakai `:nth-child` di CSS. Skrip inline hanya jika benar-benar harus jalan sebelum tampil, dengan `nonce="{{ Vite::cspNonce() }}"`.
2. **Alpine CSP build:** semua perilaku dalam `Alpine.data('…')` di `resources/js/themes/lamaran-mawar-blush.js`, didaftarkan di event `alpine:init`. Ekspresi di atribut cukup memanggil method/properti.
3. **Font:** unduh woff2 dari paket Fontsource (lewat container `node`: `npm pack @fontsource/{font}`) ke `resources/fonts/`, daftarkan di `resources/css/invitation/fonts.css`. Font yang dipakai tema ini: `allura`, `cormorant-garamond` (500/600/700), `nunito`, dan `amiri-quran`. Untuk ayat Al-Qur'an pakai **Amiri Quran** (Amiri biasa tidak punya tanda waqaf). Tanda waqaf (mis. ۗ) harus menempel di akhir kata, bukan setelah spasi.
4. **Pakai ulang yang sudah ada, jangan buat ulang:**
   - layout `<x-layouts::invitation theme="lamaran-mawar-blush" …>`;
   - navigasi bawah `<x-invitation.bottom-nav :items="…">` (warna lewat variabel `--inv-bnav-*`), tombol musik sebagai slot-nya;
   - reveal on scroll: kelas `.rv` + `resources/js/invitation/reveal.js`. Jangan taruh `.rv` di dalam komponen Livewire, bungkus dari luar;
   - Livewire `<livewire:rsvp>` dan `<livewire:wishes>` dengan `:theme="'lamaran-mawar-blush'"`; buat view-nya di `resources/views/themes/lamaran-mawar-blush/livewire/rsvp.blade.php` dan `wishes.blade.php` (salin dari Sunda Biru, ganti tampilannya saja);
   - foto galeri: `App\Support\InvitationPhotos`; tanpa foto, tampilkan placeholder tema;
   - musik: `$invitation->musicUrl()`; tombol musik disembunyikan kalau kosong.
5. **Cover dengan scroll terkunci** harus muat di layar: tombol "Buka Undangan" wajib terlihat di layar 360×640 sampai 430×932. Desain ini kanvas tinggi tetap (940px), jadi pakai pola skala `--k` / `--cvh` seperti Sunda Biru.
6. **Kontras teks** minimal 4,5:1 (teks besar 3:1). Kalau warna desain kurang, gelapkan sedikit khusus untuk teks dan catat di laporan. Ornamen dekoratif diberi `aria-hidden="true"`.
7. **Gambar** di bawah cover pakai `loading="lazy"` dan `width`/`height`.
8. Semua teks dari pengguna di-escape `{{ }}`; nama tamu dari `?to=` maks 80 karakter (sudah ditangani `InvitationController`).
9. Ikuti `prefers-reduced-motion: reduce`: semua animasi mati dan konten `.rv` tetap terlihat.

## Kriteria selesai

- [ ] Tampilan di 390px cocok dengan `referensi/lamaran-mawar-blush/screenshot-*.png`; dicek juga di 360, 430, dan desktop.
- [ ] Alur: cover terkunci → klik Buka → musik main → meluncur ke bagian pertama → navigasi bawah aktif mengikuti scroll.
- [ ] Galeri: placeholder tampil kalau klien belum upload foto; foto klien tampil kalau ada.
- [ ] `fitur_kado = false` cocok dengan `screenshot-halaman-penuh-tanpa-kado.png` dan HTML-nya tidak memuat nomor rekening.
- [ ] RSVP dan ucapan tersimpan, tampil, dan terkena rate limit.
- [ ] Kartu tema muncul di landing page pada kategori **Lamaran**, dan "Lihat →" membuka demo `/u/rian-amira-lamaran`.
- [ ] Test baru `MawarBlushPageTest` (contoh: `tests/Feature/InvitationPageTest.php`), termasuk "tidak ada `style=`", escape teks, dan kado tidak dirender saat `fitur_kado = false`; `make check` lulus.
- [ ] Tidak ada ungu, tidak ada error console atau pelanggaran CSP, `npm run build` berhasil.
- [ ] Lighthouse mobile: Performance ≥ 85, Accessibility ≥ 90 (kalau tidak bisa dijalankan, katakan, jangan dikira-kira).

Kerjakan bertahap dan laporkan tiap tahap: (1) data + seeder demo, (2) route/Blade per bagian, (3) CSS + animasi, (4) interaksi Alpine, (5) Livewire RSVP/ucapan + fitur kado opsional, (6) galeri + placeholder, (7) landing page + test.
