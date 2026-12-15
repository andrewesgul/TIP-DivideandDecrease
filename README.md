# TIP-DivideandDecrease

Aplikasi pembelajaran interaktif untuk materi **Topics in Programming – Divide and Conquer serta Decrease and Conquer**.

## Menjalankan aplikasi
Aplikasi menggunakan HTML, CSS, dan JavaScript murni (tanpa instalasi dependensi atau backend).

- Buka `index.html` langsung di browser; atau
- Aktifkan GitHub Pages melalui **Settings → Pages → Build and deployment → Deploy from a branch → main → /(root) → Save**.

Setelah GitHub Pages selesai membangun situs, alamat aplikasi akan tersedia di:
`https://andrewesgul.github.io/TIP-DivideandDecrease/`

## Materi dan simulasi
### Divide and Conquer
- Merge Sort
- Min–Max
- Convex Hull (visualisasi pembentukan batas dengan monotonic chain)
- Closest Pair (simulasi pemeriksaan pasangan untuk mengenalkan jarak minimum)

### Decrease and Conquer
- Binary Search
- Algoritma Euclid (GCD/FPB)
- Exponentiation (perpangkatan dengan eksponen dibagi dua)

## Kontrol
Pilih algoritma, ubah nilai input, lalu gunakan Putar, Sebelumnya, Langkah berikutnya, Ulangi, dan Kecepatan.

> Catatan pembelajaran: visualisasi Closest Pair pada versi ini memakai pemeriksaan pasangan secara langsung sebagai ilustrasi konsep jarak minimum. Ini belum merupakan implementasi divide-and-conquer optimal O(n log n).


## Visual pembelajaran
Versi terbaru menambahkan:
- **Diagram arsitektur Divide and Conquer:** Input → Divide → Conquer → Combine.
- **Diagram arsitektur Decrease and Conquer:** Input → Decrease → Solve → Base Case.
- **Visual pipeline simulasi:** tahap input, proses, pemeriksaan, dan output akan disorot mengikuti posisi langkah simulasi.
- **Peta konsep perbedaan** kedua strategi serta alur kerja aplikasi.

Diagram arsitektur menjelaskan pola penyelesaian masalah secara konseptual, sedangkan panel simulasi memperlihatkan progres algoritma yang dipilih.
