# Belajar Orange Data Mining

Situs materi belajar Orange Data Mining berbahasa Indonesia, dari pemula sampai mahir dan dari dasar sampai implementasi proyek. Dibangun dengan MkDocs + Material. Setiap langkah praktik didokumentasikan dengan screenshot aplikasi yang asli.

## Lingkungan

- Aplikasi: `/Applications/Orange.app`, Orange 3.41.0. Add-on belum terpasang (dicek 2026-12-25).
- Dependency situs ada di `.venv`.

```bash
.venv/bin/mkdocs serve            # pratinjau lokal
.venv/bin/mkdocs build --strict   # wajib berhasil sebelum pekerjaan dinyatakan selesai
```

## Struktur file

```
docs/
  index.md
  <NN-bagian>/index.md                    pengantar bagian, mis. 01-pengenalan/
  <NN-bagian>/bab-NN-<slug>.md            satu file per bab
  assets/images/bab-NN/NN-<slug>.png      screenshot, bernomor sesuai urutan tampil
  assets/workflows/bab-NN-<slug>.ows      workflow yang bisa diunduh
  assets/datasets/                        hanya dataset yang tidak tersedia di Orange
```

- Nama file: huruf kecil, kata dipisah tanda hubung, nomor bab dua digit.
- Setiap halaman baru didaftarkan di `nav` pada `mkdocs.yml`. Jangan daftarkan bab yang belum ditulis. Bab dikelompokkan di bawah bagiannya supaya bisa dibuka-tutup di sidebar; jangan aktifkan `navigation.sections` atau `navigation.expand`.
- Tautan antarhalaman memakai path relatif ke file `.md`.

## Format setiap bab

1. Judul (`#`), lalu tingkat, prasyarat, dan add-on yang dibutuhkan
2. **Tujuan belajar**
3. **Konsep singkat**
4. **Dataset:** asal, jumlah baris, arti kolom penting, target
5. **Langkah praktik:** bernomor, setiap langkah disertai screenshot
6. **Membaca hasil**
7. **Kesalahan umum**
8. **Latihan:** jawaban di bawah setiap soal, dalam blok buka-tutup `??? success "Lihat jawaban"` (tertutup saat halaman dibuka)
9. **Ringkasan**, tombol "Unduh contoh workflow (.ows)" yang didahului satu kalimat cara membukanya (**File > Open**), dan tautan ke bab berikutnya

Bab konsep yang tidak memakai aplikasi (mis. Bab 1) boleh melewati bagian yang tidak relevan.

## Gaya penulisan

- Bahasa Indonesia yang jelas dan ramah pemula. Sebut "materi ini", bukan "buku ini", karena ini situs web. Jelaskan istilah teknis saat pertama kali muncul.
- Nama widget, menu, tombol, dan opsi ditulis **tebal** dan persis seperti di aplikasi (bahasa Inggris), mis. **Test and Score**.
- Satu langkah berisi satu tindakan utama: apa yang dilakukan, di mana, dan apa yang akan terlihat.
- Jalankan setiap langkah di Orange sebelum menulisnya. Angka dan hasil harus berasal dari aplikasi, bukan perkiraan, dan harus sama dengan yang tampak di screenshot. Catat parameter dan random seed jika memengaruhi hasil.

## Screenshot

Aturan utama: **setiap screenshot harus terlihat jelas, dan tidak boleh ada yang tumpang tindih.**

### Sebelum mengambil

- Pakai Orange asli. Jangan membuat tiruan tampilan, dan jangan memakai gambar dari internet.
- Gunakan tema terang, bahasa Inggris, dan ukuran jendela yang konsisten.
- Tutup atau singkirkan jendela, dialog, notifikasi, dan tooltip yang tidak dibahas.
- Beri jarak antar-widget di kanvas agar ikon, label, dan garis koneksi tidak saling menutupi.
- Perbesar jendela widget sampai teks, tabel, legenda, dan label grafik tidak terpotong atau bertumpuk.
- Tunggu sampai proses selesai, kecuali proses itu yang sedang dijelaskan.

### Saat mengambil

- Satu screenshot menjelaskan satu hal. Ambil **satu jendela saja**, bukan seluruh layar.
- Jika kanvas dan jendela widget sama-sama perlu ditunjukkan, buat dua gambar terpisah. Jangan mengambil jendela yang menutupi jendela lain.
- Simpan sebagai PNG pada resolusi asli (Retina). Jangan memperbesar gambar kecil.
- Potong area kosong yang tidak perlu, tetapi sisakan konteks agar pembaca tahu letaknya.
- Jangan sampai ada data pribadi: nama pengguna, path folder pribadi, atau aplikasi lain.
- Jika perlu penanda (kotak, panah, nomor), letakkan tanpa menutupi teks atau kontrol yang dibahas.

### Setelah mengambil

Buka dan lihat **setiap** file gambar. Ambil ulang jika salah satu syarat ini gagal:

- [ ] Teks terbaca pada lebar kolom konten situs, bukan hanya saat diperbesar
- [ ] Tidak ada jendela, widget, label, atau penanda yang saling menutupi
- [ ] Tidak ada bagian penting yang terpotong
- [ ] Isinya cocok dengan langkah dan angka di teks
- [ ] Tidak ada data pribadi

### Menampilkan di halaman

Gambar diletakkan tepat setelah langkah yang dijelaskan, sebagai blok tersendiri, dengan teks alternatif dan keterangan:

```markdown
1. Klik dua kali widget **File**, lalu pilih `iris.tab`.

    <figure markdown="span">
      ![Jendela widget File dengan dataset iris terpilih](../assets/images/bab-03/02-widget-file.png)
      <figcaption>Gambar 3.2. Memilih dataset Iris di widget File</figcaption>
    </figure>
```

- Nomor gambar berurutan per bab: Gambar `<bab>.<urutan>`.
- Jangan menaruh gambar berdampingan, memakai `float`, atau memakai posisi absolut, supaya gambar tidak mengecil atau menimpa teks.
- Periksa halaman di browser pada lebar desktop dan ponsel sebelum selesai.

## Daftar bab

🧩 = membutuhkan add-on. Jangan memasang add-on tanpa persetujuan pengguna.

**Bagian 1: Pengenalan (Pemula)**
- 01 Pengenalan data mining: istilah dasar, jenis masalah, CRISP-DM
- 02 Instalasi dan antarmuka: kanvas, toolbox, menu, pengaturan
- 03 Workflow pertama: widget, koneksi, sinyal, simpan `.ows`, Iris
- 04 Mengelola workflow: anotasi, Report, contoh workflow, bantuan

**Bagian 2: Data (Pemula)**
- 05 Memuat data: File, CSV File Import, Datasets, SQL Table
- 06 Tipe dan peran variabel: numerik, kategorikal, teks, waktu; feature, target, meta
- 07 Memeriksa data: Data Table, Data Info, Column Statistics
- 08 Memilih data: Select Columns, Select Rows, Data Sampler, Unique
- 09 Menyimpan hasil: Save Data, format file

**Bagian 3: Visualisasi (Pemula-Menengah)**
- 10 Distribusi: Distributions, Box Plot, Violin Plot
- 11 Perbandingan dan tren: Bar Plot, Line Plot
- 12 Hubungan numerik: Scatter Plot, Correlations, Heat Map
- 13 Hubungan kategorikal: Mosaic Display, Sieve Diagram, Venn Diagram
- 14 Data multidimensi: Linear Projection, Radviz, FreeViz
- 15 Eksplorasi interaktif: seleksi antar-widget; latihan EDA Titanic

**Bagian 4: Persiapan Data (Menengah)**
- 16 Pembersihan: Impute, Outliers, Edit Domain, Purge Domain
- 17 Transformasi: Continuize, Discretize, normalisasi, Preprocess
- 18 Rekayasa fitur: Formula, Create Class, Aggregate Columns, Rank
- 19 Menggabungkan dan meringkas: Merge Data, Concatenate, Group by, Pivot Table, Melt, Transpose

**Bagian 5: Supervised Learning (Menengah)**
- 20 Konsep pemodelan: learner dan model, data latih dan uji, overfitting, kebocoran data
- 21 Klasifikasi dasar: Tree, Tree Viewer, kNN, Naive Bayes
- 22 Klasifikasi lanjutan: Logistic Regression, Nomogram, SVM, CN2 Rule Induction
- 23 Regresi: Linear Regression, regularisasi, Curve Fit, PLS, SGD
- 24 Evaluasi: Test and Score, cross-validation, Confusion Matrix, ROC Analysis, Performance Curve, metrik regresi
- 25 Prediksi data baru: Predictions, Save Model, Load Model, Apply Domain

**Bagian 6: Unsupervised Learning (Menengah)**
- 26 Jarak dan hierarchical clustering: Distances, Distance Map, dendrogram
- 27 k-Means dan evaluasi klaster: Silhouette Plot, interpretasi klaster
- 28 Clustering lain: DBSCAN, Louvain, Self-Organizing Map
- 29 Reduksi dimensi: PCA, MDS, t-SNE, Manifold Learning, Correspondence Analysis

**Bagian 7: Teknik Lanjutan (Mahir)**
- 30 Ensemble dan neural network: Random Forest, Gradient Boosting, AdaBoost, Stacking, Neural Network
- 31 Penyetelan dan kalibrasi: Parameter Fitter, Calibration Plot, Calibrated Learner, Permutation Plot, data tidak seimbang
- 32 Python Script: mengolah data dan memakai pustaka Orange lewat Python

**Bagian 8: Add-on (Mahir)**
- 33 🧩 Memasang add-on; Explain: interpretasi model dan SHAP
- 34 🧩 Text: praproses teks, word cloud, klasifikasi, topic modeling
- 35 🧩 Image Analytics: embedding, clustering, klasifikasi gambar
- 36 🧩 Time Series: tren, musiman, peramalan
- 37 🧩 Associate: frequent itemsets, aturan asosiasi
- 38 🧩 Geo dan Network: peta, analisis jaringan

**Bagian 9: Implementasi Proyek** (dari rumusan masalah sampai laporan)
- 39 Proyek 1: prediksi penumpang selamat (Titanic)
- 40 Proyek 2: prediksi harga rumah (Housing)
- 41 Proyek 3: deteksi penyakit jantung (Heart Disease)
- 42 Proyek 4: segmentasi pelanggan
- 43 Proyek 5: prediksi pelanggan berhenti (churn)
- 44 🧩 Proyek 6: analisis sentimen ulasan berbahasa Indonesia
- 45 🧩 Proyek 7: analisis keranjang belanja
- 46 🧩 Proyek 8: klasifikasi gambar
- 47 Proyek akhir mandiri: panduan, templat laporan, rubrik penilaian

**Lampiran:** A Referensi widget; B Memilih algoritma dan metrik; C Glosarium; D Masalah umum dan solusi; E Dataset, sumber, dan lisensi

## Dataset

- Utamakan dataset bawaan Orange: `iris`, `titanic`, `housing`, `heart_disease`, `zoo`, `brown-selected`.
- Dataset lain harus berlisensi yang mengizinkan distribusi ulang. Catat sumber dan lisensinya di Lampiran E.
- Dataset untuk Proyek 4-8 belum dipilih. Tanyakan kepada pengguna sebelum menetapkannya.

## Alur kerja

1. Kerjakan satu bab per permintaan, kecuali pengguna meminta lebih.
2. Buat dan jalankan workflow di Orange, lalu simpan `.ows`.
3. Ambil screenshot setiap langkah dan periksa satu per satu.
4. Tulis bab, daftarkan di `nav`, lalu jalankan `mkdocs build --strict`.
5. Periksa halaman di browser.
6. Laporkan hal yang belum selesai atau belum diverifikasi.

Commit, push, dan deploy hanya jika pengguna memintanya.
