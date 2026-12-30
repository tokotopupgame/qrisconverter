# QRIS Converter — Statis ke Dinamis

Halaman web sederhana untuk mengubah QRIS statis menjadi QRIS dinamis dengan nominal yang sudah terisi. Pembeli tinggal memindai dan membayar, tanpa mengetik nominal sendiri.

Tersedia dalam Bahasa Indonesia dan Bahasa Inggris. Bahasa bisa diganti lewat tombol **ID / EN** di kanan atas, tanpa memuat ulang halaman.

## Cara memakai

1. **Ambil QRIS-nya** — pindai dengan kamera, pilih gambar QRIS, atau tempel isi kodenya.
2. **Isi nominalnya** — tulis nominal pembayaran. Biaya tambahan (persen, jumlah tetap, atau keduanya) boleh ditambahkan kalau perlu. Nama yang tampil di gambar juga boleh diganti; kosongkan saja kalau mau memakai nama dari QRIS aslinya.
3. **Periksa, lalu unduh** — pastikan nama penerima dan totalnya benar, lalu unduh gambarnya atau salin isi kodenya.

## Hal yang perlu diketahui

- Semua proses berjalan di perangkat pengguna. Isi QRIS dan gambar yang dipakai tidak dikirim ke server mana pun.
- Kalau QRIS aslinya sudah punya nominal, nominal lama itu **diganti**, bukan ditambah.
- Nama penerima dan kota yang terbaca dari QRIS ditampilkan supaya mudah diperiksa sebelum QRIS baru dibagikan.
- Ini alat bantu mandiri, bukan layanan resmi Bank Indonesia atau ASPI. Selalu periksa nama penerima dan nominal sebelum membayar.

## Isi folder ini

- `index.html` — halaman utamanya (QRIS Converter).
- `tentang.html`, `cara-pakai.html`, `cara-kerja.html`, `tanya-jawab.html`, `privasi.html` — halaman Tentang, Cara pakai, Cara kerja (logika QR/QRIS-nya: standar Bank Indonesia berbasis EMVCo, isi penanda-penandanya, dan apa yang diubah alat ini), Tanya jawab, dan Privasi. Semuanya dua bahasa, sama seperti halaman utama.
- `assets/fonts/` — huruf Geist dan Geist Mono, disimpan di sini supaya halaman tidak mengambil apa pun dari luar.
- `assets/jsqr.min.js` — pembaca kode QR, baru dimuat saat kamera atau gambar dipakai.
- `assets/qrcode.min.js` — pembuat gambar kode QR, baru dimuat saat QRIS baru dibuat.
- `assets/LICENSE-jsqr.txt` dan `assets/LICENSE-qrcode.txt` — izin pakai kedua pustaka di atas.

Karena kedua pustaka itu baru dimuat saat dibutuhkan, halaman awalnya sangat ringan.

## Menayangkan halaman ini

Halaman ini statis, jadi bisa ditayangkan di mana saja yang bisa menyajikan berkas biasa, misalnya GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root) atau Cloudflare Pages. Kamera hanya bisa dipakai kalau halamannya dibuka lewat alamat **https** (atau dari komputer sendiri).

---

# QRIS Converter — Static to Dynamic (English)

A simple web page that turns a static QRIS code into a dynamic one with the amount already filled in. The buyer only has to scan and pay, without typing the amount.

Available in Indonesian and English. Switch language with the **ID / EN** buttons at the top right, without reloading the page.

## How to use it

1. **Get the QRIS code** — scan it with the camera, choose a QRIS image, or paste its contents.
2. **Enter the amount** — type the payment amount. An extra fee (percentage, fixed amount, or both) can be added if needed. The name shown on the image can also be changed; leave it empty to use the name from the original QRIS code.
3. **Check it, then download** — make sure the recipient name and total are right, then download the image or copy the code contents.

## Good to know

- Everything runs on the user's device. QRIS contents and images are never sent to any server.
- If the original QRIS code already has an amount, that old amount is **replaced**, not added to.
- The recipient name and city read from the QRIS code are shown, so they are easy to check before sharing the new code.
- This is an independent helper tool, not an official Bank Indonesia or ASPI service. Always check the recipient name and amount before paying.

## What's in this folder

- `index.html` — the main page (the QRIS Converter).
- `tentang.html`, `cara-pakai.html`, `cara-kerja.html`, `tanya-jawab.html`, `privasi.html` — the About, How to use, How it works (the QR/QRIS logic: the Bank Indonesia standard based on EMVCo, what its markers contain, and what this tool changes), Questions, and Privacy pages. All of them are bilingual, like the main page.
- `assets/fonts/` — the Geist and Geist Mono typefaces, kept here so the page loads nothing from outside.
- `assets/jsqr.min.js` — reads QR codes; only loaded when the camera or an image is used.
- `assets/qrcode.min.js` — draws QR code images; only loaded when a new QRIS code is created.
- `assets/LICENSE-jsqr.txt` and `assets/LICENSE-qrcode.txt` — licences for the two libraries above.

Because those libraries load only when needed, the first page load stays very light.

## Publishing this page

This is a static page, so it can be published anywhere that serves plain files, such as GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root) or Cloudflare Pages. The camera only works when the page is opened over **https** (or on your own computer).

## Credits

- Reading QR codes: [jsQR](https://github.com/cozmo/jsQR) 1.4.0, Apache License 2.0.
- Typefaces: [Geist](https://github.com/vercel/geist-font) by Vercel, SIL Open Font License 1.1 (see `assets/fonts/LICENSE.txt`).
- Drawing QR codes: [QR Code Generator for JavaScript](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase, MIT License.
