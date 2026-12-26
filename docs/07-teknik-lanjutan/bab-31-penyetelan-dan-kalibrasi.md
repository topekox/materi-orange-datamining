# Bab 31: Penyetelan dan Kalibrasi

**Tingkat:** Mahir · **Prasyarat:** [Bab 24](../05-supervised-learning/bab-24-evaluasi-model.md) dan [Bab 30](bab-30-ensemble-neural-network.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Model sudah jadi dan skornya bagus. Tiga pertanyaan masih tersisa: apakah pengaturannya sudah tepat, apakah peluang yang ia sebut bisa dipercaya, dan apakah ia menemukan kasus yang jarang? Bab ini menjawab ketiganya.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- memilih nilai pengaturan model dengan **Parameter Fitter**
- memeriksa apakah skor model hanya kebetulan dengan **Permutation Plot**
- memeriksa dan memperbaiki peluang dengan **Calibration Plot** dan **Calibrated Learner**
- menangani data dengan kelas yang tidak seimbang

## Konsep singkat

| Istilah | Arti |
|---|---|
| **Hyperparameter** | Pengaturan yang Anda pilih sebelum model dilatih, misalnya jumlah pohon |
| **Penyetelan** (*tuning*) | Mencoba beberapa nilai hyperparameter, lalu memilih yang skornya terbaik pada data uji |
| **Kalibrasi** | Menyesuaikan peluang supaya sesuai kenyataan |
| **Data tidak seimbang** | Satu kelas jauh lebih sedikit daripada kelas lain |

**Contoh kalibrasi:** ramalan cuaca menyebut "peluang hujan 80%" pada seratus hari. Jika hujan turun pada sekitar 80 hari di antaranya, ramalan itu terkalibrasi dengan baik.

## Dataset

| Dataset | Isi | Target |
|---|---|---|
| `heart_disease` (bawaan Orange) | 303 pasien | `diameter narrowing`: `1` berarti ada penyempitan pembuluh |
| `titanic` (bawaan Orange) | 2.201 orang | Di bab ini: `age`, dengan 2.092 `adult` dan hanya 109 `child` |

Menebak anak atau dewasa hanyalah contoh latihan. Bentuk datanya sama dengan masalah nyata seperti mencari transaksi penipuan: yang dicari sangat sedikit.

## Langkah praktik

### A. Menyetel jumlah pohon

1. Tambahkan **File** bernama `Jantung` dan pilih `heart_disease`. Tambahkan **Random Forest** dan centang **Replicable training**. Hubungkan keduanya ke **Parameter Fitter**.

2. Buka **Parameter Fitter**. Di kotak **Manual**, isi `1, 5, 10, 50, 100`, lalu tekan ++enter++.

    <figure markdown="span">
      [![Parameter Fitter: AUC untuk 1, 5, 10, 50, dan 100 pohon](../assets/images/bab-31/01-parameter-fitter.png)](../assets/images/bab-31/01-parameter-fitter.png)
      <figcaption>Gambar 31.1. Skor untuk setiap jumlah pohon</figcaption>
    </figure>

    Batang hijau (**Train**) adalah skor pada data latih, dan batang biru (**CV**) skor pada data uji. **Lihat yang biru.** AUC naik dari 0,738 (1 pohon) menjadi 0,897 (10 pohon) dan 0,906 (50 pohon). Pada 100 pohon skornya 0,905, jadi menambah pohon lagi tidak ada gunanya.

    Jika legenda menutupi batang, geser legendanya dengan mouse.

!!! note "Yang bisa disetel"
    Di Orange 3.41.0, **Parameter Fitter** hanya mendukung jumlah pohon di **Random Forest** dan jumlah komponen di **PLS**. Untuk model lain, ubah pengaturannya sendiri dan bandingkan skornya di **Test and Score**.

### B. Memeriksa apakah skornya kebetulan

1. Hubungkan `Jantung` dan **Random Forest** ke **Permutation Plot**.

    <figure markdown="span">
      [![Permutation Plot: skor CV jatuh ke sekitar 0,5 saat jawaban diacak](../assets/images/bab-31/02-permutation-plot.png)](../assets/images/bab-31/02-permutation-plot.png)
      <figcaption>Gambar 31.2. Skor asli dibandingkan dengan jawaban yang diacak</figcaption>
    </figure>

    Widget ini mengacak kolom jawaban 20 kali, lalu melatih model pada setiap hasil acakan. Titik di kanan adalah skor dengan jawaban asli, dan titik di kiri skor dengan jawaban acak.

    - **CV** (biru) turun dari 0,897 menjadi sekitar 0,47, setara menebak asal. Artinya model memang menemukan pola nyata.
    - **Train** (hijau) tetap 0,99 walaupun jawabannya acak. **Random Forest** bisa menghafal apa saja, jadi jangan percaya skor data latih.

### C. Memperbaiki peluang

1. Tambahkan **Naive Bayes** dan hubungkan ke **Calibrated Learner**. Pilih **Sigmoid calibration** dan **No threshold optimization**.

    <figure markdown="span">
      [![Calibrated Learner dengan Sigmoid calibration dan No threshold optimization](../assets/images/bab-31/03-calibrated-learner.png)](../assets/images/bab-31/03-calibrated-learner.png)
      <figcaption>Gambar 31.3. Pengaturan Calibrated Learner</figcaption>
    </figure>

2. Tambahkan **Test and Score** bernama `Skor Jantung`. Hubungkan `Jantung`, **Naive Bayes**, dan **Calibrated Learner** ke sana. Klik panah kecil di kanan judul tabel, lalu centang **LogLoss**.

    <figure markdown="span">
      [![Test and Score: LogLoss turun dari 0,468 menjadi 0,418 setelah kalibrasi](../assets/images/bab-31/04-skor-jantung.png)](../assets/images/bab-31/04-skor-jantung.png)
      <figcaption>Gambar 31.4. LogLoss sebelum dan sesudah kalibrasi</figcaption>
    </figure>

    **LogLoss** menilai kualitas peluang: semakin kecil semakin baik, dan tebakan yang yakin tetapi salah dihukum berat. Nilainya turun dari 0,468 menjadi **0,418**. Akurasi (**CA**) tetap 0,835, karena kalibrasi memperbaiki peluang, bukan jawabannya.

3. Hubungkan `Skor Jantung` ke **Calibration Plot**. Pilih `1` di **Target**, lalu pilih kedua model di **Classifier**.

    <figure markdown="span">
      [![Calibration Plot untuk Naive Bayes dan Naive Bayes + Sigmoid](../assets/images/bab-31/05-calibration-plot.png)](../assets/images/bab-31/05-calibration-plot.png)
      <figcaption>Gambar 31.5. Peluang tebakan dibandingkan dengan kenyataan</figcaption>
    </figure>

    Garis diagonal tipis adalah peluang yang sempurna. Lihat ujung-ujung kurva **Naive Bayes** (hijau): saat ia menyebut peluang hampir 100%, kenyataannya sekitar 88%. Saat ia menyebut hampir 0%, kenyataannya sekitar 13%. Ia **terlalu yakin**. Model yang dikalibrasi (oranye) tidak lagi memberi peluang seekstrem itu.

    Pesan **Can't output a model** bisa diabaikan. Grafiknya tetap benar.

### D. Menangani kelas yang tidak seimbang

1. Tambahkan **File** bernama `Penumpang` dan pilih `titanic`. Hubungkan ke **Select Columns**. Pindahkan `survived` ke **Ignored** dan `age` ke **Target**.

    <figure markdown="span">
      [![Select Columns dengan age sebagai target dan survived diabaikan](../assets/images/bab-31/06-select-columns.png)](../assets/images/bab-31/06-select-columns.png)
      <figcaption>Gambar 31.6. Menjadikan age sebagai target</figcaption>
    </figure>

2. Tambahkan dua **Logistic Regression** bernama `LR Biasa` dan `LR Seimbang`. Di `LR Seimbang`, centang **Balance class distribution**.

    <figure markdown="span">
      [![Logistic Regression dengan Balance class distribution tercentang](../assets/images/bab-31/07-lr-seimbang.png)](../assets/images/bab-31/07-lr-seimbang.png)
      <figcaption>Gambar 31.7. Menyeimbangkan kelas</figcaption>
    </figure>

    Pilihan ini memberi bobot lebih besar pada kelas yang sedikit. Orange memperingatkan bahwa skor bisa turun, dan sebentar lagi Anda akan melihat alasannya.

3. Hubungkan **Select Columns** dan kedua model ke **Test and Score** bernama `Skor Anak`. Di **Evaluation results for target**, pilih `child`.

    <figure markdown="span">
      [![Skor untuk target child: Recall LR Biasa 0,000 dan LR Seimbang 0,945](../assets/images/bab-31/08-skor-anak.png)](../assets/images/bab-31/08-skor-anak.png)
      <figcaption>Gambar 31.8. Skor untuk kelas child</figcaption>
    </figure>

    `LR Biasa` punya akurasi 95%, tetapi **Recall** 0: tidak satu pun anak ditemukan.

4. Hubungkan `Skor Anak` ke **Confusion Matrix**. Pilih `LR Biasa` di **Learners**.

    <figure markdown="span">
      [![Confusion Matrix LR Biasa: tidak ada anak yang ditemukan](../assets/images/bab-31/09-matriks-biasa.png)](../assets/images/bab-31/09-matriks-biasa.png)
      <figcaption>Gambar 31.9. Hasil LR Biasa</figcaption>
    </figure>

    Semua orang ditebak `adult`. Akurasinya tinggi hanya karena orang dewasa memang 95% dari data.

5. Pilih `LR Seimbang`.

    <figure markdown="span">
      [![Confusion Matrix LR Seimbang: 103 dari 109 anak ditemukan](../assets/images/bab-31/10-matriks-seimbang.png)](../assets/images/bab-31/10-matriks-seimbang.png)
      <figcaption>Gambar 31.10. Hasil LR Seimbang</figcaption>
    </figure>

    Sekarang 103 dari 109 anak ditemukan. Harganya: 888 orang dewasa ikut ditebak sebagai anak.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-31/11-kanvas-akhir.png)](../assets/images/bab-31/11-kanvas-akhir.png)
  <figcaption>Gambar 31.11. Workflow akhir</figcaption>
</figure>

## Membaca hasil

| Model | CA | Recall `child` | Precision `child` |
|---|---:|---:|---:|
| `LR Biasa` | 0,950 | 0,000 | 0,000 |
| `LR Seimbang` | 0,594 | 0,945 | 0,104 |

Mana yang lebih baik? **Tergantung kerugiannya.**

- Jika melewatkan satu kasus sangat merugikan (penyakit, penipuan), pilih recall tinggi. Hasilnya diperiksa ulang oleh orang.
- Jika salah tuduh yang merugikan, perhatikan precision. Di sini hanya sekitar 1 dari 10 tebakan `child` yang benar.

**Jangan menilai data tidak seimbang dengan akurasi saja.** Lihat **Recall**, **Prec**, dan **F1** untuk kelas yang jarang.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Memilih pengaturan dari batang **Train** | Skor data latih hampir selalu naik | Lihat batang **CV** |
| **Parameter Fitter** memberi peringatan *has no parameters to fit* | Modelnya tidak didukung | Pakai **Random Forest** atau **PLS**, atau bandingkan sendiri di **Test and Score** |
| Akurasi tinggi, tetapi kasus penting tidak ditemukan | Kelas tidak seimbang | Pilih kelasnya di **Evaluation results for target** dan lihat **Recall** |
| Kolom **LogLoss** tidak terlihat | Tersembunyi sejak awal | Klik panah di kanan judul tabel |
| Skor akhir terlalu optimistis | Data yang sama dipakai untuk menyetel dan menilai | Sisihkan data uji terpisah untuk penilaian terakhir |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di **Calibrated Learner**, ganti ke **Isotonic calibration**. Apakah **LogLoss** membaik?

    ??? success "Lihat jawaban"
        Tidak. **LogLoss** menjadi 0,483, lebih buruk daripada tanpa kalibrasi (0,468). *Isotonic* lebih lentur dan butuh banyak data. Untuk 303 pasien, *sigmoid* lebih aman.

2. Hubungkan `Jantung` dan `LR Biasa` ke **Permutation Plot** baru. Apa bedanya dengan **Random Forest** pada titik **Train**?

    ??? success "Lihat jawaban"
        Dengan jawaban acak, skor **Train** turun menjadi 0,62, sedangkan **Random Forest** tetap 0,99. **Logistic Regression** lebih sederhana, sehingga lebih sulit menghafal. Skor **CV** aslinya 0,908.

3. Pakai **Parameter Fitter** untuk **PLS** pada `housing`. Coba 1 sampai 13 komponen di **Range**. Berapa komponen yang cukup?

    ??? success "Lihat jawaban"
        Sekitar 6. R2 pada **CV** naik dari 0,491 (1 komponen) ke 0,689 (2) dan 0,716 (6), lalu mendatar di sekitar 0,717.

4. Tambahkan **Random Forest** dengan **Replicable training** dan **Balance class distribution** tercentang ke `Skor Anak`. Bandingkan dengan `LR Seimbang`.

    ??? success "Lihat jawaban"
        **Recall**-nya 0,890 dan **CA** 0,625, sedangkan `LR Seimbang` 0,945 dan 0,594. Polanya sama: lebih banyak anak ditemukan berarti lebih banyak salah tebak.

## Ringkasan

- **Parameter Fitter** membantu memilih pengaturan. Berhentilah saat skor **CV** mendatar.
- **Permutation Plot** memastikan skor model bukan kebetulan.
- **Calibration Plot** menunjukkan apakah peluang bisa dipercaya, dan **Calibrated Learner** memperbaikinya.
- Pada data tidak seimbang, akurasi menipu. Pakai **Recall** dan **Prec** untuk kelas yang jarang.

Untuk mencocokkan hasil, buka berkas workflow berikut di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-31-penyetelan-dan-kalibrasi.ows){ .md-button .md-button--primary download="bab-31-penyetelan-dan-kalibrasi.ows" }

**Bab berikutnya:** [Bab 32: Python Script](bab-32-python-script.md).
