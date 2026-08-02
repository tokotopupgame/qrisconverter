# QRIS.SH // TERMINAL CONVERTER
> **Version:** 1.0 (Alpha)  
> **System Design:** Skills Dark Mono  
> **Description:** A stark, technical, and minimalist QRIS generator for dynamic amounts and fee management.

---

## ◈ OVERVIEW
**QRIS.SH** adalah alat utilitas berbasis web yang dirancang khusus untuk memproses *string* QRIS (Quick Response Code Indonesian Standard) statis menjadi QRIS dinamis dengan penyesuaian nominal dan kalkulasi biaya layanan (*fee*). Antarmuka ini dibangun menggunakan prinsip desain **Skills Dark Mono**, memberikan pengalaman pengguna yang efisien, padat informasi, dan terinspirasi dari terminal perintah (*command-line*).

## ◈ KEY FEATURES
- **Multi-Method Input:** 
    - `SCAN_CAMERA`: Pemindaian langsung menggunakan kamera perangkat dengan filter grayscale teknis.
    - `UPLOAD_IMG`: Algoritma deteksi otomatis string QRIS dari file gambar dengan fitur *drag-and-drop* animasi.
    - `MANUAL_INPUT`: Input langsung untuk modifikasi string mentah.
- **Dynamic Amount Engine:** Mengganti secara otomatis Tag 54 (Nominal) pada struktur data QRIS.
- **Advanced Fee Logic:** Mendukung kalkulasi biaya tambahan dalam bentuk Persentase (MDR), Nominal Tetap, maupun kombinasi keduanya.
- **CRC16 Integrity:** Rekalkulasi otomatis checksum CRC16 (Tag 63) untuk memastikan kode QR tetap valid setelah dimodifikasi.
- **Custom Affordances:** Penambahan nama toko/merchant langsung ke dalam *canvas* gambar hasil generate.
- **High-Res Export:** Mengunduh hasil konversi dalam format PNG siap cetak.

## ◈ DESIGN SYSTEM: SKILLS DARK MONO
Aplikasi ini mengikuti panduan visual yang ketat:
- **Palette:** Monochrome (#000000, #111111, #EDEDED).
- **Typography:** JetBrains Mono untuk fungsionalitas data dan Inter untuk penekanan hierarki.
- **Aesthetics:** Tanpa bayangan (*shadowless*), radius sudut minimal (4px), dan kontras terkontrol untuk mengurangi kelelahan mata dalam penggunaan teknis.

## ◈ TECH STACK
- **Logic:** Vanilla JavaScript (ES6+).
- **QR Decoding:** [jsQR](https://github.com/cozmo/jsQR) (High-performance QR code reading library).
- **QR Encoding:** [QuickChart.io](https://quickchart.io/) API untuk rendering QR beresolusi tinggi.
- **Icons:** FontAwesome 6 (Pro-grade technical icons).

## ◈ USAGE INSTRUCTIONS
1. **Pilih Metode Input:** Gunakan tab `SCAN_CAMERA` atau `UPLOAD_IMG` untuk mengambil data string QRIS awal.
2. **Set Nominal:** Masukkan nominal dasar (Base Amount). Input ini akan otomatis terformat dengan pemisah ribuan Indonesia.
3. **Konfigurasi Fee:** Pilih jenis biaya layanan jika diperlukan. Kolom nilai akan muncul secara otomatis berdasarkan tipe yang dipilih.
4. **Custom Header:** Masukkan nama toko pada kolom `Store Name` jika ingin ditampilkan di atas kode QR.
5. **Execute:** Klik `EXECUTE_GENERATE` untuk memproses string dan merender visual baru.
6. **Download:** Gunakan `DOWNLOAD_PNG` untuk menyimpan hasil akhir.

## ◈ DIRECTORY STRUCTURE
```text
/
├── index.html          # Core application & Logic
├── README.md           # Documentation
└── assets/             # (External CDN used for libraries)
```

