# Bab 35: Image Analytics

**Tingkat:** Mahir · **Prasyarat:** [Bab 24](../05-supervised-learning/bab-24-evaluasi-model.md), [Bab 26](../06-unsupervised-learning/bab-26-hierarchical-clustering.md), dan [Bab 33](bab-33-addon-dan-explain.md) · **Add-on:** Image Analytics 0.14.0 · **Versi yang dipakai:** Orange 3.41.0 di macOS

Bagi komputer, foto hanyalah jutaan titik warna. Titik-titik itu tidak langsung berkata "ini daun maple". Di bab ini, Anda mengubah foto menjadi angka yang bermakna, lalu mengelompokkan dan menebak jenis daun tanpa menulis kode.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- memuat dan melihat kumpulan gambar
- mengubah gambar menjadi angka dengan *embedding*
- mengelompokkan gambar yang mirip
- mengklasifikasikan gambar dan memeriksa kesalahannya

## Konsep singkat

***Embedding*** mengubah satu gambar menjadi sederet angka. Gambar yang mirip mendapat deretan angka yang mirip.

Angka itu dihasilkan oleh *neural network* yang sudah dilatih orang lain dengan lebih dari sejuta foto. Jaringan itu sudah pandai mengenali bentuk, tepi, dan tekstur. Anda cukup meminjam kepandaiannya, sehingga puluhan foto saja bisa memberi hasil yang baik. Cara ini disebut ***transfer learning***.

Pembuat embedding di Orange (**Embedder**) ada dua macam:

| Jenis | Tempat gambar diproses |
|---|---|
| Tanpa keterangan, mis. **SqueezeNet** | Di komputer Anda. Selain SqueezeNet, modelnya diunduh dulu saat pertama dipakai |
| Bertanda **(Remote)**, mis. **VGG-16 (Remote)** | **Gambar dikirim ke server Orange** |

!!! warning "Gambar pribadi"
    Jangan memakai embedder **(Remote)** untuk foto wajah, dokumen, atau data pasien. Pilih yang berjalan di komputer sendiri.

## Dataset

Bab ini memakai *Luxembourg autumn leaves* dari katalog **Datasets** Orange: 79 foto daun yang dipetik di sebuah taman di Luksemburg pada musim gugur 2024. Targetnya `category`, dengan 8 jenis pohon. Sebagian besar namanya berbahasa Jerman:

| Kategori | Arti | Foto |
|---|---|---|
| `ahorn` | Maple | 11 |
| `birke` | Birch | 14 |
| `buche` | Beech | 11 |
| `eiche` | Ek (*oak*) | 10 |
| `fichte` | Spruce, sejenis cemara berdaun jarum | 9 |
| `linde` | Linden | 10 |
| `pine` | Pinus | 5 |
| `vogelbeere` | Rowan, daunnya majemuk | 9 |

## Langkah praktik

### A. Memuat gambar

1. Pasang add-on **Image Analytics** lewat **Options > Add-ons...**, lalu buka ulang Orange. Caranya sama dengan [Bab 33](bab-33-addon-dan-explain.md#a-memasang-add-on).

2. Tambahkan widget **Datasets**. Ketik `Luxembourg autumn leaves` di kotak pencarian, lalu klik dua kali baris pertama. Tunggu sampai muncul titik hijau.

    <figure markdown="span">
      [![Widget Datasets dengan Luxembourg autumn leaves terpilih](../assets/images/bab-35/01-datasets.png)](../assets/images/bab-35/01-datasets.png)
      <figcaption>Gambar 35.1. Memilih kumpulan foto daun</figcaption>
    </figure>

3. Hubungkan **Datasets** ke **Image Viewer**. Pilih `category` di **Title Attribute**.

    <figure markdown="span">
      [![Image Viewer menampilkan foto daun beserta jenisnya](../assets/images/bab-35/02-image-viewer.png)](../assets/images/bab-35/02-image-viewer.png)
      <figcaption>Gambar 35.2. Melihat isi dataset</figcaption>
    </figure>

    Foto dimuat dari internet, jadi mungkin perlu beberapa detik.

### B. Mengubah gambar menjadi angka

1. Hubungkan **Datasets** ke **Image Embedding**. Pilih **SqueezeNet** di **Embedder**.

    <figure markdown="span">
      [![Image Embedding dengan embedder SqueezeNet](../assets/images/bab-35/03-image-embedding.png)](../assets/images/bab-35/03-image-embedding.png)
      <figcaption>Gambar 35.3. Mengubah gambar menjadi angka</figcaption>
    </figure>

    Tunggu sampai angka keluaran di bagian bawah menjadi 79. Setiap foto sekarang punya 1.000 kolom angka.

2. Hubungkan **Image Embedding** ke **Image Grid**. Pilih **Crop** di **Image cell fit** supaya fotonya mengisi kotak.

    <figure markdown="span">
      [![Image Grid: daun yang mirip diletakkan berdekatan](../assets/images/bab-35/04-image-grid.png)](../assets/images/bab-35/04-image-grid.png)
      <figcaption>Gambar 35.4. Daun yang mirip saling berdekatan</figcaption>
    </figure>

    Widget ini menyusun foto berdasarkan kemiripan. Daun jarum berkumpul di kiri bawah, daun lebar bergerigi di kanan bawah, dan daun bulat di atas. Kita belum memberi tahu jenisnya sama sekali.

### C. Mengelompokkan gambar

1. Hubungkan **Image Embedding** ke **Distances**. Pilih **Cosine**, yang cocok untuk membandingkan pola pada banyak kolom.

    <figure markdown="span">
      [![Distances dengan metrik Cosine](../assets/images/bab-35/05-distances.png)](../assets/images/bab-35/05-distances.png)
      <figcaption>Gambar 35.5. Mengukur kemiripan</figcaption>
    </figure>

2. Hubungkan **Distances** ke **Hierarchical Clustering**. Pilih **Ward** di **Linkage**, `category` di **Annotations**, dan **Top N** `8`.

    <figure markdown="span">
      [![Dendrogram dengan 8 klaster: fichte dan pine terpisah rapi](../assets/images/bab-35/06-dendrogram.png)](../assets/images/bab-35/06-dendrogram.png)
      <figcaption>Gambar 35.6. Klaster foto daun</figcaption>
    </figure>

    Klaster C1 berisi semua `fichte`, sedangkan C2 dan C3 hanya berisi `pine`. Klaster C4 mencampur `ahorn` dan `eiche`, dua jenis daun yang sama-sama berlekuk.

### D. Menebak jenis daun

1. Hubungkan **Image Embedding** dan **Logistic Regression** ke **Test and Score**. Pilih **Cross validation** dengan **Number of folds** `5`.

    <figure markdown="span">
      [![Test and Score: Logistic Regression AUC 0,995 dan CA 0,899](../assets/images/bab-35/07-test-and-score.png)](../assets/images/bab-35/07-test-and-score.png)
      <figcaption>Gambar 35.7. Skor klasifikasi daun</figcaption>
    </figure>

    **CA** 0,899 berarti 71 dari 79 foto ditebak benar. Jika selalu menebak jenis terbanyak (`birke`), hanya 14 yang benar.

2. Hubungkan **Test and Score** ke **Confusion Matrix**.

    <figure markdown="span">
      [![Confusion Matrix 8 jenis daun: 71 benar dan 8 salah](../assets/images/bab-35/08-confusion-matrix.png)](../assets/images/bab-35/08-confusion-matrix.png)
      <figcaption>Gambar 35.8. Jenis daun yang tertukar</figcaption>
    </figure>

    Panel kiri di gambar ini disembunyikan dengan mengklik panah di tepinya, supaya semua kolom terlihat.

3. Klik **Select Misclassified**. Hubungkan **Confusion Matrix** ke **Image Viewer** kedua dan beri nama `Salah Tebak`.

    <figure markdown="span">
      [![Image Viewer menampilkan delapan daun yang salah ditebak](../assets/images/bab-35/09-salah-tebak.png)](../assets/images/bab-35/09-salah-tebak.png)
      <figcaption>Gambar 35.9. Delapan daun yang salah ditebak</figcaption>
    </figure>

    Anda bisa melihat langsung foto yang salah ditebak. Tulisan di bawah foto adalah jenis yang sebenarnya.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-35/10-kanvas-akhir.png)](../assets/images/bab-35/10-kanvas-akhir.png)
  <figcaption>Gambar 35.10. Workflow akhir</figcaption>
</figure>

## Membaca hasil

- **Kesalahannya masuk akal.** `eiche` dikira `ahorn` karena sama-sama berlekuk, dan `linde` dikira `buche` karena sama-sama membulat. Jenis yang bentuknya khas, yaitu `fichte` dan `pine`, tidak pernah salah.
- **Latar belakang ikut dibaca.** Sebagian foto diambil di atas kertas dan sebagian memperlihatkan rumput. Jika satu jenis selalu difoto di rumput, model bisa belajar mengenali rumputnya, bukan daunnya.
- **Datanya sedikit.** Satu foto mengubah **CA** sekitar 0,013. Foto dari taman, musim, atau kamera lain bisa memberi hasil yang berbeda.
- **Kolom embedding tidak punya nama yang berarti.** Kita tahu gambarnya mirip, tetapi tidak tahu arti setiap kolomnya. Karena itu, memeriksa foto yang salah sangat penting.

### Memakai foto sendiri

Buat satu folder untuk setiap jenis, misalnya `apel` dan `jeruk`, lalu simpan semuanya di dalam satu folder induk. Muat folder induk itu dengan widget **Import Images**. Nama setiap folder otomatis menjadi `category`.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| **Image Embedding** lama di 0% | Model embedder masih diunduh, atau koneksi lambat | Tunggu sebentar dan periksa koneksi internet |
| Pesan *Please provide data with an image attribute* | Data tidak punya kolom gambar | Pakai **Datasets** atau **Import Images** |
| Foto tidak tampil di **Image Viewer** | Tidak ada koneksi internet | Periksa koneksi, lalu buka ulang widgetnya |
| **Hierarchical Clustering** terasa acak | Metrik kurang cocok | Pakai **Cosine** di **Distances** |
| Skor tinggi, tetapi gagal pada foto baru | Model mengenali latar, bukan benda | Variasikan latar dan cahaya saat memotret |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Gulir dendrogram sampai bawah. Klaster mana saja yang hanya berisi satu jenis daun?

    ??? success "Lihat jawaban"
        C1 (`fichte`), C2 dan C3 (`pine`), serta C5 (`eiche`). C8 paling campur: `birke`, `vogelbeere`, `buche`, `ahorn`, dan `linde`.

2. Hubungkan **kNN** ke **Test and Score**. Bandingkan **CA**-nya dengan **Logistic Regression**.

    ??? success "Lihat jawaban"
        **CA** kNN 0,810, lebih rendah daripada 0,899. **AUC**-nya juga lebih rendah: 0,960 dibanding 0,995.

3. Di **Confusion Matrix**, jenis apa yang paling sering salah ditebak? Dikira apa?

    ??? success "Lihat jawaban"
        `buche`, 3 dari 11 foto. Dua dikira `birke` dan satu dikira `vogelbeere`.

4. Di **Datasets**, ganti dengan *Traffic signs* (70 gambar rambu dalam 3 kelompok). Berapa **CA** Logistic Regression? Mengapa lebih tinggi?

    ??? success "Lihat jawaban"
        0,971. Gambar rambu seragam: warnanya tegas, bentuknya baku, dan latarnya polos. Foto daun jauh lebih beragam.

5. Ganti **Embedder** menjadi **InceptionNeXt Atto**, yang juga berjalan di komputer Anda. Apakah **CA** Logistic Regression berubah?

    ??? success "Lihat jawaban"
        Naik menjadi 0,949, atau 75 dari 79 foto. Modelnya lebih baru daripada SqueezeNet. Modelnya perlu diunduh dulu saat pertama dipakai.

## Ringkasan

- **Image Embedding** mengubah gambar menjadi angka dengan memanfaatkan jaringan yang sudah terlatih.
- Setelah menjadi angka, gambar bisa diolah dengan widget biasa: **Distances**, **Hierarchical Clustering**, dan **Logistic Regression**.
- **Image Grid** menunjukkan kemiripan, dan **Image Viewer** membantu memeriksa kesalahan.
- Embedder **(Remote)** mengirim gambar ke server. Untuk gambar pribadi, pilih yang lokal.

Untuk mencocokkan hasil, pasang add-on **Image Analytics** terlebih dahulu, lalu buka berkas workflow berikut di Orange lewat **File > Open**. Fotonya dimuat dari internet.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-35-image-analytics.ows){ .md-button .md-button--primary download="bab-35-image-analytics.ows" }

**Bab berikutnya:** [Bab 36: Time Series](bab-36-time-series.md).
