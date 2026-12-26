# Bab 22: Klasifikasi Lanjutan

**Tingkat:** Menengah · **Prasyarat:** [Bab 21](bab-21-klasifikasi-dasar.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Bab ini menambah tiga algoritma klasifikasi. Dua di antaranya bisa dijelaskan dengan mudah: **Logistic Regression** lewat **Nomogram**, dan **CN2 Rule Induction** lewat daftar aturan. Yang ketiga, **SVM**, lebih sulit dijelaskan tetapi luwes.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- melatih **Logistic Regression** dan membacanya di **Nomogram**
- membaca aturan dari **CN2 Rule Induction**
- mengenal pengaturan utama **SVM**
- melihat bahwa satu pengaturan bisa sangat mengubah hasil

## Konsep singkat

| Algoritma | Cara menebak |
|---|---|
| **Logistic Regression** | Setiap fitur menyumbang poin, lalu jumlah poin diubah menjadi peluang |
| **CN2 Rule Induction** | Aturan berbentuk "jika … maka …" |
| **SVM** (*support vector machine*) | Mencari batas yang memisahkan kelas dengan jarak selebar mungkin |

- **Regularisasi** menahan model agar tidak terlalu mengikuti data latih. **Ridge (L2)** mengecilkan pengaruh fitur, sedangkan **Lasso (L1)** bisa membuatnya nol.
- **Kernel** pada SVM menentukan bentuk batasnya: **Linear** berupa garis lurus, **RBF** bisa melengkung.

## Dataset

Keduanya bawaan Orange:

| Dataset | Isi | Dipakai untuk |
|---|---|---|
| `titanic` | 2.201 orang; fitur `status`, `age`, `sex`; target `survived` | Membaca model |
| `heart_disease` | 303 pasien, 13 fitur, target `diameter narrowing` | Membandingkan algoritma |

## Langkah praktik

### A. Logistic Regression dan Nomogram

1. Tambahkan **File** bernama `Titanic` dan pilih `titanic`. Hubungkan ke **Logistic Regression**. Biarkan pengaturannya.

    <figure markdown="span">
      [![Jendela Logistic Regression: Ridge (L2) dengan C=1](../assets/images/bab-22/01-logistic.png)](../assets/images/bab-22/01-logistic.png)
      <figcaption>Gambar 22.1. Pengaturan Logistic Regression</figcaption>
    </figure>

    Semakin ke arah **Strong**, semakin kuat regularisasinya.

2. Hubungkan **Logistic Regression** ke **Nomogram**. Di **Target class**, pilih `yes` (selamat).

    <figure markdown="span">
      [![Nomogram dengan kelas target yes: sex, status, dan age beserta skala peluang](../assets/images/bab-22/02-nomogram.png)](../assets/images/bab-22/02-nomogram.png)
      <figcaption>Gambar 22.2. Pengaruh setiap fitur terhadap keselamatan</figcaption>
    </figure>

    Semakin ke kanan sebuah nilai, semakin besar poinnya untuk selamat. Garis `sex` paling panjang, jadi pengaruhnya paling besar: `female` menambah sekitar 2,4 poin. Titik biru menunjukkan orang yang sedang dihitung (`male`, `crew`, `adult`), dan peluang selamatnya sekitar 23%.

3. Seret titik biru `sex` ke `female` dan titik `status` ke `first`. Lihat titik abu-abu di **Probabilities (%)**: peluang selamat naik menjadi sekitar 88%.

    <figure markdown="span">
      [![Nomogram dengan titik sex di female dan status di first; titik peluang mendekati 90 persen](../assets/images/bab-22/03-nomogram-geser.png)](../assets/images/bab-22/03-nomogram-geser.png)
      <figcaption>Gambar 22.3. Peluang perempuan dewasa kelas satu</figcaption>
    </figure>

### B. Aturan dengan CN2

1. Hubungkan `Titanic` ke **CN2 Rule Induction**. Biarkan pengaturannya.

    <figure markdown="span">
      [![Jendela CN2 Rule Induction dengan Rule ordering Ordered](../assets/images/bab-22/04-cn2.png)](../assets/images/bab-22/04-cn2.png)
      <figcaption>Gambar 22.4. Pengaturan CN2 Rule Induction</figcaption>
    </figure>

2. Hubungkan **CN2 Rule Induction** ke **CN2 Rule Viewer**. Centang **Compact view**, lalu lebarkan kolom jika perlu.

    <figure markdown="span">
      [![CN2 Rule Viewer berisi 15 aturan bernomor 0 sampai 14](../assets/images/bab-22/05-rule-viewer.png)](../assets/images/bab-22/05-rule-viewer.png)
      <figcaption>Gambar 22.5. Daftar aturan yang dihasilkan</figcaption>
    </figure>

    Dalam mode **Ordered**, aturan dibaca **dari atas ke bawah** dan yang pertama cocok dipakai. Contohnya aturan 3: laki-laki kelas dua ditebak tidak selamat. **Distribution** `[154, 14]` berarti 154 tidak selamat dan 14 selamat. Aturan terakhir, `TRUE`, berlaku untuk siapa pun yang tidak cocok dengan aturan lain.

!!! warning "Jangan membaca satu aturan secara terpisah"
    Aturan 5 berbunyi `status=second` maka selamat. Itu bukan berarti semua penumpang kelas dua selamat: laki-laki kelas dua sudah ditangani aturan 2 dan 3 di atasnya.

### C. SVM dan perbandingan

1. Tambahkan **SVM** dan buka jendelanya. Biarkan pengaturannya.

    <figure markdown="span">
      [![Jendela SVM: Cost 1, kernel RBF, dan Iteration limit 100](../assets/images/bab-22/06-svm.png)](../assets/images/bab-22/06-svm.png)
      <figcaption>Gambar 22.6. Pengaturan SVM</figcaption>
    </figure>

    **Cost (C)** mengatur seberapa berat kesalahan dihukum. **Iteration limit** membatasi lamanya pencarian batas.

2. Tambahkan **File** bernama `Jantung` dengan dataset `heart_disease` dan hubungkan ke **Test and Score**. Hubungkan juga **Logistic Regression**, **CN2 Rule Induction**, dan **SVM** ke **Test and Score**.

    <figure markdown="span">
      [![Test and Score: CA Logistic Regression 0,848, CN2 0,657, SVM 0,818](../assets/images/bab-22/07-skor.png)](../assets/images/bab-22/07-skor.png)
      <figcaption>Gambar 22.7. Perbandingan pada data jantung</figcaption>
    </figure>

    Pengujiannya **Cross validation** 5 bagian, sama seperti di Bab 21.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-22/08-kanvas-akhir.png)](../assets/images/bab-22/08-kanvas-akhir.png)
  <figcaption>Gambar 22.8. Workflow akhir</figcaption>
</figure>

## Membaca hasil

| Model | AUC | CA |
|---|---|---|
| Logistic Regression | 0,910 | 0,848 |
| SVM | 0,887 | 0,818 |
| CN2 Rule Induction | 0,758 | 0,657 |

- **Logistic Regression** terbaik di sini, padahal termasuk yang sederhana. Model rumit tidak selalu menang.
- **CN2** tertinggal dengan pengaturan bawaan. Sebelum membuangnya, coba dulu pengaturan lain (latihan 2).
- Mencoba banyak pengaturan lalu memilih nilai tertinggi bisa memberi gambaran yang terlalu bagus. Cara yang lebih aman dibahas di Bab 31.

**AUC** untuk **SVM** bisa berbeda sekitar 0,001 setiap kali dijalankan.

Nomogram menunjukkan **hubungan** dalam data, bukan sebab-akibat.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Peluang di **Nomogram** terasa terbalik | **Target class** masih `no` | Pilih `yes` |
| **Nomogram** atau **CN2 Rule Viewer** kosong | Widget model belum menerima data | Hubungkan **File** ke widget modelnya |
| **SVM** jauh lebih buruk dari dugaan | Pencarian berhenti di **Iteration limit** | Naikkan batasnya atau hapus centangnya |
| Aturan CN2 tampak bertentangan | Aturan dibaca satu per satu | Baca berurutan dari atas |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di **Logistic Regression**, ubah **Regularization type** menjadi **Lasso (L1)**. Apakah **CA** pada data jantung berubah?

    ??? success "Lihat jawaban"
        Tidak, tetap 0,848. **AUC** hanya bergeser dari 0,910 menjadi 0,913.

2. Di **CN2 Rule Induction**, ubah **Rule ordering** menjadi **Unordered**. Berapa **CA**-nya?

    ??? success "Lihat jawaban"
        0,822, naik jauh dari 0,657. Dalam mode ini semua aturan yang cocok ikut menentukan tebakan, bukan hanya yang pertama.

3. Di **SVM**, pilih kernel **Linear**. Catat **CA**-nya, lalu hapus centang **Iteration limit**. Apa yang terjadi?

    ??? success "Lihat jawaban"
        Dengan batas 100 iterasi, **CA** hanya 0,743. Tanpa batas, menjadi 0,838. Kernel **Linear** bukan buruk, tetapi pencariannya berhenti terlalu cepat.

4. Menurut **Nomogram**, manakah yang lebih menaikkan peluang selamat: menjadi `female` atau menjadi `child`?

    ??? success "Lihat jawaban"
        `female`, sekitar 2,4 poin. `child` hanya sekitar 1 poin.

## Ringkasan

- **Logistic Regression** menjumlahkan poin setiap fitur, dan **Nomogram** menampilkannya.
- **CN2** menghasilkan aturan yang dibaca berurutan dalam mode **Ordered**.
- **SVM** luwes, tetapi perhatikan **Kernel** dan **Iteration limit**.
- Pengaturan bisa sama pentingnya dengan pilihan algoritma.

Untuk mencocokkan hasil, buka berkas workflow berikut di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-22-klasifikasi-lanjutan.ows){ .md-button .md-button--primary download="bab-22-klasifikasi-lanjutan.ows" }

**Bab berikutnya:** [Bab 23: Regresi](bab-23-regresi.md).
