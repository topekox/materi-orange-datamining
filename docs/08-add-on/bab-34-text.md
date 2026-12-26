# Bab 34: Text

**Tingkat:** Mahir · **Prasyarat:** [Bab 24](../05-supervised-learning/bab-24-evaluasi-model.md) dan [Bab 33](bab-33-addon-dan-explain.md) · **Add-on:** Text 1.18.1 · **Versi yang dipakai:** Orange 3.41.0 di macOS

Ulasan pelanggan, berita, dan pesan adalah data juga, tetapi bentuknya kalimat, bukan tabel angka. Model tidak bisa langsung membacanya. Di bab ini, Anda mengubah teks menjadi angka, lalu memakainya untuk menebak jenis dongeng dan menemukan topik.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- memuat dan membaca kumpulan teks
- membersihkan teks dan melihat kata yang penting
- mengklasifikasikan dokumen
- menemukan topik tanpa label

## Konsep singkat

| Istilah | Arti |
|---|---|
| **Dokumen** | Satu teks, misalnya satu dongeng atau satu ulasan |
| **Korpus** | Kumpulan dokumen |
| **Token** | Potongan teks, biasanya satu kata |
| **Stopword** | Kata umum yang sedikit maknanya, seperti *the*, *and*, atau "yang" dan "di" |

Teks diolah dalam tiga tahap:

1. **Dibersihkan:** huruf dikecilkan, kalimat dipotong menjadi kata, dan kata umum dibuang.
2. **Dihitung:** setiap kata menjadi satu kolom, isinya berapa kali kata itu muncul. Cara ini disebut ***bag of words*** (kantong kata), karena urutan katanya diabaikan.
3. **Dipakai:** tabel angka itu bisa masuk ke model seperti data biasa.

***Topic modeling*** mencari kelompok kata yang sering muncul bersama. Hasilnya bukan nama topik, melainkan daftar kata. Anda yang memberi namanya.

## Dataset

Bab ini memakai `grimm-tales-selected`, korpus bawaan add-on Text: 44 dongeng Grimm berbahasa Inggris.

| Kolom | Arti |
|---|---|
| `Content` | Isi dongeng (yang dianalisis) |
| `Title`, `Abstract` | Judul dan ringkasan |
| `ATU Topic` | **Target:** `Tales of Magic` (26 dongeng) atau `Animal Tales` (18 dongeng) |

ATU adalah sistem penggolongan cerita rakyat yang dipakai para peneliti.

## Langkah praktik

### A. Memuat korpus

1. Pasang add-on **Text** lewat **Options > Add-ons...**, lalu buka ulang Orange. Caranya sama dengan [Bab 33](bab-33-addon-dan-explain.md#a-memasang-add-on). Kategori baru bernama **Text Mining** muncul di toolbox.

    Saat pertama dipakai, add-on ini mengunduh data bahasa. Jaga koneksi internet dan tunggu sebentar.

2. Tambahkan widget **Corpus** dan beri nama `Dongeng`. Pilih `grimm-tales-selected.tab`. Pastikan `Content` ada di **Used text features**, karena kolom itulah yang dianalisis.

    <figure markdown="span">
      [![Widget Corpus dengan grimm-tales-selected.tab, fitur teks Content](../assets/images/bab-34/01-corpus.png)](../assets/images/bab-34/01-corpus.png)
      <figcaption>Gambar 34.1. Memuat kumpulan dongeng</figcaption>
    </figure>

3. Hubungkan `Dongeng` ke **Corpus Viewer**. Klik sebuah judul untuk membaca isinya.

    <figure markdown="span">
      [![Corpus Viewer menampilkan daftar 44 dongeng dan isi dongeng pertama](../assets/images/bab-34/02-corpus-viewer.png)](../assets/images/bab-34/02-corpus-viewer.png)
      <figcaption>Gambar 34.2. Membaca isi dokumen</figcaption>
    </figure>

### B. Membersihkan teks

1. Hubungkan `Dongeng` ke **Word Cloud** dan beri nama `Kata Mentah`. Semakin sering sebuah kata muncul, semakin besar ukurannya.

    <figure markdown="span">
      [![Word Cloud sebelum dibersihkan: koma, the, dan and paling sering](../assets/images/bab-34/03-kata-mentah.png)](../assets/images/bab-34/03-kata-mentah.png)
      <figcaption>Gambar 34.3. Kata sebelum dibersihkan</figcaption>
    </figure>

    Yang menonjol justru tanda baca dan kata seperti *the* dan *and*. Kata-kata ini tidak menceritakan isi dongeng.

2. Hubungkan `Dongeng` ke **Preprocess Text**. Di bagian **Filtering**, biarkan **Stopwords** tercentang dengan bahasa **English**. Centang juga **Document frequency**, lalu isi **Relative** dengan `0,10` dan `0,50`.

    <figure markdown="span">
      [![Preprocess Text dengan Stopwords dan Document frequency 0,10 sampai 0,50 tercentang](../assets/images/bab-34/04-preprocess.png)](../assets/images/bab-34/04-preprocess.png)
      <figcaption>Gambar 34.4. Membersihkan teks</figcaption>
    </figure>

    Jika muncul pesan tentang data NLTK, klik **Ok, got it**. **Document frequency** hanya menyimpan kata yang muncul di 10% sampai 50% dongeng. Kata yang terlalu langka atau terlalu umum dibuang. Tersisa 825 kata berbeda (**Types**).

3. Hubungkan **Preprocess Text** ke **Word Cloud** kedua dan beri nama `Kata Bersih`.

    <figure markdown="span">
      [![Word Cloud setelah dibersihkan: king, father, wife, mother, fox](../assets/images/bab-34/05-kata-bersih.png)](../assets/images/bab-34/05-kata-bersih.png)
      <figcaption>Gambar 34.5. Kata setelah dibersihkan</figcaption>
    </figure>

    Sekarang isinya terbaca: raja, ayah, istri, ibu, rubah, burung, dan serigala. Susunan kata di gambar Anda bisa berbeda, tetapi angka di tabelnya sama.

### C. Menebak jenis dongeng

1. Hubungkan **Preprocess Text** ke **Bag of Words**. Biarkan pengaturan bawaannya. Setiap kata kini menjadi satu kolom angka.

    <figure markdown="span">
      [![Bag of Words dengan Term Frequency Count](../assets/images/bab-34/06-bag-of-words.png)](../assets/images/bab-34/06-bag-of-words.png)
      <figcaption>Gambar 34.6. Mengubah kata menjadi angka</figcaption>
    </figure>

2. Hubungkan **Bag of Words** dan **Logistic Regression** ke **Test and Score**. Pilih **Cross validation** dengan **Number of folds** `5`.

    <figure markdown="span">
      [![Test and Score: Logistic Regression AUC 0,957 dan CA 0,932](../assets/images/bab-34/07-test-and-score.png)](../assets/images/bab-34/07-test-and-score.png)
      <figcaption>Gambar 34.7. Skor klasifikasi dongeng</figcaption>
    </figure>

    **CA** 0,932 berarti 41 dari 44 dongeng ditebak benar. Sebagai pembanding, selalu menebak `Tales of Magic` hanya benar 26 dari 44, atau 0,59.

3. Hubungkan **Test and Score** ke **Confusion Matrix**.

    <figure markdown="span">
      [![Confusion Matrix: 41 benar dan 3 salah](../assets/images/bab-34/08-confusion-matrix.png)](../assets/images/bab-34/08-confusion-matrix.png)
      <figcaption>Gambar 34.8. Tiga dongeng salah ditebak</figcaption>
    </figure>

    Semua dongeng hewan ditebak benar. Tiga dongeng sihir dikira dongeng hewan.

### D. Menemukan topik

1. Hubungkan **Bag of Words** ke **Topic Modelling**. Pilih **Latent Dirichlet Allocation** dan isi **Number of topics** dengan `4`.

    <figure markdown="span">
      [![Topic Modelling dengan empat topik dan kata kuncinya](../assets/images/bab-34/09-topic-modelling.png)](../assets/images/bab-34/09-topic-modelling.png)
      <figcaption>Gambar 34.9. Empat topik dari 44 dongeng</figcaption>
    </figure>

    Topik 3 berisi rubah, burung, serigala, beruang, dan kuda, jadi bisa kita namai "hewan". Topik 1 dan 4 berisi raja, pangeran, istana, dan putri: "kerajaan". Topik 2 lebih campuran, sekitar keluarga dan rumah.

2. Hubungkan **Topic Modelling** ke **Box Plot**. Pilih `Topic 3` di **Variable** dan `ATU Topic` di **Subgroups**.

    <figure markdown="span">
      [![Box Plot Topic 3: rata-rata Animal Tales 0,39 dan Tales of Magic 0,12](../assets/images/bab-34/10-box-plot.png)](../assets/images/bab-34/10-box-plot.png)
      <figcaption>Gambar 34.10. Topik 3 lebih kuat di dongeng hewan</figcaption>
    </figure>

    Topik "hewan" rata-rata mengisi 0,39 bagian dongeng hewan, tetapi hanya 0,12 bagian dongeng sihir. Model topik tidak pernah melihat labelnya, tetapi sebagian polanya cocok dengan penggolongan para ahli.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-34/11-kanvas-akhir.png)](../assets/images/bab-34/11-kanvas-akhir.png)
  <figcaption>Gambar 34.11. Workflow akhir</figcaption>
</figure>

## Membaca hasil

- **Pembersihan menentukan hasil.** Data dan widget-nya sama, tetapi isi kedua **Word Cloud** sangat berbeda.
- **Korpus ini kecil.** Satu dongeng saja mengubah **CA** sekitar 0,02. Jangan membesar-besarkan selisih skor yang tipis.
- **Topik perlu ditafsirkan.** Nama "hewan" dan "kerajaan" berasal dari kita, bukan dari Orange. Jumlah topik juga pilihan kita, jadi coba beberapa angka.
- **Bag of words tidak memahami kalimat.** "Tidak bagus" dan "bagus, tidak mahal" sama-sama berisi kata "tidak" dan "bagus".

Untuk teks berbahasa Indonesia, pilih **Indonesian** pada **Stopwords**. Anda akan memakainya di Proyek 6.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| **Word Cloud** penuh kata umum | Teks belum dibersihkan, atau bahasa stopword salah | Pakai **Preprocess Text** dan periksa bahasanya |
| Yang dianalisis judulnya, bukan isinya | Kolom yang salah di **Used text features** | Seret kolom yang benar ke kotak itu |
| Pesan *No tokens on the output* | Penyaringan terlalu ketat | Longgarkan **Document frequency** |
| Kategori **Text Mining** tidak ada | Add-on belum dipasang atau Orange belum dibuka ulang | Ulangi langkah A |
| Topik berisi kata yang hampir sama | Kata umum masih tersisa | Turunkan batas atas **Document frequency** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di **Corpus Viewer**, ketik `wolf` di **RegExp Filter**, lalu tekan Enter. Berapa dongeng yang memuatnya?

    ??? success "Lihat jawaban"
        7 dari 44 dongeng, dengan 95 kemunculan. Salah satunya *Little Red Riding Hood*.

2. Di **Confusion Matrix**, klik **Select Misclassified**, lalu hubungkan ke **Data Table**. Dongeng apa saja yang salah ditebak? Mengapa kira-kira?

    ??? success "Lihat jawaban"
        *Little Red Riding Hood*, *The Elves and the Shoemaker*, dan *The Three Languages*. *Little Red Riding Hood* mudah dimengerti: tokoh serigalanya membuat kata-katanya mirip dongeng hewan.

3. Di **Preprocess Text**, hapus centang **Document frequency**. Kata apa yang teratas di `Kata Bersih`, dan berapa **CA** di **Test and Score**?

    ??? success "Lihat jawaban"
        *said* (668 kali), disusul *came*, *little*, dan *went*. **CA** menjadi 0,909, berarti hanya satu dongeng lebih sedikit yang benar. Penyaringan ini lebih terasa manfaatnya untuk **Word Cloud** dan topik.

4. Hubungkan **Naive Bayes** ke **Test and Score**. Bandingkan **AUC** dan **CA**-nya dengan **Logistic Regression**.

    ??? success "Lihat jawaban"
        **AUC**-nya 0,970, sedikit lebih tinggi, tetapi **CA**-nya hanya 0,614. Artinya, Naive Bayes pandai mengurutkan dongeng, tetapi batas keputusannya meleset. Periksa selalu lebih dari satu metrik.

## Ringkasan

- **Corpus** memuat teks, dan **Corpus Viewer** membacanya.
- **Preprocess Text** membuang kata yang tidak berguna. **Word Cloud** memperlihatkan hasilnya.
- **Bag of Words** mengubah kata menjadi angka, sehingga model biasa bisa dipakai.
- **Topic Modelling** menemukan kelompok kata, dan Anda yang menamainya.

Untuk mencocokkan hasil, pasang add-on **Text** terlebih dahulu, lalu buka berkas workflow berikut di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-34-text.ows){ .md-button .md-button--primary download="bab-34-text.ows" }

**Bab berikutnya:** [Bab 35: Image Analytics](bab-35-image-analytics.md).
