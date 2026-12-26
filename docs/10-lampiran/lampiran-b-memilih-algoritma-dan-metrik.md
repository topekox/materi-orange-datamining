# Lampiran B: Memilih Algoritma dan Metrik

Lampiran ini membantu Anda menjawab dua pertanyaan: **algoritma mana yang dicoba dulu**, dan **angka mana yang dilihat**. Tidak ada algoritma yang selalu terbaik, jadi pakai tabel di sini sebagai titik awal, lalu bandingkan sendiri di **Test and Score**.

## Mulai dari pertanyaan

```mermaid
flowchart TD
    A{Ada target?} -->|Ya| B{Tipe target?}
    A -->|Tidak| C{Apa yang dicari?}
    B -->|Kategori| D[Klasifikasi]
    B -->|Angka| E[Regresi]
    C -->|Kelompok| F[Clustering]
    C -->|Barang yang muncul bersama| G[Asosiasi]
    C -->|Gambaran banyak kolom| H[Reduksi dimensi]
```

## Memilih model

Cara yang aman untuk hampir semua proyek:

1. Pasang **Constant** sebagai pembanding.
2. Coba model sederhana: **Logistic Regression** untuk kategori, **Linear Regression** untuk angka.
3. Coba satu model gabungan: **Random Forest** atau **Gradient Boosting**.
4. Jika selisih skornya kecil, pilih yang lebih mudah dijelaskan.

### Menurut kebutuhan

| Kebutuhan | Coba dulu | Baca |
|---|---|---|
| Alasan tebakannya harus bisa dijelaskan | **Tree**, **Logistic Regression** dengan **Nomogram** | [Bab 21](../05-supervised-learning/bab-21-klasifikasi-dasar.md), [Bab 22](../05-supervised-learning/bab-22-klasifikasi-lanjutan.md) |
| Aturan yang bisa dibaca orang | **CN2 Rule Induction**, **Tree** | [Bab 22](../05-supervised-learning/bab-22-klasifikasi-lanjutan.md), [Bab 21](../05-supervised-learning/bab-21-klasifikasi-dasar.md) |
| Skor setinggi mungkin | **Gradient Boosting**, **Random Forest**, **Stacking** | [Bab 30](../07-teknik-lanjutan/bab-30-ensemble-neural-network.md) |
| Data sedikit | **Logistic Regression**, **Naive Bayes** | [Bab 22](../05-supervised-learning/bab-22-klasifikasi-lanjutan.md), [Bab 21](../05-supervised-learning/bab-21-klasifikasi-dasar.md) |
| Teks atau gambar yang sudah diubah menjadi angka | **Logistic Regression** | [Bab 34](../08-add-on/bab-34-text.md), [Bab 35](../08-add-on/bab-35-image-analytics.md) |
| Banyak kolom yang saling berkaitan | **PLS**, **Linear Regression** dengan **Ridge regression (L2)** | [Bab 23](../05-supervised-learning/bab-23-regresi.md) |
| Bentuk rumusnya sudah diketahui | **Curve Fit** | [Bab 23](../05-supervised-learning/bab-23-regresi.md) |

### Kemampuan setiap model

| Model | Target kategori | Target angka | Samakan skala dulu? | Mudah dijelaskan? |
|---|---|---|---|---|
| **Constant** | Ya | Ya | Tidak | Ya |
| **Logistic Regression** | Ya | Tidak | **Ya** | Ya |
| **Linear Regression** | Tidak | Ya | Tidak* | Ya |
| **Naive Bayes** | Ya | Tidak | Tidak | Ya |
| **Tree** | Ya | Ya | Tidak | Ya |
| **CN2 Rule Induction** | Ya | Tidak | Tidak | Ya |
| **kNN** | Ya | Ya | **Ya** | Sebagian |
| **SVM** | Ya | Ya | Tidak | Sulit |
| **Random Forest** | Ya | Ya | Tidak | Sulit |
| **Gradient Boosting** | Ya | Ya | Tidak | Sulit |
| **AdaBoost** | Ya | Ya | Tidak | Sulit |
| **Neural Network** | Ya | Ya | Tidak | Sulit |
| **PLS** | Tidak | Ya | Tidak | Sebagian |
| **Stochastic Gradient Descent** | Ya | Ya | Tidak | Sebagian |

\* Kecuali jika memakai **Ridge regression (L2)**, **Lasso regression (L1)**, atau **Elastic net regression**, karena hukumannya bergantung pada besar koefisien.

- **Kolom skala** berasal dari percobaan di Orange 3.41.0. Satu kolom di `heart_disease` dan satu kolom di `housing` dikalikan 1000. Skor **Logistic Regression** turun dari 0,858 menjadi 0,733, dan **kNN** dari 0,624 menjadi 0,584. Skor **SVM**, **Neural Network**, dan **Stochastic Gradient Descent** tetap, karena Orange sudah menyamakan skalanya sendiri.
- **Nilai kosong:** semua model di tabel ini tetap berjalan pada data yang sebagian nilainya kosong. Meski begitu, sebaiknya Anda memutuskan sendiri cara mengisinya ([Bab 16](../04-persiapan-data/bab-16-pembersihan.md)).
- Model yang sulit dijelaskan bisa dibantu dengan widget di [Bab 33](../08-add-on/bab-33-addon-dan-explain.md).

## Memilih metode tanpa target

| Yang Anda cari | Coba dulu | Baca |
|---|---|---|
| Kelompok, jumlahnya kira-kira sudah diketahui | **k-Means** | [Bab 27](../06-unsupervised-learning/bab-27-k-means.md) |
| Kelompok bertingkat, datanya tidak besar | **Hierarchical Clustering** | [Bab 26](../06-unsupervised-learning/bab-26-hierarchical-clustering.md) |
| Kelompok berbentuk tidak beraturan, atau banyak pencilan | **DBSCAN** | [Bab 28](../06-unsupervised-learning/bab-28-clustering-lain.md) |
| Kelompok di data berkolom banyak | **Louvain Clustering** | [Bab 28](../06-unsupervised-learning/bab-28-clustering-lain.md) |
| Meringkas kolom sebelum membuat model | **PCA** | [Bab 29](../06-unsupervised-learning/bab-29-reduksi-dimensi.md) |
| Peta untuk melihat baris yang mirip | **t-SNE**, **MDS** | [Bab 29](../06-unsupervised-learning/bab-29-reduksi-dimensi.md) |
| Baris yang tidak biasa | **Outliers** | [Bab 16](../04-persiapan-data/bab-16-pembersihan.md) |
| Barang yang sering muncul bersama | **Association Rules** | [Bab 37](../08-add-on/bab-37-associate.md) |

## Metrik klasifikasi

Contoh angkanya memakai hasil **Logistic Regression** di [Bab 24](../05-supervised-learning/bab-24-evaluasi-model.md#b-confusion-matrix). Dari 303 pasien:

| | Ditebak sakit | Ditebak sehat |
|---|---|---|
| **Memang sakit** | 111 benar | 28 terlewat |
| **Memang sehat** | 18 alarm palsu | 146 benar |

| Metrik | Menjawab | Contoh |
|---|---|---|
| **CA** | Berapa bagian tebakan yang benar? | (111 + 146) / 303 = 0,848 |
| **Prec** | Dari yang ditebak sakit, berapa yang memang sakit? | 111 / (111 + 18) = 0,860 |
| **Recall** | Dari yang sakit, berapa yang ditemukan? | 111 / (111 + 28) = 0,799 |
| **Spec** | Dari yang sehat, berapa yang ditebak sehat? | 146 / (146 + 18) = 0,890 |
| **F1** | Seberapa baik gabungan **Prec** dan **Recall**? | 0,828 |
| **MCC** | Seberapa sesuai tebakan dan kenyataan? 0 = seperti menebak acak | 0,694 |
| **AUC** | Seberapa baik model mengurutkan yang sakit di atas yang sehat? | Dihitung dari peluang, bukan dari tabel |
| **LogLoss** | Seberapa bisa dipercaya peluangnya? Makin kecil makin baik | Dihitung dari peluang, bukan dari tabel |

**Spec** dan **LogLoss** awalnya tersembunyi di **Test and Score**. Klik panah di kanan judul tabel untuk menampilkannya. Untuk melihat **Prec** dan **Recall** satu kelas, pilih kelasnya di **Evaluation results for target**.

### Metrik mana yang dilihat?

| Keadaan | Lihat | Alasan |
|---|---|---|
| Jumlah tiap kelas seimbang, semua kesalahan sama ruginya | **CA** | Paling mudah dijelaskan |
| Satu kelas jauh lebih banyak | **MCC**, dan **Recall** kelas kecil | **CA** bisa tinggi walaupun kelas kecil tidak pernah ditemukan |
| Kasus yang terlewat berbahaya, misalnya penyakit | **Recall** | Mengukur bagian yang ditemukan |
| Alarm palsu mahal, misalnya memblokir pelanggan | **Prec** | Mengukur seberapa bisa dipercaya sebuah alarm |
| Hanya sebagian yang bisa ditindaklanjuti | **AUC** dan **Performance Curve** | Yang penting urutannya |
| Peluangnya dipakai langsung | **LogLoss** dan **Calibration Plot** | Peluang 0,8 harus benar-benar berarti sekitar 80% |

## Metrik regresi

| Metrik | Menjawab | Catatan |
|---|---|---|
| **MAE** | Rata-rata melesetnya berapa? | Satuannya sama dengan target, paling mudah dijelaskan |
| **RMSE** | Sama, tetapi kesalahan besar dihukum lebih berat | Pakai jika meleset jauh sangat merugikan |
| **MSE** | Kuadrat dari **RMSE** | Satuannya kuadrat, jarang dipakai di laporan |
| **MAPE** | Rata-rata melesetnya berapa bagian dari nilai sebenarnya? | Jangan dipakai jika target bisa nol atau mendekati nol |
| **R2** | Berapa bagian variasi target yang dijelaskan model? | 1 = sempurna, 0 = seperti menebak rata-rata, bisa negatif |

Contoh di [Bab 23](../05-supervised-learning/bab-23-regresi.md): **MAE** 3,388 pada harga dalam ribuan dolar berarti tebakan rata-rata meleset sekitar 3.388 dolar.

## Ukuran untuk hasil tanpa target

| Metode | Ukuran | Cara membaca |
|---|---|---|
| Clustering | *Silhouette* | Makin dekat ke 1, makin jelas kelompoknya ([Bab 27](../06-unsupervised-learning/bab-27-k-means.md)) |
| **PCA** | *Explained variance* | Bagian keragaman yang masih tersimpan ([Bab 29](../06-unsupervised-learning/bab-29-reduksi-dimensi.md)) |
| Asosiasi | *Lift* | Di atas 1 berarti lebih sering bersama daripada kebetulan ([Bab 37](../08-add-on/bab-37-associate.md)) |

Ukuran ini hanya petunjuk. Kelompok dengan *silhouette* tinggi tetap tidak berguna jika tidak bisa diberi arti.

## Contoh dari proyek

| Proyek | Ukuran utama | Alasan |
|---|---|---|
| [Bab 40](../09-proyek/bab-40-proyek-harga-rumah.md), harga rumah | **RMSE** untuk memilih, **MAE** untuk laporan | **MAE** mudah dijelaskan |
| [Bab 41](../09-proyek/bab-41-proyek-penyakit-jantung.md), penyakit jantung | **Recall** minimal 90% | Orang sakit tidak boleh terlewat |
| [Bab 43](../09-proyek/bab-43-proyek-pelanggan-berhenti.md), pelanggan berhenti | Jumlah yang tepat di 100 teratas | Hanya 100 orang yang bisa dihubungi |
| [Bab 46](../09-proyek/bab-46-proyek-klasifikasi-gambar.md), foto sampah | Kesalahan pada foto yang dipilah otomatis | Foto yang meragukan diperiksa petugas |

## Yang sering keliru

- **Membandingkan skor dari data yang berbeda.** Skor hanya bisa dibandingkan jika data dan cara mengujinya sama.
- **Memilih dari selisih kecil.** Selisih 0,01 bisa muncul hanya karena pembagian data yang berbeda.
- **Mengganti metrik setelah melihat hasil.** Tentukan metriknya sebelum model dijalankan.
- **Melihat skor data latih.** Pakai **Cross validation** atau data uji terpisah.

**Berikutnya:** [Lampiran C: Glosarium](lampiran-c-glosarium.md).
