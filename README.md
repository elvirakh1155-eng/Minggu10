# Buku Tamu Kampus

## Identitas
Nama dan NIM: **El Vira Khoirunnisa | A12.2025.07403**
Tema: Buku Tamu

## Tujuan dan batas
Menerima tiga input (nama, email, pesan) melalui form dan mengirimkannya ke `proses.php`.
Status saat ini: **akhir Minggu 10** — form dan halaman penerima sementara.
Belum membaca isian POST, belum validasi server, belum menyimpan permanen, dan belum mengirim email.

## Cara menjalankan
Kebutuhan: XAMPP, Apache, PHP 8.x, mbstring (diperiksa dengan `cek-lingkungan.php`).
Folder: `C:\xampp\htdocs\minggu10`
URL: http://localhost/minggu10/index.php

## Berkas
| Berkas | Fungsi |
|---|---|
| `index.php` | Form 3 kolom (nama, email, pesan), `action="proses.php"` `method="post"` |
| `style.css` | Tampilan responsif |
| `latihan.php` | Latihan variabel, `echo`, dan `if` |
| `proses.php` | Halaman penerima sementara (belum membaca `$_POST`) |
| `cek-lingkungan.php` | Alat bantu lokal: versi PHP dan mbstring (opsional) |

## Hasil uji Minggu 9
Diuji pada `http://127.0.0.1:8099/index.php` (server PHP lokal) dengan Chromium headless. Ulangi manual di XAMPP dan browser Anda untuk memastikan.

| ID | Tindakan | Harapan | Hasil aktual | Status |
|---|---|---|---|---|
| W9-01 | Nama kosong; email dan pesan valid; Kirim | Browser menahan submit | Tetap di `index.php`; `valueMissing = true`; pesan browser "Please fill out this field." | L |
| W9-02 | Email `rani`; lainnya valid; Kirim | Browser menahan (format email) | Tetap di `index.php`; `typeMismatch = true` pada email | L |
| W9-03 | Klik label Nama, Email, Pesan | Fokus pindah ke kendali | Fokus berturut-turut ke `nama`, `email`, `pesan` | L |
| W9-04 | Tab sampai tombol Kirim | Urutan fokus wajar dan terlihat | Urutan: nama, email, pesan, tombol Kirim; outline tombol solid 3px oranye (#b65700) | L |
| W9-05 | Viewport 360 px | Muat tanpa gulir horizontal | scrollWidth = clientWidth = 360 px | L |

Bukti: tangkapan layar form (desktop dan 360 px) diletakkan di folder `bukti/`.

## Hasil uji Minggu 10
Diuji pada PHP 8.3.6 (server bawaan PHP). Ulangi di XAMPP Anda.

| ID | Tindakan | Harapan | Hasil aktual | Status |
|---|---|---|---|---|
| W10-01 | jumlah 1, status aktif | Jumlah pesan: 1; Form siap | Jumlah pesan: 1; Form siap | L |
| W10-02 | jumlah 3 | Jumlah pesan: 3; Form siap | Jumlah pesan: 3; Form siap | L |
| W10-03 | jumlah 3, status tutup | Jumlah pesan: 3; Form ditutup | Jumlah pesan: 3; Form ditutup | L |
| W10-04 | Kirim form (Rani, rani@example.com, Halo kampus) | Menuju `proses.php`; "Halaman penerima sudah terbuka" | Pindah ke `proses.php`, status 200, judul "Halaman penerima sudah terbuka" | L |
| W10-05 | Buka `cek-lingkungan.php` | Versi PHP dan mbstring tersedia | PHP 8.3.6; mbstring: tersedia | L |

Penjelasan W10-03: `$status` bernilai "tutup", sehingga `=== "aktif"` bernilai false dan cabang `else` dijalankan. Angka 3 berasal dari `$jumlah`, jadi kedua hasil itu punya penyebab berbeda.

## Perbaikan
- **Gejala:** titik koma pada `$jumlah = 1;` dihapus (latihan 10.2), lalu halaman dimuat ulang.
- **Dugaan penyebab:** pernyataan PHP tidak diakhiri titik koma.
- **Pemeriksaan:** membaca pesan error dan nomor barisnya.
- **Hasil:** `Parse error: syntax error, unexpected variable "$status"` pada baris 3 (baris setelah pernyataan yang rusak).
- **Perbaikan dan uji ulang:** titik koma dipulihkan; halaman kembali menampilkan "Jumlah pesan: 1" dan "Form siap".
- **Pelajaran:** error sering dilaporkan pada baris sesudah kesalahan sebenarnya, jadi periksa juga baris di atasnya.
