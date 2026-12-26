# Lampiran D: Masalah Umum dan Solusi

Lampiran ini mengumpulkan masalah yang paling sering muncul, disusun menurut gejalanya. Kolom **Bab** menunjukkan bab yang membahasnya. Masalah yang khusus untuk satu bab ada di bagian "Kesalahan umum" di bab itu.

## Lima pemeriksaan pertama

Sebagian besar masalah selesai dengan lima pemeriksaan ini. Kerjakan berurutan dari widget paling kiri:

1. **Apakah datanya benar?** Hubungkan **Data Table** ke widget sebelum yang bermasalah, lalu lihat jumlah baris dan kolomnya ([Bab 7](../02-data/bab-07-memeriksa-data.md)).
2. **Apakah garisnya membawa isi yang benar?** Klik dua kali garisnya. Yang sering tertukar adalah **Data** dengan **Selected Data** ([Bab 3](../01-pengenalan/bab-03-workflow-pertama.md)), dan **Data Sample** dengan **Remaining Data** ([Bab 8](../02-data/bab-08-memilih-data.md)).
3. **Apakah perubahannya sudah dikirim?** Cari tombol **Apply** atau **Send** yang belum diklik, dan pastikan **Freeze** tidak aktif ([Bab 4](../01-pengenalan/bab-04-mengelola-workflow.md)).
4. **Apakah tipe dan perannya benar?** Periksa kolom target dan kolom angka di **File** ([Bab 6](../02-data/bab-06-tipe-dan-peran-variabel.md)).
5. **Apakah ada pesan di widgetnya?** Buka widgetnya, baca pesannya, lalu cari di [daftar pesan](#arti-pesan-yang-sering-muncul).

## Masalah menurut gejala

### Membuka Orange dan workflow

| Gejala | Penyebab | Solusi | Bab |
|---|---|---|---|
| Orange tidak terbuka di Mac | Salah memilih pemasang Apple silicon atau Intel | Periksa chip, lalu unduh yang sesuai | [2](../01-pengenalan/bab-02-instalasi-dan-antarmuka.md) |
| Toolbox hanya menampilkan sedikit widget | Kotak **Filter** masih berisi teks | Hapus teks pencarian | [2](../01-pengenalan/bab-02-instalasi-dan-antarmuka.md) |
| Toolbox mengecil menjadi deretan ikon | Panel sedang diciutkan | Pilih **View > Expand Tool Dock** | [2](../01-pengenalan/bab-02-instalasi-dan-antarmuka.md) |
| Kategori add-on tidak muncul | Add-on belum dipasang, atau Orange belum dibuka ulang | Pasang add-on, lalu tutup dan buka lagi Orange | [33](../08-add-on/bab-33-addon-dan-explain.md) |
| Daftar **Datasets** kosong | Tidak ada internet | Periksa koneksi, lalu buka ulang widgetnya | [5](../02-data/bab-05-memuat-data.md) |
| Data tidak termuat saat workflow dibuka | Berkas data dipindahkan atau tidak ikut disalin | Simpan data dan `.ows` di folder yang sama | [5](../02-data/bab-05-memuat-data.md) |
| Model lama gagal dimuat | Disimpan dengan versi Orange yang berbeda | Latih dan simpan ulang modelnya | [25](../05-supervised-learning/bab-25-prediksi-data-baru.md) |

### Data yang dimuat

| Gejala | Penyebab | Solusi | Bab |
|---|---|---|---|
| Beberapa kolom menyatu | Pemisah kolom salah | Ubah **Cell delimiter** di **CSV File Import** | [5](../02-data/bab-05-memuat-data.md) |
| Kolom angka terbaca sebagai teks | Tanda desimal tidak cocok | Ubah **Decimal** menjadi koma | [5](../02-data/bab-05-memuat-data.md) |
| Nol di depan kode hilang | Kode terbaca sebagai angka | Atur tipe **Text** di **CSV File Import** | [6](../02-data/bab-06-tipe-dan-peran-variabel.md) |
| Tanggal terbaca sebagai teks | Formatnya bukan tahun-bulan-hari | Ubah menjadi `2026-11-02` di aplikasi asalnya | [6](../02-data/bab-06-tipe-dan-peran-variabel.md) |
| Perubahan peran atau tipe tidak berpengaruh | **Apply** belum diklik | Klik **Apply** | [6](../02-data/bab-06-tipe-dan-peran-variabel.md) |
| Berkas sudah diubah, tetapi datanya masih lama | Orange belum membaca ulang | Klik **Reload** | [5](../02-data/bab-05-memuat-data.md) |
| **Missing** menulis 0, padahal ada yang tidak diisi | Nilai kosong ditulis sebagai angka, misalnya 0 atau 999 | Periksa **Min.** dan **Max.** | [7](../02-data/bab-07-memeriksa-data.md) |
| Kolom kosong setelah **Merge Data** | Penulisan kunci berbeda, misalnya `Es teh` dan `Es Teh` | Samakan penulisannya | [19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md) |
| Semua isi CSV masuk ke satu kolom di Excel | Excel memakai titik koma sebagai pemisah | Simpan sebagai `.xlsx` | [9](../02-data/bab-09-menyimpan-hasil.md) |

### Widget kosong atau tidak berubah

| Gejala | Penyebab | Solusi | Bab |
|---|---|---|---|
| Tabel atau grafik kedua kosong | Belum ada yang dipilih di widget pertama | Pilih titik, batang, atau baris dulu | [15](../03-visualisasi/bab-15-eksplorasi-interaktif.md) |
| Tabel kedua berisi semua data | Garisnya memakai **Data** | Ganti ke **Selected Data** | [3](../01-pengenalan/bab-03-workflow-pertama.md) |
| Dua widget tidak bisa dihubungkan | Ditarik dari sisi yang salah, atau sinyalnya tidak cocok | Tarik dari sisi kanan pengirim ke sisi kiri penerima | [3](../01-pengenalan/bab-03-workflow-pertama.md) |
| Semua widget berhenti berubah | **Freeze** aktif | Klik **Freeze** sekali lagi | [4](../01-pengenalan/bab-04-mengelola-workflow.md) |
| Satu widget tidak berubah | **Send Automatically** tidak dicentang | Centang, atau klik tombol kirimnya | [3](../01-pengenalan/bab-03-workflow-pertama.md) |
| Sampel tidak berubah | Sampel belum diambil ulang | Klik **Sample Data** | [8](../02-data/bab-08-memilih-data.md) |
| Kolom tidak ada di pilihan | Kolomnya ada di **Ignored** | Kembalikan ke **Features** | [8](../02-data/bab-08-memilih-data.md) |
| **Association Rules** kosong setelah berkas dibuka | Aturan tidak dicari otomatis | Klik **Find Rules** | [37](../08-add-on/bab-37-associate.md) |
| **Nomogram** atau **CN2 Rule Viewer** kosong | Widget model belum menerima data | Hubungkan **File** ke widget modelnya | [22](../05-supervised-learning/bab-22-klasifikasi-lanjutan.md) |

### Grafik

| Gejala | Penyebab | Solusi | Bab |
|---|---|---|---|
| Tidak bisa memilih titik dengan menyeret | Alat geser atau zoom sedang aktif | Klik ikon panah di **Zoom/Select** | [3](../01-pengenalan/bab-03-workflow-pertama.md) |
| Batang tanpa nama | **Annotations** belum dipilih | Pilih kolom nama | [11](../03-visualisasi/bab-11-perbandingan-dan-tren.md) |
| Histogram hanya berisi dua atau tiga batang | **Bin width** terlalu besar | Geser ke nilai yang lebih kecil | [10](../03-visualisasi/bab-10-distribusi.md) |
| Kolom tidak muncul di **Violin Plot** | Hanya kolom numerik yang ditampilkan | Pakai **Distributions** atau **Box Plot** | [10](../03-visualisasi/bab-10-distribusi.md) |
| **Heat Map** hampir satu warna | Satuan kolomnya sangat berbeda | Samakan skalanya | [12](../03-visualisasi/bab-12-hubungan-numerik.md) |
| Muncul beberapa garis regresi | **Color** berisi kolom kategorikal | Pilih **(Same color)** | [12](../03-visualisasi/bab-12-hubungan-numerik.md) |
| Label terpotong di **Mosaic Display** | Kotaknya terlalu sempit | Pindahkan kolom itu ke daftar kedua | [13](../03-visualisasi/bab-13-hubungan-kategorikal.md) |
| Peta kosong atau abu-abu | Tidak ada koneksi internet | Periksa koneksi, atau pilih peta lain di **Map** | [38](../08-add-on/bab-38-geo-dan-network.md) |

### Model dan skor

| Gejala | Penyebab | Solusi | Bab |
|---|---|---|---|
| Skor hampir sempurna | Ada kolom yang membocorkan jawaban | Periksa asal setiap kolom, lalu buang yang bocor | [20](../05-supervised-learning/bab-20-konsep-pemodelan.md) |
| Skor di data latih jauh lebih tinggi daripada data uji | Model menghafal data latih | Nilai dengan **Cross validation**, sederhanakan modelnya | [30](../07-teknik-lanjutan/bab-30-ensemble-neural-network.md) |
| Data uji sama besar dengan data latih | Garisnya masih **Data Sample** | Ganti ke **Remaining Data** | [39](../09-proyek/bab-39-proyek-titanic.md) |
| Skor berubah setiap kali dijalankan | Pengacakan tidak dikunci | Centang **Replicable training** di modelnya, atau **Replicable (deterministic) sampling** di **Data Sampler** | [39](../09-proyek/bab-39-proyek-titanic.md) |
| **kNN** jauh lebih buruk daripada model lain | Skala kolom sangat berbeda | Normalisasi lewat **Preprocess** | [21](../05-supervised-learning/bab-21-klasifikasi-dasar.md) |
| **CA** tinggi, tetapi kasus penting tidak ditemukan | Satu kelas jauh lebih banyak | Lihat **Recall** dan **MCC**, bandingkan dengan **Constant** | [24](../05-supervised-learning/bab-24-evaluasi-model.md) |
| **Recall** selalu sama dengan **CA** | Yang tampil rata-rata semua kelas | Pilih kelasnya di **Evaluation results for target** | [24](../05-supervised-learning/bab-24-evaluasi-model.md) |
| Kolom **LogLoss** tidak terlihat | Tersembunyi sejak awal | Klik panah di kanan judul tabel | [31](../07-teknik-lanjutan/bab-31-penyetelan-dan-kalibrasi.md) |
| Arah pengaruh atau peluang terbalik | **Target class** bukan kelas yang dimaksud | Pilih kelas yang ingin ditebak | [22](../05-supervised-learning/bab-22-klasifikasi-lanjutan.md) |
| Yang tampil **AUC** dan **CA**, bukan **RMSE** | Targetnya kategori | Pakai target angka | [23](../05-supervised-learning/bab-23-regresi.md) |
| Tebakan data baru kacau tanpa pesan | Nama kolom data baru berbeda | Samakan nama kolom dengan data latih | [25](../05-supervised-learning/bab-25-prediksi-data-baru.md) |
| **Test and Score** lama selesai | **Stacking** melatih setiap model berkali-kali | Tunggu, atau kurangi jumlah modelnya | [30](../07-teknik-lanjutan/bab-30-ensemble-neural-network.md) |

### Klaster dan reduksi dimensi

| Gejala | Penyebab | Solusi | Bab |
|---|---|---|---|
| Klaster hanya mengikuti satu kolom | Satuan kolom berbeda-beda | Centang **Normalize columns** | [27](../06-unsupervised-learning/bab-27-k-means.md) |
| Satu klaster raksasa dan banyak klaster kecil | Memakai **Single** | Coba **Ward** atau **Average** | [26](../06-unsupervised-learning/bab-26-hierarchical-clustering.md) |
| **DBSCAN** memberi terlalu banyak klaster atau pencilan | **Neighborhood distance** terlalu kecil | Perbesar nilainya | [28](../06-unsupervised-learning/bab-28-clustering-lain.md) |
| **Hierarchical Clustering** lambat | Jarak dihitung untuk setiap pasangan baris | Ambil sampel, atau pakai **k-Means** | [26](../06-unsupervised-learning/bab-26-hierarchical-clustering.md) |
| Komponen pertama hanya mengikuti satu kolom | Satuan kolom berbeda-beda | Centang **Normalize variables** | [29](../06-unsupervised-learning/bab-29-reduksi-dimensi.md) |
| **t-SNE** tidak berubah | Belum dijalankan ulang | Klik **Start** | [29](../06-unsupervised-learning/bab-29-reduksi-dimensi.md) |

### Teks, gambar, deret waktu, dan aturan

| Gejala | Penyebab | Solusi | Bab |
|---|---|---|---|
| **Word Cloud** penuh kata umum | Teks belum dibersihkan, atau bahasanya salah | Pakai **Preprocess Text** dan periksa bahasanya | [34](../08-add-on/bab-34-text.md) |
| Yang dianalisis judulnya, bukan isinya | Kolom yang salah di **Used text features** | Seret kolom yang benar ke kotak itu | [34](../08-add-on/bab-34-text.md) |
| **Image Embedding** lama di 0% | Modelnya masih diunduh | Tunggu dan periksa koneksi internet | [35](../08-add-on/bab-35-image-analytics.md) |
| Jumlah kategori foto tidak sesuai | Folder yang dipilih bukan folder yang langsung berisi kategori | Pilih folder satu tingkat di bawahnya | [46](../09-proyek/bab-46-proyek-klasifikasi-gambar.md) |
| Tren masih bergelombang | **Window width** tidak sama dengan panjang musim | Data bulanan: `12` | [36](../08-add-on/bab-36-time-series.md) |
| Ramalan mendatar | **p** terlalu kecil | Naikkan sampai sepanjang satu musim | [36](../08-add-on/bab-36-time-series.md) |
| Tidak ada aturan yang muncul | **Min. supp.** atau **Min. conf.** terlalu tinggi | Turunkan perlahan | [37](../08-add-on/bab-37-associate.md) |
| Aturannya ribuan | **Min. supp.** terlalu rendah | Naikkan, lalu urutkan menurut **Lift** | [37](../08-add-on/bab-37-associate.md) |

## Arti pesan yang sering muncul

Pesan ini ditulis seperti yang tampil di Orange, sebagian dipotong supaya mudah dicari.

| Pesan | Penyebab | Yang dilakukan | Bab |
|---|---|---|---|
| "At least two numeric features are needed." | Kolom numeriknya kurang dari dua | Pakai data dengan minimal dua kolom numerik | [12](../03-visualisasi/bab-12-hubungan-numerik.md) |
| "Can't output a model" | Modelnya diuji dengan **Cross validation** | Abaikan jika hanya melihat grafik; jika perlu modelnya, pilih **Test on train data** | [41](../09-proyek/bab-41-proyek-penyakit-jantung.md) |
| "Can't run stratified 5-fold cross validation" | Ada kelas dengan kurang dari 5 baris | Gabungkan kelas yang sangat kecil, atau tambah datanya | [47](../09-proyek/bab-47-proyek-akhir-mandiri.md) |
| "Categorical class variable expected." | Targetnya angka, tetapi modelnya untuk kategori | Pakai **Linear Regression** atau model lain untuk angka | [47](../09-proyek/bab-47-proyek-akhir-mandiri.md) |
| "Data has no latitude and longitude variables" | Data tidak punya koordinat | Tambahkan **Geo Coordinates** | [38](../08-add-on/bab-38-geo-dan-network.md) |
| "Data has no target variable" | Belum ada kolom target | Ubah perannya menjadi **target**, lalu klik **Apply** | [6](../02-data/bab-06-tipe-dan-peran-variabel.md) |
| "Data has too many instances. Only first 200 are shown." | **Bar Plot** hanya menggambar 200 baris pertama | Saring atau ringkas data lebih dulu | [11](../03-visualisasi/bab-11-perbandingan-dan-tren.md) |
| "Discrete features required but data has none" | Semua kolomnya numerik | Ubah dulu dengan **Discretize** | [37](../08-add-on/bab-37-associate.md) |
| "File name is not set" | Penyimpanan otomatis aktif sebelum berkas diberi nama | Klik **Save as ...** | [9](../02-data/bab-09-menyimpan-hasil.md) |
| "has no parameters to fit" | Modelnya tidak didukung **Parameter Fitter** | Bandingkan sendiri di **Test and Score** | [31](../07-teknik-lanjutan/bab-31-penyetelan-dan-kalibrasi.md) |
| "Insufficient permissions" | Orange dipasang di folder yang tidak bisa Anda ubah | Pasang Orange di folder pengguna | [33](../08-add-on/bab-33-addon-dan-explain.md) |
| "is not in domain" | Nama kolom di kode tidak ada | Pakai nama persis seperti di data | [32](../07-teknik-lanjutan/bab-32-python-script.md) |
| "No help found" | Dokumentasi belum selesai diunduh, atau tidak ada internet | Tunggu sebentar, lalu coba lagi | [4](../01-pengenalan/bab-04-mengelola-workflow.md) |
| "No tokens on the output" | Penyaringan teks terlalu ketat | Longgarkan **Document frequency** | [34](../08-add-on/bab-34-text.md) |
| "Please provide data with an image attribute" | Data tidak punya kolom gambar | Pakai **Import Images** | [35](../08-add-on/bab-35-image-analytics.md) |
| "Plotting requires numeric features" | Tidak ada kolom numerik | Pakai grafik untuk kategori | [14](../03-visualisasi/bab-14-data-multidimensi.md) |
| "Selected variable has too many values" | Kategorinya terlalu banyak untuk **Pivot Table** | Kurangi kategorinya lebih dulu | [45](../09-proyek/bab-45-proyek-keranjang-belanja.md) |
| "Stratification is ignored for regression" | Targetnya angka | Abaikan, atau hapus centang **Stratified** | [40](../09-proyek/bab-40-proyek-harga-rumah.md) |
| "Test data is present but unused" | Pilihan penguji bukan **Test on test data** | Pilih **Test on test data** | [20](../05-supervised-learning/bab-20-konsep-pemodelan.md) |
| "Venn diagram accepts at most five datasets." | Lebih dari lima data terhubung | Sisakan paling banyak lima | [13](../03-visualisasi/bab-13-hubungan-kategorikal.md) |

## Jika masalahnya belum selesai

1. **Buat contoh kecil.** Ulangi masalahnya di workflow baru dengan data bawaan seperti `iris`. Jika masalahnya hilang, penyebabnya ada di data atau pengaturan Anda.
2. **Baca dokumentasi widgetnya.** Pilih widgetnya, lalu buka bantuannya ([Bab 4](../01-pengenalan/bab-04-mengelola-workflow.md)).
3. **Tanyakan ke orang lain.** Sertakan versi Orange, sistem operasi, isi pesan yang persis, dan langkah untuk mengulanginya. Masalah yang diduga berasal dari Orange bisa dilaporkan di [halaman GitHub Orange](https://github.com/biolab/orange3/issues), dalam bahasa Inggris.

!!! warning "Sebelum membagikan workflow"
    Berkas `.ows` bisa memuat nama folder di komputer Anda, dan datanya mungkin berisi informasi pribadi. Bagikan contoh kecil dengan data bawaan, bukan data asli.

**Berikutnya:** [Lampiran E: Dataset, Sumber, dan Lisensi](lampiran-e-dataset-sumber-dan-lisensi.md).
