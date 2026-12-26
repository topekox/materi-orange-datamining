# Bab 33: Memasang Add-on dan Explain

**Tingkat:** Mahir · **Prasyarat:** [Bab 30](../07-teknik-lanjutan/bab-30-ensemble-neural-network.md) · **Add-on:** Explain 0.6.11 (dipasang di bab ini) · **Versi yang dipakai:** Orange 3.41.0 di macOS

Model menebak seorang pasien berisiko 96%. Dokter pasti bertanya: **mengapa?** Satu pohon keputusan bisa dibaca langsung, tetapi gabungan 100 pohon tidak. Add-on **Explain** membantu menjawabnya. Sebelum itu, Anda belajar cara memasang add-on.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- memasang add-on Orange
- mengetahui fitur mana yang paling diandalkan model
- menjelaskan mengapa model memberi tebakan tertentu untuk satu orang
- membedakan penjelasan model dari sebab-akibat

## Konsep singkat

**Add-on** adalah paket tambahan yang membawa widget baru, misalnya untuk teks, gambar, atau peta. Add-on dipasang sekali, lalu widgetnya muncul di toolbox.

Add-on **Explain** menjawab empat pertanyaan:

| Widget | Pertanyaan |
|---|---|
| **Feature Importance** | Fitur mana yang paling penting? |
| **Explain Model** | Ke arah mana setiap fitur mendorong tebakan? |
| **ICE** | Apa yang terjadi jika satu fitur diubah? |
| **Explain Prediction** | Mengapa tebakan untuk orang ini demikian? |

**SHAP** adalah cara membagi "jasa" sebuah tebakan kepada setiap fitur. Bayangkan tim yang menang bersama: SHAP menghitung sumbangan setiap pemain. Sumbangan bisa positif (menaikkan peluang) atau negatif (menurunkannya). **Explain Model** dan **Explain Prediction** memakai SHAP.

## Dataset

Bab ini memakai `heart_disease`, dataset bawaan Orange: 303 pasien dengan 13 fitur. Targetnya `diameter narrowing` (`1` berarti ada penyempitan pembuluh). Fitur yang sering muncul:

| Fitur | Arti |
|---|---|
| `major vessels colored` | Jumlah pembuluh besar yang tampak saat pemeriksaan (0-3) |
| `chest pain` | Jenis nyeri dada. `asymptomatic` berarti tanpa gejala |
| `thal` | Hasil tes thallium: `normal`, `fixed defect`, atau `reversable defect` |
| `max HR` | Detak jantung tertinggi saat tes |

## Langkah praktik

### A. Memasang add-on

Anda membutuhkan koneksi internet.

1. Pilih menu **Options > Add-ons...**. Tunggu daftarnya muncul, lalu centang **Explain**. Kolom **Action** berubah menjadi **Install**.

    <figure markdown="span">
      [![Dialog Installer dengan add-on Explain tercentang dan Action Install](../assets/images/bab-33/01-dialog-add-ons.png)](../assets/images/bab-33/01-dialog-add-ons.png)
      <figcaption>Gambar 33.1. Memilih add-on Explain</figcaption>
    </figure>

    Nomor versi di komputer Anda mungkin lebih baru.

2. Klik **OK** dan tunggu pemasangan selesai. Simpan pekerjaan Anda, lalu buka ulang Orange saat diminta.

3. Periksa toolbox. Sekarang ada kategori **Explain** berisi lima widget.

    <figure markdown="span">
      [![Kategori Explain di toolbox berisi lima widget](../assets/images/bab-33/02-kategori-explain.png)](../assets/images/bab-33/02-kategori-explain.png)
      <figcaption>Gambar 33.2. Kategori baru di toolbox</figcaption>
    </figure>

    Untuk melepas add-on, buka dialog yang sama dan hapus centangnya.

### B. Fitur yang paling penting

1. Tambahkan **File** bernama `Jantung` dan pilih `heart_disease`. Hubungkan ke **Random Forest**. Isi **Number of trees** dengan `100` dan centang **Replicable training**.

2. Hubungkan `Jantung` dan **Random Forest** ke **Feature Importance**. Isi **Top features** dengan `7`.

    <figure markdown="span">
      [![Feature Importance: thal, major vessels colored, dan chest pain paling penting](../assets/images/bab-33/03-feature-importance.png)](../assets/images/bab-33/03-feature-importance.png)
      <figcaption>Gambar 33.3. Fitur yang paling diandalkan model</figcaption>
    </figure>

    Widget ini mengacak satu kolom, lalu melihat seberapa jauh skornya turun. Mengacak `thal` menurunkan AUC sekitar 0,04, paling besar di antara semuanya. Garis hitam menunjukkan ketidakpastian hasil pengacakan.

### C. Arah pengaruh fitur

1. Hubungkan `Jantung` dan **Random Forest** ke **Explain Model**. Pilih `1` di **Target class** dan isi **Top features** dengan `7`.

    <figure markdown="span">
      [![Explain Model: sebaran nilai SHAP tujuh fitur teratas untuk kelas 1](../assets/images/bab-33/04-explain-model.png)](../assets/images/bab-33/04-explain-model.png)
      <figcaption>Gambar 33.4. Arah pengaruh setiap fitur</figcaption>
    </figure>

    Setiap titik adalah satu pasien. Cara membacanya:

    - **Posisi:** di kanan garis nol berarti mendorong tebakan ke arah `1` (ada penyempitan). Di kiri berarti sebaliknya.
    - **Warna:** merah berarti nilai fitur tinggi, biru berarti rendah. Untuk kategori seperti `chest pain` *asymptomatic*, merah berarti ya dan biru berarti tidak.

    Jadi `major vessels colored` yang tinggi menaikkan peluang, sedangkan `max HR` yang tinggi umumnya menurunkannya.

### D. Mengubah satu fitur

1. Hubungkan `Jantung` dan **Random Forest** ke **ICE**. Pilih `1` di **Target class** dan `age` di **Feature**.

    <figure markdown="span">
      [![ICE untuk age: rata-rata peluang naik di sekitar usia 55 sampai 60](../assets/images/bab-33/05-ice.png)](../assets/images/bab-33/05-ice.png)
      <figcaption>Gambar 33.5. Pengaruh usia pada tebakan</figcaption>
    </figure>

    Setiap garis abu-abu adalah satu pasien, dengan pertanyaan: "bagaimana tebakannya jika hanya usianya yang diubah?" Garis kuning adalah rata-ratanya. Peluang naik terutama pada usia 55 sampai 60, paling tinggi sekitar 0,06. Garis abu-abu menyebar lebar, artinya pengaruh usia berbeda untuk setiap pasien.

### E. Menjelaskan satu tebakan

1. Hubungkan `Jantung` ke **Data Table** bernama `Pilih Pasien`. Klik baris ke-2: laki-laki 67 tahun yang memang mengalami penyempitan.

    <figure markdown="span">
      [![Data Table dengan pasien baris kedua terpilih](../assets/images/bab-33/06-pilih-pasien.png)](../assets/images/bab-33/06-pilih-pasien.png)
      <figcaption>Gambar 33.6. Memilih satu pasien</figcaption>
    </figure>

2. Hubungkan **Random Forest**, `Jantung`, dan `Pilih Pasien` ke **Explain Prediction**. `Jantung` harus masuk ke **Background Data** dan `Pilih Pasien` ke **Data**. Pilih `1` di **Target class**.

    <figure markdown="span">
      [![Explain Prediction: tebakan 0,96 dari nilai dasar 0,49](../assets/images/bab-33/07-explain-prediction.png)](../assets/images/bab-33/07-explain-prediction.png)
      <figcaption>Gambar 33.7. Alasan di balik satu tebakan</figcaption>
    </figure>

    Tanpa mengetahui apa pun, model mulai dari **Base value** 0,49. Untuk pasien ini, tebakannya naik menjadi **0,96**. Bagian merah menaikkan peluang dan bagian biru menurunkannya. Penyumbang terbesar:

    - `major vessels colored` = 3: menambah 0,13
    - `chest pain=asymptomatic` = 1 (ya): menambah 0,07
    - `max HR` = 108: menambah 0,06

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-33/08-kanvas-akhir.png)](../assets/images/bab-33/08-kanvas-akhir.png)
  <figcaption>Gambar 33.8. Workflow akhir</figcaption>
</figure>

## Membaca hasil

- **Tiga fitur yang sama muncul di dua cara berbeda.** `thal`, `major vessels colored`, dan `chest pain` teratas di **Feature Importance** dan **Explain Model**, walaupun urutannya berbeda. Urutan bisa berbeda karena cara menghitungnya berbeda.
- **Yang dijelaskan adalah model, bukan penyakitnya.** "Mengubah `max HR` menurunkan tebakan" tidak berarti menaikkan detak jantung akan menyembuhkan pasien.
- **Pola yang aneh perlu ditanyakan.** Di data ini, pasien tanpa gejala nyeri justru lebih berisiko. Salah satu kemungkinannya, mereka diperiksa karena alasan lain yang serius. Penjelasan model membantu Anda menemukan pertanyaan seperti ini.
- **Model yang buruk tetap bisa dijelaskan.** Periksa skornya dulu di **Test and Score**, baru jelaskan.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Daftar add-on tidak muncul | Tidak ada koneksi internet atau memakai proxy | Periksa koneksi, atau atur proxy di pengaturan **Network** |
| Muncul *Insufficient permissions* | Orange dipasang di folder yang tidak bisa Anda ubah | Pasang Orange di folder pengguna, atau minta bantuan administrator |
| Kategori baru tidak muncul | Orange belum dibuka ulang | Tutup dan buka lagi Orange |
| Arah pengaruh terbalik | **Target class** masih `0` | Pilih `1` |
| **ICE** menampilkan *Data has been sampled* | Widget ini menggambar paling banyak 300 baris, sedangkan datanya 303 | Tidak perlu diperbaiki |
| **Explain Prediction** hanya menjelaskan satu baris | Widget ini memang memakai baris pertama saja | Pilih satu baris, atau pakai **Explain Predictions** untuk banyak baris |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di **Feature Importance**, ganti **Score** menjadi **CA**. Apakah fitur teratasnya berubah?

    ??? success "Lihat jawaban"
        Urutannya bertukar: `major vessels colored` pertama dan `thal` kedua. Tiga fitur teratasnya tetap sama. Selisih keduanya lebih kecil daripada garis ketidakpastiannya, jadi keduanya sama pentingnya.

2. Di `Pilih Pasien`, klik baris ke-1. Berapa tebakannya, dan apa penyebab utamanya?

    ??? success "Lihat jawaban"
        0,18, jadi model menebak tidak ada penyempitan, dan itu benar. Penyebab utamanya `major vessels colored` = 0 (mengurangi 0,13) dan `chest pain` yang bukan `asymptomatic` (mengurangi 0,09).

3. Di **ICE**, pilih `max HR`. Ke mana arah garis kuningnya?

    ??? success "Lihat jawaban"
        Turun, sampai sekitar 0,12 pada detak tertinggi. Semakin tinggi detak jantung yang dicapai, semakin rendah peluang yang ditebak.

4. Ganti **Random Forest** dengan **Logistic Regression**. Apakah fitur teratas di **Explain Model** masih sama?

    ??? success "Lihat jawaban"
        Ya, `major vessels colored` dan `chest pain` *asymptomatic* tetap dua teratas. Jika dua model yang sangat berbeda mengandalkan fitur yang sama, polanya lebih meyakinkan.

## Ringkasan

- Add-on dipasang lewat **Options > Add-ons...**, lalu Orange dibuka ulang.
- **Feature Importance** menunjukkan fitur yang penting, dan **Explain Model** menunjukkan arahnya.
- **ICE** memperlihatkan akibat mengubah satu fitur.
- **Explain Prediction** menjelaskan tebakan untuk satu orang.
- Penjelasan model bukan bukti sebab-akibat.

Untuk mencocokkan hasil, buka berkas workflow berikut di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-33-addon-dan-explain.ows){ .md-button .md-button--primary download="bab-33-addon-dan-explain.ows" }

Jika add-on belum terpasang, Orange menampilkan pesan ini. Klik **Install add-ons** untuk memasangnya, lalu buka ulang Orange dan berkasnya.

<figure markdown="span">
  [![Pesan bahwa workflow membutuhkan paket Orange3-Explain](../assets/images/bab-33/09-tanpa-add-on.png)](../assets/images/bab-33/09-tanpa-add-on.png)
  <figcaption>Gambar 33.9. Pesan saat add-on belum terpasang</figcaption>
</figure>

**Bab berikutnya:** Bab 34, Text (sedang disiapkan).
