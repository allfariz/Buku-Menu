# Buku Tamu Kampus

## Identitas
Nama dan NIM: Allfariz Rajih Galib / A12.2025.07350
Tema: Buku Tamu

## Tujuan dan batas
Membuat form buku tamu (nama, email, pesan) yang dikirim ke PHP
dengan metode POST. Sampai minggu 10, aplikasi baru membuktikan
bahwa PHP berjalan di server lokal dan halaman penerima dapat
dibuka. Data form belum dibaca/ditampilkan. Belum ada database
dan pengiriman email.

## Cara menjalankan
Kebutuhan: XAMPP (Apache), PHP 8.x
Folder: C:\xampp\htdocs\buku-tamu
URL: http://localhost/buku-tamu/index.php

## Berkas
- index.php: form dengan tiga kolom (nama, email, pesan)
- style.css: tampilan responsif
- latihan.php: latihan variabel, echo, dan if
- proses.php: halaman penerima sementara
- cek-lingkungan.php: pemeriksa versi PHP dan mbstring

## Hasil uji aktual

### Minggu 9
| ID | Tindakan | Harapan | Hasil aktual | Status |
|----|----------|---------|--------------|--------|
| W9-01 | Nama kosong, lainnya valid, klik Kirim | Browser menahan submit | Submit tertahan, muncul petunjuk "Please fill out this field" pada kolom nama | L |
| W9-02 | Email "rani" tanpa format | Browser menahan submit | Submit tertahan, muncul pesan format email tidak valid | L |
| W9-03 | Klik label Nama/Email/Pesan | Fokus pindah ke kolom | Kursor berpindah ke kolom nama, email, dan pesan sesuai label yang diklik | L |
| W9-04 | Tab sampai tombol Kirim | Fokus terlihat | Fokus berpindah berurutan dan terlihat garis oranye di tiap kolom dan tombol | L |
| W9-05 | Lebar layar sekitar 360 px | Tidak ada gulir horizontal | Form tetap muat di lebar 360 px, tidak ada gulir horizontal | L |

### Minggu 10
| ID | Tindakan | Harapan | Hasil aktual | Status |
|----|----------|---------|--------------|--------|
| W10-01 | jumlah 1, status aktif | Jumlah pesan: 1; Form siap | Tampil "Jumlah pesan: 1" dan "Form siap." | L |
| W10-02 | jumlah diubah ke 3 | Jumlah pesan: 3; Form siap | Tampil "Jumlah pesan: 3" dan "Form siap." | L |
| W10-03 | jumlah 3, status tutup | Jumlah pesan: 3; Form ditutup | Tampil "Jumlah pesan: 3" dan "Form ditutup." | L |
| W10-04 | Isi form lalu klik Kirim | Pindah ke proses.php, tampil "Halaman penerima sudah terbuka" | Pindah ke proses.php, tampil "Halaman penerima sudah terbuka" dan "Data form belum dibaca pada tahap ini." | L |

Versi PHP: 8.2.12
mbstring: tersedia

## Kendala dan perbaikan
Tidak ada kendala berarti pada minggu 9 dan 10. Semua uji sesuai harapan.

## Luaran
Tautan repository: https://github.com/allfariz/Buku-Menu