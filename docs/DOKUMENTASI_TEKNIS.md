# Dokumentasi Teknis — PHP Kalkulator Umur dan Gaji

Dokumen ini menjelaskan struktur kode, alur pemrosesan data, serta rekomendasi pengembangan lanjutan untuk [`Index.php`](../Index.php).

## 1. Alur Eksekusi Program

1. Pengguna membuka halaman `Index.php` (request `GET`) dan melihat formulir input berisi:
   - `nama` (`text`, wajib diisi)
   - `tanggal_lahir` (`date`, wajib diisi)
   - `pekerjaan` (`select`: `Formen`, `Leader`, `Operator Produksi`)
2. Saat tombol **Submit** (`name="submiit"`) ditekan, browser mengirim request `POST` kembali ke `Index.php`.
3. Blok PHP memeriksa kondisi `isset($_POST['submiit'])`:
   - Memanggil `hitung_umur($tanggal_lahir)` untuk menghitung umur dalam tahun.
   - Memanggil `gaji_pekerjaan($pekerjaan)` untuk memperoleh nominal gaji.
4. Bagian HTML menampilkan hasil output berupa Nama, Umur (tahun), Pekerjaan, dan Gaji dalam format Rupiah.

## 2. Rincian Fungsi PHP

### `hitung_umur($tanggal_lahir)`
- **Parameter:** `$tanggal_lahir` (*string* berformat `YYYY-MM-DD`).
- **Proses:** Membuat objek `DateTime($tanggal_lahir)` dan `DateTime()` (tanggal saat ini), lalu menghitung selisih dengan `$hari_ini->diff($tgl_lahir)`.
- **Nilai Kembali:** `int` berupa jumlah tahun (`$umur->y`).

### `gaji_pekerjaan($pekerjaan)`
- **Parameter:** `$pekerjaan` (*string*).
- **Proses:** Mencocokkan nilai menggunakan `switch` untuk mengembalikan `10000000` (`Formen`), `8000000` (`Leader`), `5000000` (`Operator Produksi`), atau `0` sebagai nilai baku.
- **Nilai Kembali:** `int`.

## 3. Catatan Teknis & Rekomendasi Perbaikan

Untuk pengembangan lebih lanjut menuju standar produksi, pertimbangkan peningkatan berikut:
- **Sanitasi Output (Pencegahan XSS):** Bungkus output `$nama` dan `$pekerjaan` dengan `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` sebelum ditampilkan ke HTML.
- **Konsistensi Penamaan:** Perhatikan bahwa atribut nama tombol saat ini menggunakan `name="submiit"` (dua huruf `i`) dan nama file menggunakan huruf kapital `Index.php` (pada server Linux yang *case-sensitive*, disarankan menggunakan `index.php` dan `submit`).
- **Validasi Tanggal:** Tambahkan validasi sisi server menggunakan `DateTime::createFromFormat('Y-m-d', ...)` agar input tanggal tidak valid tidak menimbulkan *exception*.
