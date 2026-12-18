# LAPORAN TUGAS BESAR ANALISIS KOMPLEKSITAS ALGORITMA

## Tourism Finder: Pencarian Kategori Destinasi Wisata Menggunakan Naive String Matching Iteratif dan Rekursif

**Mata Kuliah:** Analisis Kompleksitas Algoritma  
**Semester:** Ganjil 2026/2027  
**Kelompok:** 4  
**Nama anggota:**  
1. ........................................................  
2. ........................................................  
3. ........................................................

## 1. Deskripsi Studi Kasus Permasalahan

Pariwisata memiliki beragam kategori, misalnya wisata pantai, gunung, dan budaya. Informasi kategori tersebut sering muncul dalam bentuk kata pada deskripsi destinasi. Pengguna membutuhkan cara sederhana untuk mengetahui seberapa sering suatu kategori disebutkan dalam kumpulan deskripsi sehingga dapat menemukan destinasi yang sesuai dengan minatnya.

Tourism Finder merupakan aplikasi website sederhana yang mencari pola kata (pattern) pada teks deskripsi destinasi. Pengguna memilih kategori pantai, gunung, atau budaya. Sistem kemudian menghitung frekuensi kemunculan kata tersebut menggunakan algoritma Naive String Matching. Data pada versi demonstrasi merupakan data contoh/dummy yang disimpan di dalam aplikasi, bukan data resmi destinasi.

## 2. Tujuan dan Batasan

Tujuan proyek adalah menerapkan serta membandingkan implementasi iteratif dan rekursif dari Naive String Matching, mengukur running time pada beberapa ukuran masukan, dan menyajikan hasilnya melalui tabel serta grafik.

Pola yang dicari adalah kata kategori yang dipilih. Pencocokan dilakukan pada teks gabungan deskripsi dan menghitung kecocokan yang saling tumpang tindih. Teks dinormalisasi menjadi huruf kecil agar pencarian tidak membedakan huruf besar dan kecil. Ukuran input pada pengujian algoritma didefinisikan sebagai jumlah karakter teks (n), sedangkan panjang pola adalah m.

## 3. Deskripsi Algoritma

### 3.1 Naive String Matching Iteratif

Algoritma iteratif menggeser pola dari posisi awal 0 sampai n-m. Pada setiap posisi, karakter pola dibandingkan satu per satu dengan karakter teks. Jika seluruh m karakter cocok, penghitung frekuensi ditambah satu. Setelah itu algoritma melanjutkan pemeriksaan ke posisi berikutnya.

**Pseudocode:**

```text
NAIVE-ITERATIVE(T, P)
    n ← panjang(T)
    m ← panjang(P)
    count ← 0
    untuk i ← 0 sampai n-m:
        j ← 0
        selama j < m dan T[i+j] = P[j]:
            j ← j + 1
        jika j = m:
            count ← count + 1
    kembalikan count
```

### 3.2 Naive String Matching Rekursif

Implementasi rekursif membagi rentang posisi awal yang perlu diperiksa menjadi dua bagian. Fungsi rekursif memproses bagian kiri dan kanan sampai rentang berisi satu posisi. Pada kondisi dasar tersebut, karakter pola dibandingkan dengan teks pada posisi itu. Hasil dari kedua bagian dijumlahkan. Pembagian seimbang menjaga kedalaman stack tetap logaritmik, tetapi seluruh posisi tetap diperiksa.

**Pseudocode:**

```text
NAIVE-RECURSIVE(T, P)
    jika panjang(P) = 0 atau panjang(P) > panjang(T):
        kembalikan 0
    kembalikan CHECK-RANGE(T, P, 0, panjang(T)-panjang(P))

CHECK-RANGE(T, P, kiri, kanan)
    jika kiri > kanan:
        kembalikan 0
    jika kiri = kanan:
        jika semua karakter P cocok mulai dari T[kiri]:
            kembalikan 1
        selain itu:
            kembalikan 0
    tengah ← floor((kiri + kanan) / 2)
    hasilKiri ← CHECK-RANGE(T, P, kiri, tengah)
    hasilKanan ← CHECK-RANGE(T, P, tengah+1, kanan)
    kembalikan hasilKiri + hasilKanan
```

### 3.3 Alasan Pemilihan

Naive String Matching sesuai dengan persoalan karena kategori wisata direpresentasikan sebagai pola string yang dicari pada teks deskripsi. Versi iteratif dipilih sebagai pendekatan langsung dengan perulangan. Versi rekursif dipilih untuk menunjukkan penyelesaian masalah yang sama melalui pemecahan rentang posisi menjadi submasalah. Keduanya memeriksa semua posisi yang mungkin sehingga hasil frekuensinya dapat dibandingkan.

## 4. Analisis Kompleksitas

Misalkan n adalah panjang teks dan m panjang pola. Banyak posisi awal yang diperiksa adalah n-m+1. Pada setiap posisi, paling banyak m karakter dibandingkan. Oleh karena itu, kompleksitas waktu terburuk kedua implementasi adalah:

`O((n-m+1)m)`, atau disederhanakan menjadi `O(nm)`.

Jika m dianggap tetap (kata kategori pendek), pertumbuhan waktunya linear terhadap n.

Kompleksitas ruang tambahan algoritma iteratif adalah `O(1)`, karena hanya menggunakan beberapa variabel penghitung. Implementasi rekursif membagi rentang posisi secara seimbang sehingga kedalaman pemanggilan fungsi adalah `O(log(n-m+1))`; ruang stack tambahannya `O(log n)`. Versi rekursif ini tetap memeriksa setiap posisi, bukan algoritma pencarian yang lebih canggih.

## 5. Pengujian Running Time

Pengujian dilakukan dengan pola “pantai” dan teks uji sintetis yang dibentuk dari pengulangan kosakata wisata. Ukuran n adalah panjang teks dalam karakter. Waktu pada tabel berikut merupakan median dari beberapa pengulangan pengukuran di lingkungan Python saat laporan dibuat. Hasil dapat berbeda pada perangkat, bahasa pemrograman, dan lingkungan eksekusi lain.

| Input (karakter) | Iteratif (ms) | Rekursif (ms) | Frekuensi |
|---:|---:|---:|---:|
| 1 | 0.000450 | 0.000456 | 0 |
| 10 | 0.001109 | 0.002007 | 1 |
| 20 | 0.001525 | 0.003865 | 1 |
| 50 | 0.003661 | 0.010139 | 2 |
| 100 | 0.007275 | 0.019268 | 3 |
| 500 | 0.038109 | 0.110411 | 15 |
| 1.000 | 0.077296 | 0.242974 | 31 |
| 5.000 | 0.415539 | 1.374094 | 149 |
| 10.000 | 0.971060 | 2.559842 | 296 |

![Grafik perbandingan running time](grafik_running_time.svg)

*Gambar 1. Grafik hasil pengukuran running time pada lingkungan Python.*

Pengukuran di atas adalah hasil benchmark Python pada saat dokumen dibuat. Aplikasi website juga menyediakan benchmark langsung di browser; hasilnya dapat berbeda karena perbedaan perangkat dan runtime.

## 6. Analisis Perbandingan

Secara teoritis, kedua algoritma memiliki kompleksitas waktu asimtotik yang sama, yaitu `O(nm)`, karena keduanya memeriksa setiap posisi awal dan dapat membandingkan hingga m karakter pada setiap posisi. Perbedaan utama terdapat pada mekanisme pengendalian proses: iteratif menggunakan perulangan, sedangkan rekursif menggunakan pemanggilan fungsi untuk membagi rentang posisi.

Pada implementasi iteratif, penggunaan memori tambahan konstan dan tidak ada biaya pemanggilan fungsi rekursif. Implementasi rekursif memiliki tambahan penggunaan stack `O(log n)` serta overhead pemanggilan fungsi. Karena itu, pada praktiknya implementasi iteratif umumnya berpotensi lebih ringan. Namun, hasil waktu aktual harus dilihat dari pengukuran pada perangkat yang digunakan; perbedaan kecil dapat dipengaruhi noise sistem, interpreter, dan kondisi eksekusi.

Grafik dan tabel menunjukkan pengukuran pada satu lingkungan tertentu, bukan bukti bahwa satu implementasi selalu lebih cepat pada semua perangkat. Kesimpulan yang paling kuat adalah bahwa kelas kompleksitas waktu keduanya sama, sedangkan iteratif memiliki kebutuhan ruang tambahan yang lebih kecil.

## 7. Deskripsi Aplikasi dan Fitur

Tourism Finder merupakan website sederhana dengan fitur:
1. Antarmuka utama dengan penjelasan kategori wisata.
2. Pilihan kategori pantai, gunung, dan budaya.
3. Pilihan algoritma iteratif, rekursif, atau membandingkan keduanya.
4. Input size pencarian yang dapat ditentukan pengguna.
5. Hasil pencarian berupa frekuensi kemunculan kategori dan waktu eksekusi.
6. Tabel perbandingan running time iteratif dan rekursif pada berbagai ukuran input.
7. Grafik visualisasi running time.

Aplikasi dijalankan dengan membuka file `index.html` pada browser. Waktu benchmark website diukur langsung oleh browser sehingga nilainya dapat berbeda dengan pengukuran Python yang disajikan pada tabel laporan.

## 8. Kesimpulan

Tourism Finder menerapkan Naive String Matching untuk menghitung frekuensi kata kategori wisata pada deskripsi destinasi. Implementasi iteratif dan rekursif menghasilkan tujuan perhitungan yang sama dan memiliki kompleksitas waktu terburuk `O(nm)`. Implementasi iteratif memiliki ruang tambahan `O(1)`, sedangkan implementasi rekursif memiliki ruang stack `O(log n)` karena pembagian rentang posisi secara seimbang. Dengan demikian, untuk persoalan ini pendekatan iteratif lebih sederhana dan lebih hemat ruang, sementara pendekatan rekursif berguna untuk memperlihatkan penerapan pemecahan masalah secara rekursif.

## 9. Referensi

1. Dokumen Deskripsi Tugas Besar Analisis Kompleksitas Algoritma, Semester Ganjil 2026/2027, halaman 1–2.
2. Cormen, Thomas H., et al. *Introduction to Algorithms*. 4th ed., MIT Press, 2022.
3. Sedgewick, Robert, and Kevin Wayne. *Algorithms*. 4th ed., Addison-Wesley, 2011.

---

**Catatan finalisasi:** lengkapi identitas seluruh anggota kelompok, program studi, fakultas, dan universitas. Sebelum pengumpulan, jalankan kembali benchmark pada perangkat kelompok dan perbarui tabel/grafik jika diperlukan. Dataset destinasi pada website masih berupa data contoh/dummy.
