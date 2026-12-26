# Bab 40: Proyek 2, Harga Rumah

**Tingkat:** Menengah-Mahir · **Prasyarat:** [Bab 23](../05-supervised-learning/bab-23-regresi.md) dan [Bab 39](bab-39-proyek-titanic.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Di proyek pertama, Anda menebak kategori: selamat atau tidak. Sekarang Anda menebak **angka**, yaitu harga rumah. Kali ini datanya juga punya dua masalah yang harus dibereskan sebelum membuat model.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- mengerjakan proyek regresi dari awal sampai akhir
- menemukan nilai yang terpotong dan memutuskan cara menanganinya
- mempertimbangkan apakah sebuah kolom layak dipakai
- memeriksa di mana tebakan model paling meleset

## Konsep singkat

Tahapnya sama dengan Bab 39. Yang berbeda adalah ukurannya. Untuk angka, kita menghitung **seberapa jauh** tebakan meleset:

| Ukuran | Arti | Yang baik |
|---|---|---|
| **MAE** | Rata-rata selisih tebakan dengan nilai asli | Kecil |
| **RMSE** | Mirip MAE, tetapi kesalahan besar dihukum lebih berat | Kecil |
| **R2** | Bagian variasi harga yang dijelaskan model | Mendekati 1 |

**Nilai terpotong** (*censored*) adalah nilai yang dicatat sampai batas tertentu saja. Misalnya, semua harga di atas 50 ditulis 50.

## Dataset

**Housing**, bawaan Orange: 506 wilayah di sekitar Boston, tanpa data kosong. Targetnya `MEDV`, median harga rumah dalam ribuan dolar. Kolom yang penting di proyek ini:

| Kolom | Arti |
|---|---|
| `RM` | Rata-rata jumlah kamar |
| `LSTAT` | Persentase penduduk berstatus ekonomi rendah |
| `PTRATIO` | Jumlah murid per guru |
| `B` | Dihitung dari proporsi penduduk kulit hitam |

Datanya dari tahun 1970-an. Pakailah untuk belajar, bukan untuk menilai harga rumah sungguhan.

## Langkah praktik

### A. Merumuskan masalah

- **Pertanyaan:** berapa kira-kira harga rumah di suatu wilayah, dan kolom apa yang paling berhubungan dengannya?
- **Pembanding:** model harus lebih baik daripada selalu menebak harga rata-rata.
- **Ukuran:** **RMSE** untuk memilih model, dan **MAE** untuk laporan karena mudah dijelaskan.

### B. Memahami data

1. Tambahkan widget **File** dan beri nama `Rumah`. Pilih `housing.tab`.

    <figure markdown="span">
      [![Widget File dengan housing.tab: 506 baris dan 13 feature](../assets/images/bab-40/01-file.png)](../assets/images/bab-40/01-file.png)
      <figcaption>Gambar 40.1. Data Housing</figcaption>
    </figure>

2. Hubungkan `Rumah` ke **Distributions** dan pilih `MEDV`. Geser **Bin width** ke 2.

    <figure markdown="span">
      [![Distributions MEDV dengan batang tinggi di ujung kanan](../assets/images/bab-40/02-distributions.png)](../assets/images/bab-40/02-distributions.png)
      <figcaption>Gambar 40.2. Harga terpotong di 50</figcaption>
    </figure>

    Sebagian besar harga ada di sekitar 20. Namun, ada batang tinggi yang janggal di ujung kanan. Sebanyak 16 wilayah bernilai tepat 50, karena harga di atas itu ikut dicatat sebagai 50.

3. Hubungkan `Rumah` ke **Correlations** dan pilih `MEDV` di kotak kedua.

    <figure markdown="span">
      [![Correlations dengan MEDV: LSTAT -0,738 dan RM +0,695](../assets/images/bab-40/03-correlations.png)](../assets/images/bab-40/03-correlations.png)
      <figcaption>Gambar 40.3. Kolom yang berhubungan dengan harga</figcaption>
    </figure>

    `LSTAT` dan `RM` paling kuat hubungannya. Harga cenderung turun saat `LSTAT` naik (−0,738), dan naik saat jumlah kamar bertambah (+0,695).

### C. Menyiapkan data

1. Hubungkan `Rumah` ke **Select Rows**. Klik **Add Condition**, lalu atur `MEDV` **is below** `50`.

    <figure markdown="span">
      [![Select Rows: MEDV is below 50, tersisa 490 baris](../assets/images/bab-40/04-select-rows.png)](../assets/images/bab-40/04-select-rows.png)
      <figcaption>Gambar 40.4. Mengeluarkan harga yang terpotong</figcaption>
    </figure>

    Tersisa 490 wilayah. Harga asli 16 wilayah tadi tidak diketahui, jadi model akan belajar dari angka yang salah jika tetap dipakai. Akibatnya, model ini hanya berlaku untuk harga di bawah 50.

2. Hubungkan **Select Rows** ke **Select Columns**. Pindahkan `B` ke **Ignored**.

    <figure markdown="span">
      [![Select Columns dengan kolom B di Ignored](../assets/images/bab-40/05-select-columns.png)](../assets/images/bab-40/05-select-columns.png)
      <figcaption>Gambar 40.5. Tidak memakai kolom B</figcaption>
    </figure>

    Kolom `B` dibuat dari data ras. Memakainya untuk menilai harga bisa melanggengkan ketidakadilan, jadi kita tidak memakainya.

3. Hubungkan **Select Columns** ke **Data Sampler**. Atur **Fixed proportion of data** ke 70% dan centang **Replicable (deterministic) sampling**. Hapus centang **Stratify sample (when possible)**, lalu klik **Sample Data**.

    <figure markdown="span">
      [![Data Sampler: 343 dan 147 baris](../assets/images/bab-40/06-data-sampler.png)](../assets/images/bab-40/06-data-sampler.png)
      <figcaption>Gambar 40.6. Memisahkan data uji akhir</figcaption>
    </figure>

    343 wilayah dipakai untuk membuat model, dan 147 disimpan untuk uji akhir.

### D. Membandingkan model

1. Tambahkan **Constant**, **Linear Regression**, dan **Random Forest**. Di **Random Forest**, isi **Number of trees** dengan `100` dan centang **Replicable training**.

2. Hubungkan **Data Sampler** dan ketiga model ke **Test and Score**. Atur **Number of folds** ke 5. Hapus centang **Stratified**, karena pilihan itu hanya untuk target kategori.

    <figure markdown="span">
      [![Test and Score membandingkan tiga model](../assets/images/bab-40/07-test-and-score.png)](../assets/images/bab-40/07-test-and-score.png)
      <figcaption>Gambar 40.7. Membandingkan model</figcaption>
    </figure>

    | Model | RMSE | MAE | R2 |
    |---|---|---|---|
    | Constant | 7,898 | 5,798 | −0,001 |
    | Linear Regression | 4,085 | 3,021 | 0,732 |
    | Random Forest | 3,227 | 2,289 | 0,833 |

    Kesalahan **Random Forest** paling kecil, jadi model ini yang kita pilih.

### E. Menguji model terpilih

1. Hubungkan **Data Sampler** ke **Random Forest** supaya modelnya dilatih dengan 343 wilayah.

2. Tambahkan **Predictions** dan beri nama `Uji Akhir`. Hubungkan **Random Forest** dan **Data Sampler** ke sana. Klik dua kali garis dari **Data Sampler**, lalu ganti sambungannya menjadi **Remaining Data** ke **Data**.

    <figure markdown="span">
      [![Predictions pada 147 wilayah: MAE 1,928 dan R2 0,891](../assets/images/bab-40/08-uji-akhir.png)](../assets/images/bab-40/08-uji-akhir.png)
      <figcaption>Gambar 40.8. Nilai pada data yang belum pernah dilihat</figcaption>
    </figure>

    **MAE** 1,928 berarti tebakannya rata-rata meleset sekitar 1.900 dolar, dari harga rata-rata sekitar 22.000 dolar. **R2**-nya 0,891.

3. Hubungkan `Uji Akhir` ke **Scatter Plot** dan beri nama `Tebakan dan Asli`. Pilih `MEDV` di **Axis x**, `Random Forest` di **Axis y**, dan **(Same color)** di **Color**. Centang **Show regression line**.

    <figure markdown="span">
      [![Scatter Plot harga asli dan tebakan, r = 0,94](../assets/images/bab-40/09-tebakan-dan-asli.png)](../assets/images/bab-40/09-tebakan-dan-asli.png)
      <figcaption>Gambar 40.9. Tebakan dibandingkan harga asli</figcaption>
    </figure>

    Setiap titik adalah satu wilayah. Makin dekat titik-titik ke garis, makin konsisten tebakannya. Yang paling meleset ada di sekitar `MEDV` 15: harga aslinya 15, tetapi ditebak 25.

### F. Memakai model

1. Hubungkan **Select Columns** ke **Create Instance** dan beri nama `Wilayah Baru`. Klik **Median**, isi `RM` dengan 7, lalu gulir ke bawah dan isi `LSTAT` dengan 5. Hapus centang **Append this instance to input data**.

    <figure markdown="span">
      [![Create Instance dengan RM 7](../assets/images/bab-40/10-wilayah-baru.png)](../assets/images/bab-40/10-wilayah-baru.png)
      <figcaption>Gambar 40.10. Membuat satu wilayah</figcaption>
    </figure>

    Kolom lain memakai nilai tengahnya, jadi ini wilayah biasa dengan rumah besar.

2. Tambahkan **Predictions** lain dan beri nama `Prediksi`. Hubungkan **Random Forest** dan `Wilayah Baru` ke sana. Pilih **(None)** di **Shown regression error** dan hapus centang di bawah tabel, karena harga aslinya tidak ada.

    <figure markdown="span">
      [![Predictions: harga ditebak 31,4](../assets/images/bab-40/11-prediksi.png)](../assets/images/bab-40/11-prediksi.png)
      <figcaption>Gambar 40.11. Prediksi untuk wilayah baru</figcaption>
    </figure>

    Harganya ditebak 31,4, atau sekitar 31.400 dolar. Angka di kolom `MEDV` hanya isian bawaan dan tidak dipakai model.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir proyek](../assets/images/bab-40/12-kanvas-akhir.png)](../assets/images/bab-40/12-kanvas-akhir.png)
  <figcaption>Gambar 40.12. Workflow akhir</figcaption>
</figure>

## Membaca hasil

!!! example "Laporan singkat"
    **Pertanyaan.** Berapa kira-kira harga rumah di suatu wilayah di sekitar Boston?

    **Data.** 490 wilayah. Kami mengeluarkan 16 wilayah yang harganya terpotong di 50.000 dolar, dan tidak memakai kolom yang dibuat dari data ras.

    **Hasil.** Model **Random Forest** meleset rata-rata 1.900 dolar pada 147 wilayah yang belum pernah dilihatnya.

    **Temuan.** Jumlah kamar dan `LSTAT` paling berhubungan dengan harga.

    **Keterbatasan.** Datanya dari tahun 1970-an, dan model hanya berlaku untuk harga di bawah 50.000 dolar. Sesekali tebakannya meleset sampai 10.000 dolar.

Tiga hal yang perlu diingat:

- **Keputusan di tahap C ikut menentukan hasil.** Tulis apa yang dibuang dan alasannya, supaya pembaca bisa menilai.
- **Rata-rata menyembunyikan kesalahan besar.** Lihat juga grafik tebakan dan nilai asli, jangan hanya **MAE**.
- **Membuang kolom `B` belum menjamin adil.** Kolom lain, misalnya `LSTAT`, bisa membawa pola yang mirip.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Pesan *Stratification is ignored for regression* | **Stratified** tercentang, padahal targetnya angka | Hapus centangnya, atau abaikan pesannya |
| **Test and Score** menampilkan **AUC** dan **CA** | Targetnya kategori | Pastikan `MEDV` berada di **Target** |
| **Uji Akhir** memakai 343 baris, bukan 147 | Garisnya masih **Data Sample** | Ganti ke **Remaining Data** |
| `Random Forest` tidak ada di pilihan **Axis y** | **Scatter Plot** terhubung ke data, bukan ke `Uji Akhir` | Hubungkan dari `Uji Akhir` |
| Tebakan tidak pernah melebihi 50 | Data latihnya berhenti di bawah 50 | Jangan pakai model di luar rentang datanya |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di `Wilayah Baru`, ganti `RM` menjadi 6, lalu 8. Bagaimana tebakannya berubah?

    ??? success "Lihat jawaban"
        Dengan 6 kamar 23,3, dengan 7 kamar 31,4, dan dengan 8 kamar 40,2. Makin banyak kamar, makin mahal.

2. Di **Select Rows**, ganti **is below** menjadi **is at most**, sehingga 16 wilayah tadi ikut masuk. Berapa **RMSE** **Random Forest** di **Test and Score**?

    ??? success "Lihat jawaban"
        3,605, naik dari 3,227. Harga yang terpotong menambah kesalahan. Sebagian kenaikan juga terjadi karena rentang harganya lebih lebar.

3. Hubungkan **Data Sampler** dan **Random Forest** ke **Rank**. Dua kolom mana yang paling dipakai model?

    ??? success "Lihat jawaban"
        `LSTAT` (0,426) dan `RM` (0,412). Kolom ketiga, `CRIM`, hanya 0,041. Ini cocok dengan **Correlations**.

4. Tambahkan **Tree** ke **Test and Score**. Apakah hasilnya lebih baik daripada **Random Forest**?

    ??? success "Lihat jawaban"
        Tidak. **RMSE**-nya 4,187, mirip **Linear Regression**. **Random Forest** menggabungkan banyak pohon, jadi kesalahan satu pohon ditutupi pohon lain.

5. Seorang agen ingin memakai model ini untuk rumah mewah seharga 80.000 dolar. Apa saran Anda?

    ??? success "Lihat jawaban"
        Jangan. Model tidak pernah melihat harga 50.000 dolar ke atas, jadi tebakannya pasti terlalu rendah. Kumpulkan data rumah mewah dulu.

## Ringkasan

- Periksa sebaran target sebelum membuat model. Batang tinggi di ujung bisa berarti nilainya terpotong.
- Catat setiap baris dan kolom yang dibuang beserta alasannya.
- Pilih model dengan **RMSE**, lalu laporkan **MAE** dalam satuan yang dipahami pembaca.
- Jangan memakai model di luar rentang data latihnya.

Untuk mencocokkan hasil, unduh berkas workflow berikut, lalu buka di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-40-proyek-harga-rumah.ows){ .md-button .md-button--primary download="bab-40-proyek-harga-rumah.ows" }

**Bab berikutnya:** [Bab 41: Proyek 3, Penyakit Jantung](bab-41-proyek-penyakit-jantung.md).
