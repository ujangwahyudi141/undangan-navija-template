# Prompt: Implementasi Tema "Mihrab Sage" — Navija Undangan

## Ringkasan tema

| | |
|---|---|
| Nama tema | Mihrab Sage |
| Slug tema | `aqiqah-mihrab-sage` |
| Kategori acara utama | **Aqiqah** |
| Deskripsi kartu landing | Islami modern · sage & emas |
| Warna kartu landing | latar `#EEF3EA`, nama `#2F4637`, label kategori `#4E6A52` |
| Undangan demo | `/u/al-fatih-aqiqah?to=Tamu+Undangan` |

## Konteks project

Navija Undangan (undangan.navija.id): Laravel 13 + Livewire 4 (Alpine CSP build), Blade, MySQL, Docker Compose. Desain untuk HP lebar 390px; di layar lebar satu kolom `max-width: 430px` di tengah, latar luar polos. **Tidak boleh ada warna ungu.**

Tema "Sunda Biru" sudah ada dan menjadi **contoh acuan**. Baca dulu sebelum menulis kode:
- `resources/views/themes/sunda-biru/` (index + `partials/` + `livewire/`)
- `resources/css/themes/sunda-biru.css`, `resources/js/themes/sunda-biru.js`
- README bagian "Undangan publik & tema Sunda Biru"

## Langkah 0: ambil bahan desain

    git clone --depth 1 https://github.com/ujangwahyudi141/undangan-navija-template /tmp/navija-template
    mkdir -p referensi/aqiqah-mihrab-sage public/themes/aqiqah-mihrab-sage
    cp -r /tmp/navija-template/tema-aqiqah-mihrab-sage/referensi/. referensi/aqiqah-mihrab-sage/
    cp -r /tmp/navija-template/tema-aqiqah-mihrab-sage/assets/. public/themes/aqiqah-mihrab-sage/
    rm -rf /tmp/navija-template

Kalau clone gagal, berhenti dan minta saya menjalankan `gh auth login`. Lihat semua file di `referensi/aqiqah-mihrab-sage/`, termasuk screenshot PNG, sebelum menulis kode.

## Bahan desain

- `referensi/aqiqah-mihrab-sage/tema-aqiqah-mihrab-sage.dc.html`: sumber desain (markup, CSS, animasi, logika).
- `referensi/aqiqah-mihrab-sage/screenshot-*.png`:
  - `screenshot-cover-tertutup-dan-dibuka.png`: cover tanpa foto (ilustrasi bayi), kiri tertutup, kanan setelah dibuka (mihrab menyala).
  - `screenshot-versi-foto-tertutup-dan-dibuka.png`: cover kalau klien upload foto bayi.
  - `screenshot-navigasi-bawah.png`: navigasi bawah + tombol musik, aktif di "Si Kecil" dan "Lokasi".
  - `screenshot-halaman-penuh.png`: seluruh halaman, fitur kado aktif.
  - `screenshot-halaman-penuh-tanpa-kado.png`: seluruh halaman, fitur kado nonaktif.
- `public/themes/aqiqah-mihrab-sage/muka-bayi.webp`: muka bayi kartun berpeci, latar transparan. Dipakai sebagai `<image>` di dalam SVG ilustrasi bayi (fallback kalau tidak ada foto). Semua ornamen lain SVG inline.

Terjemahan sintaks `.dc.html`:

| Di referensi | Jadikan |
|---|---|
| `{{namaVariabel}}` | `{{ $variabel }}` di Blade, atau state Alpine/Livewire |
| `<sc-for list="{{x}}" as="y">` | `@foreach($x as $y)` |
| `onClick="{{fungsi}}"` | `x-on:click` ke method komponen `Alpine.data()` |
| `class Component extends DCLogic` | komponen `Alpine.data()` di `resources/js/themes/aqiqah-mihrab-sage.js` |
| `<helmet><style>` | `resources/css/themes/aqiqah-mihrab-sage.css` |
| `style="…"` (inline) | **kelas CSS** (lihat Aturan proyek) |
| `style="{{kadoStyle}}"`, `{{fotoStyle}}`, `{{ilustrasiStyle}}` | `@if` di Blade (bagian yang nonaktif tidak dirender sama sekali) |
| `href="/_blob/146c3684529d59a784328d776001c6c5"` | `/themes/aqiqah-mihrab-sage/muka-bayi.webp` |
| `data-props='{"$preview":…}'` | abaikan |

Salin persis semua SVG inline (defs pola bintang delapan, mihrab, lentera, bintang, ilustrasi bayi + bulan sabit, daun eucalyptus, deretan lengkung serambi, pembatas, ikon), `@keyframes`, dan nilai warna. Pertahankan awalan kelas `a1-`.

## Spesifikasi desain

**Palet:** hijau hutan `#3E5A47`, hijau gelap `#2F4637`, sage tua `#5F7A62`, sage `#8EA58C`, sage muda `#DCE6D8`, mint `#EEF3EA`, krem `#FAF8F2`, emas `#C9A55C`, emas muda `#E8D3A0`, teks `#2E3A31`, teks isi `#4A564C`.

**Font:** Cormorant Garamond 500/600/700: judul dan nama. Plus Jakarta Sans 400–800: teks utama. Amiri: teks Arab (doa hadis dan kalimat thayyibah; belum ada ayat Al-Qur'an di tema ini, kalau nanti ditambah pakai Amiri Quran). Semua di-host sendiri (lihat Aturan proyek).

**Urutan bagian:**
1. Cover (kanvas tinggi tetap 860px, tanpa `id`): bingkai mihrab, 3 lentera, bintang, ilustrasi bayi atau foto, "مَا شَاءَ اللّٰهُ تَبَارَكَ اللّٰهُ", "Tasyakuran Aqiqah", nama bayi, tanggal, daun, kartu nama tamu, tombol Buka Undangan.
2. Doa `#a1-doa` (hijau hutan): doa perlindungan anak HR. Bukhari, Arab + terjemahan.
3. Si Kecil `#a1-bayi`: salam, ilustrasi/foto dalam bingkai mihrab, nama, arti nama, 3 kotak (jam + tanggal lahir, berat, panjang), "Putra/Putri ke-… dari" + orang tua.
4. Hitung mundur `#a1-acara`: "Insya Allah", 4 kotak berbentuk lengkung, tombol Simpan ke Kalender.
5. Waktu & Tempat `#a1-lokasi`: kartu berbentuk mihrab per acara + Lihat Lokasi.
6. Galeri `#a1-galeri` (hijau hutan).
7. RSVP.
8. Kado untuk Si Kecil `#a1-kado` (**opsional**, lihat Data): rekening + tombol salin, alamat kado fisik.
9. Ucapan & Doa `#a1-ucapan`.
10. Penutup (hijau hutan): "جَزَاكُمُ اللّٰهُ خَيْرًا", "Jazakumullahu Khairan", nama orang tua, footer Navija.

Navigasi bawah: Si Kecil (ikon bulan) → `#a1-bayi`, Acara → `#a1-acara`, Lokasi → `#a1-lokasi`, Galeri → `#a1-galeri`, Doa → `#a1-ucapan`. Menu aktif: pil emas muda.

**Perilaku khusus tema ini:**
- Cover masuk: mihrab + lentera turun (`a1-drop` 1,4 detik), teks muncul berurutan (`a1-in`, delay 0,6–1,35 detik), kartu tamu 1,7 detik, tombol 1,9 detik.
- Terus-menerus: lentera bergoyang (`a1-swing` 4 detik) + cahaya berdenyut (`a1-glowp` 3 detik), bintang berkelip (`a1-tw`), ilustrasi bayi melayang (`a1-float` 5 detik) dengan "z z" naik memudar, daun bergoyang (`a1-breeze` 8 detik).
- Klik Buka: kelas `open` di cover → bagian dalam mihrab menyala keemasan (`.a1-light` opacity 0 → 0,85 dalam 1,6 detik), lentera dan bintang berdenyut lebih cepat (1,4 dan 1,2 detik), versi foto: foto membesar pelan (scale 1,08 dalam 6 detik). Musik mulai, setelah 1,4 detik meluncur ke `#a1-doa`, navigasi bawah naik (delay 1 detik), tombol musik muncul (delay 1,3 detik).
- Hitung mundur ke acara pertama, zona Asia/Jakarta.

## Data

Tabel `invitations` saat ini khusus pernikahan (`nama_pria`, `nama_wanita`, …). Tambahkan lewat **migrasi baru** (jangan ubah migrasi lama):
- `jenis_acara` (default `pernikahan`; tema ini `aqiqah`);
- data anak: `nama_anak`, `nama_panggilan` (nullable), `arti_nama` (nullable), `jenis_kelamin` (`L`/`P`, menentukan "Putra"/"Putri"), `lahir_pada` (datetime), `berat_gram` (nullable), `panjang_cm` (nullable), `anak_ke`, `nama_ayah`, `nama_ibu`;
- **`fitur_kado`** (boolean, default `true`) dan `alamat_kado` (nullable).

Tambah factory state `aqiqah()` dan sesuaikan teks yang masih menganggap pernikahan (judul halaman, deskripsi WhatsApp, file kalender) supaya mengikuti `jenis_acara`.

**Fitur kado opsional:** klien memilih lewat sakelar "Tampilkan bagian kado/amplop digital?" saat mengisi data. Kalau `false`, bagian `#a1-kado` **tidak dirender** (`@if`) dan nomor rekening tidak ada di HTML. Kolom rekening dan alamat kado hanya tampil dan divalidasi kalau sakelar aktif. Kalau aktif tapi salah satunya kosong, sembunyikan kartu yang kosong saja. Rekening memakai data/komponen amplop yang sudah ada di Sunda Biru kalau ada.

**Foto:** satu foto opsional (foto bayi) lewat `InvitationPhotos`. Ada foto: tampil di cover (bingkai lengkung putih bergaris emas) dan di Si Kecil (clip bentuk mihrab). Tidak ada: ilustrasi bayi SVG + `muka-bayi.webp` di kedua tempat.

Data demo (seeder `MihrabSageSeeder`, dipanggil dari `DatabaseSeeder`, status `published`, slug `al-fatih-aqiqah`):
- Anak: Muhammad Al Fatih (L), arti "sang pembuka, semoga kelak menjadi pembuka pintu-pintu kebaikan", lahir Senin 1 Februari 2027 04.30 WIB, 3,2 kg, 49 cm, anak pertama.
- Orang tua: Bapak Fajar Nugraha & Ibu Rina Lestari.
- Acara Minggu 7 Februari 2027 di Kediaman Keluarga Bapak Fajar Nugraha, Jl. Ciumbuleuit No. 88, Kota Bandung: Cukur Rambut & Doa 09.00–10.00 WIB; Tasyakuran 10.00–13.00 WIB.
- Kado aktif: Bank Syariah Indonesia 7123 4567 89 a.n. Fajar Nugraha, plus alamat kado yang sama dengan lokasi acara.
- Tanpa foto (supaya demo memperlihatkan ilustrasi).
- Tambahkan juga undangan kedua `al-fatih-aqiqah-tanpa-kado` (`fitur_kado = false`, status `published`) untuk pengecekan, tapi jangan dipasang di landing page.

## Pasang di landing page (wajib)

Di `App\Support\LandingContent::themes()`, ganti/tambah entri:

```php
[
    'slug' => 'aqiqah-mihrab-sage',
    'name' => 'Mihrab Sage',
    'event' => 'Aqiqah',
    'description' => 'Islami modern · sage & emas',
    'tone' => 'aqiqah-mihrab-sage',
    'demo' => 'al-fatih-aqiqah',
],
```

- Kalau sudah ada entri contoh dengan slug yang sama yang bertanda "Segera" (`'demo' => null`), **ganti entri itu**, jangan menambah duplikat.
- Tambah tone `'aqiqah-mihrab-sage'` di `$tones` pada `resources/views/components/landing/themes.blade.php` dengan warna kartu dari Ringkasan tema.
- Urutan kartu: tema yang sudah punya demo di depan, yang "Segera" di belakang.
- Update `LandingPageTest` (jumlah "Lihat →" dan "Segera").

## Aturan proyek (wajib, jangan dilanggar)

1. **CSP ketat** (`app/Http/Middleware/SecurityHeaders.php`): tidak boleh ada atribut `style="…"`, `<style>` atau `<script>` inline tanpa nonce, dan font atau CDN dari luar. Ubah semua inline style desain jadi kelas. Nilai per-elemen (posisi kelopak, delay) pakai `:nth-child` di CSS. Skrip inline hanya jika benar-benar harus jalan sebelum tampil, dengan `nonce="{{ Vite::cspNonce() }}"`.
2. **Alpine CSP build:** semua perilaku dalam `Alpine.data('…')` di `resources/js/themes/aqiqah-mihrab-sage.js`, didaftarkan di event `alpine:init`. Ekspresi di atribut cukup memanggil method/properti.
3. **Font:** unduh woff2 dari paket Fontsource (lewat container `node`: `npm pack @fontsource/{font}`) ke `resources/fonts/`, daftarkan di `resources/css/invitation/fonts.css`. Untuk ayat Al-Qur'an pakai **Amiri Quran** (Amiri biasa tidak punya tanda waqaf). Tanda waqaf (mis. ۗ) harus menempel di akhir kata, bukan setelah spasi.
4. **Pakai ulang yang sudah ada, jangan buat ulang:**
   - layout `<x-layouts::invitation theme="aqiqah-mihrab-sage" …>`;
   - navigasi bawah `<x-invitation.bottom-nav :items="…">` (warna lewat variabel `--inv-bnav-*`), tombol musik sebagai slot-nya;
   - reveal on scroll: kelas `.rv` + `resources/js/invitation/reveal.js`. Jangan taruh `.rv` di dalam komponen Livewire, bungkus dari luar;
   - Livewire `<livewire:rsvp>` dan `<livewire:wishes>` dengan `:theme="'aqiqah-mihrab-sage'"`; buat view-nya di `resources/views/themes/aqiqah-mihrab-sage/livewire/rsvp.blade.php` dan `wishes.blade.php` (salin dari Sunda Biru, ganti tampilannya saja);
   - foto: `App\Support\InvitationPhotos` dan `$invitation->photoUrl()`; fallback ke ilustrasi tema;
   - musik: `$invitation->musicUrl()`; tombol musik disembunyikan kalau kosong.
5. **Cover dengan scroll terkunci** harus muat di layar: tombol "Buka Undangan" wajib terlihat di layar 360×640 sampai 430×932. Desain ini kanvas tinggi tetap (860px), jadi pakai pola skala `--k` / `--cvh` seperti Sunda Biru.
6. **Kontras teks** minimal 4,5:1 (teks besar 3:1). Kalau warna desain kurang, gelapkan sedikit khusus untuk teks dan catat di laporan. Ornamen dekoratif diberi `aria-hidden="true"`.
7. **Gambar** di bawah cover pakai `loading="lazy"` dan `width`/`height`.
8. Semua teks dari pengguna di-escape `{{ }}`; nama tamu dari `?to=` maks 80 karakter (sudah ditangani `InvitationController`).
9. Ikuti `prefers-reduced-motion: reduce`: semua animasi mati dan konten `.rv` tetap terlihat.

## Kriteria selesai

- [ ] Tampilan di 390px cocok dengan `referensi/aqiqah-mihrab-sage/screenshot-*.png`; dicek juga di 360, 430, dan desktop.
- [ ] Alur: cover terkunci → klik Buka → musik main → meluncur ke bagian pertama → navigasi bawah aktif mengikuti scroll.
- [ ] Fallback foto berfungsi untuk semua kombinasi foto yang ada di tema ini (ada foto bayi / tidak ada), teks Putra/Putri mengikuti jenis kelamin.
- [ ] `fitur_kado = false` cocok dengan `screenshot-halaman-penuh-tanpa-kado.png` dan HTML-nya tidak memuat nomor rekening.
- [ ] RSVP dan ucapan tersimpan, tampil, dan terkena rate limit.
- [ ] Kartu tema muncul di landing page pada kategori **Aqiqah**, dan "Lihat →" membuka demo `/u/al-fatih-aqiqah`.
- [ ] Test baru `MihrabSagePageTest` (contoh: `tests/Feature/InvitationPageTest.php`), termasuk "tidak ada `style=`", escape teks, dan kado tidak dirender saat `fitur_kado = false`; `make check` lulus.
- [ ] Tidak ada ungu, tidak ada error console atau pelanggaran CSP, `npm run build` berhasil.
- [ ] Lighthouse mobile: Performance ≥ 85, Accessibility ≥ 90 (kalau tidak bisa dijalankan, katakan, jangan dikira-kira).

Kerjakan bertahap dan laporkan tiap tahap: (1) data + seeder demo, (2) route/Blade per bagian, (3) CSS + animasi, (4) interaksi Alpine, (5) Livewire RSVP/ucapan + fitur kado opsional, (6) foto + fallback, (7) landing page + test.
