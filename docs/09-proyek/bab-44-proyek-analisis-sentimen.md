# Bab 44: Proyek 6, Analisis Sentimen

**Tingkat:** Mahir · **Prasyarat:** [Bab 34](../08-add-on/bab-34-text.md) dan [Bab 25](../05-supervised-learning/bab-25-prediksi-data-baru.md) · **Add-on:** Text · **Versi yang dipakai:** Orange 3.41.0 di macOS

Sebuah toko daring menerima ribuan ulasan. Tidak ada waktu untuk membaca semuanya, tetapi keluhan harus cepat ditemukan. Anda akan membuat dua cara untuk menebak apakah sebuah ulasan bernada positif atau negatif, lalu membandingkannya.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- membersihkan teks bahasa Indonesia sehari-hari
- menebak sentimen dengan **kamus kata** dan dengan **model**
- membandingkan kedua cara pada ulasan yang sama
- menemukan kata yang menandai keluhan

## Konsep singkat

**Sentimen** adalah nada sebuah teks: positif atau negatif.

| Cara | Cara kerja | Butuh contoh berlabel? |
|---|---|---|
| **Kamus kata** | Menghitung kata positif dan negatif yang ada di daftar | Tidak |
| **Model** | Belajar sendiri dari ulasan yang sudah diberi label | Ya |

Kamus bisa langsung dipakai, tetapi hanya mengenal kata yang ada di daftarnya. Model mempelajari kata yang benar-benar dipakai pembeli, termasuk singkatan seperti "tdk" dan "gak".

## Dataset

**Ulasan belanja**: 2.000 ulasan produk dari Tokopedia, 1.000 positif dan 1.000 negatif.

| Kolom | Arti |
|---|---|
| `Kategori` | Jenis barang, misalnya `Elektronik` |
| `Ulasan` | Teks ulasan pembeli |
| `Sentimen` | **Target:** `positif` atau `negatif`, diberi label oleh manusia |

[:material-download: ulasan-belanja.csv](../assets/datasets/ulasan-belanja.csv){ .md-button download="ulasan-belanja.csv" }

Sumber: Sutoyo, R., Chowanda, A., Achmad, S., dkk. (2022). *PRDECT-ID Dataset*. Mendeley Data, V1. [doi.org/10.17632/574v66hf2v.1](https://doi.org/10.17632/574v66hf2v.1). Lisensi [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Perubahan: diambil 2.000 dari 5.400 ulasan secara acak dengan jumlah kedua sentimen yang sama, hanya tiga kolom yang disimpan, dan nama kategori serta label diterjemahkan. Sebelum diambil, ulasan yang sangat pendek, kembar, berisi kata kasar, atau mungkin memuat nama orang dibuang. Tanda `??` di beberapa ulasan sudah ada di data aslinya.

??? info "Label yang bocor ke dalam teks"
    Di data asli, 42 ulasan memuat kata "positive" atau "negative" di tempat yang aneh, misalnya "Negative service". Kata itu bisa membocorkan jawaban kepada model, jadi semuanya dibuang. Selalu baca sebagian data sebelum memakainya.

## Langkah praktik

### A. Merumuskan masalah

- **Pertanyaan:** apakah sebuah ulasan positif atau negatif, dan apa yang dikeluhkan?
- **Kesalahan yang lebih berat:** keluhan yang dikira positif, karena tidak akan ditangani.
- **Ukuran keberhasilan:** ulasan yang ditebak benar, dan jumlah keluhan yang terlewat.

### B. Memuat ulasan

1. Pasang add-on **Text** jika belum ada. Caranya sama dengan [Bab 33](../08-add-on/bab-33-addon-dan-explain.md#a-memasang-add-on).

2. Tambahkan widget **File** dan beri nama `Ulasan`. Buka `ulasan-belanja.csv`. Ubah **Role** `Kategori` menjadi **meta** dan `Sentimen` menjadi **target**, lalu klik **Apply**.

    <figure markdown="span">
      [![Widget File dengan Sentimen sebagai target](../assets/images/bab-44/01-file.png)](../assets/images/bab-44/01-file.png)
      <figcaption>Gambar 44.1. Data ulasan belanja</figcaption>
    </figure>

3. Hubungkan `Ulasan` ke **Corpus** dan beri nama `Korpus`. Pilih **Indonesian** di **Language**. Pastikan `Ulasan` ada di **Used text features**.

    <figure markdown="span">
      [![Corpus dengan bahasa Indonesian dan kolom Ulasan](../assets/images/bab-44/02-corpus.png)](../assets/images/bab-44/02-corpus.png)
      <figcaption>Gambar 44.2. Mengubah data menjadi korpus</figcaption>
    </figure>

4. Hubungkan `Korpus` ke **Corpus Viewer** dan beri nama `Baca Ulasan`. Bacalah beberapa ulasan.

    <figure markdown="span">
      [![Corpus Viewer menampilkan ulasan pertama](../assets/images/bab-44/03-baca-ulasan.png)](../assets/images/bab-44/03-baca-ulasan.png)
      <figcaption>Gambar 44.3. Membaca ulasan</figcaption>
    </figure>

    Bahasanya tidak baku: "gak", "kalo", "lengkapnlah". Inilah tantangan utama proyek ini.

### C. Membersihkan teks

1. Hubungkan `Korpus` ke **Preprocess Text**. Di **Tokenization**, pilih **Regexp** dan biarkan polanya `\w+`. Pilihan ini membuang tanda baca.

2. Di **Filtering**, hapus centang **Stopwords** dan centang **Regexp**. Ganti isi kotaknya dengan pola berikut.

    ```text
    ^(yang|yg|dan|di|ke|dari|dr|ini|itu|untuk|utk|buat|dengan|dgn|saya|sy|aku|gan|kak|nya|ya|yaa|juga|jg|ada|sudah|sdh|udah|udh|pada|karena|krn|atau|jadi|jd|sih|deh|dong|lah|kok|aja|saja|akan|lagi|lg|pas|kalau|kalo|klo|oleh|sebagai|seperti|para|the)$
    ```

    Pola ini membuang kata umum yang tidak membawa nada, seperti "yang" dan "di", termasuk singkatannya. Tanda `|` berarti "atau", sedangkan `^` dan `$` memastikan hanya kata yang persis sama yang dibuang.

3. Centang **Document frequency**, pilih **Absolute**, dan isi `5` dan `2000`.

    <figure markdown="span">
      [![Preprocess Text dengan filter Regexp dan Document frequency 5 sampai 2000](../assets/images/bab-44/04-preprocess.png)](../assets/images/bab-44/04-preprocess.png)
      <figcaption>Gambar 44.4. Membersihkan teks</figcaption>
    </figure>

    Kata yang muncul di kurang dari 5 ulasan dibuang. Tersisa 809 kata berbeda (**Types**).

!!! warning "Jangan buang kata tidak"
    Daftar **Stopwords** bahasa Indonesia bawaan ikut membuang "tidak" dan "kurang". Akibatnya, "tidak bagus" berubah menjadi "bagus". Karena itu, kita memakai pola sendiri.

### D. Menyiapkan data uji

1. Hubungkan **Preprocess Text** ke **Bag of Words**. Biarkan pengaturan bawaannya.

    <figure markdown="span">
      [![Bag of Words dengan Term Frequency Count](../assets/images/bab-44/05-bag-of-words.png)](../assets/images/bab-44/05-bag-of-words.png)
      <figcaption>Gambar 44.5. Mengubah kata menjadi angka</figcaption>
    </figure>

2. Hubungkan **Bag of Words** ke **Data Sampler**. Atur **Fixed proportion of data** ke 70%, centang kedua pilihan di **Options**, lalu klik **Sample Data**.

    <figure markdown="span">
      [![Data Sampler: 1400 dan 600 ulasan](../assets/images/bab-44/06-data-sampler.png)](../assets/images/bab-44/06-data-sampler.png)
      <figcaption>Gambar 44.6. Memisahkan data uji</figcaption>
    </figure>

    1.400 ulasan untuk melatih model, dan 600 untuk menguji **kedua** cara.

### E. Cara 1: kamus kata

1. Hubungkan **Data Sampler** ke **Sentiment Analysis** dan beri nama `Kamus`. Ganti sambungannya menjadi **Remaining Data** ke **Corpus**. Pilih **Multilingual sentiment** dengan bahasa **Indonesian**.

    <figure markdown="span">
      [![Sentiment Analysis dengan Multilingual sentiment bahasa Indonesian](../assets/images/bab-44/07-kamus.png)](../assets/images/bab-44/07-kamus.png)
      <figcaption>Gambar 44.7. Menilai dengan kamus kata</figcaption>
    </figure>

    Saat pertama dipakai, kamusnya diunduh, jadi perlu internet. Widget ini menambah kolom `sentiment`: di atas nol berarti lebih banyak kata positif, di bawah nol berarti lebih banyak kata negatif.

2. Hubungkan `Kamus` ke **Formula** dan beri nama `Tebakan Kamus`. Klik **New > Categorical**, beri nama `Tebakan`, isi rumus berikut, lalu klik **Send**.

    ```text
    "positif" if sentiment > 0 else "negatif" if sentiment < 0 else "tidak tahu"
    ```

    <figure markdown="span">
      [![Formula mengubah skor menjadi tebakan](../assets/images/bab-44/08-tebakan-kamus.png)](../assets/images/bab-44/08-tebakan-kamus.png)
      <figcaption>Gambar 44.8. Mengubah skor menjadi tebakan</figcaption>
    </figure>

3. Hubungkan `Tebakan Kamus` ke **Pivot Table** dan beri nama `Hasil Kamus`. Pilih `Sentimen` di **Rows** dan `Tebakan` di **Columns**.

    <figure markdown="span">
      [![Pivot Table sentimen dan tebakan kamus](../assets/images/bab-44/09-hasil-kamus.png)](../assets/images/bab-44/09-hasil-kamus.png)
      <figcaption>Gambar 44.9. Hasil kamus kata</figcaption>
    </figure>

    Kamus menebak benar 136 + 255 = 391 dari 600 ulasan (65%). Ulasan positif cukup baik, tetapi dari 300 keluhan hanya 136 yang ditemukan. 70 keluhan malah dikira positif.

### F. Cara 2: model

1. Tambahkan **Logistic Regression** dan **Naive Bayes**. Hubungkan keduanya dan **Data Sampler** ke **Test and Score**, lalu beri nama `Bandingkan`. Atur **Number of folds** ke 5 dan pilih `negatif` di **Evaluation results for target**.

    <figure markdown="span">
      [![Test and Score membandingkan dua model](../assets/images/bab-44/10-bandingkan.png)](../assets/images/bab-44/10-bandingkan.png)
      <figcaption>Gambar 44.10. Membandingkan model</figcaption>
    </figure>

    **Logistic Regression** lebih baik: **CA** 0,932 dan **Recall** 0,946 untuk ulasan negatif.

2. Hubungkan **Data Sampler** ke **Logistic Regression**. Tambahkan **Predictions** dan beri nama `Uji Akhir`. Hubungkan **Logistic Regression** dan **Data Sampler** ke sana, lalu ganti sambungan dari **Data Sampler** menjadi **Remaining Data** ke **Data**.

3. Hubungkan `Uji Akhir` ke **Confusion Matrix**, lalu klik **Select Misclassified**.

    <figure markdown="span">
      [![Confusion Matrix: 281 dan 278 benar, 41 salah](../assets/images/bab-44/11-confusion-matrix.png)](../assets/images/bab-44/11-confusion-matrix.png)
      <figcaption>Gambar 44.11. Hasil model pada ulasan uji</figcaption>
    </figure>

    Pada 600 ulasan yang sama:

    | | Kamus | Model |
    |---|---|---|
    | Ditebak benar | 391 (65%) | 559 (93%) |
    | Keluhan yang ditemukan | 136 dari 300 | 281 dari 300 |
    | Keluhan yang dikira positif | 70 | 19 |

### G. Membaca kesalahan

1. Hubungkan **Confusion Matrix** ke **Corpus Viewer** dan beri nama `Salah Tebak`.

    <figure markdown="span">
      [![Corpus Viewer berisi 41 ulasan yang salah ditebak](../assets/images/bab-44/12-salah-tebak.png)](../assets/images/bab-44/12-salah-tebak.png)
      <figcaption>Gambar 44.12. Ulasan yang salah ditebak</figcaption>
    </figure>

    Baca beberapa dari 41 ulasan ini. Banyak yang nadanya memang campuran, misalnya: "Pengiriman lambat, tidak sesuai jadwal, tetapi puas." Ada juga kata yang salah ketik atau dipanjangkan, seperti "mantaapppp", sehingga model tidak mengenalnya.

### H. Mencari keluhan utama

1. Hubungkan **Logistic Regression** ke **Data Table** dan beri nama `Kata Penentu`. Klik judul kolom `positif` sampai angka paling kecil ada di atas.

    <figure markdown="span">
      [![Data Table koefisien: tidak, kurang, dan kecewa di atas](../assets/images/bab-44/13-kata-penentu.png)](../assets/images/bab-44/13-kata-penentu.png)
      <figcaption>Gambar 44.13. Kata yang menandai ulasan negatif</figcaption>
    </figure>

    Angka negatif menarik tebakan ke arah `negatif`. Tiga teratas adalah "tidak", "kurang", dan "kecewa". Model juga menemukan sendiri bahwa "tdk", "gak", dan "ga" bermakna sama.

2. Hubungkan **Preprocess Text** ke **Select Rows** dan beri nama `Ulasan Negatif`. Buat syarat `Sentimen` **is** `negatif`.

3. Hubungkan `Ulasan Negatif` ke **Word Cloud** dan beri nama `Kata Keluhan`.

    <figure markdown="span">
      [![Word Cloud 1000 ulasan negatif](../assets/images/bab-44/14-kata-keluhan.png)](../assets/images/bab-44/14-kata-keluhan.png)
      <figcaption>Gambar 44.14. Kata di ulasan negatif</figcaption>
    </figure>

    Selain kata umum, tampak "sesuai" (140 kali), "dikirim" (118), "lama" (71), dan "rusak" (70). Untuk memastikan artinya, baca ulasannya di `Baca Ulasan`. "Sesuai" di sini biasanya bagian dari "tidak sesuai".

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir proyek](../assets/images/bab-44/15-kanvas-akhir.png)](../assets/images/bab-44/15-kanvas-akhir.png)
  <figcaption>Gambar 44.15. Workflow akhir</figcaption>
</figure>

Nama saluran di garis disembunyikan supaya gambarnya tidak penuh. Di layar Anda, namanya tetap terlihat. Garis hijau wajar: jenis datanya baru diperiksa saat dikirim.

## Membaca hasil

!!! example "Laporan singkat"
    **Pertanyaan.** Ulasan mana yang berisi keluhan, dan apa yang dikeluhkan?

    **Data.** 2.000 ulasan belanja, separuhnya negatif.

    **Hasil.** Pada 600 ulasan uji, model menebak benar 93%, sedangkan kamus kata 65%. Model menemukan 281 dari 300 keluhan.

    **Keluhan yang sering muncul.** Barang tidak sesuai pesanan, masalah pengiriman, dan barang rusak.

    **Usulan.** Pakai model untuk menyaring ulasan, lalu minta petugas membaca yang ditandai negatif lebih dulu.

    **Keterbatasan.** Jumlah kedua sentimen dibuat sama. Di toko sungguhan, ulasan positif biasanya jauh lebih banyak, jadi hasilnya perlu diuji ulang.

Tiga hal yang perlu diingat:

- **Kamus umum tidak mengenal bahasa pembeli.** "Mantap", "murah", dan "mahal" tidak ada di daftarnya.
- **Membersihkan teks bisa merusak arti.** Satu kata seperti "tidak" sangat menentukan.
- **Model hanya melihat kata, bukan maksud.** Sindiran seperti "bagus banget, sehari sudah rusak" bisa membuatnya salah.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| **Corpus** tidak menampilkan `Ulasan` | Tipe kolomnya bukan **text** | Ubah **Type** menjadi **text** di `Ulasan` |
| Skor turun menjadi sekitar 0,91 | **Stopwords** masih tercentang | Hapus centangnya, pakai **Regexp** |
| `Kamus` berisi 1.400 ulasan | Garisnya masih **Data Sample** | Ganti ke **Remaining Data** |
| **Formula** menampilkan kesalahan | Tanda kutip pada rumus hilang | Tulis `"positif"` lengkap dengan kutipnya |
| `Kamus` gagal memuat | Kamus belum pernah diunduh dan tidak ada internet | Sambungkan internet, lalu coba lagi |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di **Preprocess Text**, centang juga **Stopwords** dengan bahasa **Indonesian**. Apa yang terjadi pada skor `Bandingkan` dan `Hasil Kamus`?

    ??? success "Lihat jawaban"
        **CA** **Logistic Regression** turun dari 0,932 menjadi 0,905. Kamus menebak benar 367 ulasan, sebelumnya 391. Kata penting seperti "tidak" dan "kurang" ikut terbuang.

2. Ubah batas bawah **Document frequency** dari 5 menjadi 50. Berapa kata yang tersisa, dan berapa skornya?

    ??? success "Lihat jawaban"
        Tinggal 81 kata, dan **CA** **Logistic Regression** 0,879. Dengan sepersepuluh jumlah kata, skornya hanya turun sekitar 5 poin. Beberapa kata yang sering dipakai sudah membawa sebagian besar informasi.

3. Di `Baca Ulasan`, ketik `\btidak\b` di **RegExp Filter**. Lalu coba `\b(tidak|tdk|gak|ga|gk|nggak|ngga|enggak|g)\b`. Berapa ulasan yang cocok?

    ??? success "Lihat jawaban"
        303 dan 719. Jadi, 416 ulasan (58%) hanya memakai bentuk lain dari "tidak". Jika hanya mencari "tidak", banyak keluhan terlewat.

4. Toko ingin lebih sedikit keluhan yang terlewat. Dengan cara dari [Bab 41](bab-41-proyek-penyakit-jantung.md), apa yang bisa dilakukan, dan apa akibatnya?

    ??? success "Lihat jawaban"
        Turunkan ambang untuk kelas `negatif`. Keluhan yang terlewat berkurang dari 19, tetapi lebih banyak ulasan positif ikut ditandai, sekarang 22. Petugas harus membaca lebih banyak.

5. Apakah model ini bisa langsung dipakai untuk komentar politik di media sosial?

    ??? success "Lihat jawaban"
        Sebaiknya tidak. Model belajar dari kata belanja seperti "pengiriman" dan "original". Kata di topik lain berbeda, jadi perlu contoh berlabel dari topik itu.

## Ringkasan

- Kamus kata cepat dipakai, tetapi hanya mengenal kata di daftarnya.
- Model belajar bahasa pembeli dari contoh berlabel, termasuk singkatan.
- Periksa daftar kata yang dibuang. Jangan sampai "tidak" ikut hilang.
- Bandingkan dua cara pada data uji yang sama, lalu baca kesalahannya.

Untuk mencocokkan hasil, pasang add-on **Text**, simpan berkas workflow berikut di folder yang sama dengan `ulasan-belanja.csv`, lalu buka di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-44-proyek-analisis-sentimen.ows){ .md-button .md-button--primary download="bab-44-proyek-analisis-sentimen.ows" }

**Bab berikutnya:** [Bab 45: Proyek 7, Keranjang Belanja](bab-45-proyek-keranjang-belanja.md).
