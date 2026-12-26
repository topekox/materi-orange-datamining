# Bab 46: Proyek 8, Klasifikasi Gambar

**Tingkat:** Mahir · **Prasyarat:** [Bab 35](../08-add-on/bab-35-image-analytics.md) dan [Bab 44](bab-44-proyek-analisis-sentimen.md) · **Add-on:** Image Analytics · **Versi yang dipakai:** Orange 3.41.0 di macOS

Sebuah bank sampah ingin memasang kamera di atas meja pilah. Kamera itu menebak bahan setiap barang, dan petugas hanya memeriksa barang yang meragukan. Anda akan membuat modelnya dan menentukan kapan petugas perlu turun tangan.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- memuat foto sendiri dari folder
- membandingkan dua *embedder*
- menguji model pada foto yang belum pernah dilihat
- membuat aturan kapan keputusan diserahkan kepada manusia

## Konsep singkat

- ***Embedder*** mengubah foto menjadi deretan angka. Pilihan embedder sering lebih berpengaruh daripada pilihan model. Penjelasannya ada di [Bab 35](../08-add-on/bab-35-image-analytics.md#konsep-singkat).
- **Keyakinan** adalah peluang tertinggi yang diberikan model untuk satu foto. Misalnya: kaca 0,53 dan plastik 0,47. Model menebak kaca, tetapi hampir sama ragunya.
- **Pembagian kerja:** foto dengan keyakinan tinggi dipilah otomatis, sisanya diperiksa petugas.

## Dataset

**Foto sampah**: 400 foto dari 5 bahan, difoto di atas papan putih.

| Folder | Isi | Kegunaan |
|---|---|---|
| `latih` | 300 foto, 60 per bahan | Melatih model |
| `baru` | 100 foto, 20 per bahan | Menguji model |

Bahannya: `Kaca`, `Kardus`, `Kertas`, `Logam`, dan `Plastik`. Setiap bahan disimpan di foldernya sendiri. Nama folder itulah yang menjadi label.

[:material-download: foto-sampah.zip (3 MB)](../assets/datasets/foto-sampah.zip){ .md-button download="foto-sampah.zip" }

Unduh, lalu ekstrak. Anda akan mendapat folder `foto-sampah`.

Sumber: Thung, G., dan Yang, M. *TrashNet*. [github.com/garythung/trashnet](https://github.com/garythung/trashnet). Lisensi MIT, disertakan di dalam berkas zip. Perubahan: dipilih 400 dari 2.527 foto secara acak, foto yang hampir kembar dan foto berisi tulisan tangan atau surat dilewati, ukurannya diperkecil, dan nama kategorinya diterjemahkan. Kategori *trash* tidak dipakai.

## Langkah praktik

### A. Merumuskan masalah

- **Pertanyaan:** terbuat dari bahan apa barang di foto ini?
- **Biaya kesalahan:** barang yang salah pilah mencemari satu wadah. Memeriksa satu barang hanya butuh beberapa detik.
- **Ukuran keberhasilan:** sebagian besar barang terpilah otomatis, dengan sedikit kesalahan.

### B. Memuat foto

1. Pasang add-on **Image Analytics** jika belum ada. Caranya sama dengan [Bab 33](../08-add-on/bab-33-addon-dan-explain.md#a-memasang-add-on).

2. Tambahkan widget **Import Images** dan beri nama `Foto Latih`. Klik tombol folder, lalu pilih folder `latih` di dalam `foto-sampah`.

    <figure markdown="span">
      [![Import Images dengan 300 foto dalam 5 kategori](../assets/images/bab-46/01-foto-latih.png)](../assets/images/bab-46/01-foto-latih.png)
      <figcaption>Gambar 46.1. Memuat foto latihan</figcaption>
    </figure>

    Tulisannya harus **300 images / 5 categories**. Jika kategorinya salah, periksa folder yang Anda pilih.

3. Hubungkan `Foto Latih` ke **Image Viewer** dan beri nama `Lihat Foto`. Gulir ke bawah untuk melihat bahan lain.

    <figure markdown="span">
      [![Image Viewer menampilkan foto kaca](../assets/images/bab-46/02-lihat-foto.png)](../assets/images/bab-46/02-lihat-foto.png)
      <figcaption>Gambar 46.2. Memeriksa foto</figcaption>
    </figure>

    Kaca dan plastik bening terlihat mirip. Ingat ini saat membaca hasilnya nanti.

### C. Membandingkan embedder

1. Hubungkan `Foto Latih` ke **Image Embedding** dan beri nama `SqueezeNet`. Pilih **SqueezeNet** di **Embedder**.

    <figure markdown="span">
      [![Image Embedding dengan embedder SqueezeNet](../assets/images/bab-46/03-squeezenet.png)](../assets/images/bab-46/03-squeezenet.png)
      <figcaption>Gambar 46.3. Embedder pertama</figcaption>
    </figure>

2. Tambahkan **Image Embedding** kedua, hubungkan ke `Foto Latih`, dan beri nama `InceptionNeXt`. Pilih **InceptionNeXt Atto**.

    Modelnya diunduh saat pertama dipakai, jadi perlu internet. Setelah itu, kedua embedder memproses foto di komputer Anda, tidak dikirim ke server.

3. Tambahkan **Logistic Regression**. Hubungkan `SqueezeNet` dan **Logistic Regression** ke **Test and Score**, lalu beri nama `Skor SqueezeNet`. Atur **Number of folds** ke 5.

    <figure markdown="span">
      [![Test and Score untuk SqueezeNet dengan CA 0,710](../assets/images/bab-46/04-skor-squeezenet.png)](../assets/images/bab-46/04-skor-squeezenet.png)
      <figcaption>Gambar 46.4. Skor dengan SqueezeNet</figcaption>
    </figure>

4. Ulangi untuk `InceptionNeXt`, lalu beri nama `Skor InceptionNeXt`.

    <figure markdown="span">
      [![Test and Score untuk InceptionNeXt Atto dengan CA 0,767](../assets/images/bab-46/05-skor-inceptionnext.png)](../assets/images/bab-46/05-skor-inceptionnext.png)
      <figcaption>Gambar 46.5. Skor dengan InceptionNeXt Atto</figcaption>
    </figure>

    **CA** naik dari 0,710 menjadi 0,767, padahal modelnya sama. Kita memakai **InceptionNeXt Atto**.

!!! note "Skor Anda mungkin sedikit berbeda"
    Urutan foto di setiap komputer bisa berbeda, sehingga pembagian *fold* ikut berbeda. Dalam 20 kali percobaan dengan urutan acak, skornya bergeser sekitar 4 sampai 5 poin, tetapi InceptionNeXt rata-rata tetap lebih baik 5 poin.

### D. Menguji pada foto baru

1. Hubungkan `InceptionNeXt` ke **Logistic Regression**, supaya modelnya dilatih dengan semua foto latihan.

2. Tambahkan **Import Images** kedua dan beri nama `Foto Baru`. Pilih folder `baru`.

3. Hubungkan `Foto Baru` ke **Image Embedding** dan beri nama `Embedding Baru`. Pilih **InceptionNeXt Atto**, sama dengan foto latihan.

4. Hubungkan **Logistic Regression** dan `Embedding Baru` ke **Predictions**, lalu beri nama `Uji Foto Baru`.

    <figure markdown="span">
      [![Predictions untuk 100 foto baru dengan CA 0,850](../assets/images/bab-46/06-uji-foto-baru.png)](../assets/images/bab-46/06-uji-foto-baru.png)
      <figcaption>Gambar 46.6. Menebak foto baru</figcaption>
    </figure>

    Dari 100 foto baru, 85 ditebak benar. Angka di kolom **Logistic Regression** adalah peluang untuk Kaca, Kardus, Kertas, Logam, dan Plastik, berurutan.

### E. Membaca kesalahan

1. Hubungkan `Uji Foto Baru` ke **Confusion Matrix**, lalu klik **Select Misclassified**.

    <figure markdown="span">
      [![Confusion Matrix 100 foto baru, 15 salah](../assets/images/bab-46/07-confusion-matrix.png)](../assets/images/bab-46/07-confusion-matrix.png)
      <figcaption>Gambar 46.7. Bahan yang tertukar</figcaption>
    </figure>

    Kesalahan terbanyak: 5 kaca dikira plastik.

2. Hubungkan **Confusion Matrix** ke **Image Viewer** dan beri nama `Salah Tebak`.

    <figure markdown="span">
      [![Image Viewer berisi 15 foto yang salah ditebak](../assets/images/bab-46/08-salah-tebak.png)](../assets/images/bab-46/08-salah-tebak.png)
      <figcaption>Gambar 46.8. Foto yang salah ditebak</figcaption>
    </figure>

    Tulisan di bawah foto adalah bahan yang sebenarnya. Banyak yang memang sulit: botol bening, benda yang kecil di foto, dan kardus berwarna.

### F. Membuat aturan keputusan

1. Hubungkan `Uji Foto Baru` ke **Formula** dan beri nama `Keputusan`. Klik **New > Categorical**, beri nama `Hasil`, lalu isi rumus:

    ```text
    "benar" if category == Logistic_Regression else "salah"
    ```

2. Klik **New > Categorical** lagi, beri nama `Keputusan`, isi rumus berikut, lalu klik **Send**.

    ```text
    "otomatis" if max(Logistic_Regression__Kaca_, Logistic_Regression__Kardus_, Logistic_Regression__Kertas_, Logistic_Regression__Logam_, Logistic_Regression__Plastik_) >= 0.6 else "petugas"
    ```

    <figure markdown="span">
      [![Formula berisi Hasil dan Keputusan](../assets/images/bab-46/09-keputusan.png)](../assets/images/bab-46/09-keputusan.png)
      <figcaption>Gambar 46.9. Aturan keputusan</figcaption>
    </figure>

    `max` mengambil peluang tertinggi, yaitu keyakinan model. Di dalam rumus, spasi dan tanda kurung pada nama kolom ditulis sebagai garis bawah.

3. Hubungkan `Keputusan` ke **Pivot Table** dan beri nama `Ringkasan`. Pilih `Keputusan` di **Rows** dan `Hasil` di **Columns**.

    <figure markdown="span">
      [![Pivot Table keputusan dan hasil](../assets/images/bab-46/10-ringkasan.png)](../assets/images/bab-46/10-ringkasan.png)
      <figcaption>Gambar 46.10. Hasil aturan keputusan</figcaption>
    </figure>

    Dari 100 foto, 84 dipilah otomatis dengan 8 kesalahan. Sisanya, 16 foto, diperiksa petugas, dan 7 di antaranya memang salah ditebak.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir proyek](../assets/images/bab-46/11-kanvas-akhir.png)](../assets/images/bab-46/11-kanvas-akhir.png)
  <figcaption>Gambar 46.11. Workflow akhir</figcaption>
</figure>

Nama saluran di garis disembunyikan supaya gambarnya tidak penuh. Di layar Anda, namanya tetap terlihat.

## Membaca hasil

| | Semua otomatis | Yang ragu diperiksa petugas |
|---|---|---|
| Dipilah otomatis | 100 | 84 |
| Diperiksa petugas | 0 | 16 |
| Salah pilah | 15 | 8 |

Dengan memeriksa 16 barang, kesalahan berkurang hampir separuh. Perhitungan ini menganggap petugas selalu benar.

!!! example "Laporan singkat"
    **Pertanyaan.** Bisakah kamera membantu memilah sampah?

    **Data.** 300 foto latihan dan 100 foto baru dari 5 bahan.

    **Hasil.** Model menebak benar 85 dari 100 foto baru. Jika foto dengan keyakinan di bawah 0,6 diperiksa petugas, 84 barang terpilah otomatis dengan 8 kesalahan.

    **Titik lemah.** Kaca sering dikira plastik.

    **Usulan.** Pakai sebagai alat bantu petugas, bukan pengganti. Tambahkan foto kaca dan plastik bening.

    **Keterbatasan.** Semua foto diambil di atas papan putih dengan satu barang per foto. Di meja pilah, barangnya bertumpuk dan kotor. Uji dulu dengan foto dari lokasi sebenarnya.

Dua hal yang perlu diingat:

- **Model bisa yakin sekaligus salah.** Delapan kesalahan tetap lolos dengan keyakinan minimal 0,6.
- **Seratus foto itu sedikit.** Satu foto menggeser hasil 1 poin, jadi jangan menganggap 85% sebagai angka pasti.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| **Import Images** menampilkan **400 images / 11 categories** | Folder yang dipilih `foto-sampah` | Pilih folder `latih` |
| Tebakan foto baru kacau | Embedder foto latihan dan foto baru berbeda | Samakan pilihan **Embedder** |
| **Image Embedding** lama di awal | Modelnya sedang diunduh | Tunggu dan periksa koneksi internet |
| **Formula** menampilkan kesalahan | Nama kolom tidak cocok | Pilih kolomnya lewat **Select Feature** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Hubungkan **kNN** ke `Skor InceptionNeXt`. Mana yang lebih baik?

    ??? success "Lihat jawaban"
        **Logistic Regression**. **CA**-nya 0,767, sedangkan kNN 0,700.

2. Naikkan batas keyakinan menjadi `0.8`, lalu `0.9`. Apa yang terjadi?

    ??? success "Lihat jawaban"
        Pada 0,8, ada 72 foto otomatis dengan 6 kesalahan. Pada 0,9, tinggal 62 foto otomatis, tetapi kesalahannya tetap 6. Pekerjaan petugas bertambah tanpa manfaat, jadi 0,9 terlalu tinggi.

3. Bagaimana jika fotonya lebih sedikit? Sisipkan **Data Sampler** di antara `InceptionNeXt` dan **Logistic Regression**. Coba 20%, lalu 50%, dengan kedua pilihan di **Options** dicentang.

    ??? success "Lihat jawaban"
        Dengan 60 foto latihan, 70 dari 100 foto baru ditebak benar. Dengan 150 foto, 81 benar, dan dengan 300 foto, 85 benar. Menambah foto masih membantu, tetapi manfaatnya makin kecil.

4. Bank sampah menyatukan kertas dan kardus dalam satu wadah. Berapa kesalahan yang tersisa pada foto baru?

    ??? success "Lihat jawaban"
        12. Tiga kesalahan antara kertas dan kardus (2 + 1) tidak lagi berpengaruh, jadi 88 dari 100 barang masuk wadah yang benar.

5. Semua foto plastik diambil di dapur dan semua foto kaca di halaman. Apa bahayanya?

    ??? success "Lihat jawaban"
        Model bisa belajar mengenali latarnya, bukan bahannya. Skornya tampak tinggi, tetapi gagal di tempat lain. Foto setiap bahan di tempat dan cahaya yang sama.

## Ringkasan

- **Import Images** memuat foto dari folder dan memakai nama folder sebagai label.
- Bandingkan beberapa embedder sebelum mengganti model.
- Uji model pada foto baru, lalu lihat langsung foto yang salah.
- Gunakan keyakinan model untuk menentukan kapan manusia perlu memeriksa.

Untuk mencocokkan hasil, pasang add-on **Image Analytics**, simpan berkas workflow berikut di sebelah folder `foto-sampah`, bukan di dalamnya, lalu buka di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-46-proyek-klasifikasi-gambar.ows){ .md-button .md-button--primary download="bab-46-proyek-klasifikasi-gambar.ows" }

**Bab berikutnya:** [Bab 47: Proyek Akhir Mandiri](bab-47-proyek-akhir-mandiri.md).
