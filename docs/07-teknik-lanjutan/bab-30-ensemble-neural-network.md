# Bab 30: Ensemble dan Neural Network

**Tingkat:** Mahir · **Prasyarat:** [Bab 23](../05-supervised-learning/bab-23-regresi.md) dan [Bab 24](../05-supervised-learning/bab-24-evaluasi-model.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Satu orang bisa salah menebak harga rumah. Rata-rata tebakan seratus orang biasanya lebih baik. **Ensemble** memakai ide yang sama: menggabungkan banyak model menjadi satu. Bab ini juga mengenalkan **neural network**, model yang belajar lewat lapisan-lapisan perhitungan.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- menjelaskan perbedaan **Random Forest**, **Gradient Boosting**, **AdaBoost**, dan **Stacking**
- melatih **Neural Network** dan mengenali tanda ia belum cukup belajar
- membandingkan semuanya dengan model sederhana secara adil
- memutuskan kapan model yang rumit layak dipakai

## Konsep singkat

| Metode | Cara kerja | Perumpamaan |
|---|---|---|
| **Random Forest** | Banyak pohon dilatih terpisah pada sampel data yang berbeda, lalu hasilnya dirata-rata | Bertanya kepada banyak orang |
| **Gradient Boosting** | Pohon dibuat berurutan, setiap pohon memperbaiki kesalahan sebelumnya | Merevisi tulisan berkali-kali |
| **AdaBoost** | Berurutan juga, tetapi baris yang sulit ditebak diberi perhatian lebih | Mengulang soal yang salah |
| **Stacking** | Tebakan beberapa model menjadi masukan bagi satu model penggabung | Ketua yang menimbang pendapat tim |

**Neural Network** berisi **neuron**, yaitu unit hitung kecil yang disusun dalam lapisan. Setiap neuron menggabungkan masukannya dengan bobot tertentu. Selama latihan, bobot itu diubah sedikit demi sedikit supaya kesalahannya mengecil. Satu putaran latihan disebut **iterasi**.

## Dataset

Bab ini memakai `housing`, dataset bawaan Orange: 506 wilayah di sekitar Boston dengan 13 fitur. Targetnya `MEDV`, median harga rumah dalam ribuan dolar. Latihannya memakai `heart_disease`.

## Langkah praktik

### A. Menggabungkan banyak pohon

1. Tambahkan **File** bernama `Rumah` dan pilih `housing`. Hubungkan ke **Test and Score**. Tambahkan juga **Linear Regression** dan **Tree**, lalu hubungkan keduanya ke **Test and Score** sebagai pembanding.

2. Tambahkan **Random Forest**. Isi **Number of trees** dengan `100` dan centang **Replicable training** supaya hasilnya sama setiap kali dijalankan.

    <figure markdown="span">
      [![Random Forest dengan 100 pohon dan Replicable training](../assets/images/bab-30/01-random-forest.png)](../assets/images/bab-30/01-random-forest.png)
      <figcaption>Gambar 30.1. Pengaturan Random Forest</figcaption>
    </figure>

3. Tambahkan **Gradient Boosting**. Biarkan pengaturan awalnya.

    <figure markdown="span">
      [![Gradient Boosting dengan 100 pohon dan learning rate 0,1](../assets/images/bab-30/02-gradient-boosting.png)](../assets/images/bab-30/02-gradient-boosting.png)
      <figcaption>Gambar 30.2. Pengaturan Gradient Boosting</figcaption>
    </figure>

    **Learning rate** mengatur besarnya koreksi setiap pohon. Nilai kecil membuat model belajar pelan dan biasanya butuh lebih banyak pohon.

4. Hubungkan **Random Forest** dan **Gradient Boosting** ke **Test and Score**, lalu buka **Test and Score**.

    <figure markdown="span">
      [![Skor empat model: Gradient Boosting terbaik dengan RMSE 2,951](../assets/images/bab-30/03-skor-pohon.png)](../assets/images/bab-30/03-skor-pohon.png)
      <figcaption>Gambar 30.3. Satu pohon dibandingkan dengan banyak pohon</figcaption>
    </figure>

    Lihat **RMSE**, ukuran kesalahan tebakan dalam ribuan dolar (semakin kecil semakin baik). Satu pohon: 4,599. Seratus pohon di **Random Forest**: 3,337. **Gradient Boosting**: **2,951**.

### B. AdaBoost

1. Tambahkan **AdaBoost**. Centang **Fixed seed for random generator**, lalu hubungkan ke **Test and Score**.

    <figure markdown="span">
      [![AdaBoost dengan 50 estimator dan seed tetap](../assets/images/bab-30/04-adaboost.png)](../assets/images/bab-30/04-adaboost.png)
      <figcaption>Gambar 30.4. Pengaturan AdaBoost</figcaption>
    </figure>

    **Base estimator: Tree** berarti model yang digabungkan adalah pohon. Anda bisa menggantinya dengan menghubungkan model lain ke **AdaBoost**.

### C. Neural Network

1. Tambahkan **Neural Network**, biarkan pengaturan awalnya, lalu hubungkan ke **Test and Score**.

    <figure markdown="span">
      [![Neural Network dengan 100 neuron dan 200 iterasi](../assets/images/bab-30/05-neural-network.png)](../assets/images/bab-30/05-neural-network.png)
      <figcaption>Gambar 30.5. Pengaturan Neural Network</figcaption>
    </figure>

    **Neurons in hidden layers** berisi `100,`, artinya satu lapisan dengan 100 neuron. Isian `50, 20` berarti dua lapisan. **Maximal number of iterations** membatasi lamanya latihan.

### D. Stacking

1. Tambahkan **Stacking**. Hubungkan **Random Forest** dan **Gradient Boosting** ke **Stacking**, lalu hubungkan **Stacking** ke **Test and Score**.

    <figure markdown="span">
      [![Jendela Stacking yang menerima dua learner](../assets/images/bab-30/06-stacking.png)](../assets/images/bab-30/06-stacking.png)
      <figcaption>Gambar 30.6. Widget Stacking</figcaption>
    </figure>

    Kedua model tetap terhubung ke **Test and Score** juga, supaya bisa dibandingkan. Jika tidak ada model yang masuk ke **Aggregate**, Orange memakai model linear sebagai penggabung.

2. Buka **Test and Score** dan gulir tabelnya ke bawah.

    <figure markdown="span">
      [![Skor model tambahan: AdaBoost 3,171, Neural Network 5,129, Stack 2,989](../assets/images/bab-30/07-skor-semua.png)](../assets/images/bab-30/07-skor-semua.png)
      <figcaption>Gambar 30.7. Skor model yang baru ditambahkan</figcaption>
    </figure>

    Model hasil **Stacking** muncul dengan nama `Stack`.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-30/08-kanvas-akhir.png)](../assets/images/bab-30/08-kanvas-akhir.png)
  <figcaption>Gambar 30.8. Workflow akhir</figcaption>
</figure>

## Membaca hasil

| Model | RMSE | R2 |
|---|---:|---:|
| **Gradient Boosting** | **2,951** | **0,897** |
| **Stacking** | 2,989 | 0,894 |
| **AdaBoost** | 3,171 | 0,881 |
| **Random Forest** | 3,337 | 0,868 |
| **Tree** | 4,599 | 0,749 |
| **Linear Regression** | 4,847 | 0,722 |
| **Neural Network** | 5,129 | 0,688 |

- **Keempat ensemble mengalahkan satu pohon.** Kesalahan **Gradient Boosting** sekitar 36% lebih kecil daripada **Tree**.
- **Stacking tidak otomatis menang.** Di sini hasilnya hampir sama dengan **Gradient Boosting**, padahal lebih rumit.
- **Neural Network kalah dari garis lurus.** Penyebab utamanya: ia berhenti sebelum selesai belajar. Buktikan sendiri di Latihan 2.

Selisih kecil belum tentu nyata. Di tabel **Compare models by**, peluang kesalahan **Gradient Boosting** lebih besar daripada `Stack` adalah 0,192. Jadi keunggulannya belum meyakinkan.

**Harga yang dibayar:** satu pohon bisa dibaca di **Tree Viewer**, sedangkan gabungan 100 pohon sulit dijelaskan. Mulailah dari model sederhana, lalu pakai ensemble jika peningkatannya memang berarti.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Skor **Random Forest** berubah setiap dijalankan | Pengacakan tidak dikunci | Centang **Replicable training** |
| Skor **AdaBoost** berubah setiap dijalankan | Pengacakan tidak dikunci | Centang **Fixed seed for random generator** |
| Skor **Neural Network** buruk | Iterasinya terlalu sedikit | Naikkan **Maximal number of iterations** |
| **Test and Score** lama selesai | **Stacking** melatih setiap model berkali-kali | Tunggu, atau kurangi jumlah modelnya |
| Skor di data latih hampir sempurna | Ensemble mudah menghafal data latih | Nilai dengan **Cross validation**, bukan **Test on train data** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah soal 1 dan 2.

1. Ubah **Number of trees** di **Random Forest** dari 100 menjadi 10. Seberapa besar pengaruhnya?

    ??? success "Lihat jawaban"
        RMSE naik dari 3,337 menjadi 3,483. Sepuluh pohon sudah jauh lebih baik daripada satu (4,599). Menambah pohon sampai 100 masih membantu, tetapi hanya sedikit.

2. Ubah **Maximal number of iterations** di **Neural Network** dari 200 menjadi 1000. Apa yang terjadi?

    ??? success "Lihat jawaban"
        RMSE turun dari 5,129 menjadi 3,585, dan R2 naik dari 0,688 menjadi 0,848. Sekarang ia mengalahkan **Linear Regression** dan **Tree**, tetapi masih di bawah keempat ensemble.

3. Ganti dataset di `Rumah` menjadi `heart_disease`, dan ganti **Linear Regression** dengan **Logistic Regression**. Model mana yang AUC-nya paling tinggi?

    ??? success "Lihat jawaban"
        **Logistic Regression** dengan AUC 0,910, sedikit di atas **Random Forest** (0,908) dan `Stack` (0,902). **Gradient Boosting**, juara di data rumah, hanya 0,882. Pada data kecil, model sederhana sering cukup. **Selalu sertakan model sederhana sebagai pembanding.**

## Ringkasan

- **Random Forest** merata-rata banyak pohon yang dilatih terpisah. **Gradient Boosting** dan **AdaBoost** membuat model secara berurutan.
- **Stacking** menggabungkan model yang berbeda, tetapi tidak selalu lebih baik.
- **Neural Network** butuh iterasi yang cukup.
- Model terbaik bergantung pada datanya. Bandingkan dengan model sederhana, lalu pilih.

Untuk mencocokkan hasil, buka berkas workflow berikut di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-30-ensemble-neural-network.ows){ .md-button .md-button--primary download="bab-30-ensemble-neural-network.ows" }

**Bab berikutnya:** [Bab 31: Penyetelan dan Kalibrasi](bab-31-penyetelan-dan-kalibrasi.md).
