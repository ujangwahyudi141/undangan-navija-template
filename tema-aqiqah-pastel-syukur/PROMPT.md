# Prompt: Implementasi Tema "Pastel Syukur" — Navija Undangan

## Ringkasan tema

| | |
|---|---|
| Nama tema | Pastel Syukur |
| Slug tema | `aqiqah-pastel-syukur` |
| Kategori acara utama | **Aqiqah** |
| Deskripsi kartu landing | Pastel hangat · hijau daun & emas |
| Warna kartu landing | latar `#EAF0D6`, nama `#3F5A2B`, label kategori `#53682E` |
| Undangan demo | `/u/al-fatih-aqiqah?to=Tamu+Undangan` |

## Konteks project

Navija Undangan (undangan.navija.id): Laravel 13 + Livewire 4 (Alpine CSP build), Blade, MySQL, Docker Compose. Desain untuk HP lebar 390px; di layar lebar satu kolom `max-width: 430px` di tengah, latar luar polos. **Tidak boleh ada warna ungu.**

Tema "Sunda Biru" sudah ada dan menjadi **contoh acuan**. Baca dulu sebelum menulis kode:
- `resources/views/themes/sunda-biru/` (index + `partials/` + `livewire/`)
- `resources/css/themes/sunda-biru.css`, `resources/js/themes/sunda-biru.js`
- README bagian "Undangan publik & tema Sunda Biru"

## Langkah 0: ambil bahan desain

    git clone --depth 1 https://github.com/ujangwahyudi141/undangan-navija-template /tmp/navija-template
    mkdir -p referensi/aqiqah-pastel-syukur public/themes/aqiqah-pastel-syukur
    cp -r /tmp/navija-template/tema-aqiqah-pastel-syukur/referensi/. referensi/aqiqah-pastel-syukur/
    cp -r /tmp/navija-template/tema-aqiqah-pastel-syukur/assets/. public/themes/aqiqah-pastel-syukur/
    rm -rf /tmp/navija-template

Kalau clone gagal, berhenti dan minta saya menjalankan `gh auth login`. Lihat semua file di `referensi/aqiqah-pastel-syukur/`, termasuk screenshot PNG, sebelum menulis kode.

## Bahan desain

- `referensi/aqiqah-pastel-syukur/tema-aqiqah-pastel-syukur.dc.html`: sumber desain (markup, CSS, animasi, logika).
- `referensi/aqiqah-pastel-syukur/screenshot-*.png`:
  - `screenshot-cover-tertutup.png` dan `screenshot-cover-dibuka.png`: cover sebelum dan sesudah Buka Undangan (lentera dan bintang lebih terang, bayi membesar pelan).
  - `screenshot-navigasi.png`: navigasi bawah + tombol musik.
  - `screenshot-halaman-penuh.png`: seluruh halaman, fitur kado aktif.
  - `screenshot-halaman-penuh-tanpa-kado.png`: seluruh halaman, fitur kado nonaktif.
- `public/themes/aqiqah-pastel-syukur/bayi-kartun.webp`: ilustrasi bayi kartun tidur berpeci (320×360, tepi krem `#FBF6EA`). Dipakai di cover dan di bagian Si Kecil (fallback kalau klien tidak upload foto). Gambar ini milik bro sendiri; semua ornamen lain (daun, lentera, masjid, domba, kembang) adalah SVG inline buatan sendiri.

Terjemahan sintaks `.dc.html`:

| Di referensi | Jadikan |
|---|---|
| `{{namaVariabel}}` | `{{ $variabel }}` di Blade, atau state Alpine/Livewire |
| `<sc-for list="{{x}}" as="y">` | `@foreach($x as $y)` |
| `onClick="{{fungsi}}"` | `x-on:click` ke method komponen `Alpine.data()` |
| `class Component extends DCLogic` | komponen `Alpine.data()` di `resources/js/themes/aqiqah-pastel-syukur.js` |
| `<helmet><style>` | `resources/css/themes/aqiqah-pastel-syukur.css` |
| `style="…"` (inline) | **kelas CSS** (lihat Aturan proyek) |
| `style="{{kadoStyle}}"` | `@if` di Blade (bagian yang nonaktif tidak dirender sama sekali) |
| `src="{{fotoBayi}}"` (default `/_blob/29d9de495c3d0e23764ff310bc0f8b7f`) | foto klien kalau ada, kalau tidak `/themes/aqiqah-pastel-syukur/bayi-kartun.webp` |
| `data-props='{"$preview":…}'` | abaikan |

Salin persis semua SVG inline (defs bintang, hati, daun, kembang daisy, cahaya lentera; sudut daun kiri-kanan; lentera; bingkai basmalah bergelombang; pita; bukit + masjid + domba + kembang; tepi awan bergelombang antarbagian; pembatas hati; ikon), `@keyframes`, dan nilai warna. Pertahankan awalan kelas `a1-`.

## Spesifikasi desain

Gaya: poster aqiqah pastel, krem hangat dengan daun cat air hijau, lentera emas menggantung, basmalah dalam bingkai bergelombang, tulisan "Aqiqah" skrip besar hijau zaitun, pita krem "Putra Kami", foto/ilustrasi bayi yang memudar halus ke latar, kartu info bergaris putus-putus, siluet masjid dan domba lucu di bukit.

**Palet:** krem `#FBF6EA` (latar), krem terang `#FFFDF6` (kartu), hijau pucat `#EAF0D6` dan `#DDE7C4` (bagian selang-seling), zaitun `#4F6B31` (judul, tombol), zaitun gelap `#3F5A2B`, daun `#8FAE6B` `#A8C084` `#C3D5A2` `#6E8F4A`, emas `#E0AE4A`, emas muda `#F4DA95`, garis kartu `#E3CD8F`, pita `#E8D3A0` (teks `#6B5226`), teks `#3C4630`, teks isi `#586047`, label kecil `#53682E`, nav tidak aktif `#5F6D45`. Kontras sudah dihitung (semua teks ≥ 4,5:1; teks besar emas di atas hijau ≥ 3:1).

**Font:** Pacifico 400 (judul skrip), Nunito 400/600/700/800 (teks), Amiri 400 (Arab). Semua di-host sendiri (lihat Aturan proyek).

**Urutan bagian** (pemisah antarbagian: tepi awan bergelombang, bukan garis lurus):
1. Cover (kanvas tinggi tetap 980px, tanpa `id`): daun sudut kiri-kanan, 3 lentera, bintang berkelip, basmalah dalam bingkai bergelombang + pembatas hati, salam, kalimat pembuka, bayi di kiri (memudar ke latar lewat `mask-image` radial), "Aqiqah" skrip + pita "Putra Kami" di kanan, paragraf syukur, kartu info 3 kolom (hari/tanggal, waktu, tempat) bergaris putus-putus, kartu nama tamu, tombol Buka Undangan, bukit + masjid + domba + kembang di dasar.
2. Doa `#a1-doa` (hijau pucat): doa perlindungan anak HR. Bukhari, Arab + terjemahan, diapit pembatas hati.
3. Si Kecil `#a1-bayi`: salam, ilustrasi/foto bayi (300×330, memudar ke latar), nama skrip, arti nama, 3 kotak (jam lahir + tanggal, berat, panjang), "Putra pertama dari" + orang tua.
4. Hitung mundur `#a1-acara` (hijau pucat): "Insya Allah", 4 kotak, tanggal, tombol Simpan ke Kalender.
5. Waktu & Tempat `#a1-lokasi`: kartu per acara + Lihat Lokasi.
6. Galeri `#a1-galeri` (hijau pucat): 4 foto, dua berbentuk lengkung atas.
7. RSVP.
8. Kado untuk Si Kecil `#a1-kado` (**opsional**, lihat Data, hijau pucat): kartu rekening hijau + tombol salin, alamat kado fisik.
9. Ucapan & Doa `#a1-ucapan`.
10. Penutup (hijau pucat): "جَزَاكُمُ اللّٰهُ خَيْرًا", "Jazakumullahu Khairan", salam penutup skrip, pil hijau "Keluarga Besar …", bukit + masjid + domba, footer Navija (hijau gelap).

Navigasi bawah: Si Kecil (ikon bulan) → `#a1-bayi`, Acara → `#a1-acara`, Lokasi → `#a1-lokasi`, Galeri → `#a1-galeri`, Doa → `#a1-ucapan`. Menu aktif: pil hijau pucat `#DDE7C4` dengan teks `#3F5A2B`.

**Perilaku khusus tema ini:**
- Cover masuk: daun dan lentera turun (`a1-drop` 1,4 detik), teks muncul berurutan (`a1-in`, delay 0,5–1,7 detik), tombol 1,9 detik.
- Terus-menerus: lentera bergoyang (`a1-swing` 4 detik) + cahaya berdenyut (`a1-glowp` 3 detik), bintang berkelip (`a1-tw`), bayi melayang (`a1-float` 6 detik), daun bergoyang (`a1-breeze` 7 detik), domba naik-turun pelan (`a1-bob` 3,6 detik), tombol Buka berdenyut (`a1-pulse`).
- Klik Buka: kelas `open` di cover → cahaya lentera dan bintang berdenyut lebih cepat (1,4 dan 1,2 detik), bayi membesar pelan (scale 1,05 dalam 6 detik). Musik mulai, setelah 1,4 detik meluncur ke `#a1-doa`, navigasi bawah naik (delay 1 detik), tombol musik muncul (delay 1,3 detik).
- Hitung mundur ke acara pertama, zona Asia/Jakarta.

## Data

Tabel `invitations` saat ini khusus pernikahan (`nama_pria`, `nama_wanita`, …). Tambahkan lewat **migrasi baru** (jangan ubah migrasi lama):
- `jenis_acara` (default `pernikahan`; tema ini `aqiqah`);
- data anak: `nama_anak`, `nama_panggilan` (nullable), `arti_nama` (nullable), `jenis_kelamin` (`L`/`P`, menentukan "Putra"/"Putri"), `lahir_pada` (datetime), `berat_gram` (nullable), `panjang_cm` (nullable), `anak_ke`, `nama_ayah`, `nama_ibu`;
- **`fitur_kado`** (boolean, default `true`) dan `alamat_kado` (nullable).

Tambah factory state `aqiqah()` dan sesuaikan teks yang masih menganggap pernikahan (judul halaman, deskripsi WhatsApp, file kalender) supaya mengikuti `jenis_acara`.

**Fitur kado opsional:** klien memilih lewat sakelar "Tampilkan bagian kado/amplop digital?" saat mengisi data. Kalau `false`, bagian `#a1-kado` **tidak dirender** (`@if`) dan nomor rekening tidak ada di HTML. Kolom rekening dan alamat kado hanya tampil dan divalidasi kalau sakelar aktif. Kalau aktif tapi salah satunya kosong, sembunyikan kartu yang kosong saja. Rekening memakai data/komponen amplop yang sudah ada di Sunda Biru kalau ada.

**Foto:** satu foto opsional (foto bayi) lewat `InvitationPhotos`. Ada foto: tampil di cover dan di Si Kecil dengan efek memudar (`mask-image`) yang sama. Tidak ada: `bayi-kartun.webp` di kedua tempat. Foto asli sebaiknya berlatar terang/krem supaya pudarnya menyatu.

Data demo (seeder `PastelSyukurSeeder`, dipanggil dari `DatabaseSeeder`, status `published`, slug `al-fatih-aqiqah`):
- Anak: Muhammad Al Fatih (L), arti "sang pembuka, semoga kelak menjadi pembuka pintu-pintu kebaikan", lahir Senin 1 Februari 2027 04.30 WIB, 3,2 kg, 49 cm, anak pertama.
- Orang tua: Bapak Fajar Nugraha & Ibu Rina Lestari.
- Acara Minggu 7 Februari 2027 di Kediaman Keluarga Bapak Fajar Nugraha, Jl. Ciumbuleuit No. 88, Kota Bandung: Cukur Rambut & Doa 09.00–10.00 WIB; Tasyakuran 10.00–13.00 WIB.
- Kado aktif: Bank Syariah Indonesia 7123 4567 89 a.n. Fajar Nugraha, plus alamat kado yang sama dengan lokasi acara.
- Tanpa foto (supaya demo memperlihatkan kartun bayi).
- Tambahkan juga undangan kedua `al-fatih-aqiqah-tanpa-kado` (`fitur_kado = false`, status `published`) untuk pengecekan, tapi jangan dipasang di landing page.

## Pasang di landing page (wajib)

Di `App\Support\LandingContent::themes()`, ganti/tambah entri:

```php
[
    'slug' => 'aqiqah-pastel-syukur',
    'name' => 'Pastel Syukur',
    'event' => 'Aqiqah',
    'description' => 'Pastel hangat · hijau daun & emas',
    'tone' => 'aqiqah-pastel-syukur',
    'demo' => 'al-fatih-aqiqah',
],
```

- Kalau sudah ada entri contoh dengan slug yang sama yang bertanda "Segera" (`'demo' => null`), **ganti entri itu**, jangan menambah duplikat.
- Tambah tone `'aqiqah-pastel-syukur'` di `$tones` pada `resources/views/components/landing/themes.blade.php` dengan warna kartu dari Ringkasan tema.
- Urutan kartu: tema yang sudah punya demo di depan, yang "Segera" di belakang.
- Update `LandingPageTest` (jumlah "Lihat →" dan "Segera").

## Aturan proyek (wajib, jangan dilanggar)

1. **CSP ketat** (`app/Http/Middleware/SecurityHeaders.php`): tidak boleh ada atribut `style="…"`, `<style>` atau `<script>` inline tanpa nonce, dan font atau CDN dari luar. Ubah semua inline style desain jadi kelas. Nilai per-elemen (posisi kelopak, delay) pakai `:nth-child` di CSS. Skrip inline hanya jika benar-benar harus jalan sebelum tampil, dengan `nonce="{{ Vite::cspNonce() }}"`.
2. **Alpine CSP build:** semua perilaku dalam `Alpine.data('…')` di `resources/js/themes/aqiqah-pastel-syukur.js`, didaftarkan di event `alpine:init`. Ekspresi di atribut cukup memanggil method/properti.
3. **Font:** unduh woff2 dari paket Fontsource (lewat container `node`: `npm pack @fontsource/{font}`) ke `resources/fonts/`, daftarkan di `resources/css/invitation/fonts.css`. Untuk ayat Al-Qur'an pakai **Amiri Quran** (Amiri biasa tidak punya tanda waqaf). Tanda waqaf (mis. ۗ) harus menempel di akhir kata, bukan setelah spasi.
4. **Pakai ulang yang sudah ada, jangan buat ulang:**
   - layout `<x-layouts::invitation theme="aqiqah-pastel-syukur" …>`;
   - navigasi bawah `<x-invitation.bottom-nav :items="…">` (warna lewat variabel `--inv-bnav-*`), tombol musik sebagai slot-nya;
   - reveal on scroll: kelas `.rv` + `resources/js/invitation/reveal.js`. Jangan taruh `.rv` di dalam komponen Livewire, bungkus dari luar;
   - Livewire `<livewire:rsvp>` dan `<livewire:wishes>` dengan `:theme="'aqiqah-pastel-syukur'"`; buat view-nya di `resources/views/themes/aqiqah-pastel-syukur/livewire/rsvp.blade.php` dan `wishes.blade.php` (salin dari Sunda Biru, ganti tampilannya saja);
   - foto: `App\Support\InvitationPhotos` dan `$invitation->photoUrl()`; fallback ke ilustrasi tema;
   - musik: `$invitation->musicUrl()`; tombol musik disembunyikan kalau kosong.
5. **Cover dengan scroll terkunci** harus muat di layar: tombol "Buka Undangan" wajib terlihat di layar 360×640 sampai 430×932. Desain ini kanvas tinggi tetap (980px), jadi pakai pola skala `--k` / `--cvh` seperti Sunda Biru.
6. **Kontras teks** minimal 4,5:1 (teks besar 3:1). Kalau warna desain kurang, gelapkan sedikit khusus untuk teks dan catat di laporan. Ornamen dekoratif diberi `aria-hidden="true"`.
7. **Gambar** di bawah cover pakai `loading="lazy"` dan `width`/`height`.
8. Semua teks dari pengguna di-escape `{{ }}`; nama tamu dari `?to=` maks 80 karakter (sudah ditangani `InvitationController`).
9. Ikuti `prefers-reduced-motion: reduce`: semua animasi mati dan konten `.rv` tetap terlihat.

## Kriteria selesai

- [ ] Tampilan di 390px cocok dengan `referensi/aqiqah-pastel-syukur/screenshot-*.png`; dicek juga di 360, 430, dan desktop.
- [ ] Alur: cover terkunci → klik Buka → musik main → meluncur ke bagian pertama → navigasi bawah aktif mengikuti scroll.
- [ ] Fallback foto berfungsi untuk semua kombinasi foto yang ada di tema ini (ada foto bayi / tidak ada), teks Putra/Putri mengikuti jenis kelamin.
- [ ] `fitur_kado = false` cocok dengan `screenshot-halaman-penuh-tanpa-kado.png` dan HTML-nya tidak memuat nomor rekening.
- [ ] RSVP dan ucapan tersimpan, tampil, dan terkena rate limit.
- [ ] Kartu tema muncul di landing page pada kategori **Aqiqah**, dan "Lihat →" membuka demo `/u/al-fatih-aqiqah`.
- [ ] Test baru `PastelSyukurPageTest` (contoh: `tests/Feature/InvitationPageTest.php`), termasuk "tidak ada `style=`", escape teks, dan kado tidak dirender saat `fitur_kado = false`; `make check` lulus.
- [ ] Tidak ada ungu, tidak ada error console atau pelanggaran CSP, `npm run build` berhasil.
- [ ] Lighthouse mobile: Performance ≥ 85, Accessibility ≥ 90 (kalau tidak bisa dijalankan, katakan, jangan dikira-kira).

Kerjakan bertahap dan laporkan tiap tahap: (1) data + seeder demo, (2) route/Blade per bagian, (3) CSS + animasi, (4) interaksi Alpine, (5) Livewire RSVP/ucapan + fitur kado opsional, (6) foto + fallback, (7) landing page + test.
