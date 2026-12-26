# Bab 17: Transformasi Data

**Tingkat:** Menengah · **Prasyarat:** [Bab 16](bab-16-pembersihan.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Data yang sudah bersih belum tentu berbentuk pas untuk dianalisis. Ada metode yang hanya menerima angka, dan ada yang terganggu jika skala kolomnya jauh berbeda. Di bab ini Anda mengubah bentuk data dengan **Discretize**, **Continuize**, dan **Preprocess**.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- mengubah angka menjadi kelompok
- mengubah kategori menjadi angka
- menyamakan skala kolom numerik
- merangkai beberapa langkah dalam satu widget

## Konsep singkat

| Transformasi | Contoh | Widget |
|---|---|---|
| **Diskretisasi:** angka menjadi kelompok | Umur 63 menjadi `≥ 60` | **Discretize** |
| **Kontinuisasi:** kategori menjadi angka | `male` menjadi 1 | **Continuize** |
| **Normalisasi:** skala angka disamakan | Kolesterol 126–564 menjadi 0–1 | **Continuize** |
| Beberapa langkah berurutan | Isi nilai kosong, lalu normalisasi | **Preprocess** |

**Mengapa skala penting?** Beberapa metode membandingkan baris berdasarkan jaraknya. Selisih kolesterol bisa mencapai ratusan, sedangkan `ST by exercise` hanya berkisar 0 sampai 6,2. Tanpa normalisasi, kolesterol lebih menentukan jarak hanya karena angkanya besar.

## Dataset

**Heart Disease** berisi 303 pasien dengan 13 fitur: 6 numerik dan 7 kategorikal. Targetnya `diameter narrowing` (1 = ada penyempitan pembuluh, 0 = tidak). Dataset ini masih memiliki 6 nilai kosong, seperti yang dibahas di Bab 16.

## Langkah praktik

### A. Mengubah umur menjadi kelompok

1. Tambahkan widget **File** bernama `Data Jantung` dan pilih `heart_disease.tab`. Hubungkan ke **Discretize**.

2. Klik `age`, pilih **Custom**, lalu ketik `45, 60` dan tekan Enter.

    <figure markdown="span">
      [![Discretize: kolom age memakai Custom dengan batas 45 dan 60](../assets/images/bab-17/01-discretize.png)](../assets/images/bab-17/01-discretize.png)
      <figcaption>Gambar 17.1. Membagi umur menjadi tiga kelompok</figcaption>
    </figure>

    Dua batas menghasilkan tiga kelompok. Kolom lain tetap berupa angka karena mengikuti **General preset: keep**.

3. Hubungkan **Discretize** ke **Distributions** bernama `Kelompok Umur`, lalu pilih `age`.

    <figure markdown="span">
      [![Distributions umur dalam tiga kelompok, dibagi menurut diameter narrowing](../assets/images/bab-17/02-kelompok-umur.png)](../assets/images/bab-17/02-kelompok-umur.png)
      <figcaption>Gambar 17.2. Penyempitan pembuluh menurut kelompok umur</figcaption>
    </figure>

    Bagian yang mengalami penyempitan naik menurut umur: 25% di bawah 45 tahun, 46% di kelompok tengah, dan 58% mulai umur 60. Umur tepat 45 masuk `45 - 60`, dan umur tepat 60 masuk `≥ 60`.

### B. Mengubah kategori menjadi angka

1. Hubungkan **Data Jantung** ke **Continuize**. Di **Categorical Variables**, pastikan **General preset** terpilih, lalu pilih **One-hot encoding**.

    <figure markdown="span">
      [![Continuize dengan One-hot encoding untuk semua kolom kategorikal](../assets/images/bab-17/03-one-hot.png)](../assets/images/bab-17/03-one-hot.png)
      <figcaption>Gambar 17.3. Mengubah kategori menjadi kolom 0 dan 1</figcaption>
    </figure>

2. Hubungkan **Continuize** ke **Data Table** bernama `Hasil Continuize`. Geser ke kolom `chest pain`.

    <figure markdown="span">
      [![Data Table berisi kolom chest pain=asymptomatic, chest pain=atypical ang, dan seterusnya, dengan nilai 0 atau 1](../assets/images/bab-17/04-hasil-continuize.png)](../assets/images/bab-17/04-hasil-continuize.png)
      <figcaption>Gambar 17.4. Satu kolom per kategori</figcaption>
    </figure>

    Satu kolom `chest pain` menjadi empat kolom, satu untuk setiap kategori. Nilai 1 menandai kategori pasien itu. Jumlah fitur bertambah dari 13 menjadi 25.

### C. Menyamakan skala

1. Kembali ke **Continuize**. Di **Numeric Variables**, klik **General preset**, lalu pilih **Normalize to interval [0, 1]**.

    <figure markdown="span">
      [![Continuize dengan Normalize to interval 0 sampai 1 untuk semua kolom numerik](../assets/images/bab-17/05-normalize.png)](../assets/images/bab-17/05-normalize.png)
      <figcaption>Gambar 17.5. Menyamakan skala kolom numerik</figcaption>
    </figure>

2. Hubungkan **Continuize** ke **Column Statistics** bernama `Statistik`.

    <figure markdown="span">
      [![Column Statistics: Min 0 dan Max 1 di setiap kolom yang tampak](../assets/images/bab-17/06-statistik.png)](../assets/images/bab-17/06-statistik.png)
      <figcaption>Gambar 17.6. Semua kolom kini berada di antara 0 dan 1</figcaption>
    </figure>

    Nilai terkecil setiap kolom menjadi 0 dan yang terbesar menjadi 1. Rata-rata kolesterol, yang semula 246,69, menjadi 0,28.

### D. Merangkai langkah dengan Preprocess

1. Hubungkan **Data Jantung** ke **Preprocess**. Klik dua kali **Impute Missing Values**, lalu klik dua kali **Normalize Features**.

    <figure markdown="span">
      [![Preprocess berisi Impute Missing Values dan Normalize Features](../assets/images/bab-17/07-preprocess.png)](../assets/images/bab-17/07-preprocess.png)
      <figcaption>Gambar 17.7. Dua langkah yang dirangkai di Preprocess</figcaption>
    </figure>

    Langkah dijalankan dari atas ke bawah. Pengaturan bawaannya adalah **Average/Most frequent** dan **Standardize to μ=0, σ²=1**.

2. Hubungkan **Preprocess** ke **Data Table** bernama `Hasil Preprocess`.

    <figure markdown="span">
      [![Data Table tanpa nilai kosong; umur dan kolom numerik lain sudah distandarkan](../assets/images/bab-17/08-hasil-preprocess.png)](../assets/images/bab-17/08-hasil-preprocess.png)
      <figcaption>Gambar 17.8. Data setelah melewati Preprocess</figcaption>
    </figure>

    Tulisan **no missing data** menunjukkan semua nilai kosong sudah terisi. Umur 63 di baris pertama menjadi 0,949, artinya sekitar 0,95 simpangan baku di atas rata-rata.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir: Data Jantung ke Discretize, Continuize, dan Preprocess beserta tampilan hasilnya](../assets/images/bab-17/09-kanvas-akhir.png)](../assets/images/bab-17/09-kanvas-akhir.png)
  <figcaption>Gambar 17.9. Workflow akhir</figcaption>
</figure>

## Membaca hasil

**Memilih cara normalisasi**

| Pilihan | Hasil | Cocok jika |
|---|---|---|
| **Normalize to interval [0, 1]** | Nilai antara 0 dan 1 | Batas nilainya jelas dan tidak ada pencilan besar |
| **Standardize to μ=0, σ²=1** | Rata-rata 0, simpangan baku 1 | Pilihan umum untuk banyak metode |

**Diskretisasi membuang rincian.** Setelah dikelompokkan, pasien berumur 46 dan 59 tahun dianggap sama. Pakai jika kelompoknya memang bermakna atau metodenya membutuhkan kategori.

**Mengapa memakai Preprocess?** **Preprocess** juga punya keluaran **Preprocessor**, yaitu resep langkahnya tanpa data. Resep ini bisa diberikan ke model supaya langkah yang sama dihitung hanya dari data latih. Alasannya dibahas di Bab 20.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Hanya satu kolom yang berubah | Kolom itu yang terpilih, bukan **General preset** | Klik **General preset**, lalu pilih caranya |
| Kolom menjadi sangat banyak | **One-hot encoding** pada kolom dengan banyak kategori | Gabungkan kategori yang jarang di **Edit Domain** |
| Kelompok umur tidak sesuai | Batas di **Custom** salah ketik | Tulis angka berurutan, dipisah koma |
| Hampir semua nilai berkumpul di dekat 0 | Ada pencilan besar saat memakai rentang 0 sampai 1 | Coba **Standardize to μ=0, σ²=1** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di **Discretize**, ubah `age` menjadi **Equal frequency, intervals** dengan nilai 3. Di mana batasnya, dan berapa isi setiap kelompok?

    ??? success "Lihat jawaban"
        Batasnya 51,5 dan 58,5. Isinya 106, 92, dan 105 orang. Jumlahnya tidak persis sama karena pasien dengan umur yang sama tidak bisa dipisah.

2. Di **Continuize**, ubah **One-hot encoding** menjadi **First value as base**. Berapa jumlah fiturnya, dan kolom `chest pain` mana yang hilang?

    ??? success "Lihat jawaban"
        18 fitur. Kolom `chest pain=asymptomatic` hilang karena menjadi kategori dasar: jika tiga kolom lainnya 0, berarti pasien itu `asymptomatic`.

3. Setelah dinormalisasi ke 0 sampai 1, hanya 8 dari 303 pasien yang nilai kolesterolnya di atas 0,5. Mengapa?

    ??? success "Lihat jawaban"
        Karena satu pencilan bernilai 564 menjadi angka 1. Nilai pasien lain terdesak ke bagian bawah rentang.

4. Sebuah kolom berisi ukuran baju S, M, dan L. Pilihan mana di **Continuize** yang mempertahankan urutannya?

    ??? success "Lihat jawaban"
        **Treat as ordinal**, yang mengubahnya menjadi 0, 1, dan 2. Pastikan urutan kategorinya sudah benar di **Edit Domain**.

## Ringkasan

- **Discretize** mengubah angka menjadi kelompok.
- **Continuize** mengubah kategori menjadi angka dan menyamakan skala.
- Normalisasi mencegah kolom berangka besar mendominasi.
- **Preprocess** merangkai beberapa langkah secara berurutan.

Unduh berkas ini, lalu buka di Orange lewat **File > Open** untuk mencocokkan hasil Anda.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-17-transformasi.ows){ .md-button .md-button--primary download="bab-17-transformasi.ows" }

**Bab berikutnya:** [Bab 18: Rekayasa Fitur](bab-18-rekayasa-fitur.md).
