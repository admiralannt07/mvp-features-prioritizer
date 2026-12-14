# Laporan Ujian Tengah Semester (UTS)

## Prioritas Fitur MVP Berbasis Validasi Bisnis dan Efisiensi Resource Menggunakan Metode SAW

**Studi Kasus: Aplikasi Manajemen Budidaya Ikan Lele Skala Kecil**

## 1. Latar Belakang Masalah

Petani ikan lele skala kecil mengelola operasi harian (pemberian pakan, kematian ikan, sampling pertumbuhan) secara manual dan tersebar di catatan terpisah, sehingga sulit menilai biaya dan hasil setiap siklus budidaya. Pengembang harus memilih fitur awal MVP dengan resource terbatas, sehingga diperlukan pengambilan keputusan multi-kriteria (MCDM) untuk menentukan urutan prioritas fitur.

Metode SAW (Simple Additive Weighting) dipilih karena konsepnya sederhana, transparan, hasilnya mudah dipahami pemangku kepentingan non-teknis, dan sesuai untuk masalah dengan kriteria benefit dan cost yang memiliki bobot preferensi. Tujuan aplikasi SPK ini adalah mengurutkan lima kandidat fitur berdasarkan bobot keputusan sehingga fitur pertama MVP terpilih secara objektif dan dapat dipertanggungjawabkan.

## 2. Alternatif (Kandidat Fitur)

| Kode | Nama Fitur | Deskripsi Singkat |
|---|---|---|
| F01 | Manajemen Kolam dan Siklus Budidaya | Mendaftarkan kolam, memulai dan mengakhiri siklus budidaya, mencatat metadata siklus (luas kolam, tanggal tebar, jumlah benih, rata-rata berat benih), serta menampilkan status siklus aktif per kolam. |
| F02 | Pencatatan Pakan Harian | Mencatat setiap pemberian pakan pada siklus aktif (tanggal, jenis pakan, perkiraan jumlah dalam kg, catatan singkat) dan menampilkan ringkasan pakan harian dan per siklus. |
| F03 | Pencatatan Mortalitas Ikan | Mencatat kejadian kematian ikan pada siklus aktif (jumlah ekor, dugaan penyebab, tanggal) serta menampilkan akumulasi mortalitas dan angka kelangsungan hidup (survival rate) indikatif. |
| F04 | Pemantauan Pertumbuhan Ikan | Mencatat hasil sampling berkala (jumlah ikan sampel, rata-rata berat dalam gram) dan menampilkan tren rata-rata berat tubuh ikan sepanjang siklus aktif. |
| F05 | Rekapitulasi Panen dan Biaya Produksi | Pada akhir siklus, merangkum total jumlah dan biaya pakan, catatan mortalitas, biomassa panen (diinput manual), serta perkiraan biaya pakan per kilogram ikan panen. |

## 3. Kriteria dan Bobot

| Kriteria | Jenis | Bobot | Cara Mengukur |
|---|---|---:|---|
| Dampak Pengguna (User Impact) | Benefit | 0,25 | Rating 1-5 |
| Nilai Bisnis (Business Value) | Benefit | 0,25 | Rating 1-5 |
| Nilai Validasi (Validation Value) | Benefit | 0,20 | Rating 1-5 |
| Effort Pengembangan (Development Effort) | Cost | 0,15 | Orang-hari |
| Risiko Teknis (Technical Risk) | Cost | 0,15 | Rating 1-5 |

Rating 1 = kontribusi/risiko sangat rendah, 3 = sedang, 5 = sangat tinggi. Total bobot = 1,00. Bobot merupakan ketetapan proyek.

## 4. Matriks Keputusan

| Kode | Nama Fitur | Dampak Pengguna | Nilai Bisnis | Nilai Validasi | Effort (orang-hari) | Risiko Teknis |
|---|---|---:|---:|---:|---:|---:|
| F01 | Manajemen Kolam dan Siklus Budidaya | 4 | 5 | 4 | 12 | 2 |
| F02 | Pencatatan Pakan Harian | 5 | 4 | 5 | 4 | 1 |
| F03 | Pencatatan Mortalitas Ikan | 4 | 3 | 4 | 5 | 2 |
| F04 | Pemantauan Pertumbuhan Ikan | 4 | 3 | 3 | 7 | 2 |
| F05 | Rekapitulasi Panen dan Biaya Produksi | 3 | 5 | 3 | 8 | 3 |

## 5. Perhitungan Manual Metode SAW

Rumus normalisasi:

- Kriteria benefit: r_ij = x_ij / max(x_j)
- Kriteria cost: r_ij = min(x_j) / x_ij
- Skor preferensi: V_i = SUM (w_j x r_ij)

### Langkah 1 - Matriks Keputusan

Matriks keputusan awal (5 alternatif x 5 kriteria) ditunjukkan pada Tabel bagian 4.

### Langkah 2 - Menentukan Nilai Maksimum dan Minimum Kolom

Kriteria benefit memakai nilai maksimum kolom; kriteria cost memakai nilai minimum kolom.

| Kriteria | Jenis | Nilai Acuan | Diperoleh Dari |
|---|---|---:|---|
| Dampak Pengguna | Benefit | 5 | maksimum kolom |
| Nilai Bisnis | Benefit | 5 | maksimum kolom |
| Nilai Validasi | Benefit | 5 | maksimum kolom |
| Effort Pengembangan (orang-hari) | Cost | 4 | minimum kolom |
| Risiko Teknis | Cost | 1 | minimum kolom |

### Langkah 3 - Normalisasi Matriks

| Kode | r(Dampak Pengguna) | r(Nilai Bisnis) | r(Nilai Validasi) | r(Effort) | r(Risiko Teknis) |
|---|---|---|---|---|---|
| F01 | 4/5 = 0,8000 | 5/5 = 1,0000 | 4/5 = 0,8000 | 4/12 = 0,3333 | 1/2 = 0,5000 |
| F02 | 5/5 = 1,0000 | 4/5 = 0,8000 | 5/5 = 1,0000 | 4/4 = 1,0000 | 1/1 = 1,0000 |
| F03 | 4/5 = 0,8000 | 3/5 = 0,6000 | 4/5 = 0,8000 | 4/5 = 0,8000 | 1/2 = 0,5000 |
| F04 | 4/5 = 0,8000 | 3/5 = 0,6000 | 3/5 = 0,6000 | 4/7 = 0,5714 | 1/2 = 0,5000 |
| F05 | 3/5 = 0,6000 | 5/5 = 1,0000 | 3/5 = 0,6000 | 4/8 = 0,5000 | 1/3 = 0,3333 |

### Langkah 4 - Menghitung Skor Preferensi (V)

- **V(F01)** = 0,25 x 0,8000 + 0,25 x 1,0000 + 0,20 x 0,8000 + 0,15 x 0,3333 + 0,15 x 0,5000 = 0,2000 + 0,2500 + 0,1600 + 0,0500 + 0,0750 = **0,7350**
- **V(F02)** = 0,25 x 1,0000 + 0,25 x 0,8000 + 0,20 x 1,0000 + 0,15 x 1,0000 + 0,15 x 1,0000 = 0,2500 + 0,2000 + 0,2000 + 0,1500 + 0,1500 = **0,9500**
- **V(F03)** = 0,25 x 0,8000 + 0,25 x 0,6000 + 0,20 x 0,8000 + 0,15 x 0,8000 + 0,15 x 0,5000 = 0,2000 + 0,1500 + 0,1600 + 0,1200 + 0,0750 = **0,7050**
- **V(F04)** = 0,25 x 0,8000 + 0,25 x 0,6000 + 0,20 x 0,6000 + 0,15 x 0,5714 + 0,15 x 0,5000 = 0,2000 + 0,1500 + 0,1200 + 0,0857 + 0,0750 = **0,6307**
- **V(F05)** = 0,25 x 0,6000 + 0,25 x 1,0000 + 0,20 x 0,6000 + 0,15 x 0,5000 + 0,15 x 0,3333 = 0,1500 + 0,2500 + 0,1200 + 0,0750 + 0,0500 = **0,6450**

### Langkah 5 - Perangkingan

| Peringkat | Kode | Nama Fitur | Skor Preferensi (V) |
|---:|---|---|---:|
| 1 | F02 | Pencatatan Pakan Harian | 0,9500 |
| 2 | F01 | Manajemen Kolam dan Siklus Budidaya | 0,7350 |
| 3 | F03 | Pencatatan Mortalitas Ikan | 0,7050 |
| 4 | F05 | Rekapitulasi Panen dan Biaya Produksi | 0,6450 |
| 5 | F04 | Pemantauan Pertumbuhan Ikan | 0,6307 |

Urutan prioritas: F02 (0,9500) > F01 (0,7350) > F03 (0,7050) > F05 (0,6450) > F04 (0,6307).

## 6. Kesimpulan Alternatif Terbaik

Alternatif terbaik adalah **F02 - Pencatatan Pakan Harian** dengan skor preferensi 0,9500. Pemberian pakan adalah aktivitas petani dengan frekuensi tertinggi, sehingga alur pencatatan yang cepat memberi dampak harian terbesar dan menghasilkan sinyal adopsi paling jelas (penggunaan aktif harian) untuk validasi MVP. Ruang lingkup satu formulir ditambah satu daftar ringkasan, sehingga usaha paling kecil dan risiko teknis paling rendah dari kelima fitur. Dalam kerangka SAW, fitur ini unggul karena mencapai nilai maksimum pada Dampak Pengguna dan Nilai Validasi (kriteria berbobot besar) sekaligus menjadi yang termurah dan berisiko paling rendah, sehingga normalisasi cost memberinya skor penuh pada kedua kriteria berbobot 0,15.

## 7. Asumsi dan Keterbatasan

- Penilaian kriteria merupakan estimasi hasil pertimbangan analis berdasarkan konteks kasus; belum divalidasi dengan data pengguna nyata.
- Estimasi effort mengasumsikan satu pengembang umum dan bukan durasi kalender.
- Bobot bersifat tentatif; perubahan bobot dapat mengubah urutan peringkat (analisis sensitivitas di luar lingkup UTS).
- Peringkat SAW hanya mengurutkan alternatif secara individual; urutan implementasi perlu mempertimbangkan dependensi antar fitur secara terpisah.
- Model biaya MVP terbatas pada biaya pakan dan benih (tanpa tenaga kerja dan energi).
- Studi kasus disusun untuk keperluan perkuliahan dan bukan merupakan hasil MVP nyata.

## 8. Validasi Hasil

- Tepat lima alternatif unik dalam satu skenario MVP: PASS.
- Total bobot 1,00: PASS.
- Skol benefit/risiko bilangan bulat 1-5; effort orang-hari positif: PASS.
- Dependensi merujuk kode fitur yang valid dan tidak membentuk siklus: PASS.
- Tidak ada pembagian nol (semua nilai > 0): PASS.
- Peringkat menurun ketat tanpa seri dan dapat direproduksi dari skrip: PASS.
- SAW dihitung mesin deterministik (skrip Python); lembar Normalisasi/SkorPreferensi pada workbook memakai rumus hidup dan hasilnya cocok: PASS.

