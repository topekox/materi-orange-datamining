# Bab 7: Memeriksa Data

**Tingkat:** Pemula · **Prasyarat:** [Bab 6](bab-06-tipe-dan-peran-variabel.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Data jarang datang dalam keadaan sempurna. Ada nilai yang kosong, angka yang janggal, atau kolom yang hampir semua isinya sama. Di bab ini Anda memeriksa data dengan tiga widget, sebelum membuat grafik atau model.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- melihat ukuran, tipe kolom, dan jumlah nilai kosong dengan **Data Info**
- mengurutkan data dan menemukan nilai kosong di **Data Table**
- membaca ringkasan setiap kolom di **Column Statistics**
- menemukan nilai yang mencolok dan menentukan tindak lanjutnya

## Konsep singkat

### Tiga widget, tiga sudut pandang

| Widget | Menjawab pertanyaan |
|---|---|
| **Data Info** | Seberapa besar datanya, dan apa saja isinya? |
| **Data Table** | Seperti apa baris-barisnya? |
| **Column Statistics** | Bagaimana sebaran nilai di setiap kolom? |

### Istilah statistik yang dipakai

| Istilah di Orange | Arti |
|---|---|
| **Mean** | Rata-rata |
| **Median** | Nilai tengah setelah data diurutkan |
| **Mode** | Nilai yang paling sering muncul |
| **Dispersion** | Seberapa beragam nilainya. Makin besar, makin beragam |
| **Min.** dan **Max.** | Nilai terkecil dan terbesar |
| **Missing** | Jumlah dan persentase nilai kosong |

Nilai yang jauh berbeda dari kebanyakan nilai lain disebut **pencilan** (*outlier*). Pencilan bisa berupa salah ketik, bisa juga kejadian langka yang benar-benar terjadi.

## Dataset

**Heart Disease** adalah dataset bawaan Orange berisi pemeriksaan 303 pasien. Ada 13 feature dan 1 target. Beberapa kolom yang penting di bab ini:

| Kolom | Tipe | Isi |
|---|---|---|
| `diameter narrowing` | kategorikal, target | 1 = ada penyempitan pembuluh jantung, 0 = tidak |
| `age` | numerik | Umur pasien |
| `rest SBP` | numerik | Tekanan darah sistolik saat istirahat |
| `cholesterol` | numerik | Kadar kolesterol |
| `chest pain` | kategorikal | Jenis nyeri dada, 4 pilihan |
| `major vessels colored` | numerik | Jumlah pembuluh utama yang terlihat saat pemeriksaan, 0 sampai 3 |
| `thal` | kategorikal | Hasil tes thalium, 3 pilihan |

## Langkah praktik

### A. Melihat baris dengan Data Table

1. Tambahkan widget **File** dan ganti namanya menjadi `Data Jantung`. Muat `heart_disease.tab` lewat **Browse documentation datasets**.

    <figure markdown="span">
      [![Widget File berisi heart_disease.tab dengan 303 baris dan 13 feature](../assets/images/bab-07/01-memuat-data-jantung.png)](../assets/images/bab-07/01-memuat-data-jantung.png)
      <figcaption>Gambar 7.1. Memuat dataset Heart Disease</figcaption>
    </figure>

2. Hubungkan **Data Jantung** ke **Data Table**, lalu buka tabelnya. Baca bagian **Info** lebih dulu.

    <figure markdown="span">
      [![Data Table dengan info 303 instances, 13 features, 0.2 % missing data, dan target dengan 2 nilai](../assets/images/bab-07/02-ringkasan-data-table.png)](../assets/images/bab-07/02-ringkasan-data-table.png)
      <figcaption>Gambar 7.2. Ringkasan data di bagian Info</figcaption>
    </figure>

    Tulisan **0.2 % missing data** berarti ada nilai yang kosong, tetapi belum terlihat di kolom mana. Jika judul kolom terpotong, seret batas kanannya untuk melebarkan.

3. Klik judul kolom `cholesterol` dua kali. Klik pertama mengurutkan dari yang terkecil, klik kedua dari yang terbesar.

    <figure markdown="span">
      [![Tabel terurut menurut kolesterol, baris teratas bernomor 153 dengan nilai 564](../assets/images/bab-07/03-kolesterol-terurut.png)](../assets/images/bab-07/03-kolesterol-terurut.png)
      <figcaption>Gambar 7.3. Kolesterol diurutkan dari yang terbesar</figcaption>
    </figure>

    Nilai tertinggi adalah 564, jauh di atas urutan kedua, yaitu 417. Nomor di kiri tetap nomor baris aslinya, sehingga Anda tahu nilai itu ada di baris 153.

4. Klik **Restore Original Order** untuk mengembalikan urutan semula.

5. Centang **Visualize numeric values**. Setiap angka mendapat garis yang panjangnya mengikuti nilainya.

    <figure markdown="span">
      [![Kolom numerik dengan garis biru untuk target 0 dan merah untuk target 1](../assets/images/bab-07/04-visualize-numeric.png)](../assets/images/bab-07/04-visualize-numeric.png)
      <figcaption>Gambar 7.4. Angka ditampilkan bersama garis</figcaption>
    </figure>

    Warnanya mengikuti target karena **Color by instance classes** aktif: biru untuk 0, merah untuk 1. Hapus centang **Visualize numeric values** sebelum melanjutkan.

6. Geser tabel ke kanan sampai kolom `major vessels colored`, lalu gulir ke baris 167.

    <figure markdown="span">
      [![Baris 167 berisi tanda tanya pada kolom major vessels colored](../assets/images/bab-07/05-nilai-kosong.png)](../assets/images/bab-07/05-nilai-kosong.png)
      <figcaption>Gambar 7.5. Tanda tanya di baris 167 berarti nilainya kosong</figcaption>
    </figure>

    Orange menampilkan nilai kosong sebagai **?**. Nilai kosong tidak sama dengan 0. Angka 0 berarti "tidak ada pembuluh yang terlihat", sedangkan **?** berarti "tidak diketahui".

    !!! tip "Menemukan nilai kosong dengan cepat"
        Klik judul kolomnya dua kali. Pada urutan terbesar ke terkecil, semua **?** berkumpul di atas.

### B. Melihat ringkasan dengan Data Info

1. Hubungkan **Data Jantung** ke **Data Info**, lalu buka jendelanya.

    <figure markdown="span">
      [![Data Info: 303 rows, 14 columns, 7 categorical, 6 numeric, 6 nilai kosong](../assets/images/bab-07/06-data-info.png)](../assets/images/bab-07/06-data-info.png)
      <figcaption>Gambar 7.6. Ringkasan data dan asal-usulnya</figcaption>
    </figure>

    **Missing data** menulis jumlah pastinya: 6 nilai kosong. Bagian **Additional attributes** berisi keterangan sumber data, dan hanya muncul jika berkasnya menyertakan keterangan itu.

### C. Memeriksa setiap kolom dengan Column Statistics

1. Hubungkan **Data Jantung** ke **Column Statistics**, lalu buka jendelanya. Setiap baris di sini mewakili satu **kolom** data.

    <figure markdown="span">
      [![Column Statistics menampilkan sebaran, mean, mode, median, dispersion, min, max, dan missing setiap kolom](../assets/images/bab-07/07-column-statistics.png)](../assets/images/bab-07/07-column-statistics.png)
      <figcaption>Gambar 7.7. Statistik setiap kolom</figcaption>
    </figure>

    Kolom kategorikal tidak memiliki **Mean**, **Median**, **Min.**, dan **Max.**, karena isinya bukan angka yang bisa dihitung.

2. Klik judul **Missing** dua kali. Kolom dengan nilai kosong terbanyak naik ke atas.

    <figure markdown="span">
      [![Baris teratas: major vessels colored dengan 4 nilai kosong dan thal dengan 2 nilai kosong](../assets/images/bab-07/08-urut-missing.png)](../assets/images/bab-07/08-urut-missing.png)
      <figcaption>Gambar 7.8. Kolom diurutkan menurut nilai kosong</figcaption>
    </figure>

    Keenam nilai kosong tadi ada di dua kolom: 4 di `major vessels colored` dan 2 di `thal`.

3. Klik baris `major vessels colored`. Tahan ++cmd++ (di Windows ++ctrl++), lalu klik baris `thal`.

    <figure markdown="span">
      [![Baris major vessels colored dan thal terpilih dan berwarna biru](../assets/images/bab-07/09-kolom-dipilih.png)](../assets/images/bab-07/09-kolom-dipilih.png)
      <figcaption>Gambar 7.9. Memilih dua kolom sekaligus</figcaption>
    </figure>

4. Hubungkan **Column Statistics** ke **Data Table** baru, ganti namanya menjadi `Kolom Terpilih`, lalu buka jendelanya.

    <figure markdown="span">
      [![Data Table berisi dua kolom saja dengan 1.0 % missing data](../assets/images/bab-07/10-tabel-kolom-terpilih.png)](../assets/images/bab-07/10-tabel-kolom-terpilih.png)
      <figcaption>Gambar 7.10. Hanya kolom terpilih yang dikirim</figcaption>
    </figure>

    Isinya tetap 303 baris, tetapi hanya dua kolom. Targetnya tidak ikut karena tidak dipilih.

5. Workflow Anda sekarang seperti ini:

    <figure markdown="span">
      [![Kanvas: Data Jantung terhubung ke Data Table, Data Info, dan Column Statistics; Column Statistics terhubung ke Kolom Terpilih](../assets/images/bab-07/11-kanvas-akhir.png)](../assets/images/bab-07/11-kanvas-akhir.png)
      <figcaption>Gambar 7.11. Workflow akhir</figcaption>
    </figure>

    Tulisan **Reduced Data → Data** berarti yang dikirim adalah data dengan kolom terpilih, bukan tabel statistiknya.

## Membaca hasil

**Nilai kosong.** Hanya 6 dari 3.939 nilai feature (303 baris × 13 kolom) yang kosong, atau 0,2%. Jumlah ini kecil, tetapi tetap perlu ditangani karena sebagian metode tidak menerima nilai kosong. Caranya dibahas di Bab 16.

**Kolesterol 564.** Nilai ini jauh dari median 241. Jangan langsung menghapusnya. Tanyakan dulu:

1. Apakah nilainya mungkin terjadi, atau mustahil seperti umur 250 tahun?
2. Bisakah dicocokkan dengan sumber datanya?
3. Apakah hasil analisis berubah banyak jika baris itu dikeluarkan?

**Mean dan median.** Jika keduanya berdekatan, sebarannya cenderung seimbang. Jika mean jauh lebih besar, ada nilai besar yang menariknya ke atas. Contohnya `ST by exercise`: mean 1,040, sedangkan median 0,8.

**Warna pada Distribution.** Warna menunjukkan target. Pada `thal` di Gambar 7.8, batang pertama (*normal*) sebagian besar biru, sedangkan batang kedua (*reversable defect*) sebagian besar merah. Perbedaan seperti ini adalah petunjuk awal bahwa kolom itu berguna untuk memprediksi target.

!!! note "Dispersion dihitung dengan dua cara"
    Untuk angka, **Dispersion** adalah simpangan baku dibagi rata-rata. Untuk kategori, yang dipakai adalah *entropy*, yaitu ukuran keberagaman pilihan. Jadi, bandingkan angka dengan angka dan kategori dengan kategori, jangan dicampur.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Urutan baris di **Data Table** berubah | Judul kolom terklik | Klik **Restore Original Order** |
| **Data Table** kedua kosong | Belum ada baris yang dipilih di **Column Statistics** | Pilih satu kolom atau lebih |
| Kolom teks tidak ada di **Column Statistics** | Widget ini tidak menampilkan kolom bertipe teks | Periksa kolom teks di **Data Table** |
| **Missing** menulis 0, padahal ada data yang tidak diisi | Nilai kosong ditulis sebagai angka, misalnya 0 atau 999 | Periksa **Min.** dan **Max.**, lalu cocokkan dengan keterangan data |
| **Mean** tampil untuk kode atau nomor identitas | Kolom kode bertipe numerik | Ubah tipenya, seperti di Bab 6 |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Di **Data Table**, berapa umur pasien termuda dan tertua, dan di baris berapa?

    ??? success "Lihat jawaban"
        Klik judul `age`. Yang termuda 29 tahun, di baris 133. Klik sekali lagi: yang tertua 77 tahun, di baris 162.

2. Di **Column Statistics**, urutkan menurut **Dispersion** dari yang terbesar. Kolom numerik mana yang teratas? Mengapa `chest pain` (1.2) ada di bawah `rest SBP` (0.13)?

    ??? success "Lihat jawaban"
        Yang teratas `major vessels colored`, 1.39. Orange mengurutkan kolom numerik dan kategorikal secara terpisah, karena **Dispersion** keduanya dihitung dengan cara berbeda.

3. Ganti data di **Data Jantung** menjadi `titanic.tab`. Menurut **Data Info**, berapa ukurannya, dan adakah nilai yang kosong?

    ??? success "Lihat jawaban"
        **Size** menulis **2201 rows, 4 columns**, dan **Missing data** menulis **none**. Tidak ada nilai kosong.

4. Ganti lagi menjadi `zoo.tab`. **Data Info** menulis 18 kolom, tetapi **Column Statistics** hanya menampilkan 17. Kolom apa yang hilang?

    ??? success "Lihat jawaban"
        Kolom `name`. Tipenya teks, dan **Column Statistics** tidak menampilkan kolom teks.

## Ringkasan

- Periksa data sebelum membuat grafik atau model.
- **Data Info** untuk gambaran umum, **Data Table** untuk baris, **Column Statistics** untuk kolom.
- Tanda **?** berarti nilai kosong, bukan nol.
- Urutkan **Missing** untuk menemukan kolom yang bermasalah.
- Pencilan perlu diperiksa, bukan langsung dihapus.

Buka berkas ini di Orange lewat **File > Open** untuk mencocokkan hasil Anda.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-07-memeriksa-data.ows){ .md-button .md-button--primary download="bab-07-memeriksa-data.ows" }

**Bab berikutnya:** [Bab 8: Memilih Data](bab-08-memilih-data.md).
