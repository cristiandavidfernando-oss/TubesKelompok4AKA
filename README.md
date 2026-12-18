# Tourism Finder — Tugas Besar AKA Nomor 114

Website pencarian kategori destinasi wisata menggunakan algoritma Naive String Matching iteratif dan rekursif.

## Menjalankan aplikasi
Buka `index.html` dengan browser modern. Website berjalan secara lokal tanpa instalasi dan tanpa koneksi internet.

## Fitur
- Pencarian kategori wisata: pantai, gunung, dan budaya.
- Pilihan algoritma iteratif, rekursif, atau perbandingan.
- Input size pencarian dan benchmark yang dapat diisi manual (1–10.000 destinasi).
- Tabel hasil perbandingan running time.
- Grafik running time.

## Algoritma
- Iteratif: memeriksa setiap posisi awal yang mungkin menggunakan perulangan.
- Rekursif: membagi rentang posisi awal secara seimbang hingga setiap posisi diperiksa.
- Kompleksitas waktu keduanya: O((n-m+1)m), disederhanakan menjadi O(nm).
- Ruang tambahan iteratif: O(1).
- Ruang stack rekursif: O(log n).

## Catatan
Dataset destinasi pada aplikasi adalah data contoh/dummy. Waktu benchmark berubah sesuai perangkat dan browser. Untuk laporan final, lengkapi identitas anggota kelompok dan lakukan pengujian ulang pada perangkat yang digunakan.
