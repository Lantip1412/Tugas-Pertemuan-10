# PHP Kalkulator Umur dan Gaji

Aplikasi web PHP dasar yang memproses input formulir pengguna untuk menghitung **umur secara otomatis** berdasarkan tanggal lahir dan menentukan **besaran gaji** sesuai pilihan jabatan.

## Fitur Utama

- **Formulir Input HTML (`POST`):** Menerima input nama, tanggal lahir (`type="date"`), dan pilihan jabatan (`select`).
- **Perhitungan Umur Otomatis:** Menghitung selisih tahun dari tanggal lahir hingga tanggal hari ini menggunakan kelas bawaan PHP `DateTime::diff()`.
- **Pemetaan Gaji Berdasarkan Jabatan:** Menentukan nominal gaji otomatis melalui pernyataan `switch` pada fungsi `gaji_pekerjaan()`.
- **Pemformatan Mata Uang Rupiah:** Menampilkan nominal gaji dengan pemisah ribuan format Indonesia menggunakan `number_format()`.

## Tabel Pemetaan Gaji

| Jabatan (`pekerjaan`) | Gaji (Rp) |
| :--- | ---: |
| `Formen` | Rp 10.000.000 |
| `Leader` | Rp 8.000.000 |
| `Operator Produksi` | Rp 5.000.000 |
| Lainnya (*default*) | Rp 0 |

## Struktur Repositori

```text
.
├── Index.php                  # Formulir HTML + logika pemrosesan PHP
├── README.md                  # Ringkasan proyek dan panduan menjalankan
├── .gitignore                 # Daftar pengecualian file sementara/lokal
└── docs/
    └── DOKUMENTASI_TEKNIS.md  # Penjelasan alur fungsi, input/output, dan catatan keamanan
```

## Prasyarat

- **PHP 7.4+** atau **PHP 8.x** (bisa melalui XAMPP, Laragon, atau PHP CLI bawaan).
- Browser modern (Chrome, Firefox, Edge, dll.).

## Cara Menjalankan Secara Lokal

### Opsi 1 — PHP Built-in Server (Paling Cepat)

```bash
git clone https://github.com/Lantip1412/php-kalkulator-umur-dan-gaji.git
cd php-kalkulator-umur-dan-gaji
php -S localhost:8000
```

Buka di browser: `http://localhost:8000/Index.php`

### Opsi 2 — XAMPP / Laragon

1. Salin folder repositori ke `htdocs/php-kalkulator-umur-dan-gaji` (XAMPP) atau `www/php-kalkulator-umur-dan-gaji` (Laragon).
2. Nyalakan layanan **Apache**.
3. Akses `http://localhost/php-kalkulator-umur-dan-gaji/Index.php`.

## Dokumentasi Tambahan

Detail penjelasan setiap fungsi, alur request `POST`, dan catatan peningkatan keamanan tersedia di [`docs/DOKUMENTASI_TEKNIS.md`](docs/DOKUMENTASI_TEKNIS.md).
