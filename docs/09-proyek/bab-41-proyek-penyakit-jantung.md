# Bab 41: Proyek 3, Penyakit Jantung

**Tingkat:** Mahir · **Prasyarat:** [Bab 24](../05-supervised-learning/bab-24-evaluasi-model.md) dan [Bab 39](bab-39-proyek-titanic.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Di proyek ini, kedua jenis kesalahan tidak sama beratnya. Orang sehat yang disebut sakit hanya perlu diperiksa ulang. Orang sakit yang disebut sehat bisa terlambat ditolong. Anda akan menyesuaikan model dengan kenyataan itu.

!!! warning "Hanya untuk belajar"
    Model di bab ini bukan alat diagnosis. Datanya kecil dan berasal dari tahun 1980-an. Untuk masalah kesehatan, temui dokter.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- menentukan kesalahan mana yang lebih merugikan
- memilih **ambang** yang sesuai dengan tujuan proyek
- memasang ambang itu pada model
- menjelaskan untung dan ruginya dengan angka

## Konsep singkat

Model memberi setiap pasien **peluang sakit**. **Ambang** (*threshold*) menentukan mulai peluang berapa pasien disebut sakit. Bawaannya 0,5.

| Istilah | Arti |
|---|---|
| **Sensitivity** | Bagian orang sakit yang berhasil ditemukan. Sama dengan **Recall** kelas sakit |
| **Specificity** | Bagian orang sehat yang benar disebut sehat |
| **Terlewat** | Orang sakit yang disebut sehat |
| **Alarm palsu** | Orang sehat yang disebut sakit |

Jika ambang diturunkan, lebih sedikit orang sakit yang terlewat, tetapi alarm palsu bertambah. Keduanya tidak bisa diperbaiki sekaligus hanya dengan menggeser ambang.

## Dataset

**Heart Disease**, bawaan Orange: 303 pasien dengan 13 kolom hasil pemeriksaan. Targetnya `diameter narrowing`: `1` berarti ada penyempitan pembuluh jantung (di bab ini disebut "sakit"), `0` berarti tidak.

Ada enam nilai kosong. Tidak perlu diisi sendiri, karena **Logistic Regression** dan **Random Forest** di Orange mengisinya otomatis.

## Langkah praktik

### A. Merumuskan masalah

- **Pertanyaan:** pasien mana yang perlu diperiksa lebih lanjut?
- **Kesalahan yang lebih berat:** orang sakit yang terlewat.
- **Sasaran:** menemukan **minimal 90%** orang sakit, dengan alarm palsu sesedikit mungkin.

Sasaran ditulis sekarang, sebelum melihat hasil model. Di dunia nyata, dokterlah yang menentukannya.

### B. Memahami dan membagi data

1. Tambahkan widget **File** dan beri nama `Jantung`. Pilih `heart_disease.tab`.

    <figure markdown="span">
      [![Widget File dengan heart_disease.tab: 303 baris dan 13 feature](../assets/images/bab-41/01-file.png)](../assets/images/bab-41/01-file.png)
      <figcaption>Gambar 41.1. Data Heart Disease</figcaption>
    </figure>

2. Hubungkan `Jantung` ke **Distributions** dan pilih `diameter narrowing`.

    <figure markdown="span">
      [![Distributions diameter narrowing: 164 bernilai 0 dan 139 bernilai 1](../assets/images/bab-41/02-distributions.png)](../assets/images/bab-41/02-distributions.png)
      <figcaption>Gambar 41.2. Jumlah pasien sakit dan tidak</figcaption>
    </figure>

    164 orang tidak sakit dan 139 sakit (46%). Kedua kelas cukup seimbang.

3. Hubungkan `Jantung` ke **Data Sampler**. Atur **Fixed proportion of data** ke 70%, centang kedua pilihan di **Options**, lalu klik **Sample Data**.

    <figure markdown="span">
      [![Data Sampler: 213 dan 90 baris](../assets/images/bab-41/03-data-sampler.png)](../assets/images/bab-41/03-data-sampler.png)
      <figcaption>Gambar 41.3. Memisahkan data uji akhir</figcaption>
    </figure>

    213 pasien dipakai untuk membuat model, dan 90 disimpan untuk uji akhir.

### C. Membandingkan model

1. Tambahkan **Constant**, **Random Forest** (**Number of trees** `100`, **Replicable training** tercentang), dan **Logistic Regression**.

2. Tambahkan **Test and Score** dan beri nama `Bandingkan`. Hubungkan **Data Sampler** dan ketiga model ke sana. Atur **Number of folds** ke 5 dan pilih `1` di **Evaluation results for target**.

    <figure markdown="span">
      [![Test and Score membandingkan tiga model untuk kelas 1](../assets/images/bab-41/04-bandingkan.png)](../assets/images/bab-41/04-bandingkan.png)
      <figcaption>Gambar 41.4. Membandingkan model</figcaption>
    </figure>

    **Logistic Regression** paling baik: **AUC** 0,926 dan **CA** 0,850. Namun, **Recall**-nya hanya 0,786. Artinya, sekitar 2 dari 10 orang sakit terlewat. Sasaran 90% belum tercapai.

### D. Memilih ambang

1. Hubungkan `Bandingkan` ke **Calibration Plot** dan beri nama `Pilih Ambang`. Pilih `1` di **Target**, `Logistic Regression` di **Classifier**, dan **Sensitivity and specificity** di **Metrics**.

2. Seret garis putus-putus ke kiri sampai 0,20. Lihat angkanya di kotak **Info**.

    <figure markdown="span">
      [![Calibration Plot dengan garis ambang di 0,20](../assets/images/bab-41/05-pilih-ambang.png)](../assets/images/bab-41/05-pilih-ambang.png)
      <figcaption>Gambar 41.5. Mencari ambang yang mencapai sasaran</figcaption>
    </figure>

    Kurva yang turun adalah **Sensitivity**, dan yang naik adalah **Specificity**. Pada ambang 0,20, **Sensitivity** 0,918 dan **Specificity** 0,678. Pada ambang 0,25, **Sensitivity** sudah turun ke 0,898, di bawah sasaran. Jadi, kita memilih 0,20.

    Pesan **Can't output a model** wajar. Di sini ada lima model hasil cross-validation, jadi tidak ada satu model yang bisa dikirim.

### E. Memasang ambang

1. Tambahkan **Test and Score** kedua dan beri nama `Latih Ulang`. Hubungkan **Data Sampler** dan **Logistic Regression** ke sana. Pilih **Test on train data**.

    <figure markdown="span">
      [![Test and Score dengan Test on train data](../assets/images/bab-41/06-latih-ulang.png)](../assets/images/bab-41/06-latih-ulang.png)
      <figcaption>Gambar 41.6. Melatih satu model</figcaption>
    </figure>

    Widget ini dipakai hanya untuk melatih satu model dengan semua data latih. Abaikan skornya, karena model dinilai pada data yang sudah dilihatnya.

2. Hubungkan `Latih Ulang` ke **Calibration Plot** kedua dan beri nama `Pasang Ambang`. Atur sama seperti `Pilih Ambang`, lalu seret garisnya ke 0,20.

    <figure markdown="span">
      [![Calibration Plot kedua dengan ambang 0,20](../assets/images/bab-41/07-pasang-ambang.png)](../assets/images/bab-41/07-pasang-ambang.png)
      <figcaption>Gambar 41.7. Memasang ambang pada model</figcaption>
    </figure>

    Kali ini tidak ada pesan, karena modelnya hanya satu. Widget mengirim model yang ambangnya sudah 0,20.

### F. Menguji

1. Hubungkan **Data Sampler** ke **Logistic Regression** supaya model biasa juga terlatih.

2. Tambahkan **Predictions** dan beri nama `Uji Akhir`. Hubungkan **Logistic Regression**, `Pasang Ambang`, dan **Data Sampler** ke sana. Ganti sambungan dari **Data Sampler** menjadi **Remaining Data** ke **Data**. Pilih `1` di **Target class**.

    <figure markdown="span">
      [![Predictions pada 90 pasien dengan dua model](../assets/images/bab-41/08-uji-akhir.png)](../assets/images/bab-41/08-uji-akhir.png)
      <figcaption>Gambar 41.8. Membandingkan ambang 0,50 dan 0,20</figcaption>
    </figure>

    Peluang dari kedua model sama. Yang berbeda hanya keputusannya. Lihat baris 9: peluang sakitnya 0,44, jadi model biasa menjawab `0` dan model baru menjawab `1`.

3. Hubungkan `Uji Akhir` ke **Confusion Matrix**. Pilih `Logistic Regression` di **Learners**.

    <figure markdown="span">
      [![Confusion Matrix ambang 0,50: 10 orang sakit terlewat](../assets/images/bab-41/09-matrix-biasa.png)](../assets/images/bab-41/09-matrix-biasa.png)
      <figcaption>Gambar 41.9. Ambang bawaan 0,50</figcaption>
    </figure>

4. Pilih `Logistic Regression, thresh=0.20`.

    <figure markdown="span">
      [![Confusion Matrix ambang 0,20: 4 orang sakit terlewat](../assets/images/bab-41/10-matrix-ambang.png)](../assets/images/bab-41/10-matrix-ambang.png)
      <figcaption>Gambar 41.10. Ambang 0,20</figcaption>
    </figure>

    | | Ambang 0,50 | Ambang 0,20 |
    |---|---|---|
    | Orang sakit yang ditemukan | 31 dari 41 | 37 dari 41 |
    | Orang sakit yang terlewat | 10 | 4 |
    | Alarm palsu | 6 | 14 |

5. Hubungkan **Logistic Regression** ke **Nomogram**. Pilih `1` di **Target class** dan isi **Best ranked** dengan `4`.

    <figure markdown="span">
      [![Nomogram empat kolom yang paling berpengaruh](../assets/images/bab-41/11-nomogram.png)](../assets/images/bab-41/11-nomogram.png)
      <figcaption>Gambar 41.11. Kolom yang paling berpengaruh</figcaption>
    </figure>

    Yang paling berpengaruh adalah `ST by exercise` (perubahan rekaman jantung saat olahraga). Untuk `max HR` (detak jantung maksimum), nilai yang rendah justru menaikkan peluang sakit.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir proyek](../assets/images/bab-41/12-kanvas-akhir.png)](../assets/images/bab-41/12-kanvas-akhir.png)
  <figcaption>Gambar 41.12. Workflow akhir</figcaption>
</figure>

Nama saluran di garis disembunyikan supaya gambarnya tidak penuh. Di layar Anda, namanya tetap terlihat.

## Membaca hasil

!!! example "Laporan singkat"
    **Pertanyaan.** Pasien mana yang perlu diperiksa lebih lanjut?

    **Data.** 303 pasien dengan 13 hasil pemeriksaan.

    **Hasil.** Pada 90 pasien yang belum pernah dilihatnya, model menemukan 37 dari 41 orang sakit (90%).

    **Harganya.** 14 dari 49 orang sehat ikut diminta periksa ulang. Dengan ambang bawaan hanya 6, tetapi 10 orang sakit terlewat.

    **Keterbatasan.** Data uji hanya 90 orang, jadi angkanya bisa berubah pada pasien lain. Empat orang sakit tetap terlewat, sehingga model tidak boleh menggantikan dokter.

Tiga hal yang perlu diingat:

- **CA bisa menyesatkan.** **CA** turun dari 0,822 menjadi 0,800, padahal model baru lebih sesuai dengan tujuan.
- **Ambang adalah keputusan, bukan hasil hitungan.** Komputer menghitung akibatnya, manusia memilih yang bisa diterima.
- **Pilih ambang sebelum melihat data uji.** Jika dipilih dengan melihat `Uji Akhir`, nilainya terlalu bagus dan tidak bisa dipercaya.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| `Pasang Ambang` menampilkan *Can't output a model* | `Latih Ulang` masih memakai **Cross validation** | Pilih **Test on train data** |
| Ambang tidak berpengaruh pada `Uji Akhir` | **Metrics** masih **Calibration curve** | Pilih **Sensitivity and specificity** |
| Arah kurva terbalik | **Target** bukan `1` | Pilih `1` di **Target** |
| Angka `Uji Akhir` berbeda jauh | Garisnya masih **Data Sample** | Ganti ke **Remaining Data** |
| `Uji Akhir` hanya menampilkan satu model | `Pasang Ambang` belum terhubung | Hubungkan `Pasang Ambang` ke `Uji Akhir` |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Geser ambang di `Pasang Ambang` ke 0,10. Berapa orang sakit yang terlewat, dan berapa alarm palsunya?

    ??? success "Lihat jawaban"
        3 orang terlewat dan 23 alarm palsu. Hanya satu orang sakit tambahan yang ditemukan, dengan 9 alarm palsu tambahan.

2. Sekarang geser ke 0,30. Apa bedanya?

    ??? success "Lihat jawaban"
        7 orang terlewat dan 11 alarm palsu. Alarm palsunya berkurang, tetapi sasaran 90% tidak tercapai (**Recall** 0,829).

3. Di `Pilih Ambang`, pilih `Random Forest`. Pada ambang 0,35, apakah sasaran 90% tercapai?

    ??? success "Lihat jawaban"
        Ya. **Sensitivity** 0,908 dan **Specificity** 0,670, mirip **Logistic Regression** pada ambang 0,20. Setiap model punya ambang yang cocok sendiri.

4. Tambahkan **Naive Bayes** ke `Bandingkan`. Berapa **Recall**-nya pada ambang bawaan?

    ??? success "Lihat jawaban"
        0,837, lebih tinggi daripada **Logistic Regression** (0,786), tetapi **AUC**-nya lebih rendah: 0,912 dibanding 0,926. Bandingkan model dengan **AUC** dulu, lalu atur ambangnya.

5. Sebuah penyaring email harus menandai spam. Apakah ambangnya sebaiknya diturunkan seperti di bab ini?

    ??? success "Lihat jawaban"
        Sebaiknya tidak. Di sini, email penting yang masuk folder spam lebih merugikan daripada spam yang lolos. Jadi, ambangnya justru dinaikkan.

## Ringkasan

- Tentukan kesalahan mana yang lebih merugikan sebelum membuat model.
- Tulis sasaran dalam angka, lalu pilih ambang yang mencapainya dengan cross-validation.
- **Calibration Plot** bisa memilih ambang dan mengirim model dengan ambang baru.
- Laporkan keuntungan **dan** harganya.

Untuk mencocokkan hasil, unduh berkas workflow berikut, lalu buka di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-41-proyek-penyakit-jantung.ows){ .md-button .md-button--primary download="bab-41-proyek-penyakit-jantung.ows" }

**Bab berikutnya:** [Bab 42: Proyek 4, Segmentasi Pelanggan](bab-42-proyek-segmentasi-pelanggan.md).
