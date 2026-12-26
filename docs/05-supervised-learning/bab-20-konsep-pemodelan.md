# Bab 20: Konsep Pemodelan

**Tingkat:** Menengah · **Prasyarat:** [Bab 8](../02-data/bab-08-memilih-data.md) dan [Bab 18](../04-persiapan-data/bab-18-rekayasa-fitur.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Membuat model di Orange hanya perlu beberapa klik. Yang lebih sulit adalah mengetahui apakah model itu bisa dipercaya. Bab ini membahas dasarnya sebelum Anda mempelajari berbagai algoritma.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- membedakan learner dan model
- membagi data menjadi data latih dan data uji
- mengenali overfitting
- mengenali kebocoran data

## Konsep singkat

| Istilah | Arti |
|---|---|
| **Learner** | Resep belajar: algoritma beserta pengaturannya, belum melihat data |
| **Model** | Hasil learner setelah belajar dari data, siap menebak |
| **Data latih** | Data yang dipakai untuk belajar |
| **Data uji** | Data yang disimpan untuk menguji, tidak dipakai belajar |
| **Overfitting** | Model menghafal data latih sehingga kurang baik pada data baru |
| **Underfitting** | Model terlalu sederhana sehingga kurang baik di keduanya |
| **Kebocoran data** | Model mendapat informasi yang seharusnya belum tersedia saat menebak |

Ibarat belajar untuk ujian: data latih adalah soal latihan, data uji adalah soal ujian. Siswa yang menghafal jawaban latihan belum tentu lulus ujian.

## Dataset

Bab ini memakai `heart_disease`, dataset bawaan Orange: 303 pasien dengan 13 fitur. Targetnya `diameter narrowing`, bernilai `1` jika ada penyempitan pembuluh darah jantung dan `0` jika tidak.

Model di bab ini hanya untuk belajar, bukan untuk diagnosis.

## Langkah praktik

### A. Learner dan model

1. Tambahkan widget **File** dan pilih `heart_disease`. Hubungkan ke widget **Tree** (kategori **Model**), lalu ubah judulnya menjadi `Tree Dibatasi` (klik kanan widget, **Rename**). Buka jendelanya dan isi **Limit the maximal tree depth to** dengan `3`.

    <figure markdown="span">
      [![Jendela Tree bernama Tree Dibatasi dengan kedalaman maksimal 3](../assets/images/bab-20/01-tree-dibatasi.png)](../assets/images/bab-20/01-tree-dibatasi.png)
      <figcaption>Gambar 20.1. Pohon dengan kedalaman dibatasi</figcaption>
    </figure>

    Algoritma yang dipakai adalah pohon keputusan (*decision tree*): serangkaian pertanyaan bertingkat yang berakhir pada tebakan.

2. Hubungkan `Tree Dibatasi` ke **Tree Viewer**. Di jendelanya, pilih **2 levels** pada **Depth** dan centang **Show details in non-leaves**.

    <figure markdown="span">
      [![Tree Viewer menampilkan dua tingkat teratas pohon: thal, lalu chest pain dan major vessels colored](../assets/images/bab-20/02-tree-viewer.png)](../assets/images/bab-20/02-tree-viewer.png)
      <figcaption>Gambar 20.2. Model yang dipelajari dari data</figcaption>
    </figure>

    Ini **model**-nya: pertanyaan pertama adalah `thal`, lalu `chest pain` atau `major vessels colored`. Angka `54.1%, 164/303` berarti 164 dari 303 pasien di kotak itu masuk kelas `0`. Pilihan **Depth** hanya mengatur tampilan; model lengkapnya punya 15 simpul dan 8 daun.

### B. Data latih dan data uji

1. Hubungkan **File** ke **Data Sampler**. Pilih **Fixed proportion of data** sebesar `70 %`, biarkan **Replicable (deterministic) sampling** tercentang, lalu klik **Sample Data**.

    <figure markdown="span">
      [![Data Sampler dengan proporsi 70 persen; keluaran 213 dan 90 baris](../assets/images/bab-20/03-data-sampler.png)](../assets/images/bab-20/03-data-sampler.png)
      <figcaption>Gambar 20.3. Membagi data latih dan data uji</figcaption>
    </figure>

    Sebanyak 213 baris menjadi data latih dan 90 baris disisihkan sebagai data uji.

2. Hubungkan **Data Sampler** ke **Test and Score** (kategori **Evaluate**). Klik dua kali garis penghubungnya, lalu tarik garis dari **Remaining Data** ke **Test Data**. Klik **OK**.

    <figure markdown="span">
      [![Edit Links: Data Sample ke Data, Remaining Data ke Test Data](../assets/images/bab-20/04-edit-links.png)](../assets/images/bab-20/04-edit-links.png)
      <figcaption>Gambar 20.4. Menyambungkan data uji</figcaption>
    </figure>

### C. Overfitting

1. Tambahkan satu widget **Tree** lagi bernama `Tree Bebas`. Jangan sambungkan data ke widget ini. Hapus centang pada **Min. number of instances in leaves**, **Do not split subsets smaller than**, **Limit the maximal tree depth to**, dan **Stop when majority reaches**.

    <figure markdown="span">
      [![Jendela Tree bernama Tree Bebas dengan semua batasan dimatikan](../assets/images/bab-20/05-tree-bebas.png)](../assets/images/bab-20/05-tree-bebas.png)
      <figcaption>Gambar 20.5. Pohon tanpa batasan</figcaption>
    </figure>

    Tanpa data, widget ini hanya mengirim **learner**.

2. Hubungkan `Tree Bebas` dan `Tree Dibatasi` ke **Test and Score**. Di jendelanya, pilih **Test on train data**.

    <figure markdown="span">
      [![Test and Score pada data latih: CA Tree Bebas 1,000 dan Tree Dibatasi 0,869](../assets/images/bab-20/06-test-on-train.png)](../assets/images/bab-20/06-test-on-train.png)
      <figcaption>Gambar 20.6. Nilai pada data latih</figcaption>
    </figure>

    `Tree Bebas` mendapat **CA** (*classification accuracy*, bagian tebakan yang benar) 1,000: tidak salah satu pun. Peringatan di bagian bawah hanya mengingatkan bahwa data uji belum dipakai.

3. Sekarang pilih **Test on test data**.

    <figure markdown="span">
      [![Test and Score pada data uji: CA Tree Bebas 0,778 dan Tree Dibatasi 0,800](../assets/images/bab-20/07-test-on-test.png)](../assets/images/bab-20/07-test-on-test.png)
      <figcaption>Gambar 20.7. Nilai pada data uji</figcaption>
    </figure>

    Pada 90 pasien yang belum pernah dilihat, `Tree Bebas` turun menjadi 0,778, sedangkan `Tree Dibatasi` 0,800.

### D. Kebocoran data

Bayangkan data rumah sakit memuat biaya tindakan, yang baru tercatat **setelah** pasien didiagnosis. Kita simulasikan kolom itu.

1. Hubungkan **File** ke **Formula**. Klik **New**, pilih **Numeric**, beri nama `biaya_tindakan`, isi ekspresi berikut, lalu klik **Send**.

    ```text
    500 + 2000 * int(diameter_narrowing)
    ```

    <figure markdown="span">
      [![Formula membuat kolom biaya_tindakan dari diameter_narrowing](../assets/images/bab-20/08-formula.png)](../assets/images/bab-20/08-formula.png)
      <figcaption>Gambar 20.8. Membuat kolom yang bocor</figcaption>
    </figure>

2. Tambahkan **Test and Score** kedua bernama `Uji Bocor`. Hubungkan **Formula** dan `Tree Dibatasi` ke widget ini, dan biarkan **Cross validation** terpilih.

    <figure markdown="span">
      [![Uji Bocor: semua metrik Tree Dibatasi bernilai 1,000](../assets/images/bab-20/09-uji-bocor.png)](../assets/images/bab-20/09-uji-bocor.png)
      <figcaption>Gambar 20.9. Hasil yang terlalu bagus</figcaption>
    </figure>

    **Cross validation** menguji model bergantian pada beberapa bagian data (dibahas di Bab 24). Semua nilainya 1,000, padahal ini data uji. Model cukup membaca `biaya_tindakan` untuk mengetahui jawabannya.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-20/10-kanvas-akhir.png)](../assets/images/bab-20/10-kanvas-akhir.png)
  <figcaption>Gambar 20.10. Workflow akhir</figcaption>
</figure>

## Membaca hasil

| Model | Data latih | Data uji |
|---|---|---|
| `Tree Bebas` | 1,000 | 0,778 |
| `Tree Dibatasi` | 0,869 | 0,800 |

- **Nilai pada data latih menipu.** `Tree Bebas` tampak sempurna, tetapi selisihnya dengan data uji besar. Itu tanda overfitting.
- **Selisih pada data uji kecil.** Dari 90 pasien, 0,778 berarti 70 tebakan benar dan 0,800 berarti 72. Dengan pembagian data yang berbeda, urutannya bisa berubah (lihat latihan 2).
- **Nilai yang terlalu bagus patut dicurigai.** Untuk setiap fitur, tanyakan: apakah nilainya sudah diketahui pada saat kita ingin menebak?

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Nilai data latih dan data uji persis sama | **Data Sample** tersambung ke **Test Data** | Sambungkan **Remaining Data** ke **Test Data** lewat **Edit Links** |
| Peringatan *Test data is present but unused* | Pilihan penguji bukan **Test on test data** | Pilih **Test on test data** |
| Akurasi 1,000 pada data baru | Ada fitur yang bocor | Periksa asal setiap fitur, lalu buang yang bocor |
| Model dipilih dari nilai data latih | Overfitting tidak terlihat | Bandingkan pada data yang tidak dipakai belajar |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Ubah kedalaman `Tree Dibatasi` menjadi `1`. Berapa **CA** pada data latih dan data uji? Apa namanya?

    ??? success "Lihat jawaban"
        Data latih 0,761 dan data uji 0,767. Keduanya lebih rendah daripada kedalaman 3: modelnya terlalu sederhana (**underfitting**).

2. Kembalikan kedalaman ke `3`. Di **Test and Score**, pilih **Cross validation** (5 bagian). Model mana yang **CA**-nya lebih tinggi?

    ??? success "Lihat jawaban"
        `Tree Bebas` 0,751 dan `Tree Dibatasi` 0,732, kebalikan dari hasil pada data uji. Selisih sekecil ini belum cukup untuk memastikan model mana yang lebih baik.

3. Sebuah model menebak apakah pelanggan akan berhenti berlangganan. Salah satu fiturnya `alasan_berhenti`. Apa masalahnya?

    ??? success "Lihat jawaban"
        Kebocoran data. Alasan berhenti baru ada setelah pelanggan berhenti, sehingga tidak tersedia saat menebak.

4. Manakah yang merupakan learner: `Tree Bebas` yang belum diberi data, atau pohon yang tampil di **Tree Viewer**?

    ??? success "Lihat jawaban"
        `Tree Bebas` yang belum diberi data. Pohon di **Tree Viewer** adalah model.

## Ringkasan

- **Learner** adalah resep, **model** adalah hasil belajar dari data.
- Uji model pada data yang tidak dipakai untuk belajar.
- **Overfitting** terlihat dari nilai data latih yang jauh di atas nilai data uji.
- **Kebocoran data** membuat hasil tampak bagus tetapi tidak berguna di dunia nyata.

Untuk mencocokkan hasil, buka berkas workflow berikut di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-20-konsep-pemodelan.ows){ .md-button .md-button--primary download="bab-20-konsep-pemodelan.ows" }

**Bab berikutnya:** [Bab 21: Klasifikasi Dasar](bab-21-klasifikasi-dasar.md).
