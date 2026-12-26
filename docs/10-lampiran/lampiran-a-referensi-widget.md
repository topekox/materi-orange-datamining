# Lampiran A: Referensi Widget

Lampiran ini memuat 104 widget bawaan Orange 3.41.0 dan 74 widget dari add-on yang dipakai di materi ini. Kolom **Bab** menunjukkan bab yang membahasnya. Tanda "-" berarti widget itu belum dibahas.

Untuk mencari nama widget di halaman ini, tekan ++ctrl+f++ di Windows atau ++cmd+f++ di macOS. Cara mencari widget di Orange ada di [Bab 2](../01-pengenalan/bab-02-instalasi-dan-antarmuka.md).

## Mencari menurut tujuan

| Saya ingin ... | Widget | Baca |
|---|---|---|
| Memuat data dari Excel atau CSV | **File**, **CSV File Import** | [Bab 5](../02-data/bab-05-memuat-data.md) |
| Memeriksa isi data | **Data Table**, **Column Statistics** | [Bab 7](../02-data/bab-07-memeriksa-data.md) |
| Memilih baris atau kolom | **Select Rows**, **Select Columns** | [Bab 8](../02-data/bab-08-memilih-data.md) |
| Mengisi nilai kosong | **Impute** | [Bab 16](../04-persiapan-data/bab-16-pembersihan.md) |
| Membuat kolom baru | **Formula** | [Bab 18](../04-persiapan-data/bab-18-rekayasa-fitur.md) |
| Menggabungkan dua tabel | **Merge Data**, **Concatenate** | [Bab 19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md) |
| Meringkas per kelompok | **Group by**, **Pivot Table** | [Bab 19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md) |
| Melihat sebaran satu kolom | **Distributions**, **Box Plot** | [Bab 10](../03-visualisasi/bab-10-distribusi.md) |
| Melihat hubungan dua kolom angka | **Scatter Plot**, **Correlations** | [Bab 12](../03-visualisasi/bab-12-hubungan-numerik.md) |
| Melihat hubungan dua kategori | **Mosaic Display**, **Sieve Diagram** | [Bab 13](../03-visualisasi/bab-13-hubungan-kategorikal.md) |
| Menebak kategori | **Tree**, **Logistic Regression** | [Bab 21](../05-supervised-learning/bab-21-klasifikasi-dasar.md), [Bab 22](../05-supervised-learning/bab-22-klasifikasi-lanjutan.md) |
| Menebak angka | **Linear Regression**, **Random Forest** | [Bab 23](../05-supervised-learning/bab-23-regresi.md) |
| Membandingkan model | **Test and Score** | [Bab 24](../05-supervised-learning/bab-24-evaluasi-model.md) |
| Memakai model untuk data baru | **Predictions** | [Bab 25](../05-supervised-learning/bab-25-prediksi-data-baru.md) |
| Mengelompokkan data | **k-Means**, **Hierarchical Clustering** | [Bab 27](../06-unsupervised-learning/bab-27-k-means.md) |
| Meringkas banyak kolom | **PCA** | [Bab 29](../06-unsupervised-learning/bab-29-reduksi-dimensi.md) |
| Menjelaskan sebuah prediksi | **Explain Prediction** | [Bab 33](../08-add-on/bab-33-addon-dan-explain.md) |

## Widget bawaan

### Data

Memuat, memeriksa, dan menyimpan data.

| Widget | Kegunaan | Bab |
|---|---|---|
| **File** | Memuat data dari berkas atau alamat web | [5](../02-data/bab-05-memuat-data.md) |
| **CSV File Import** | Memuat CSV dengan pengaturan pemisah dan tipe kolom | [5](../02-data/bab-05-memuat-data.md) |
| **Datasets** | Mengunduh dataset contoh dari katalog Orange | [5](../02-data/bab-05-memuat-data.md) |
| **SQL Table** | Memuat data dari database | [5](../02-data/bab-05-memuat-data.md) |
| **Data Table** | Menampilkan isi data sebagai tabel | [7](../02-data/bab-07-memeriksa-data.md) |
| **Paint Data** | Membuat data dengan menggambar titik | - |
| **Data Info** | Menampilkan jumlah baris, kolom, dan tipe data | [7](../02-data/bab-07-memeriksa-data.md) |
| **Rank** | Mengurutkan kolom menurut hubungannya dengan target | [18](../04-persiapan-data/bab-18-rekayasa-fitur.md) |
| **Edit Domain** | Mengganti nama, tipe, dan kategori kolom | [16](../04-persiapan-data/bab-16-pembersihan.md) |
| **Color** | Mengatur warna kolom dan kategori | [12](../03-visualisasi/bab-12-hubungan-numerik.md) |
| **Column Statistics** | Meringkas setiap kolom: rata-rata, sebaran, nilai kosong | [7](../02-data/bab-07-memeriksa-data.md) |
| **Save Data** | Menyimpan data ke berkas | [9](../02-data/bab-09-menyimpan-hasil.md) |

### Transform

Memilih, membersihkan, dan mengubah bentuk data.

| Widget | Kegunaan | Bab |
|---|---|---|
| **Data Sampler** | Mengambil sebagian baris secara acak | [8](../02-data/bab-08-memilih-data.md) |
| **Select Columns** | Memilih kolom dan menentukan perannya | [8](../02-data/bab-08-memilih-data.md) |
| **Select Rows** | Menyaring baris dengan syarat | [8](../02-data/bab-08-memilih-data.md) |
| **Transpose** | Menukar baris dan kolom | [19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md) |
| **Split** | Memecah kolom berisi beberapa pilihan menjadi kolom 0/1 | - |
| **Merge Data** | Menggabungkan dua tabel lewat kolom kunci | [19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md) |
| **Concatenate** | Menumpuk beberapa tabel | [19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md) |
| **Select by Data Index** | Mencocokkan baris dengan subset dari data yang sama | - |
| **Unique** | Membuang baris kembar | [8](../02-data/bab-08-memilih-data.md) |
| **Aggregate Columns** | Menghitung jumlah, rata-rata, dan lainnya dari beberapa kolom | [18](../04-persiapan-data/bab-18-rekayasa-fitur.md) |
| **Group by** | Meringkas baris per kelompok | [19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md) |
| **Pivot Table** | Membuat tabel silang | [19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md) |
| **Apply Domain** | Menyamakan kolom data baru dengan data acuan | [25](../05-supervised-learning/bab-25-prediksi-data-baru.md) |
| **Preprocess** | Merangkai beberapa langkah persiapan data | [17](../04-persiapan-data/bab-17-transformasi.md) |
| **Impute** | Mengisi nilai kosong | [16](../04-persiapan-data/bab-16-pembersihan.md) |
| **Continuize** | Mengubah kategori menjadi angka dan menyamakan skala | [17](../04-persiapan-data/bab-17-transformasi.md) |
| **Discretize** | Mengubah angka menjadi rentang | [17](../04-persiapan-data/bab-17-transformasi.md) |
| **Randomize** | Mengacak isi kolom, misalnya untuk menguji model | - |
| **Purge Domain** | Membuang kategori dan kolom yang tidak terpakai | [16](../04-persiapan-data/bab-16-pembersihan.md) |
| **Melt** | Mengubah tabel lebar menjadi panjang | [19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md) |
| **Formula** | Membuat kolom baru dengan rumus | [18](../04-persiapan-data/bab-18-rekayasa-fitur.md) |
| **Create Class** | Membuat kategori dari isi teks | [18](../04-persiapan-data/bab-18-rekayasa-fitur.md) |
| **Create Instance** | Membuat satu baris data secara manual | [39](../09-proyek/bab-39-proyek-titanic.md) |
| **Python Script** | Menjalankan kode Python | [32](../07-teknik-lanjutan/bab-32-python-script.md) |

### Visualize

Membuat grafik dan melihat isi model.

| Widget | Kegunaan | Bab |
|---|---|---|
| **Tree Viewer** | Menampilkan pohon keputusan | [21](../05-supervised-learning/bab-21-klasifikasi-dasar.md) |
| **Box Plot** | Membandingkan sebaran angka antar-kelompok | [10](../03-visualisasi/bab-10-distribusi.md) |
| **Violin Plot** | Menampilkan bentuk sebaran tiap kelompok | [10](../03-visualisasi/bab-10-distribusi.md) |
| **Distributions** | Menampilkan sebaran satu kolom | [10](../03-visualisasi/bab-10-distribusi.md) |
| **Scatter Plot** | Menampilkan hubungan dua kolom angka | [12](../03-visualisasi/bab-12-hubungan-numerik.md) |
| **Line Plot** | Menampilkan profil baris di banyak kolom | [11](../03-visualisasi/bab-11-perbandingan-dan-tren.md) |
| **Bar Plot** | Membandingkan nilai dengan batang | [11](../03-visualisasi/bab-11-perbandingan-dan-tren.md) |
| **Sieve Diagram** | Membandingkan frekuensi nyata dan harapan dua kategori | [13](../03-visualisasi/bab-13-hubungan-kategorikal.md) |
| **Mosaic Display** | Menampilkan proporsi gabungan kategori | [13](../03-visualisasi/bab-13-hubungan-kategorikal.md) |
| **FreeViz** | Memproyeksikan banyak kolom dan menata sumbunya otomatis | [14](../03-visualisasi/bab-14-data-multidimensi.md) |
| **Linear Projection** | Memproyeksikan banyak kolom ke bidang datar | [14](../03-visualisasi/bab-14-data-multidimensi.md) |
| **Radviz** | Memproyeksikan kolom yang disusun melingkar | [14](../03-visualisasi/bab-14-data-multidimensi.md) |
| **Heat Map** | Menampilkan nilai sebagai warna | [12](../03-visualisasi/bab-12-hubungan-numerik.md) |
| **Venn Diagram** | Menampilkan irisan beberapa kumpulan data | [13](../03-visualisasi/bab-13-hubungan-kategorikal.md) |
| **Silhouette Plot** | Menilai seberapa cocok setiap titik dengan klasternya | [27](../06-unsupervised-learning/bab-27-k-means.md) |
| **Pythagorean Tree** | Menampilkan pohon keputusan sebagai susunan kotak | - |
| **Pythagorean Forest** | Menampilkan semua pohon dalam **Random Forest** | - |
| **CN2 Rule Viewer** | Menampilkan aturan dari **CN2 Rule Induction** | [22](../05-supervised-learning/bab-22-klasifikasi-lanjutan.md) |
| **Nomogram** | Menampilkan pengaruh setiap kolom pada prediksi | [22](../05-supervised-learning/bab-22-klasifikasi-lanjutan.md) |
| **Scoring Sheet Viewer** | Menampilkan lembar skor dari **Scoring Sheet** | - |

### Model

Melatih model untuk menebak kelas atau angka.

| Widget | Kegunaan | Bab |
|---|---|---|
| **Constant** | Tebakan dasar sebagai pembanding | [24](../05-supervised-learning/bab-24-evaluasi-model.md) |
| **CN2 Rule Induction** | Belajar aturan "jika ..., maka ..." | [22](../05-supervised-learning/bab-22-klasifikasi-lanjutan.md) |
| **Calibrated Learner** | Memperbaiki peluang dan ambang sebuah model | [31](../07-teknik-lanjutan/bab-31-penyetelan-dan-kalibrasi.md) |
| **kNN** | Menebak dari baris yang paling mirip | [21](../05-supervised-learning/bab-21-klasifikasi-dasar.md) |
| **Tree** | Pohon keputusan | [21](../05-supervised-learning/bab-21-klasifikasi-dasar.md) |
| **Random Forest** | Gabungan banyak pohon | [30](../07-teknik-lanjutan/bab-30-ensemble-neural-network.md) |
| **Gradient Boosting** | Pohon berurutan yang saling memperbaiki | [30](../07-teknik-lanjutan/bab-30-ensemble-neural-network.md) |
| **SVM** | Mencari batas terbaik antar-kelas | [22](../05-supervised-learning/bab-22-klasifikasi-lanjutan.md) |
| **Linear Regression** | Menebak angka dengan rumus garis lurus | [23](../05-supervised-learning/bab-23-regresi.md) |
| **Logistic Regression** | Menebak peluang kelas | [22](../05-supervised-learning/bab-22-klasifikasi-lanjutan.md) |
| **Naive Bayes** | Menebak kelas dari peluang tiap kolom | [21](../05-supervised-learning/bab-21-klasifikasi-dasar.md) |
| **Scoring Sheet** | Model berupa lembar skor yang mudah dihitung | - |
| **AdaBoost** | Gabungan model yang fokus pada baris sulit | [30](../07-teknik-lanjutan/bab-30-ensemble-neural-network.md) |
| **PLS** | Regresi untuk kolom yang saling berkaitan | [23](../05-supervised-learning/bab-23-regresi.md) |
| **Curve Fit** | Mencocokkan rumus buatan sendiri | [23](../05-supervised-learning/bab-23-regresi.md) |
| **Neural Network** | Jaringan saraf tiruan | [30](../07-teknik-lanjutan/bab-30-ensemble-neural-network.md) |
| **Stochastic Gradient Descent** | Model linear yang dilatih bertahap | [23](../05-supervised-learning/bab-23-regresi.md) |
| **Stacking** | Menggabungkan prediksi beberapa model | [30](../07-teknik-lanjutan/bab-30-ensemble-neural-network.md) |
| **Save Model** | Menyimpan model ke berkas | [25](../05-supervised-learning/bab-25-prediksi-data-baru.md) |
| **Load Model** | Memuat model dari berkas | [25](../05-supervised-learning/bab-25-prediksi-data-baru.md) |

### Evaluate

Menguji model dan memakainya untuk prediksi.

| Widget | Kegunaan | Bab |
|---|---|---|
| **Test and Score** | Menguji dan membandingkan model | [24](../05-supervised-learning/bab-24-evaluasi-model.md) |
| **Predictions** | Menampilkan prediksi untuk data baru | [25](../05-supervised-learning/bab-25-prediksi-data-baru.md) |
| **Feature as Predictor** | Memakai sebuah kolom sebagai prediksi, untuk dibandingkan dengan model | - |
| **Confusion Matrix** | Menghitung jenis tebakan benar dan salah | [24](../05-supervised-learning/bab-24-evaluasi-model.md) |
| **ROC Analysis** | Menampilkan kemampuan model di semua ambang | [24](../05-supervised-learning/bab-24-evaluasi-model.md) |
| **Performance Curve** | Menampilkan lift dan kurva kinerja lain | [24](../05-supervised-learning/bab-24-evaluasi-model.md) |
| **Calibration Plot** | Memeriksa apakah peluang model bisa dipercaya | [31](../07-teknik-lanjutan/bab-31-penyetelan-dan-kalibrasi.md) |
| **Permutation Plot** | Memeriksa overfitting dengan mengacak target | [31](../07-teknik-lanjutan/bab-31-penyetelan-dan-kalibrasi.md) |
| **Parameter Fitter** | Mencoba beberapa nilai pengaturan model | [31](../07-teknik-lanjutan/bab-31-penyetelan-dan-kalibrasi.md) |

### Unsupervised

Mencari pola tanpa target.

| Widget | Kegunaan | Bab |
|---|---|---|
| **Distance File** | Memuat jarak dari berkas | - |
| **Distance Matrix** | Menampilkan jarak antarbaris sebagai tabel | [26](../06-unsupervised-learning/bab-26-hierarchical-clustering.md) |
| **t-SNE** | Memetakan baris yang mirip agar berdekatan | [29](../06-unsupervised-learning/bab-29-reduksi-dimensi.md) |
| **Correlations** | Menghitung korelasi semua pasangan kolom | [12](../03-visualisasi/bab-12-hubungan-numerik.md) |
| **Distance Map** | Menampilkan jarak sebagai warna | [26](../06-unsupervised-learning/bab-26-hierarchical-clustering.md) |
| **Hierarchical Clustering** | Mengelompokkan bertingkat dengan dendrogram | [26](../06-unsupervised-learning/bab-26-hierarchical-clustering.md) |
| **k-Means** | Mengelompokkan ke sejumlah klaster | [27](../06-unsupervised-learning/bab-27-k-means.md) |
| **Louvain Clustering** | Mengelompokkan lewat jaringan tetangga | [28](../06-unsupervised-learning/bab-28-clustering-lain.md) |
| **DBSCAN** | Mengelompokkan menurut kepadatan dan menandai derau | [28](../06-unsupervised-learning/bab-28-clustering-lain.md) |
| **Manifold Learning** | Mereduksi dimensi untuk pola melengkung | [29](../06-unsupervised-learning/bab-29-reduksi-dimensi.md) |
| **Outliers** | Menandai baris yang tidak biasa | [16](../04-persiapan-data/bab-16-pembersihan.md) |
| **PCA** | Meringkas banyak kolom menjadi beberapa komponen | [29](../06-unsupervised-learning/bab-29-reduksi-dimensi.md) |
| **Neighbors** | Mencari baris yang paling mirip dengan baris acuan | - |
| **Correspondence Analysis** | Memetakan hubungan antar-kategori | [29](../06-unsupervised-learning/bab-29-reduksi-dimensi.md) |
| **Distances** | Menghitung jarak antarbaris atau antarkolom | [26](../06-unsupervised-learning/bab-26-hierarchical-clustering.md) |
| **Distance Transformation** | Mengubah skala atau membalik nilai jarak | - |
| **MDS** | Memetakan jarak ke bidang datar | [29](../06-unsupervised-learning/bab-29-reduksi-dimensi.md) |
| **Save Distance Matrix** | Menyimpan jarak ke berkas | - |
| **Self-Organizing Map** | Mengelompokkan baris di petak-petak peta | [28](../06-unsupervised-learning/bab-28-clustering-lain.md) |

## Widget dari add-on

Cara memasang add-on ada di [Bab 33](../08-add-on/bab-33-addon-dan-explain.md).

!!! warning "Data yang dikirim ke server"
    Widget bertanda "memakai server" mengirim teks atau gambar Anda ke luar komputer. Jangan pakai untuk data pribadi atau rahasia.

### Explain

| Widget | Kegunaan | Bab |
|---|---|---|
| **Feature Importance** | Mengukur turunnya skor jika sebuah kolom diacak | [33](../08-add-on/bab-33-addon-dan-explain.md) |
| **Explain Model** | Menampilkan pengaruh kolom pada seluruh prediksi | [33](../08-add-on/bab-33-addon-dan-explain.md) |
| **Explain Prediction** | Menjelaskan satu prediksi | [33](../08-add-on/bab-33-addon-dan-explain.md) |
| **Explain Predictions** | Menjelaskan banyak prediksi sekaligus | [33](../08-add-on/bab-33-addon-dan-explain.md) |
| **ICE** | Menampilkan perubahan prediksi saat satu kolom berubah | [33](../08-add-on/bab-33-addon-dan-explain.md) |

### Text Mining

| Widget | Kegunaan | Bab |
|---|---|---|
| **Corpus** | Memuat kumpulan dokumen | [34](../08-add-on/bab-34-text.md) |
| **Import Documents** | Memuat dokumen dari folder | - |
| **Create Corpus** | Mengetik atau menempel dokumen | - |
| **The Guardian** | Mengambil artikel The Guardian (perlu kunci API) | - |
| **NY Times** | Mengambil artikel New York Times (perlu kunci API) | - |
| **Pubmed** | Mengambil data artikel ilmiah dari PubMed | - |
| **Twitter** | Mengambil cuitan (perlu kunci API) | - |
| **Wikipedia** | Mengambil artikel Wikipedia | - |
| **Preprocess Text** | Membersihkan dan memecah teks menjadi kata | [34](../08-add-on/bab-34-text.md) |
| **Corpus to Network** | Membuat jaringan kata atau dokumen | - |
| **Bag of Words** | Menghitung kata di setiap dokumen | [34](../08-add-on/bab-34-text.md) |
| **Document Embedding** | Mengubah dokumen menjadi deretan angka | - |
| **Sentiment Analysis** | Menghitung sentimen dengan kamus kata | [44](../09-proyek/bab-44-proyek-analisis-sentimen.md) |
| **Tweet Profiler** | Menebak emosi dalam teks (memakai server) | - |
| **Topic Modelling** | Menemukan topik dalam dokumen | [34](../08-add-on/bab-34-text.md) |
| **LDAvis** | Menjelajahi topik dari **Topic Modelling** | - |
| **Corpus Viewer** | Membaca dan mencari isi dokumen | [34](../08-add-on/bab-34-text.md) |
| **Score Documents** | Memberi skor dokumen menurut daftar kata (sebagian cara memakai server) | - |
| **Word Cloud** | Menampilkan kata menurut frekuensinya | [34](../08-add-on/bab-34-text.md) |
| **Concordance** | Menampilkan kata bersama kalimat di sekitarnya | - |
| **Document Map** | Menampilkan jumlah dokumen per wilayah di peta | - |
| **Word Enrichment** | Mencari kata khas di dokumen terpilih | - |
| **Duplicate Detection** | Mencari dan membuang dokumen kembar | - |
| **Word List** | Membuat dan menyunting daftar kata | - |
| **Extract Keywords** | Mencari kata kunci (pilihan **mBERT** memakai server) | - |
| **Annotated Corpus Map** | Memberi kata kunci pada kelompok di peta dokumen | - |
| **Ontology** | Menyusun kata menjadi hierarki (memakai server) | - |
| **Semantic Viewer** | Mencari kalimat yang maknanya mirip (memakai server) | - |
| **Collocations** | Mencari pasangan kata yang sering bersama | - |
| **Statistics** | Menghitung statistik dokumen, misalnya jumlah kata | - |

### Image Analytics

| Widget | Kegunaan | Bab |
|---|---|---|
| **Import Images** | Memuat gambar dari folder | [35](../08-add-on/bab-35-image-analytics.md) |
| **Image Viewer** | Menampilkan gambar | [35](../08-add-on/bab-35-image-analytics.md) |
| **Image Embedding** | Mengubah gambar menjadi angka (pilihan **(Remote)** memakai server) | [35](../08-add-on/bab-35-image-analytics.md) |
| **Image Grid** | Menata gambar yang mirip agar berdekatan | [35](../08-add-on/bab-35-image-analytics.md) |
| **Save Images** | Menyimpan gambar ke folder | - |

### Time Series

| Widget | Kegunaan | Bab |
|---|---|---|
| **Yahoo Finance** | Mengambil harga saham | - |
| **Form Timeseries** | Menandai data sebagai deret waktu | [36](../08-add-on/bab-36-time-series.md) |
| **Interpolate** | Mengisi nilai kosong pada deret waktu | - |
| **Moving Transform** | Menghitung rata-rata bergerak dan ringkasan lain | [36](../08-add-on/bab-36-time-series.md) |
| **Line Chart** | Menampilkan nilai menurut waktu | [36](../08-add-on/bab-36-time-series.md) |
| **Periodogram** | Mencari panjang siklus | - |
| **Correlogram** | Mengukur kemiripan nilai dengan masa lalunya | [36](../08-add-on/bab-36-time-series.md) |
| **Spiralogram** | Menampilkan pola musiman sebagai spiral | [36](../08-add-on/bab-36-time-series.md) |
| **Granger Causality** | Menguji apakah satu deret membantu meramal deret lain | - |
| **ARIMA Model** | Meramal satu deret waktu | [36](../08-add-on/bab-36-time-series.md) |
| **VAR Model** | Meramal beberapa deret yang saling berkaitan | - |
| **Model Evaluation** | Membandingkan model peramalan | [36](../08-add-on/bab-36-time-series.md) |
| **Time Slice** | Memilih dan memutar potongan waktu | - |
| **Difference** | Menghitung perubahan antarwaktu | - |
| **Seasonal Adjustment** | Memisahkan pola musiman dari tren | [36](../08-add-on/bab-36-time-series.md) |

### Associate

| Widget | Kegunaan | Bab |
|---|---|---|
| **Frequent Itemsets** | Mencari barang yang sering muncul bersama | [37](../08-add-on/bab-37-associate.md) |
| **Association Rules** | Membuat aturan "jika ..., maka ..." | [37](../08-add-on/bab-37-associate.md) |

### Geo

| Widget | Kegunaan | Bab |
|---|---|---|
| **Geo Coordinates** | Menambah koordinat dari nama tempat | [38](../08-add-on/bab-38-geo-dan-network.md) |
| **Geo Labels** | Menambah nama tempat dari koordinat | - |
| **Geo Map** | Menampilkan titik di peta | [38](../08-add-on/bab-38-geo-dan-network.md) |
| **Choropleth Map** | Mewarnai wilayah menurut nilai | [38](../08-add-on/bab-38-geo-dan-network.md) |
| **Geo Transform** | Mengubah sistem koordinat | - |
| **Manage Geo Services** | Mengatur penyedia gambar peta | - |

### Network

| Widget | Kegunaan | Bab |
|---|---|---|
| **Network File** | Memuat berkas jaringan | [38](../08-add-on/bab-38-geo-dan-network.md) |
| **Network Explorer** | Menampilkan jaringan | [38](../08-add-on/bab-38-geo-dan-network.md) |
| **Network Generator** | Membuat jaringan contoh | - |
| **Network Analysis** | Menghitung ukuran jaringan dan simpul | [38](../08-add-on/bab-38-geo-dan-network.md) |
| **Network Clustering** | Mencari kelompok dalam jaringan | [38](../08-add-on/bab-38-geo-dan-network.md) |
| **Network Of Groups** | Menyatukan simpul menjadi jaringan antar-kelompok | - |
| **Network From Distances** | Membuat jaringan dari baris yang jaraknya dekat | - |
| **Network of Neighbors** | Menghubungkan setiap baris dengan tetangga terdekatnya | - |
| **Network Embeddings** | Mengubah simpul menjadi deretan angka | - |
| **Single Mode** | Mengubah jaringan dua jenis simpul menjadi satu jenis | [38](../08-add-on/bab-38-geo-dan-network.md) |
| **Save Network** | Menyimpan jaringan ke berkas | - |

**Berikutnya:** [Lampiran B: Memilih Algoritma dan Metrik](lampiran-b-memilih-algoritma-dan-metrik.md).
