# Bab 16: Pembersihan Data

**Tingkat:** Menengah · **Prasyarat:** [Bab 15](../03-visualisasi/bab-15-eksplorasi-interaktif.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Data nyata jarang langsung siap dipakai: ada nilai yang kosong, angka yang janggal, dan nama yang sulit dibaca. Di bab ini Anda membersihkannya dengan **Impute**, **Outliers**, **Edit Domain**, dan **Purge Domain**.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- menemukan dan mengisi nilai kosong dengan cara yang masuk akal
- mencari pencilan dan memutuskan apa yang perlu dilakukan
- mengganti nama kolom dan kategori
- membuang kategori yang tidak lagi terpakai

## Konsep singkat

| Masalah | Contoh | Widget |
|---|---|---|
| **Nilai kosong** (*missing value*) | Hasil tes pasien tidak tercatat | **Impute** |
| **Pencilan** (*outlier*): baris yang sangat berbeda dari yang lain | Kolesterol 564 | **Outliers** |
| Nama tidak jelas | Kategori `0` dan `1` | **Edit Domain** |
| Kategori tanpa anggota | Sisa setelah baris disaring | **Purge Domain** |

Mengisi nilai kosong disebut **imputasi**. Nilai isiannya adalah tebakan, bukan hasil pengukuran, jadi catat cara yang Anda pakai.

## Dataset

**Heart Disease** berisi 303 pasien. Yang dibahas di bab ini:

- `major vessels colored`: jumlah pembuluh besar yang terlihat saat pemeriksaan, 0 sampai 3
- `thal`: hasil pemeriksaan jantung, terdiri dari tiga kategori
- `cholesterol`: kadar kolesterol
- `chest pain`: jenis nyeri dada
- target `diameter narrowing`: 1 = ada penyempitan pembuluh, 0 = tidak

## Langkah praktik

### A. Mengisi nilai kosong

1. Tambahkan widget **File** bernama `Data Jantung` dan pilih `heart_disease.tab`. Hubungkan ke **Column Statistics**. Klik judul kolom **Missing** sampai angka terbesar berada di atas.

    <figure markdown="span">
      [![Column Statistics terurut menurut Missing: major vessels colored 4 dan thal 2](../assets/images/bab-16/01-missing.png)](../assets/images/bab-16/01-missing.png)
      <figcaption>Gambar 16.1. Kolom yang punya nilai kosong</figcaption>
    </figure>

    Ada 6 nilai kosong: 4 di `major vessels colored` dan 2 di `thal`.

2. Hubungkan **Data Jantung** ke **Impute**. Di **Default Method**, pilih **Average/Most frequent**.

    Kolom numerik diisi rata-rata, dan kolom kategorikal diisi kategori yang paling sering muncul. Untuk `thal`, isinya menjadi `normal`.

3. Di daftar **Individual Attribute Settings**, klik `major vessels colored`. Pilih **Fixed value** dan biarkan nilainya 0.

    <figure markdown="span">
      [![Impute dengan Default Method Average/Most frequent dan major vessels colored diisi nilai tetap 0](../assets/images/bab-16/02-impute.png)](../assets/images/bab-16/02-impute.png)
      <figcaption>Gambar 16.2. Mengatur cara mengisi nilai kosong</figcaption>
    </figure>

    Rata-rata kolom ini 0,67, padahal jumlah pembuluh harus bilangan bulat. Karena itu dipakai 0, yaitu median dan nilai yang paling sering muncul.

### B. Mencari pencilan

1. Hubungkan **Impute** ke **Outliers** dan buka jendelanya. Biarkan pengaturan bawaannya.

    <figure markdown="span">
      [![Outliers dengan metode Local Outlier Factor; 278 baris wajar dan 25 pencilan](../assets/images/bab-16/03-outliers.png)](../assets/images/bab-16/03-outliers.png)
      <figcaption>Gambar 16.3. Hasil pencarian pencilan</figcaption>
    </figure>

    **Local Outlier Factor** membandingkan setiap baris dengan 20 baris terdekatnya. **Contamination** 10% berarti Anda memperkirakan sekitar 10% data adalah pencilan. Hasilnya 278 baris wajar dan 25 pencilan.

2. Hubungkan **Impute** ke **Scatter Plot** bernama `Pencilan`. Lalu hubungkan **Outliers** ke `Pencilan`. Di **Edit Links** yang terbuka, klik **Clear All**, tarik garis dari **Outliers** ke **Data Subset**, lalu klik **OK**.

    <figure markdown="span">
      [![Edit Links: keluaran Outliers terhubung ke Data Subset](../assets/images/bab-16/04-edit-links.png)](../assets/images/bab-16/04-edit-links.png)
      <figcaption>Gambar 16.4. Menghubungkan Outliers ke Data Subset</figcaption>
    </figure>

3. Buka `Pencilan`. Pilih `age` di **Axis x** dan `cholesterol` di **Axis y**.

    <figure markdown="span">
      [![Scatter Plot age dan cholesterol; 25 pencilan tampil sebagai titik penuh, salah satunya cholesterol 564](../assets/images/bab-16/05-pencilan.png)](../assets/images/bab-16/05-pencilan.png)
      <figcaption>Gambar 16.5. Letak pencilan di antara semua data</figcaption>
    </figure>

    Titik penuh adalah pencilan. Yang paling jauh berumur 67 tahun dengan kolesterol 564. Sebagian pencilan berada di tengah grafik, karena **Outliers** menilai semua kolom, bukan hanya dua kolom ini.

!!! warning "Jangan langsung menghapus pencilan"
    Pencilan bisa berupa salah ketik, tetapi bisa juga pasien yang memang tidak biasa. Periksa barisnya dulu. Di bab ini semua baris dipertahankan.

### C. Mengganti nama yang sulit dibaca

1. Hubungkan **Impute** ke **Edit Domain**. Klik `diameter narrowing`, lalu ubah **Name** menjadi `penyempitan`.

2. Di **Values**, klik dua kali `0` dan ubah menjadi `tidak`. Ubah juga `1` menjadi `ya`. Klik **Apply**.

    <figure markdown="span">
      [![Edit Domain: diameter narrowing menjadi penyempitan, nilai 0 menjadi tidak dan 1 menjadi ya](../assets/images/bab-16/06-edit-domain.png)](../assets/images/bab-16/06-edit-domain.png)
      <figcaption>Gambar 16.6. Mengganti nama kolom dan kategori</figcaption>
    </figure>

    Nama di daftar kiri menunjukkan perubahannya. Tanpa **Apply**, perubahan tidak dikirim ke widget berikutnya.

### D. Membuang kategori kosong

1. Hubungkan **Edit Domain** ke **Select Rows**. Buat syarat `chest pain` **is not** `asymptomatic`.

    <figure markdown="span">
      [![Select Rows dengan syarat chest pain is not asymptomatic; 159 baris cocok](../assets/images/bab-16/07-select-rows.png)](../assets/images/bab-16/07-select-rows.png)
      <figcaption>Gambar 16.7. Membuang satu kelompok pasien</figcaption>
    </figure>

    Tersisa 159 dari 303 pasien.

2. Hubungkan **Select Rows** ke **Distributions** bernama `Sebelum` dan pilih `chest pain`.

    <figure markdown="span">
      [![Distributions chest pain: kategori asymptomatic masih punya tempat tetapi tidak berbatang](../assets/images/bab-16/08-sebelum.png)](../assets/images/bab-16/08-sebelum.png)
      <figcaption>Gambar 16.8. Kategori kosong masih tampil</figcaption>
    </figure>

    Semua pasien `asymptomatic` sudah dibuang, tetapi kategorinya masih tercatat sehingga menyisakan tempat kosong.

3. Hubungkan **Select Rows** ke **Purge Domain** dan buka jendelanya.

    <figure markdown="span">
      [![Purge Domain menampilkan Sorted: 3, reduced: 1, removed: 0 pada Features](../assets/images/bab-16/09-purge.png)](../assets/images/bab-16/09-purge.png)
      <figcaption>Gambar 16.9. Ringkasan perubahan di Purge Domain</figcaption>
    </figure>

    Di bagian **Features**, **reduced: 1** berarti satu kolom kehilangan kategori yang tidak terpakai.

4. Hubungkan **Purge Domain** ke **Distributions** bernama `Sesudah` dan pilih `chest pain`.

    <figure markdown="span">
      [![Distributions chest pain setelah Purge Domain: hanya tiga kategori](../assets/images/bab-16/10-sesudah.png)](../assets/images/bab-16/10-sesudah.png)
      <figcaption>Gambar 16.10. Kategori kosong sudah hilang</figcaption>
    </figure>

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir: Data Jantung ke Column Statistics dan Impute, lalu ke Outliers, Pencilan, Edit Domain, Select Rows, Purge Domain, Sebelum, dan Sesudah](../assets/images/bab-16/11-kanvas-akhir.png)](../assets/images/bab-16/11-kanvas-akhir.png)
  <figcaption>Gambar 16.11. Workflow akhir</figcaption>
</figure>

## Membaca hasil

**Pilih cara mengisi sesuai arti kolomnya.** Beberapa pilihan di **Impute**:

| Pilihan | Cocok jika | Kekurangan |
|---|---|---|
| **Average/Most frequent** | Nilai kosongnya sedikit | Sebaran data menyempit |
| **As a distinct value** | Kekosongan itu sendiri punya arti | Menambah kategori atau kolom |
| **Model-based imputer (simple tree)** | Kolom lain bisa membantu menebak | Lebih lambat |
| **Remove instances with unknown values** | Data banyak dan yang kosong sedikit | Kehilangan baris |

**Pencilan bergantung pada pengaturannya.** Jika **Contamination** diubah, jumlah pencilan ikut berubah. Kolom berangka besar seperti `cholesterol` juga lebih berpengaruh pada jarak. Cara menyamakan skala dibahas di Bab 17.

**Purge Domain juga mengurutkan kategori.** **Sorted: 3** berarti urutan kategori di tiga kolom berubah menjadi menurut abjad. Hapus centang **Sort categorical feature values** jika urutannya bermakna.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Nilai kosong masih ada | **Default Method** masih **Don't impute** | Pilih cara mengisi yang lain |
| Nama baru tidak muncul | **Apply** di **Edit Domain** belum diklik | Klik **Apply** |
| Hampir semua titik disorot | Yang terhubung **Inliers** | Klik dua kali garisnya dan pilih **Outliers** |
| Kategori kosong masih tampil | Grafik terhubung ke **Select Rows** | Hubungkan ke **Purge Domain** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di **Impute**, pilih **Remove instances with unknown values** sebagai **Default Method**, lalu pilih **Default (above)** untuk `major vessels colored`. Berapa baris yang tersisa?

    ??? success "Lihat jawaban"
        297 baris. Enam nilai kosong itu ada di enam pasien yang berbeda.

2. Di **Outliers**, ubah **Contamination** menjadi 5%. Berapa pencilan yang ditemukan? Apakah pasien dengan kolesterol 564 masih termasuk?

    ??? success "Lihat jawaban"
        12 pencilan, dan pasien itu masih termasuk.

3. Di **Select Rows**, ubah syaratnya menjadi `chest pain` **is** `asymptomatic`. Apa yang berubah di **Purge Domain**, dan mengapa?

    ??? success "Lihat jawaban"
        Bagian **Features** menampilkan **removed: 1**. Semua 144 baris berisi `asymptomatic`, jadi kolom `chest pain` tidak lagi membedakan apa pun dan dibuang.

4. Sebuah data penjualan punya kolom `diskon` yang kosong jika tidak ada diskon. Bagaimana sebaiknya nilai kosong itu diisi?

    ??? success "Lihat jawaban"
        Dengan **Fixed value** 0. Kosong di sini berarti "tidak ada diskon", jadi rata-rata akan memberi kesan keliru.

## Ringkasan

- **Impute** mengisi nilai kosong, dan setiap kolom bisa memakai cara sendiri.
- **Outliers** menandai baris yang tidak biasa. Keputusan membuangnya tetap di tangan Anda.
- **Edit Domain** mengganti nama kolom dan kategori.
- **Purge Domain** membuang kategori dan kolom yang tidak lagi berguna.

Unduh berkas ini, lalu buka di Orange lewat **File > Open** untuk mencocokkan hasil Anda.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-16-pembersihan.ows){ .md-button .md-button--primary download="bab-16-pembersihan.ows" }

**Bab berikutnya:** [Bab 17: Transformasi Data](bab-17-transformasi.md).
