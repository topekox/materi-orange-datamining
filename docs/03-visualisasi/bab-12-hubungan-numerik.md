# Bab 12: Hubungan Numerik

**Tingkat:** Pemula-Menengah · **Prasyarat:** [Bab 11](bab-11-perbandingan-dan-tren.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Apakah rumah dengan lebih banyak kamar lebih mahal? Seberapa kuat hubungannya? Di bab ini Anda mencari hubungan antara kolom-kolom numerik dengan **Correlations**, **Scatter Plot**, dan **Heat Map**.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- menemukan pasangan kolom yang paling berhubungan dengan **Correlations**
- melihat bentuk hubungannya dengan **Scatter Plot**
- melihat banyak kolom sekaligus dengan **Heat Map**
- menghindari kesimpulan yang salah dari angka korelasi

## Konsep singkat

**Korelasi** mengukur seberapa erat dua kolom numerik berubah bersama. Nilainya ditulis **r**, dari -1 sampai +1:

| Nilai r | Arti |
|---|---|
| Mendekati +1 | Jika yang satu naik, yang lain cenderung naik |
| Mendekati 0 | Tidak ada hubungan garis lurus yang jelas |
| Mendekati -1 | Jika yang satu naik, yang lain cenderung turun |

Tanda plus dan minus menunjukkan **arah**, bukan kekuatan. Jadi -0,7 lebih kuat daripada +0,3.

| Widget | Pertanyaan yang dijawab |
|---|---|
| **Correlations** | Pasangan mana yang paling berhubungan? |
| **Scatter Plot** | Seperti apa bentuk hubungannya? |
| **Heat Map** | Bagaimana pola nilai di banyak kolom sekaligus? |

!!! warning "Korelasi bukan sebab-akibat"
    Penjualan es dan pemakaian kipas angin bisa naik bersama karena cuaca panas, bukan karena yang satu menyebabkan yang lain.

## Dataset

**Housing** berisi data 506 wilayah di Boston, dari penelitian yang terbit tahun 1978. Setiap baris adalah satu wilayah, bukan satu rumah. Ada 13 feature dan semuanya numerik.

| Kolom | Arti |
|---|---|
| `MEDV` (target) | Harga tengah (median) rumah, dalam ribuan dolar |
| `RM` | Rata-rata jumlah kamar per rumah |
| `LSTAT` | Persentase penduduk berstatus ekonomi rendah |
| `RAD`, `TAX` | Akses ke jalan raya utama dan tarif pajak properti |

!!! note "Pakai hanya untuk belajar"
    Data ini sudah lama, dan kolom `B` dihitung dari proporsi penduduk kulit hitam. Jangan memakainya untuk keputusan nyata.

Bagian C dan D memakai **Iris**, yang sudah Anda kenal sejak Bab 3.

## Langkah praktik

### A. Mencari hubungan terkuat

1. Tambahkan widget **File** dan ganti namanya menjadi `Data Rumah`. Pilih `housing.tab`.

    <figure markdown="span">
      [![Widget File memuat housing.tab: 506 instances, 13 features, dan target numerik MEDV](../assets/images/bab-12/01-widget-file.png)](../assets/images/bab-12/01-widget-file.png)
      <figcaption>Gambar 12.1. Dataset Housing di widget File</figcaption>
    </figure>

2. Hubungkan **Data Rumah** ke **Correlations** dan buka jendelanya. Pastikan pilihan di bawah **Pearson correlation** adalah `MEDV`.

    <figure markdown="span">
      [![Correlations untuk MEDV: LSTAT -0.738 di urutan pertama dan RM +0.695 di urutan kedua](../assets/images/bab-12/02-korelasi.png)](../assets/images/bab-12/02-korelasi.png)
      <figcaption>Gambar 12.2. Kolom yang paling berkorelasi dengan MEDV</figcaption>
    </figure>

    Pasangan diurutkan dari yang terkuat, tanpa melihat tandanya. Yang teratas adalah `LSTAT` (-0,738), lalu `RM` (+0,695).

### B. Melihat bentuk hubungannya

1. Hubungkan **Data Rumah** ke **Scatter Plot**. Lalu hubungkan juga **Correlations** ke **Scatter Plot**.

2. Klik dua kali garis antara **Correlations** dan **Scatter Plot**. Di **Edit Links**, klik **Clear All**, tarik garis dari **Features** ke **Features**, lalu klik **OK**.

    Sekarang **Scatter Plot** menampilkan pasangan yang Anda pilih di **Correlations**. Karena itu, pilihan sumbunya menjadi abu-abu.

3. Pilih baris `LSTAT : MEDV` di **Correlations**. Di **Scatter Plot**, ubah **Color** menjadi **(Same color)**, lalu gulir panel kiri ke bawah dan centang **Show regression line**.

    <figure markdown="span">
      [![Scatter Plot LSTAT dan MEDV dengan garis regresi menurun, r = -0.74](../assets/images/bab-12/03-scatter-lstat.png)](../assets/images/bab-12/03-scatter-lstat.png)
      <figcaption>Gambar 12.3. Harga rumah turun saat LSTAT naik</figcaption>
    </figure>

    Setiap titik adalah satu wilayah. Garisnya menurun, tetapi titiknya **melengkung**: harga turun cepat di awal, lalu melandai.

4. Pilih baris `MEDV : RM` di **Correlations**.

    <figure markdown="span">
      [![Scatter Plot MEDV dan RM dengan garis regresi menaik, r = 0.70](../assets/images/bab-12/04-scatter-rm.png)](../assets/images/bab-12/04-scatter-rm.png)
      <figcaption>Gambar 12.4. Rumah dengan lebih banyak kamar cenderung lebih mahal</figcaption>
    </figure>

    Kali ini garisnya menaik. Titik yang berjajar di tepi kanan adalah 16 wilayah dengan `MEDV` tepat 50, nilai tertinggi di data ini. Harga aslinya kemungkinan lebih tinggi, tetapi dicatat paling banyak 50.

### C. Memeriksa kelompok yang tersembunyi

1. Tambahkan **File** kedua bernama `Data Iris` dan pilih `iris.tab`. Hubungkan ke **Scatter Plot** baru bernama `Scatter Plot Iris`. Pilih `petal length` di **Axis x**, `sepal width` di **Axis y**, dan **(Same color)** di **Color**. Centang **Show regression line**.

    <figure markdown="span">
      [![Scatter Plot petal length dan sepal width tanpa warna, dengan garis regresi menurun, r = -0.42](../assets/images/bab-12/05-iris-gabungan.png)](../assets/images/bab-12/05-iris-gabungan.png)
      <figcaption>Gambar 12.5. Semua bunga digabung: hubungannya tampak negatif</figcaption>
    </figure>

    Hubungannya tampak negatif: r = -0,42.

2. Ubah **Color** menjadi `iris`.

    <figure markdown="span">
      [![Scatter Plot yang sama diwarnai menurut spesies; garis setiap spesies menaik](../assets/images/bab-12/06-iris-spesies.png)](../assets/images/bab-12/06-iris-spesies.png)
      <figcaption>Gambar 12.6. Dipisah per spesies: hubungannya positif</figcaption>
    </figure>

    Setelah dipisah, r setiap spesies justru **positif**: 0,18 (setosa), 0,56 (versicolor), dan 0,40 (virginica). Garis hitam adalah garis semua data.

### D. Melihat banyak kolom sekaligus

1. Hubungkan **Data Iris** ke **Heat Map**. Di **Split By**, ubah **Rows** menjadi `iris`.

    <figure markdown="span">
      [![Heat Map Iris dengan baris dibagi menurut spesies; petal length dan petal width paling gelap pada setosa](../assets/images/bab-12/07-heat-map.png)](../assets/images/bab-12/07-heat-map.png)
      <figcaption>Gambar 12.7. Heat Map Iris yang dibagi menurut spesies</figcaption>
    </figure>

    Setiap baris tipis adalah satu bunga. Biru tua berarti nilai kecil, kuning berarti nilai besar. `petal length` dan `petal width` jelas lebih kecil pada setosa.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas: Data Rumah ke Correlations dan Scatter Plot, Data Iris ke Scatter Plot Iris dan Heat Map](../assets/images/bab-12/08-kanvas-akhir.png)](../assets/images/bab-12/08-kanvas-akhir.png)
  <figcaption>Gambar 12.8. Workflow akhir</figcaption>
</figure>

## Membaca hasil

**Lihat angka dan grafiknya.** Angka r hanya menggambarkan hubungan garis lurus. Lengkungan di Gambar 12.3 dan batas 50 di Gambar 12.4 hanya terlihat di grafik.

**Kelompok bisa membalik kesimpulan.** Gambar 12.5 dan 12.6 memakai data yang sama, tetapi arah hubungannya berlawanan. Gejala ini disebut **paradoks Simpson**. Warnai titik menurut kelompok sebelum menyimpulkan.

**Pearson atau Spearman?** **Pearson correlation** mengukur hubungan garis lurus. **Spearman correlation** memakai urutan nilai, sehingga cocok untuk hubungan yang melengkung tetapi searah.

**Heat Map menampilkan nilai, bukan korelasi.** Warnanya memakai satu skala untuk semua kolom, jadi pakailah pada kolom yang satuannya sama.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Memilih baris di **Correlations** tidak mengubah **Scatter Plot** | Yang terhubung bukan **Features** | Ulangi langkah B.2 |
| **Axis x** dan **Axis y** tidak bisa diubah | Sumbunya diatur oleh **Correlations** | Hapus sambungan **Features** jika ingin memilih sendiri |
| Muncul beberapa garis regresi | **Color** berisi kolom kategorikal | Pilih **(Same color)** jika hanya perlu satu garis |
| **Heat Map** hampir semuanya biru | Satuan kolomnya sangat berbeda | Samakan skalanya dulu (dibahas di Bab 17) |
| **At least two numeric features are needed.** | Data hanya punya satu atau tidak punya kolom numerik | Pakai data dengan minimal dua kolom numerik |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Di **Correlations** untuk Housing, ubah `MEDV` menjadi **(All combinations)**. Pasangan apa yang paling kuat?

    ??? success "Lihat jawaban"
        `RAD` dan `TAX`, dengan r = +0,910. Keduanya membawa informasi yang mirip.

2. Pilih lagi `MEDV`, lalu ganti ke **Spearman correlation**. Berapa nilai `LSTAT`, dan mengapa berubah?

    ??? success "Lihat jawaban"
        Menjadi -0,853, lebih kuat dari Pearson (-0,738). Hubungannya melengkung tetapi terus menurun, sehingga lebih cocok diukur dengan urutan.

3. Pasangan kolom apa yang paling berkorelasi di Iris?

    ??? success "Lihat jawaban"
        `petal length` dan `petal width`, dengan r = +0,963.

4. Hubungkan **Data Rumah** ke **Heat Map**. Mengapa hampir semuanya biru?

    ??? success "Lihat jawaban"
        Satu skala warna dipakai dari 0 sampai 711. Nilai `TAX` dan `B` mencapai ratusan, sehingga kolom lain yang nilainya kecil tampak sama-sama biru.

## Ringkasan

- **Correlations** mengurutkan pasangan kolom; **Scatter Plot** menunjukkan bentuk hubungannya.
- Tanda r menunjukkan arah. Kekuatannya dilihat dari jaraknya ke 0.
- Korelasi bukan bukti sebab-akibat, dan bisa berbalik jika datanya dikelompokkan.
- Pakai **Heat Map** pada kolom dengan satuan yang sama.

Unduh berkas ini, lalu buka di Orange lewat **File > Open** untuk mencocokkan hasil Anda.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-12-hubungan-numerik.ows){ .md-button .md-button--primary download="bab-12-hubungan-numerik.ows" }

**Bab berikutnya:** [Bab 13: Hubungan Kategorikal](bab-13-hubungan-kategorikal.md).
