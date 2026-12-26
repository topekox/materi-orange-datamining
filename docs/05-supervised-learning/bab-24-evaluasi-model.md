# Bab 24: Evaluasi Model

**Tingkat:** Menengah · **Prasyarat:** [Bab 23](bab-23-regresi.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Satu angka akurasi jarang cukup untuk memutuskan apakah sebuah model layak dipakai. Bab ini membahas cara melihat **di mana** model salah dan **seberapa merugikan** kesalahan itu.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- memilih cara pengujian di **Test and Score**
- memakai **Constant** sebagai pembanding
- membaca precision, recall, dan **Confusion Matrix**
- membaca **ROC Analysis** dan **Performance Curve**

## Konsep singkat

**Cara menguji**

| Pilihan di Test and Score | Cara kerja | Kapan dipakai |
|---|---|---|
| **Cross validation** | Data dibagi beberapa bagian (*fold*); setiap bagian bergantian menjadi data uji | Pilihan umum |
| **Random sampling** | Pembagian acak diulang beberapa kali | Data besar |
| **Leave one out** | Setiap baris bergantian menjadi data uji | Data sangat kecil |
| **Test on train data** | Menguji pada data latih | Hanya untuk melihat overfitting |
| **Test on test data** | Menguji pada data uji terpisah | Penilaian akhir |

**Stratified** menjaga perbandingan kelas tetap sama di setiap bagian.

**Metrik klasifikasi**, dengan kelas sakit sebagai contoh:

| Metrik | Pertanyaan yang dijawab |
|---|---|
| **CA** | Berapa bagian tebakan yang benar? |
| **Prec** (*precision*) | Dari yang ditebak sakit, berapa yang memang sakit? |
| **Recall** | Dari yang memang sakit, berapa yang tertangkap? |
| **F1** | Gabungan precision dan recall |
| **AUC** | Seberapa baik model mengurutkan orang sakit di atas orang sehat? (0,5 = acak, 1 = sempurna) |
| **MCC** | Kesesuaian keseluruhan (0 = tidak lebih baik dari menebak, 1 = sempurna) |

Metrik regresi (**MAE**, **RMSE**, **R2**) sudah dijelaskan di [Bab 23](bab-23-regresi.md).

## Dataset

Keduanya bawaan Orange:

| Dataset | Isi | Target |
|---|---|---|
| `heart_disease` | 303 pasien: 164 sehat, 139 sakit | `diameter narrowing` (`1` = sakit) |
| `housing` | 506 wilayah | `MEDV`, harga rumah dalam ribuan dolar |

## Langkah praktik

### A. Test and Score dengan pembanding

1. Tambahkan **File** bernama `Jantung` dan pilih `heart_disease`. Hubungkan ke **Test and Score**. Tambahkan **Logistic Regression**, **Naive Bayes**, dan **Constant**, lalu hubungkan ketiganya ke **Test and Score**.

    <figure markdown="span">
      [![Test and Score: CA Logistic Regression 0,848, Naive Bayes 0,835, Constant 0,541](../assets/images/bab-24/01-skor.png)](../assets/images/bab-24/01-skor.png)
      <figcaption>Gambar 24.1. Nilai rata-rata kedua kelas</figcaption>
    </figure>

    **Constant** selalu menebak kelas terbanyak tanpa melihat fitur. **CA**-nya 0,541, dan itulah batas bawahnya: model yang tidak bisa melampaui angka ini tidak berguna.

2. Di **Evaluation results for target**, pilih `1`.

    <figure markdown="span">
      [![Test and Score dengan target 1: Recall Logistic Regression 0,799 dan Naive Bayes 0,820](../assets/images/bab-24/02-target-satu.png)](../assets/images/bab-24/02-target-satu.png)
      <figcaption>Gambar 24.2. Nilai khusus untuk pasien sakit</figcaption>
    </figure>

    Sekarang **Prec** dan **Recall** khusus untuk pasien sakit. **Recall** `Constant` adalah 0: tidak satu pun pasien sakit tertangkap, meskipun **CA**-nya 0,541.

### B. Confusion Matrix

1. Hubungkan **Test and Score** ke **Confusion Matrix**. Pilih **Logistic Regression**, lalu klik **Select Misclassified**.

    <figure markdown="span">
      [![Confusion Matrix Logistic Regression: 146 dan 111 benar, 18 dan 28 salah](../assets/images/bab-24/03-confusion.png)](../assets/images/bab-24/03-confusion.png)
      <figcaption>Gambar 24.3. Rincian tebakan benar dan salah</figcaption>
    </figure>

    Baris adalah kenyataan (**Actual**), kolom adalah tebakan (**Predicted**):

    - 146 orang sehat dan 111 orang sakit ditebak benar.
    - 18 orang sehat ditebak sakit (*false positive*, alarm palsu).
    - 28 orang sakit ditebak sehat (*false negative*, terlewat).

    Dari sini **Recall** = 111 / 139 = 0,799 dan **Prec** = 111 / 129 = 0,860, sama seperti di **Test and Score**.

2. Hubungkan **Confusion Matrix** ke **Data Table** bernama `Salah Tebak`.

    <figure markdown="span">
      [![Data Table berisi 46 pasien yang salah ditebak](../assets/images/bab-24/04-salah-tebak.png)](../assets/images/bab-24/04-salah-tebak.png)
      <figcaption>Gambar 24.4. Pasien yang salah ditebak</figcaption>
    </figure>

    Tabel ini berisi 46 pasien yang salah ditebak. Kolom pertama adalah kenyataan, kolom kedua adalah tebakan. Memeriksa baris-baris ini sering memberi petunjuk fitur apa yang kurang.

### C. ROC Analysis

1. Hubungkan **Test and Score** ke **ROC Analysis**. Di **Target**, pilih `1`. Hapus centang **Default threshold (0.5) point** dan **Show performance line** agar grafiknya sederhana.

    <figure markdown="span">
      [![ROC Analysis untuk target 1: dua kurva di kiri atas dan Constant di garis diagonal](../assets/images/bab-24/05-roc.png)](../assets/images/bab-24/05-roc.png)
      <figcaption>Gambar 24.5. Kurva ROC tiga model</figcaption>
    </figure>

    Model memberi setiap pasien peluang sakit. **Ambang** (*threshold*) menentukan mulai peluang berapa pasien disebut sakit, dan nilai umumnya 0,5. Kurva ROC menunjukkan apa yang terjadi pada semua ambang:

    - sumbu tegak (**TP Rate**) adalah bagian orang sakit yang tertangkap
    - sumbu datar (**FP Rate**) adalah bagian orang sehat yang salah dituduh sakit

    Semakin dekat kurva ke pojok kiri atas, semakin baik. `Constant` berada di garis diagonal, setara dengan menebak acak.

### D. Performance Curve

1. Hubungkan **Test and Score** ke **Performance Curve**. Di **Target**, pilih `1`, lalu pilih **Cumulative Gains**. Klik `Naive Bayes` dan `Constant` di daftar **Models** untuk mematikannya, dan hapus centang **Show thresholds**.

    <figure markdown="span">
      [![Performance Curve jenis Cumulative Gains untuk Logistic Regression](../assets/images/bab-24/06-performance.png)](../assets/images/bab-24/06-performance.png)
      <figcaption>Gambar 24.6. Cumulative Gains</figcaption>
    </figure>

    Grafik ini menjawab: jika kita hanya mampu memeriksa sebagian pasien, berapa banyak orang sakit yang tertangkap? Lihat **P Rate** 0,4: memeriksa 40% pasien yang peluangnya paling tinggi menangkap sekitar 76% orang sakit. Jika pasien dipilih acak, hanya sekitar 40% (garis putus-putus miring).

    Catatan *Can't output a model* tidak memengaruhi grafik.

### E. Pembanding untuk regresi

1. Tambahkan **File** bernama `Housing` dengan dataset `housing`, **Linear Regression**, dan **Test and Score** kedua bernama `Uji Harga`. Hubungkan `Housing`, **Linear Regression**, dan **Constant** ke `Uji Harga`.

    <figure markdown="span">
      [![Test and Score: Constant R2 -0,004 dan Linear Regression R2 0,722](../assets/images/bab-24/07-uji-harga.png)](../assets/images/bab-24/07-uji-harga.png)
      <figcaption>Gambar 24.7. Pembanding untuk regresi</figcaption>
    </figure>

    Untuk target angka, **Constant** selalu menebak rata-rata. **R2**-nya sekitar 0 dan **MAE**-nya 6,665. **Linear Regression** memangkas kesalahan itu menjadi 3,388.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-24/08-kanvas-akhir.png)](../assets/images/bab-24/08-kanvas-akhir.png)
  <figcaption>Gambar 24.8. Workflow akhir</figcaption>
</figure>

## Membaca hasil

| Model | CA | Prec (sakit) | Recall (sakit) | Orang sakit terlewat |
|---|---|---|---|---|
| Logistic Regression | 0,848 | 0,860 | 0,799 | 28 |
| Naive Bayes | 0,835 | 0,820 | 0,820 | 25 |
| Constant | 0,541 | 0,000 | 0,000 | 139 |

Mana yang lebih baik? **Tergantung kerugian dari setiap jenis kesalahan.**

- Jika melewatkan orang sakit lebih berbahaya, utamakan **Recall**. **Naive Bayes** sedikit lebih unggul.
- Jika alarm palsu lebih merugikan, utamakan **Prec**. **Logistic Regression** lebih unggul.

Selisih kedua model hanya beberapa pasien, jadi jangan menganggapnya pasti.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| **Recall** selalu sama dengan **CA** | Targetnya masih rata-rata semua kelas | Pilih kelasnya di **Evaluation results for target** |
| **CA** tinggi tetapi model tidak berguna | Satu kelas jauh lebih banyak | Bandingkan dengan **Constant**, lihat **Recall** dan **MCC** |
| `Salah Tebak` kosong | Belum ada sel yang dipilih | Klik **Select Misclassified** |
| **Confusion Matrix** tidak menampilkan hasil regresi | Widget ini hanya untuk klasifikasi | Pakai **MAE**, **RMSE**, dan **R2** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di **Confusion Matrix**, pilih **Naive Bayes**. Berapa alarm palsu dan berapa orang sakit yang terlewat?

    ??? success "Lihat jawaban"
        25 alarm palsu dan 25 orang sakit terlewat.

2. Pilih lagi **Logistic Regression**, lalu ubah **Show** menjadi **Proportion of actual**. Angka mana yang sama dengan **Recall** untuk kelas `1`?

    ??? success "Lihat jawaban"
        79,9%, di baris `1` dan kolom `1`.

3. Di **Test and Score**, kembalikan target ke rata-rata dan ubah **Number of folds** menjadi `10`. Apakah **CA** berubah banyak?

    ??? success "Lihat jawaban"
        Tidak. **Logistic Regression** 0,845 (sebelumnya 0,848) dan **Naive Bayes** tetap 0,835.

4. Dari 1.000 transaksi, 10 adalah penipuan. Sebuah model menebak semuanya aman. Berapa **CA** dan **Recall** untuk penipuan?

    ??? success "Lihat jawaban"
        **CA** 0,99 dan **Recall** 0. Akurasinya tinggi, tetapi tidak satu pun penipuan tertangkap.

## Ringkasan

- **Cross validation** adalah cara pengujian yang aman untuk kebanyakan kasus.
- Selalu bandingkan dengan **Constant**.
- **Confusion Matrix** menunjukkan jenis kesalahan, bukan hanya jumlahnya.
- **ROC Analysis** dan **Performance Curve** menunjukkan perilaku model pada berbagai ambang.
- Pilih metrik berdasarkan kerugian dari setiap jenis kesalahan.

Untuk mencocokkan hasil, buka berkas workflow berikut di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-24-evaluasi-model.ows){ .md-button .md-button--primary download="bab-24-evaluasi-model.ows" }

**Bab berikutnya:** [Bab 25: Prediksi Data Baru](bab-25-prediksi-data-baru.md).
