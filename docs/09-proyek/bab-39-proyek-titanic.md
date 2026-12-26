# Bab 39: Proyek 1, Titanic

**Tingkat:** Menengah-Mahir · **Prasyarat:** [Bab 24](../05-supervised-learning/bab-24-evaluasi-model.md) dan [Bab 25](../05-supervised-learning/bab-25-prediksi-data-baru.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Ini proyek pertama Anda. Tidak ada widget yang sulit di sini. Yang baru adalah mengerjakannya **dari awal sampai akhir**: dari pertanyaan, model, sampai laporan singkat.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- mengerjakan proyek klasifikasi mengikuti enam tahap CRISP-DM
- memilih model dengan alasan yang jelas
- menguji model pada data yang disimpan sejak awal
- menulis laporan singkat beserta keterbatasannya

## Konsep singkat

Proyek ini mengikuti enam tahap **CRISP-DM** dari [Bab 1](../01-pengenalan/bab-01-pengenalan-data-mining.md#alur-kerja-crisp-dm):

| Tahap | Di proyek ini |
|---|---|
| 1. Pemahaman bisnis | Merumuskan pertanyaan dan ukuran berhasil |
| 2. Pemahaman data | Melihat isi data dan polanya |
| 3. Persiapan data | Menyisihkan data uji akhir |
| 4. Pemodelan | Membandingkan empat model |
| 5. Evaluasi | Menguji satu model terpilih |
| 6. Penerapan | Memprediksi orang baru dan menulis laporan |

## Dataset

**Titanic**, bawaan Orange: 2201 orang di kapal Titanic, tanpa data kosong.

| Kolom | Arti | Peran |
|---|---|---|
| `status` | Kelas tiket (`first`, `second`, `third`) atau awak kapal (`crew`) | feature |
| `age` | `adult` (dewasa) atau `child` (anak) | feature |
| `sex` | `female` atau `male` | feature |
| `survived` | Selamat (`yes`) atau tidak (`no`) | target |

## Langkah praktik

### A. Merumuskan masalah

Sebelum membuka Orange, tulis tiga hal ini:

- **Pertanyaan:** siapa yang cenderung selamat, dan seberapa baik hal itu bisa diprediksi dari tiga kolom?
- **Pembanding:** model harus lebih baik daripada selalu menebak "tidak selamat".
- **Ukuran:** **CA** (bagian tebakan yang benar) dan **Recall** kelas `yes` (bagian orang selamat yang berhasil ditemukan).

### B. Memahami data

1. Tambahkan widget **File** dan beri nama `Titanic`. Pilih `titanic.tab`.

    <figure markdown="span">
      [![Widget File dengan titanic.tab: 2201 baris dan 3 feature](../assets/images/bab-39/01-file.png)](../assets/images/bab-39/01-file.png)
      <figcaption>Gambar 39.1. Data Titanic</figcaption>
    </figure>

    `survived` sudah berperan sebagai **target**, dan tidak ada nilai kosong. Data ini tidak perlu dibersihkan.

2. Hubungkan `Titanic` ke **Distributions** dan pilih `survived`.

    <figure markdown="span">
      [![Distributions kolom survived: batang no sekitar dua kali batang yes](../assets/images/bab-39/02-distributions.png)](../assets/images/bab-39/02-distributions.png)
      <figcaption>Gambar 39.2. Jumlah yang selamat dan tidak</figcaption>
    </figure>

    1490 orang tidak selamat dan 711 selamat (32%). Jadi, selalu menebak "tidak" sudah benar sekitar 68%. Itulah angka yang harus dikalahkan.

3. Hubungkan `Titanic` ke **Mosaic Display**. Pilih `sex` dan `status` di dua kotak teratas, dan `survived` di **Interior Coloring**. Hapus centang **Compare with total**.

    <figure markdown="span">
      [![Mosaic Display menurut sex dan status, merah berarti selamat](../assets/images/bab-39/03-mosaic.png)](../assets/images/bab-39/03-mosaic.png)
      <figcaption>Gambar 39.3. Siapa yang lebih banyak selamat</figcaption>
    </figure>

    Merah berarti selamat. Perempuan jauh lebih banyak yang selamat (73%) daripada laki-laki (21%). Di antara perempuan, kelas tiga paling rendah (46%), sedangkan kelas satu 97%.

### C. Menyiapkan data

1. Hubungkan `Titanic` ke **Data Sampler**. Atur **Fixed proportion of data** ke 70%. Centang **Replicable (deterministic) sampling** dan **Stratify sample (when possible)**, lalu klik **Sample Data**.

    <figure markdown="span">
      [![Data Sampler: 70 persen, menghasilkan 1541 dan 660 baris](../assets/images/bab-39/04-data-sampler.png)](../assets/images/bab-39/04-data-sampler.png)
      <figcaption>Gambar 39.4. Memisahkan data uji akhir</figcaption>
    </figure>

    1541 orang dipakai untuk membuat model. Sisanya, 660 orang, **disimpan dan tidak disentuh** sampai tahap E.

### D. Membandingkan model

1. Tambahkan **Constant**, **Tree**, **Logistic Regression**, dan **Random Forest**. Di **Random Forest**, centang **Replicable training**.

    **Constant** selalu menebak kelas terbanyak. Inilah pembandingnya.

2. Hubungkan **Data Sampler** dan keempat model ke **Test and Score**. Atur **Number of folds** ke 5, dan pilih `yes` di **Evaluation results for target**.

    <figure markdown="span">
      [![Test and Score membandingkan empat model untuk kelas yes](../assets/images/bab-39/05-test-and-score.png)](../assets/images/bab-39/05-test-and-score.png)
      <figcaption>Gambar 39.5. Membandingkan model</figcaption>
    </figure>

    | Model | CA | Prec | Recall |
    |---|---|---|---|
    | Constant | 0,677 | 0,000 | 0,000 |
    | Tree | 0,785 | 0,911 | 0,371 |
    | Logistic Regression | 0,774 | 0,727 | 0,482 |
    | Random Forest | 0,785 | 0,892 | 0,380 |

    Ketiga model mengalahkan pembanding, dan **CA**-nya hampir sama. Kita memilih **Logistic Regression** karena menemukan lebih banyak orang yang selamat (**Recall** tertinggi) dan mudah dijelaskan.

### E. Menguji model terpilih

1. Hubungkan **Data Sampler** ke **Logistic Regression**. Sekarang modelnya dilatih dengan 1541 orang.

2. Tambahkan **Predictions** dan beri nama `Uji Akhir`. Hubungkan **Logistic Regression** ke sana, lalu **Data Sampler** ke sana juga. Klik dua kali garis dari **Data Sampler**, lalu ganti sambungannya menjadi **Remaining Data** ke **Data**.

3. Buka `Uji Akhir` dan pilih `yes` di **Target class**.

    <figure markdown="span">
      [![Predictions pada 660 orang: CA 0,788 dan recall 0,512](../assets/images/bab-39/06-uji-akhir.png)](../assets/images/bab-39/06-uji-akhir.png)
      <figcaption>Gambar 39.6. Nilai pada data yang belum pernah dilihat</figcaption>
    </figure>

    **CA** 0,788 dan **Recall** 0,512. Nilainya mirip dengan tahap D, jadi model ini tidak sekadar menghafal data latih.

4. Hubungkan `Uji Akhir` ke **Confusion Matrix**.

    <figure markdown="span">
      [![Confusion Matrix: 411 dan 109 benar, 36 dan 104 salah](../assets/images/bab-39/07-confusion-matrix.png)](../assets/images/bab-39/07-confusion-matrix.png)
      <figcaption>Gambar 39.7. Jenis kesalahan model</figcaption>
    </figure>

    Dari 213 orang yang selamat, 109 ditemukan dan 104 terlewat. Dari 447 yang tidak selamat, 36 salah ditebak selamat.

5. Hubungkan **Logistic Regression** ke **Nomogram** dan pilih `yes` di **Target class**.

    <figure markdown="span">
      [![Nomogram: sex punya garis terpanjang, lalu status, lalu age](../assets/images/bab-39/08-nomogram.png)](../assets/images/bab-39/08-nomogram.png)
      <figcaption>Gambar 39.8. Kolom yang paling berpengaruh</figcaption>
    </figure>

    Makin panjang garisnya, makin besar pengaruhnya. Urutannya: `sex`, `status`, lalu `age`.

### F. Memakai model

1. Hubungkan `Titanic` ke **Create Instance** dan beri nama `Penumpang Baru`. Pilih `first`, `adult`, dan `female`. Hapus centang **Append this instance to input data**.

    <figure markdown="span">
      [![Create Instance berisi first, adult, female](../assets/images/bab-39/09-penumpang-baru.png)](../assets/images/bab-39/09-penumpang-baru.png)
      <figcaption>Gambar 39.9. Membuat satu penumpang</figcaption>
    </figure>

    Nilai `survived` di sini hanya isian bawaan. Model tidak memakainya.

2. Tambahkan **Predictions** lain dan beri nama `Prediksi`. Hubungkan **Logistic Regression** dan `Penumpang Baru` ke sana. Hapus centang **Show classification errors** dan centang di bawah tabel, karena jawaban sebenarnya tidak ada.

    <figure markdown="span">
      [![Predictions: peluang selamat 0,87](../assets/images/bab-39/10-prediksi.png)](../assets/images/bab-39/10-prediksi.png)
      <figcaption>Gambar 39.10. Prediksi untuk penumpang baru</figcaption>
    </figure>

    Perempuan dewasa di kelas satu diperkirakan selamat dengan peluang 87%.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir proyek](../assets/images/bab-39/11-kanvas-akhir.png)](../assets/images/bab-39/11-kanvas-akhir.png)
  <figcaption>Gambar 39.11. Workflow akhir</figcaption>
</figure>

## Membaca hasil

Hasil proyek perlu ditulis supaya orang lain bisa memakainya. Contohnya:

!!! example "Laporan singkat"
    **Pertanyaan.** Siapa yang cenderung selamat dari kecelakaan Titanic?

    **Data.** 2201 orang, dengan status, umur, dan jenis kelamin.

    **Hasil.** Model **Logistic Regression** menebak benar 78,8% dari 660 orang yang belum pernah dilihatnya. Menebak "tidak selamat" untuk semua orang hanya benar 67,7%.

    **Temuan.** Jenis kelamin paling berpengaruh, lalu kelas tiket. Perempuan kelas satu paling banyak selamat (97%), laki-laki kelas dua paling sedikit (14%).

    **Keterbatasan.** Model melewatkan 104 dari 213 orang yang selamat, dan semuanya laki-laki. Datanya hanya punya tiga kolom.

Tiga hal yang perlu diingat:

- **Bandingkan dengan tebakan sederhana.** Angka 78,8% baru berarti setelah Anda tahu pembandingnya 67,7%.
- **Model hanya sebaik kolomnya.** Letak kabin atau waktu naik sekoci tidak tercatat, jadi model sulit mengenali laki-laki yang selamat.
- **Pola bukan sebab.** Model menunjukkan perempuan lebih banyak selamat, tetapi tidak menjelaskan alasannya.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Nilai di `Uji Akhir` memakai 1541 orang, bukan 660 | Garisnya masih **Data Sample** | Klik dua kali garisnya, lalu ganti ke **Remaining Data** |
| **Recall** berbeda dari angka di bab ini | Kelas target masih rata-rata semua kelas | Pilih `yes` di **Test and Score** dan `Uji Akhir` |
| Angka berubah setiap kali dijalankan | Pengambilan sampel acak | Centang **Replicable (deterministic) sampling** |
| Model diganti setelah melihat hasil uji akhir | Data uji ikut dipakai memilih model | Pilih model di **Test and Score**, lalu uji sekali saja |
| Hanya melaporkan **CA** | Kesalahan pada kelas kecil tidak terlihat | Laporkan juga **Recall** dan **Confusion Matrix** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Ubah `Penumpang Baru` menjadi laki-laki dewasa di kelas tiga. Berapa peluang selamatnya? Bagaimana jika ia anak laki-laki di kelas yang sama?

    ??? success "Lihat jawaban"
        Laki-laki dewasa: 10%. Anak laki-laki: 20%. Keduanya tetap diprediksi tidak selamat.

2. Klik sel 104 di **Confusion Matrix**, lalu hubungkan ke **Distributions**. Lihat `sex` dan `status`. Siapa saja yang terlewat?

    ??? success "Lihat jawaban"
        Semuanya laki-laki. Yang terbanyak awak kapal, 48 orang. Model hampir selalu memprediksi laki-laki tidak selamat (kecuali anak laki-laki di kelas satu), jadi laki-laki yang selamat mudah terlewat.

3. Sisipkan **Select Columns** di antara **Data Sampler** dan **Test and Score**, lalu pindahkan `sex` ke **Ignored**. Apa yang terjadi pada **Logistic Regression**?

    ??? success "Lihat jawaban"
        **CA** turun dari 0,774 menjadi 0,722, dan **Recall** dari 0,482 menjadi 0,319. Ini sesuai dengan **Nomogram**: `sex` paling berpengaruh.

4. Teman Anda memilih **Tree** karena **Prec**-nya 0,911. Apakah pilihannya salah?

    ??? success "Lihat jawaban"
        Tidak. **Tree** jarang salah saat menebak "selamat", tetapi hanya menemukan 37% orang yang selamat. Pilihan bergantung pada kesalahan mana yang lebih merugikan, dan itu diputuskan di tahap A.

5. Tulis laporan singkat dengan kata-kata Anda sendiri, paling banyak lima kalimat, untuk pembaca yang tidak mengenal data mining.

    ??? success "Lihat jawaban"
        Contoh: "Kami mempelajari data 2201 orang di kapal Titanic. Perempuan dan penumpang kelas satu lebih banyak yang selamat. Dari tiga informasi saja, perkiraan kami benar untuk sekitar 8 dari 10 orang. Namun, separuh orang yang selamat tidak terdeteksi, semuanya laki-laki. Hasil ini menggambarkan pola, bukan penyebab."

## Ringkasan

- Mulai dari pertanyaan, pembanding, dan ukuran berhasil, bukan dari model.
- Sisihkan data uji akhir sejak awal dan pakai sekali saja.
- Jika nilai beberapa model hampir sama, pilih yang sesuai kebutuhan dan mudah dijelaskan.
- Laporan yang baik menyebutkan hasil, temuan, dan keterbatasan.

Untuk mencocokkan hasil, unduh berkas workflow berikut, lalu buka di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-39-proyek-titanic.ows){ .md-button .md-button--primary download="bab-39-proyek-titanic.ows" }

**Bab berikutnya:** [Bab 40: Proyek 2, Harga Rumah](bab-40-proyek-harga-rumah.md).
