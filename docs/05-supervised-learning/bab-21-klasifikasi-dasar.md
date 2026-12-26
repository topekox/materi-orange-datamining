# Bab 21: Klasifikasi Dasar

**Tingkat:** Menengah · **Prasyarat:** [Bab 20](bab-20-konsep-pemodelan.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

**Klasifikasi** adalah menebak kategori, misalnya spesies bunga atau ada tidaknya penyakit. Bab ini memperkenalkan tiga algoritma yang cara kerjanya mudah dibayangkan.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- membaca pohon keputusan di **Tree Viewer**
- menjelaskan cara kerja **kNN** dan **Naive Bayes**
- membandingkan beberapa algoritma di **Test and Score**
- memberi **kNN** data yang sudah dinormalisasi

## Konsep singkat

| Algoritma | Cara menebak | Perlu normalisasi? |
|---|---|---|
| **Tree** | Mengikuti pertanyaan bertingkat sampai ke daun | Tidak |
| **kNN** (*k-nearest neighbors*) | Melihat `k` data yang paling mirip, lalu memilih kelas terbanyak | Ya |
| **Naive Bayes** | Menghitung peluang tiap kelas dari setiap fitur, dengan anggapan fitur tidak saling memengaruhi | Tidak |

## Dataset

Keduanya bawaan Orange:

| Dataset | Isi | Dipakai untuk |
|---|---|---|
| `iris` | 150 bunga, 4 ukuran, 3 spesies | Membaca pohon |
| `heart_disease` | 303 pasien, 13 fitur, target `diameter narrowing` | Membandingkan algoritma |

## Langkah praktik

### A. Membaca pohon keputusan

1. Tambahkan **File** bernama `Iris` dan pilih `iris`. Hubungkan ke **Tree**. Biarkan pengaturannya.

    <figure markdown="span">
      [![Jendela widget Tree dengan pengaturan bawaan](../assets/images/bab-21/01-tree.png)](../assets/images/bab-21/01-tree.png)
      <figcaption>Gambar 21.1. Pengaturan Tree</figcaption>
    </figure>

2. Hubungkan **Tree** ke **Tree Viewer**, lalu klik simpul `petal length` yang berada di cabang `≤ 1.7`.

    <figure markdown="span">
      [![Tree Viewer untuk data iris dengan satu simpul petal length dipilih](../assets/images/bab-21/02-tree-viewer.png)](../assets/images/bab-21/02-tree-viewer.png)
      <figcaption>Gambar 21.2. Pohon keputusan untuk Iris</figcaption>
    </figure>

    Di gambar ini panel pengaturan di kiri disembunyikan (tanda `<` membukanya kembali) dan pohonnya diperbesar.

    Baca dari atas: jika `petal length` paling besar 1,9 maka bunganya `Iris-setosa` (50 dari 50). Jika tidak, pohon memeriksa `petal width`, dan seterusnya. Teks `97.9%, 47/48` berarti 47 dari 48 bunga di daun itu adalah `Iris-versicolor`.

3. Hubungkan **Tree Viewer** ke **Data Table**.

    <figure markdown="span">
      [![Data Table berisi 54 bunga dari simpul yang dipilih](../assets/images/bab-21/03-data-table.png)](../assets/images/bab-21/03-data-table.png)
      <figcaption>Gambar 21.3. Isi simpul yang dipilih</figcaption>
    </figure>

    Simpul yang dipilih berisi 54 bunga: 49 `Iris-versicolor` dan 5 `Iris-virginica`. Data tabel mengikuti simpul yang Anda klik.

### B. Membandingkan tiga algoritma

1. Tambahkan **File** kedua bernama `Jantung` dan pilih `heart_disease`. Hubungkan ke **Test and Score**.

2. Tambahkan **kNN** dan **Naive Bayes** dari kategori **Model**. Hubungkan keduanya, beserta **Tree**, ke **Test and Score**. Biarkan **Cross validation** dengan **Number of folds** 5 dan **Stratified** tercentang.

    <figure markdown="span">
      [![Test and Score: CA Tree 0,749, kNN 0,620, Naive Bayes 0,835](../assets/images/bab-21/04-skor-awal.png)](../assets/images/bab-21/04-skor-awal.png)
      <figcaption>Gambar 21.4. Perbandingan pertama</figcaption>
    </figure>

    Ketiga widget model hanya mengirim **learner**. **Test and Score** yang melatih dan mengujinya. **kNN** jauh tertinggal, dengan **CA** 0,620.

### C. Menormalisasi data untuk kNN

1. Buka jendela **kNN**.

    <figure markdown="span">
      [![Jendela kNN: 5 tetangga, jarak Euclidean, bobot Uniform](../assets/images/bab-21/05-knn.png)](../assets/images/bab-21/05-knn.png)
      <figcaption>Gambar 21.5. Pengaturan kNN</figcaption>
    </figure>

    **kNN** menghitung jarak antarpasien. Kolom `cholesterol` bernilai ratusan, sedangkan `major vessels colored` hanya 0 sampai 3. Akibatnya kolom berangka besar mendominasi jarak.

2. Tambahkan **Preprocess**. Di jendelanya, klik dua kali **Normalize Features** dan biarkan **Standardize to μ=0, σ²=1**.

    <figure markdown="span">
      [![Preprocess dengan Normalize Features, pilihan Standardize](../assets/images/bab-21/06-preprocess.png)](../assets/images/bab-21/06-preprocess.png)
      <figcaption>Gambar 21.6. Menyiapkan normalisasi</figcaption>
    </figure>

3. Tambahkan **kNN** kedua, ubah judulnya menjadi `kNN Normalisasi`. Hubungkan **Preprocess** ke widget ini, lalu hubungkan widget ini ke **Test and Score**.

    <figure markdown="span">
      [![Test and Score: kNN Normalisasi mendapat CA 0,842](../assets/images/bab-21/07-skor-normalisasi.png)](../assets/images/bab-21/07-skor-normalisasi.png)
      <figcaption>Gambar 21.7. kNN setelah dinormalisasi</figcaption>
    </figure>

    **CA** naik dari 0,620 menjadi 0,842 tanpa mengganti algoritma.

!!! tip "Mengapa lewat Preprocess ke learner?"
    Dengan cara ini normalisasi dihitung ulang dari data latih pada setiap putaran pengujian, sehingga tidak terjadi kebocoran data seperti yang dibahas di [Bab 20](bab-20-konsep-pemodelan.md).

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-21/08-kanvas-akhir.png)](../assets/images/bab-21/08-kanvas-akhir.png)
  <figcaption>Gambar 21.8. Workflow akhir</figcaption>
</figure>

## Membaca hasil

| Model | AUC | CA |
|---|---|---|
| Tree | 0,747 | 0,749 |
| kNN | 0,679 | 0,620 |
| Naive Bayes | 0,908 | 0,835 |
| kNN Normalisasi | 0,880 | 0,842 |

**AUC** mengukur seberapa baik model mengurutkan pasien dari yang paling kecil sampai paling besar kemungkinannya sakit (dibahas di Bab 24).

- **Naive Bayes** dan **kNN Normalisasi** hampir setara: yang satu unggul di **AUC**, yang lain sedikit di **CA**.
- **Tree** bernilai lebih rendah, tetapi alasannya paling mudah dijelaskan.
- Urutan ini berlaku untuk data ini. Pada data lain hasilnya bisa berbeda, jadi selalu bandingkan.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| **kNN** jauh lebih buruk daripada model lain | Skala kolom sangat berbeda | Normalisasi lewat **Preprocess** |
| **Data Table** kosong | Belum ada simpul yang diklik | Klik satu simpul di **Tree Viewer** |
| Nama model di tabel tidak bisa dibedakan | Dua widget berjudul sama | Ubah judul widget |
| Pohon sangat besar dan sulit dibaca | Kedalaman tidak dibatasi | Kecilkan **Limit the maximal tree depth to** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Ubah **Number of neighbors** di `kNN Normalisasi` menjadi `1`, lalu `15`. Berapa **CA**-nya?

    ??? success "Lihat jawaban"
        `1` tetangga: 0,746. `15` tetangga: 0,822. Keduanya lebih rendah daripada `5` tetangga (0,842). Satu tetangga terlalu mudah terpengaruh data yang janggal.

2. Kembalikan menjadi `5`, lalu ubah **Metric** menjadi **Manhattan**. Berapa **CA**-nya?

    ??? success "Lihat jawaban"
        0,825, sedikit di bawah **Euclidean** (0,842).

3. Hubungkan **Preprocess** ke **Tree** juga. Apakah nilai **Tree** berubah?

    ??? success "Lihat jawaban"
        Tidak, **CA** tetap 0,749. Pohon hanya membandingkan satu kolom dengan satu batas, sehingga skala tidak berpengaruh. Putuskan lagi garisnya setelah selesai.

4. Anda harus menjelaskan alasan sebuah tebakan kepada orang awam. Model mana yang Anda pilih dari bab ini?

    ??? success "Lihat jawaban"
        **Tree**, karena setiap tebakan bisa ditelusuri sebagai rangkaian pertanyaan. Pertimbangkan juga bahwa **CA**-nya pada data jantung lebih rendah.

## Ringkasan

- **Tree** mudah dibaca, dan simpulnya bisa diperiksa lewat **Tree Viewer**.
- **kNN** peka terhadap skala, jadi normalisasikan datanya.
- **Naive Bayes** cepat dan hampir tanpa pengaturan.
- Bandingkan algoritma pada pengujian yang sama di **Test and Score**.

Untuk mencocokkan hasil, buka berkas workflow berikut di Orange lewat **File > Open**. **Data Table** terisi setelah Anda mengeklik simpul di **Tree Viewer**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-21-klasifikasi-dasar.ows){ .md-button .md-button--primary download="bab-21-klasifikasi-dasar.ows" }

**Bab berikutnya:** [Bab 22: Klasifikasi Lanjutan](bab-22-klasifikasi-lanjutan.md).
