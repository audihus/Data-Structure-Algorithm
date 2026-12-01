# Kartu Pattern DSA

## Fondasi

### Rekursi (sum_list, 509 Fibonacci)
- **Sinyal soal** - masalah bisa dipecah jadi versi lebih kecil dari dirinya sendiri, misalnya n jadi n - 1, atau list jadi list tanpa elemen pertama
- **Pattern** - rekursi
- **Ide inti** - jawab 3 pertanyaan. Base case (input terkecil), cara mengecilkan masalah, dan cara menggabungkan hasil. Percaya panggilan yang lebih kecil sudah benar.
- **Kompleksitas** - waktu = jumlah panggilan × kerja per panggilan. Memori = kedalaman stack paling dalam.
  - sum_list dengan slicing: waktu O(n²), memori O(n²)
  - sum_list dengan indeks: waktu O(n), memori O(n)
  - fib polos: waktu O(2^n), memori O(n)
- **Jebakan**
  - Base case harus input terkecil yang mungkin. `len == 1` membuat `[]` error, yang benar `len == 0`.
  - Base case harus mengembalikan tipe yang sama. Jumlah list kosong itu `0`, bukan string.
  - `nums[1:]` di dalam rekursi menyalin list setiap panggilan, jadi O(n²).
  - fib polos menghitung nilai yang sama berulang-ulang, jadi O(2^n).
  - Batas stack Python sekitar 1000, lewat dari itu muncul `RecursionError`.

## Arrays dan Hashing

### 217 Contains Duplicate
- **Sinyal soal** - ada angka yang muncul lebih dari sekali
- **Pattern** - hashing (set)
- **Ide inti** - simpan angka yang sudah dilihat di set, lalu setiap angka baru dicek dulu ke set
- **Kompleksitas** - waktu O(n), memori O(n)
- **Jebakan** - brute force pakai nilai, bukan indeks, jadi elemen dibandingkan dengan dirinya sendiri. Cek sebelahan tanpa sort dulu.
- **Alternatif** - sort dulu, waktu O(n log n), memori O(1), tapi list asli berubah