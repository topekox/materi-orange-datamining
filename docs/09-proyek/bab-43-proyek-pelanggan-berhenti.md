# Bab 43: Proyek 5, Pelanggan Berhenti

**Tingkat:** Mahir · **Prasyarat:** [Bab 24](../05-supervised-learning/bab-24-evaluasi-model.md), [Bab 25](../05-supervised-learning/bab-25-prediksi-data-baru.md), dan [Bab 39](bab-39-proyek-titanic.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Sebuah perusahaan telekomunikasi ingin menelepon pelanggan yang akan berhenti, sebelum mereka pergi. Waktu petugasnya terbatas: hanya 100 telepon. Siapa yang harus ditelepon lebih dulu?

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- membuang baris kembar sebelum membagi data
- memeriksa apakah kolom boleh dipakai untuk memprediksi
- mengurutkan pelanggan menurut risikonya
- mengukur manfaat model sesuai jumlah telepon yang tersedia

## Konsep singkat

**Churn** berarti pelanggan berhenti memakai layanan.

Di [Bab 41](bab-41-proyek-penyakit-jantung.md) kita memilih **ambang** peluang. Di sini cara berpikirnya lain: jumlah telepon sudah ditentukan. Jadi, kita **mengurutkan** semua pelanggan dari risiko tertinggi, lalu mengambil 100 teratas.

| Istilah | Arti |
|---|---|
| **P Rate** | Bagian pelanggan yang ditelepon, dari semua pelanggan |
| **TP Rate** | Bagian pelanggan berhenti yang berhasil dijangkau. Sama dengan **Recall** |
| **Kebocoran data** | Model memakai informasi yang belum ada saat prediksi dibuat |

## Dataset

**Iranian Churn**: 3.150 pelanggan perusahaan telekomunikasi di Iran. Satu baris mewakili satu pelanggan. Tidak ada nilai kosong.

| Kolom | Arti |
|---|---|
| `Gagal Telepon` | Jumlah panggilan yang gagal |
| `Keluhan` | Pernah mengeluh: `ada` atau `tidak` |
| `Lama Langganan` | Lama berlangganan dalam bulan |
| `Tingkat Biaya` | Tingkat biaya, makin besar makin mahal |
| `Detik Telepon`, `Jumlah Telepon`, `Jumlah SMS`, `Nomor Berbeda` | Pemakaian layanan |
| `Umur`, `Kelompok Umur` | Umur pelanggan dan kelompoknya (1 sampai 5) |
| `Paket` | `prabayar` atau `kontrak` |
| `Status` | `aktif` atau `tidak aktif` |
| `Nilai Pelanggan` | Nilai pelanggan yang dihitung perusahaan |
| `Berhenti` | **Target:** `ya` atau `tidak` |

[:material-download: Unduh pelanggan-berhenti.csv](../assets/datasets/pelanggan-berhenti.csv){ .md-button download="pelanggan-berhenti.csv" }

Sumber: *Iranian Churn* (2020). UCI Machine Learning Repository. [doi.org/10.24432/C5JW3Z](https://doi.org/10.24432/C5JW3Z). Lisensi [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Perubahan: nama kolom diterjemahkan, dan kode angka `Keluhan`, `Paket`, `Status`, serta `Berhenti` diganti dengan namanya. Angka lainnya tidak diubah.

## Langkah praktik

### A. Merumuskan masalah

- **Pertanyaan:** pelanggan mana yang paling mungkin berhenti?
- **Batasan:** hanya 100 pelanggan yang bisa ditelepon.
- **Ukuran keberhasilan:** berapa dari 100 orang itu yang memang akan berhenti.

### B. Menyiapkan data

1. Tambahkan widget **File** dan beri nama `Pelanggan`. Buka `pelanggan-berhenti.csv`. Ubah **Role** `Berhenti` menjadi **target**, lalu klik **Apply**.

    <figure markdown="span">
      [![Widget File dengan Berhenti sebagai target](../assets/images/bab-43/01-file.png)](../assets/images/bab-43/01-file.png)
      <figcaption>Gambar 43.1. Data pelanggan telekomunikasi</figcaption>
    </figure>

2. Hubungkan `Pelanggan` ke **Unique**. Biarkan semua kolom terpilih.

    <figure markdown="span">
      [![Unique: 3150 baris masuk dan 2850 keluar](../assets/images/bab-43/02-unique.png)](../assets/images/bab-43/02-unique.png)
      <figcaption>Gambar 43.2. Membuang baris kembar</figcaption>
    </figure>

    Dari 3.150 baris, tersisa 2.850. Ada 300 baris kembar yang dibuang. Jika dibiarkan, baris yang sama bisa muncul di data latih **dan** data uji, sehingga model seperti sudah melihat soal ujian. Data ini tidak punya nomor pelanggan, jadi kita menganggap baris yang isinya persis sama sebagai pelanggan yang sama.

3. Hubungkan **Unique** ke **Distributions** dan pilih `Berhenti`.

    <figure markdown="span">
      [![Distributions Berhenti: 2404 tidak dan 446 ya](../assets/images/bab-43/03-distributions.png)](../assets/images/bab-43/03-distributions.png)
      <figcaption>Gambar 43.3. Jumlah pelanggan yang berhenti</figcaption>
    </figure>

    446 pelanggan berhenti dan 2.404 bertahan. Jadi, hanya sekitar 16% yang berhenti.

### C. Memeriksa kebocoran data

Tanyakan pada setiap kolom: apakah isinya sudah diketahui **sebelum** pelanggan berhenti?

Menurut keterangan sumbernya, semua kolom direkam selama 9 bulan pertama, sedangkan `Berhenti` dicatat di akhir bulan ke-12. Ada jarak 3 bulan untuk bertindak. Jadi, semua kolom boleh dipakai, termasuk `Status`.

Contoh kolom yang **tidak** boleh dipakai adalah "tanggal penutupan nomor", karena baru terisi setelah pelanggan pergi.

### D. Membandingkan model

1. Hubungkan **Unique** ke **Data Sampler**. Atur **Fixed proportion of data** ke 70%, centang kedua pilihan di **Options**, lalu klik **Sample Data**.

    <figure markdown="span">
      [![Data Sampler: 1995 dan 855 baris](../assets/images/bab-43/04-data-sampler.png)](../assets/images/bab-43/04-data-sampler.png)
      <figcaption>Gambar 43.4. Memisahkan data uji akhir</figcaption>
    </figure>

2. Tambahkan **Constant**, **Logistic Regression**, dan **Random Forest** (**Number of trees** `100`, **Replicable training** tercentang).

3. Tambahkan **Test and Score** dan beri nama `Bandingkan`. Hubungkan **Data Sampler** dan ketiga model ke sana. Atur **Number of folds** ke 5 dan pilih `ya` di **Evaluation results for target**.

    <figure markdown="span">
      [![Test and Score membandingkan tiga model untuk kelas ya](../assets/images/bab-43/05-bandingkan.png)](../assets/images/bab-43/05-bandingkan.png)
      <figcaption>Gambar 43.5. Membandingkan model</figcaption>
    </figure>

    **Random Forest** terbaik dengan **AUC** 0,980. Perhatikan **Constant**: **CA**-nya 0,844 padahal ia tidak menemukan satu pun pelanggan yang berhenti. Karena itu, kita memakai **AUC**, yang menilai seberapa baik model mengurutkan pelanggan.

### E. Menguji

1. Hubungkan **Data Sampler** ke **Random Forest** supaya modelnya terlatih.

2. Tambahkan **Predictions** dan beri nama `Uji Akhir`. Hubungkan **Random Forest** dan **Data Sampler** ke sana. Ganti sambungan dari **Data Sampler** menjadi **Remaining Data** ke **Data**. Pilih `ya` di **Target class**.

    <figure markdown="span">
      [![Predictions Random Forest pada 855 pelanggan](../assets/images/bab-43/06-uji-akhir.png)](../assets/images/bab-43/06-uji-akhir.png)
      <figcaption>Gambar 43.6. Menguji pada pelanggan baru</figcaption>
    </figure>

    Pada 855 pelanggan yang belum pernah dilihat, **AUC**-nya 0,979. Hampir sama dengan hasil sebelumnya, jadi modelnya bisa dipercaya untuk data serupa.

3. Hubungkan `Uji Akhir` ke **Performance Curve**. Pilih `ya` di **Target** dan **Cumulative Gains**, lalu hapus centang **Show points**. Seret garis putus-putus ke sekitar 0,12.

    <figure markdown="span">
      [![Cumulative Gains dengan garis di sekitar 0,12](../assets/images/bab-43/07-performance-curve.png)](../assets/images/bab-43/07-performance-curve.png)
      <figcaption>Gambar 43.7. Manfaat 100 telepon</figcaption>
    </figure>

    Angka 0,12 berasal dari 100 telepon dibagi 855 pelanggan. Di titik itu, **TP Rate** sekitar 0,67. Artinya, dengan menelepon 12% pelanggan, sekitar dua pertiga orang yang akan berhenti terjangkau. Garis miring menunjukkan hasil jika menelepon secara acak.

### F. Membuat daftar telepon

1. Hubungkan `Uji Akhir` ke **Data Table** dan beri nama `Daftar Telepon`. Klik judul kolom `Random Forest (ya)` sampai urutannya dari yang terbesar.

2. Klik baris paling atas, gulir ke bawah, lalu tekan ++shift++ dan klik baris ke-100. Lihat angka di bawah jendela sampai tertulis `100`.

    <figure markdown="span">
      [![Data Table terurut menurut peluang berhenti dengan 100 baris terpilih](../assets/images/bab-43/08-daftar-telepon.png)](../assets/images/bab-43/08-daftar-telepon.png)
      <figcaption>Gambar 43.8. 100 pelanggan paling berisiko</figcaption>
    </figure>

3. Hubungkan `Daftar Telepon` ke **Distributions** dan beri nama `100 Teratas`. Pilih `Berhenti`.

    <figure markdown="span">
      [![Distributions 100 teratas: 90 ya dan 10 tidak](../assets/images/bab-43/09-seratus-teratas.png)](../assets/images/bab-43/09-seratus-teratas.png)
      <figcaption>Gambar 43.9. Hasil daftar telepon</figcaption>
    </figure>

    **90 dari 100** orang di daftar memang berhenti. Jika 100 orang dipilih acak, hanya sekitar 16.

### G. Mencari tandanya

1. Tambahkan **Rank**. Hubungkan **Data Sampler** dan **Random Forest** ke sana.

    <figure markdown="span">
      [![Rank dengan Keluhan di urutan pertama](../assets/images/bab-43/10-rank.png)](../assets/images/bab-43/10-rank.png)
      <figcaption>Gambar 43.10. Kolom yang paling berpengaruh</figcaption>
    </figure>

    `Keluhan` berada di puncak di ketiga kolom nilai. `Status` dan banyaknya pemakaian juga penting.

2. Hubungkan **Unique** ke **Pivot Table**. Pilih `Keluhan` di **Rows** dan `Berhenti` di **Columns**.

    <figure markdown="span">
      [![Pivot Table Keluhan dan Berhenti](../assets/images/bab-43/11-pivot.png)](../assets/images/bab-43/11-pivot.png)
      <figcaption>Gambar 43.11. Keluhan dan pelanggan berhenti</figcaption>
    </figure>

    Dari 230 pelanggan yang mengeluh, 190 berhenti (83%). Dari yang tidak mengeluh, hanya 256 dari 2.620 (10%).

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir proyek](../assets/images/bab-43/12-kanvas-akhir.png)](../assets/images/bab-43/12-kanvas-akhir.png)
  <figcaption>Gambar 43.12. Workflow akhir</figcaption>
</figure>

Nama saluran di garis disembunyikan supaya gambarnya tidak penuh. Di layar Anda, namanya tetap terlihat.

## Membaca hasil

!!! example "Laporan singkat"
    **Pertanyaan.** Siapa 100 pelanggan yang harus ditelepon lebih dulu?

    **Data.** 2.850 pelanggan setelah baris kembar dibuang.

    **Hasil.** Pada 855 pelanggan uji, 90 dari 100 orang di daftar memang akan berhenti. Tanpa model, hanya sekitar 16.

    **Tanda utama.** Pelanggan yang pernah mengeluh jauh lebih sering berhenti: 83% dibanding 10%.

    **Usulan.** Telepon 100 orang teratas, dan tangani setiap keluhan lebih cepat.

    **Keterbatasan.** Model menebak siapa yang akan berhenti, bukan siapa yang mau bertahan setelah ditelepon. Itu perlu diuji dengan percobaan kecil.

Tiga hal yang perlu diingat:

- **Ukur sesuai kapasitas.** "90 dari 100" lebih mudah dipahami pimpinan daripada **AUC** 0,979.
- **Tanda bukan berarti penyebab.** Keluhan sering muncul sebelum pelanggan berhenti, tetapi data ini tidak membuktikan bahwa keluhan yang membuat mereka pergi.
- **Model punya umur.** Kebiasaan pelanggan berubah, jadi latih ulang dengan data baru secara berkala.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| **Test and Score** meminta target | `Berhenti` masih **feature** | Ubah menjadi **target**, lalu klik **Apply** |
| Jumlah data latih 2.205, bukan 1.995 | **Data Sampler** terhubung langsung ke `Pelanggan` | Hubungkan lewat **Unique** |
| `100 Teratas` berisi kebanyakan `tidak` | Tabel terurut dari peluang terkecil | Klik judul kolom `Random Forest (ya)` sekali lagi |
| **Performance Curve** baru mulai di sekitar **P Rate** 0,4 | **Target** masih `tidak` | Pilih `ya` |
| `Uji Akhir` berisi 1.995 baris | Garisnya masih **Data Sample** | Ganti ke **Remaining Data** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di `Daftar Telepon`, pilih 50, 150, lalu 200 baris teratas. Berapa yang memang berhenti?

    ??? success "Lihat jawaban"
        49 dari 50, 119 dari 150, dan 129 dari 200. Makin panjang daftarnya, makin banyak telepon yang meleset. Dari 150 ke 200, 50 telepon tambahan hanya menjangkau 10 orang.

2. Tambahkan **kNN** ke `Bandingkan`, lalu lewati **Unique** dengan menghubungkan `Pelanggan` langsung ke **Data Sampler**. Apakah skornya banyak berubah?

    ??? success "Lihat jawaban"
        Tidak banyak. **AUC** **kNN** berubah dari 0,796 menjadi 0,800, dan **Random Forest** dari 0,980 menjadi 0,977. Di data ini pengaruhnya kecil, tetapi Anda baru tahu setelah memeriksanya. Baris kembar tetap sebaiknya dibuang.

3. Hubungkan **Data Sampler** ke **Logistic Regression**, lalu **Logistic Regression** ke `Uji Akhir`. Urutkan `Daftar Telepon` menurut `Logistic Regression (ya)`. Berapa hasil 100 teratasnya?

    ??? success "Lihat jawaban"
        72 dari 100. Selisih **AUC** 0,933 dan 0,979 tampak kecil, tetapi berarti 18 pelanggan lagi yang terjangkau dengan jumlah telepon yang sama.

4. Bagaimana jika perusahaan cukup menelepon semua orang yang mengeluh? Hubungkan `Uji Akhir` ke **Pivot Table** untuk memeriksanya.

    ??? success "Lihat jawaban"
        Ada 67 orang yang mengeluh, dan 53 di antaranya berhenti (79%). Aturan ini mudah dan cukup tepat, tetapi hanya menjangkau 53 dari 134 orang yang berhenti (40%). Model menjangkau 90.

5. Tim lain mengusulkan kolom "alasan berhenti" supaya model lebih akurat. Apakah boleh dipakai?

    ??? success "Lihat jawaban"
        Tidak. Kolom itu baru terisi setelah pelanggan berhenti, jadi termasuk kebocoran data. Skornya akan tampak hampir sempurna, tetapi modelnya tidak berguna untuk pelanggan yang masih ada.

## Ringkasan

- Buang baris kembar sebelum membagi data.
- Pastikan setiap kolom sudah diketahui sebelum kejadian yang diprediksi.
- Jika kapasitas terbatas, urutkan menurut risiko dan ambil yang teratas.
- Sampaikan hasil dalam jumlah orang, bukan hanya skor.

Untuk mencocokkan hasil, simpan berkas workflow berikut di folder yang sama dengan `pelanggan-berhenti.csv`, lalu buka di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-43-proyek-pelanggan-berhenti.ows){ .md-button .md-button--primary download="bab-43-proyek-pelanggan-berhenti.ows" }

**Bab berikutnya:** [Bab 44: Proyek 6, Analisis Sentimen](bab-44-proyek-analisis-sentimen.md).
