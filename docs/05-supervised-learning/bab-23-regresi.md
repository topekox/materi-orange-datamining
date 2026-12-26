# Bab 23: Regresi

**Tingkat:** Menengah · **Prasyarat:** [Bab 22](bab-22-klasifikasi-lanjutan.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

**Regresi** adalah menebak **angka**, misalnya harga rumah atau jumlah penjualan. Alur kerjanya sama dengan klasifikasi; yang berbeda adalah algoritma dan cara menilainya.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- melatih **Linear Regression** dan membaca koefisiennya
- menjelaskan pengaruh regularisasi
- mencocokkan garis lengkung dengan **Curve Fit**
- membandingkan model regresi, termasuk **PLS** dan **SGD**

## Konsep singkat

| Widget | Cara kerja singkat |
|---|---|
| **Linear Regression** | Menjumlahkan setiap fitur yang sudah dikalikan koefisiennya, ditambah sebuah angka awal (*intercept*) |
| **Curve Fit** | Mencocokkan rumus yang Anda tulis sendiri |
| **PLS** (*partial least squares*) | Meringkas fitur yang saling mirip menjadi beberapa komponen, lalu menebak dari komponen itu |
| **Stochastic Gradient Descent** (SGD) | Memperbaiki koefisien sedikit demi sedikit; cocok untuk data besar |

Nilai yang dipakai untuk menilai:

| Metrik | Arti | Lebih baik jika |
|---|---|---|
| **MAE** | Rata-rata besar kesalahan | Kecil |
| **RMSE** | Mirip MAE, tetapi kesalahan besar dihukum lebih berat | Kecil |
| **R2** | Bagian variasi target yang dijelaskan model | Mendekati 1 |

## Dataset

Bab ini memakai `housing`, dataset bawaan Orange: 506 wilayah di sekitar Boston dengan 13 fitur. Targetnya `MEDV`, median harga rumah dalam ribuan dolar. Fitur yang sering disebut di bab ini:

| Kolom | Arti |
|---|---|
| `RM` | Rata-rata jumlah kamar |
| `LSTAT` | Persentase penduduk berstatus ekonomi rendah |
| `NOX` | Kadar nitrogen oksida di udara |

Data ini berasal dari tahun 1970-an, dan kolom `B` dihitung dari proporsi penduduk kulit hitam. Pakailah hanya untuk belajar, jangan untuk menilai harga rumah sungguhan.

## Langkah praktik

### A. Linear Regression

1. Tambahkan **File** bernama `Housing` dan pilih `housing`. Hubungkan ke **Linear Regression**. Biarkan **No regularization** terpilih.

    <figure markdown="span">
      [![Jendela Linear Regression dengan No regularization](../assets/images/bab-23/01-linear.png)](../assets/images/bab-23/01-linear.png)
      <figcaption>Gambar 23.1. Pengaturan Linear Regression</figcaption>
    </figure>

2. Hubungkan **Linear Regression** ke **Data Table** bernama `Koefisien`. Jika jendela **Edit Links** muncul, pastikan **Coefficients** tersambung ke **Data**, lalu klik **OK**.

    <figure markdown="span">
      [![Data Table berisi intercept dan 13 koefisien Linear Regression](../assets/images/bab-23/02-koefisien.png)](../assets/images/bab-23/02-koefisien.png)
      <figcaption>Gambar 23.2. Koefisien setiap fitur</figcaption>
    </figure>

    Koefisien `RM` sebesar 3,81 berarti: jika fitur lain tetap, tambahan satu kamar menaikkan tebakan harga 3,81 ribu dolar. Tanda minus pada `LSTAT` berarti tebakan harga turun saat `LSTAT` naik.

3. Hubungkan `Housing` dan **Linear Regression** ke **Test and Score**.

    <figure markdown="span">
      [![Test and Score: Linear Regression RMSE 4,847, MAE 3,388, R2 0,722](../assets/images/bab-23/03-skor-linear.png)](../assets/images/bab-23/03-skor-linear.png)
      <figcaption>Gambar 23.3. Nilai pengujian regresi</figcaption>
    </figure>

    **MAE** 3,388 berarti tebakannya rata-rata meleset sekitar 3,4 ribu dolar. Catatan *Stratification is ignored for regression* wajar, karena target angka tidak punya kelas.

### B. Regularisasi

1. Tambahkan **Linear Regression** kedua bernama `Lasso` dan hubungkan `Housing` ke widget ini. Pilih **Lasso regression (L1)**, lalu geser **Regularization strength** sampai **Alpha: 1**.

    <figure markdown="span">
      [![Jendela Lasso: Lasso regression (L1) dengan Alpha 1](../assets/images/bab-23/04-lasso.png)](../assets/images/bab-23/04-lasso.png)
      <figcaption>Gambar 23.4. Mengaktifkan regularisasi Lasso</figcaption>
    </figure>

2. Hubungkan `Lasso` ke **Data Table** bernama `Koefisien Lasso`.

    <figure markdown="span">
      [![Data Table koefisien Lasso; INDUS, CHAS, dan NOX bernilai nol](../assets/images/bab-23/05-koefisien-lasso.png)](../assets/images/bab-23/05-koefisien-lasso.png)
      <figcaption>Gambar 23.5. Tiga koefisien menjadi nol</figcaption>
    </figure>

    Koefisien `INDUS`, `CHAS`, dan `NOX` menjadi nol, artinya ketiganya tidak dipakai. Koefisien `RM` juga mengecil, dari 3,81 menjadi 0,95.

### C. Curve Fit

Hubungan `LSTAT` dengan harga berbentuk lengkung: harga turun cepat di awal, lalu melandai. Kita cocokkan rumus eksponensial.

1. Hubungkan `Housing` ke **Curve Fit**. Klik **+** tiga kali untuk membuat `p1`, `p2`, dan `p3`, lalu ketik rumus berikut di **Expression**.

    ```text
    p1 * exp(-p2 * LSTAT) + p3
    ```

    <figure markdown="span">
      [![Jendela Curve Fit dengan parameter p1, p2, p3 dan rumus eksponensial LSTAT](../assets/images/bab-23/06-curve-fit.png)](../assets/images/bab-23/06-curve-fit.png)
      <figcaption>Gambar 23.6. Mencocokkan kurva</figcaption>
    </figure>

    Orange mencari sendiri nilai yang paling cocok: `p1` sekitar 41,5, `p2` 0,141, dan `p3` 12,4.

### D. PLS, SGD, dan perbandingan

1. Tambahkan **PLS**. Biarkan **Components** bernilai 2.

    <figure markdown="span">
      [![Jendela PLS dengan 2 komponen](../assets/images/bab-23/07-pls.png)](../assets/images/bab-23/07-pls.png)
      <figcaption>Gambar 23.7. Pengaturan PLS</figcaption>
    </figure>

2. Tambahkan **Stochastic Gradient Descent** dan ubah judulnya menjadi `SGD`. Centang **Fixed seed for random shuffling** dengan nilai 0.

    <figure markdown="span">
      [![Jendela Stochastic Gradient Descent dengan Fixed seed for random shuffling tercentang](../assets/images/bab-23/08-sgd.png)](../assets/images/bab-23/08-sgd.png)
      <figcaption>Gambar 23.8. Pengaturan SGD</figcaption>
    </figure>

    SGD mengacak urutan data. Dengan seed yang tetap, angka Anda akan sama dengan materi ini.

3. Hubungkan `Lasso`, **Curve Fit**, **PLS**, dan `SGD` ke **Test and Score**. Jika **Edit Links** muncul, pastikan **Learner** tersambung ke **Learner**.

    <figure markdown="span">
      [![Test and Score membandingkan Linear Regression, Lasso, Curve Fit, PLS, dan SGD](../assets/images/bab-23/09-skor-semua.png)](../assets/images/bab-23/09-skor-semua.png)
      <figcaption>Gambar 23.9. Perbandingan lima model</figcaption>
    </figure>

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-23/10-kanvas-akhir.png)](../assets/images/bab-23/10-kanvas-akhir.png)
  <figcaption>Gambar 23.10. Workflow akhir</figcaption>
</figure>

## Membaca hasil

| Model | RMSE | MAE | R2 |
|---|---|---|---|
| Linear Regression | 4,847 | 3,388 | 0,722 |
| PLS | 5,081 | 3,427 | 0,694 |
| SGD | 5,100 | 3,637 | 0,692 |
| Curve Fit | 5,335 | 3,953 | 0,663 |
| Lasso | 5,354 | 3,712 | 0,660 |

- **Linear Regression** biasa paling baik di sini. Regularisasi tidak selalu menaikkan nilai; manfaatnya lebih terasa jika fiturnya banyak dibanding jumlah barisnya.
- **Curve Fit** hanya memakai satu fitur, tetapi hasilnya setara dengan `Lasso` yang memakai sepuluh fitur. Bentuk hubungan yang tepat sangat membantu.
- **Jangan membandingkan besar koefisien secara langsung.** Koefisien `NOX` tampak besar (-17,8) karena nilai `NOX` sendiri kecil, di bawah 1. Karena itu pula **Lasso** mudah membuangnya.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Kolom nilai berisi **AUC** dan **CA**, bukan **RMSE** | Target bertipe kategori | Pakai target angka |
| Nilai SGD berubah-ubah | Urutan data diacak | Centang **Fixed seed for random shuffling** |
| **Curve Fit** tidak menghasilkan model | Ada parameter di rumus yang belum dibuat | Tambahkan lewat tombol **+** |
| Semua koefisien Lasso hampir nol | **Alpha** terlalu besar | Geser **Regularization strength** ke kiri |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Ubah **Alpha** pada `Lasso` menjadi `10`. Berapa koefisien yang menjadi nol, dan berapa **R2**-nya?

    ??? success "Lihat jawaban"
        9 koefisien menjadi nol dan **R2** turun menjadi 0,510. Modelnya terlalu sederhana (underfitting).

2. Ubah **Components** pada **PLS** menjadi `1`, lalu `5`. Berapa **R2**-nya?

    ??? success "Lihat jawaban"
        `1` komponen: 0,494. `5` komponen: 0,714. Semakin banyak komponen, hasilnya semakin dekat dengan **Linear Regression** (0,722).

3. Di **Curve Fit**, ganti rumusnya menjadi garis lurus: `p1 * LSTAT + p2`. Berapa **R2**-nya?

    ??? success "Lihat jawaban"
        0,539, jauh di bawah rumus lengkung (0,663). Orange juga memberi tahu bahwa `p3` tidak dipakai.

4. Model A punya **MAE** 3 dan **RMSE** 3,2. Model B punya **MAE** 3 dan **RMSE** 8. Apa bedanya?

    ??? success "Lihat jawaban"
        Rata-rata kesalahannya sama, tetapi model B sesekali meleset sangat jauh. **RMSE** menghukum kesalahan besar lebih berat.

## Ringkasan

- Regresi menebak angka, dan dinilai dengan **MAE**, **RMSE**, dan **R2**.
- Koefisien **Linear Regression** menunjukkan arah dan besar perubahan tebakan.
- **Lasso** bisa membuang fitur dengan membuat koefisiennya nol.
- **Curve Fit** berguna jika Anda tahu bentuk hubungannya.

Untuk mencocokkan hasil, buka berkas workflow berikut di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-23-regresi.ows){ .md-button .md-button--primary download="bab-23-regresi.ows" }

**Bab berikutnya:** [Bab 24: Evaluasi Model](bab-24-evaluasi-model.md).
