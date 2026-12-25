# Bab 3: Workflow Pertama

**Tingkat:** Pemula · **Prasyarat:** [Bab 2](bab-02-instalasi-dan-antarmuka.md), Orange sudah terpasang · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Di bab ini Anda menyusun workflow pertama: memuat data bunga Iris, melihatnya sebagai tabel dan grafik, lalu memeriksa sebagian data yang dipilih langsung dari grafik.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- menjelaskan arti widget, koneksi, dan sinyal
- menambahkan widget ke kanvas dan menghubungkannya
- memuat dataset dan memeriksanya dengan **Data Table**
- membuat **Scatter Plot** dan memilih data dari grafik
- mengganti nama widget, menyimpan, dan membuka kembali workflow

## Konsep singkat

Di Orange, analisis disusun sebagai **workflow**, yaitu rangkaian langkah yang digambar di layar.

| Istilah | Arti | Contoh di bab ini |
|---|---|---|
| **Kanvas** | Area kosong tempat workflow disusun | Bidang putih di sebelah kanan |
| **Toolbox** | Daftar widget yang tersedia, dikelompokkan per kategori | Panel di sebelah kiri |
| **Widget** | Satu langkah kerja dengan tugas tertentu | **File** memuat data |
| **Koneksi** | Garis yang menghubungkan dua widget | Garis dari **File** ke **Data Table** |
| **Sinyal** | Isi yang mengalir melalui koneksi | **Data**, **Selected Data** |

Widget menerima masukan dari sisi **kiri** dan mengirim keluaran dari sisi **kanan**. Karena itu, workflow biasanya dibaca dari kiri ke kanan:

```mermaid
flowchart LR
    A[File] -->|Data| B[Data Table]
    A -->|Data| C[Scatter Plot]
    C -->|Selected Data| D[Data Table kedua]
```

Saat keluaran sebuah widget berubah, widget sesudahnya ikut diperbarui. Anda tidak perlu menjalankan ulang semuanya.

## Dataset

Kita memakai **Iris**, dataset klasik yang sudah tersedia di dalam Orange. Isinya ukuran 150 bunga iris dari tiga spesies.

| Kolom | Tipe | Peran | Arti |
|---|---|---|---|
| `sepal length` | numerik | feature | Panjang kelopak luar (sepal), dalam cm |
| `sepal width` | numerik | feature | Lebar kelopak luar, dalam cm |
| `petal length` | numerik | feature | Panjang mahkota (petal), dalam cm |
| `petal width` | numerik | feature | Lebar mahkota, dalam cm |
| `iris` | kategorikal | target | Spesies: *Iris-setosa*, *Iris-versicolor*, *Iris-virginica* |

**Feature** adalah kolom yang menjelaskan setiap bunga. **Target** adalah kolom yang ingin dipahami atau diprediksi. Tipe dan peran kolom dibahas lebih dalam di Bab 6.

## Langkah praktik

### A. Menyiapkan kanvas

1. Buka aplikasi Orange. Jendela **Welcome to Orange** akan muncul.

    <figure markdown="span">
      [![Jendela Welcome to Orange berisi tombol New, Open, Recent, Video Tutorials, Get Started, Examples, dan Documentation](../assets/images/bab-03/01-layar-pembuka.png)](../assets/images/bab-03/01-layar-pembuka.png)
      <figcaption>Gambar 3.1. Layar pembuka Orange</figcaption>
    </figure>

2. Klik **New** untuk membuat workflow baru. Kanvas kosong berjudul **Untitled** siap dipakai.

    <figure markdown="span">
      [![Jendela utama Orange dengan toolbox di kiri dan kanvas kosong di kanan](../assets/images/bab-03/02-kanvas-kosong.png)](../assets/images/bab-03/02-kanvas-kosong.png)
      <figcaption>Gambar 3.2. Toolbox di sebelah kiri dan kanvas kosong di sebelah kanan</figcaption>
    </figure>

    !!! note "Tampilan sedikit berbeda?"
        Di bawah toolbox biasanya ada panel deskripsi widget. Di gambar ini panel tersebut disembunyikan lewat tombol **?** di pojok kiri bawah agar semua kategori terlihat. Klik tombol yang sama untuk menampilkannya lagi.

### B. Memuat data

1. Di toolbox, buka kategori **Data**, lalu klik widget **File**. Widget itu muncul di kanvas. Anda juga bisa menyeretnya dari toolbox.

    <figure markdown="span">
      [![Widget File berada di kanvas dengan garis putus-putus di sisi kanannya](../assets/images/bab-03/03-widget-file-di-kanvas.png)](../assets/images/bab-03/03-widget-file-di-kanvas.png)
      <figcaption>Gambar 3.3. Widget File di kanvas</figcaption>
    </figure>

    Garis putus-putus di sisi kanan adalah tempat keluaran. **File** tidak punya sisi masukan karena tugasnya memang memuat data.

2. Klik dua kali widget **File** untuk membuka jendelanya. Pada pemasangan baru, `iris.tab` sudah terpilih di bagian **Source**.

    <figure markdown="span">
      [![Jendela widget File menampilkan dataset Iris dengan 150 baris dan lima kolom](../assets/images/bab-03/04-jendela-file.png)](../assets/images/bab-03/04-jendela-file.png)
      <figcaption>Gambar 3.4. Jendela widget File dengan dataset Iris</figcaption>
    </figure>

    Bagian yang perlu diperhatikan:

    - **Source**: asal data, dari berkas atau dari alamat URL
    - **Info**: ringkasan data, di sini 150 baris (*instances*) dan 4 feature tanpa nilai kosong
    - **Columns**: nama, tipe, peran, dan nilai setiap kolom
    - angka **150** di bagian bawah: jumlah baris yang dikirim ke widget berikutnya

    !!! tip "Iris tidak muncul?"
        Klik **Browse documentation datasets**, lalu pilih `iris.tab`. Jika ada pemberitahuan yang menutupi bagian atas jendela, klik **Ok, got it**.

3. Tutup jendela **File**. Datanya tetap termuat meskipun jendelanya ditutup.

### C. Melihat data sebagai tabel

1. Seret dari sisi kanan **File** ke area kosong di kanvas, lalu lepaskan. Menu pencarian widget akan muncul. Ketik `data table`.

    <figure markdown="span">
      [![Menu pencarian widget dengan teks data table dan satu hasil bernama Data Table](../assets/images/bab-03/05-menu-cepat.png)](../assets/images/bab-03/05-menu-cepat.png)
      <figcaption>Gambar 3.5. Mencari widget dari menu cepat</figcaption>
    </figure>

2. Tekan ++enter++. **Data Table** ditambahkan dan langsung terhubung ke **File**.

    <figure markdown="span">
      [![Kanvas berisi widget File yang terhubung ke Data Table melalui sinyal Data](../assets/images/bab-03/06-file-ke-data-table.png)](../assets/images/bab-03/06-file-ke-data-table.png)
      <figcaption>Gambar 3.6. File terhubung ke Data Table</figcaption>
    </figure>

    Tulisan **Data** pada garis adalah nama sinyal yang dikirim. Garis di sisi widget berubah dari putus-putus menjadi utuh karena sudah terhubung.

3. Klik dua kali **Data Table** untuk melihat isinya.

    <figure markdown="span">
      [![Jendela Data Table menampilkan kolom iris, sepal length, sepal width, petal length, dan petal width](../assets/images/bab-03/07-jendela-data-table.png)](../assets/images/bab-03/07-jendela-data-table.png)
      <figcaption>Gambar 3.7. Isi dataset Iris di Data Table</figcaption>
    </figure>

    Setiap baris mewakili satu bunga. Kolom target `iris` tampil paling kiri dengan latar berbeda. Gulir ke bawah untuk melihat spesies lainnya, lalu tutup jendelanya.

### D. Melihat data sebagai grafik

1. Seret lagi dari sisi kanan **File** ke area kosong, ketik `scatter plot`, lalu tekan ++enter++.

    <figure markdown="span">
      [![Kanvas berisi File yang terhubung ke Data Table dan Scatter Plot](../assets/images/bab-03/08-scatter-plot-di-kanvas.png)](../assets/images/bab-03/08-scatter-plot-di-kanvas.png)
      <figcaption>Gambar 3.8. Satu widget File mengirim data ke dua widget</figcaption>
    </figure>

    Satu keluaran boleh dihubungkan ke beberapa widget. Keduanya menerima data yang sama.

2. Klik dua kali **Scatter Plot**. Grafik awal memakai **sepal length** sebagai sumbu x dan **sepal width** sebagai sumbu y.

    <figure markdown="span">
      [![Scatter Plot sepal length dan sepal width, titik versicolor dan virginica saling bercampur](../assets/images/bab-03/09-scatter-plot-awal.png)](../assets/images/bab-03/09-scatter-plot-awal.png)
      <figcaption>Gambar 3.9. Scatter Plot dengan sumbu awal</figcaption>
    </figure>

    Setiap titik adalah satu bunga dan warnanya menunjukkan spesies. Titik merah dan hijau masih banyak bercampur.

3. Ubah **Axis x** menjadi **petal length** dan **Axis y** menjadi **petal width**.

    <figure markdown="span">
      [![Scatter Plot petal length dan petal width, kelompok setosa terpisah jelas di kiri bawah](../assets/images/bab-03/10-scatter-plot-petal.png)](../assets/images/bab-03/10-scatter-plot-petal.png)
      <figcaption>Gambar 3.10. Scatter Plot dengan ukuran mahkota bunga</figcaption>
    </figure>

    Sekarang ketiga spesies jauh lebih mudah dibedakan. *Iris-setosa* membentuk kelompok sendiri di kiri bawah.

### E. Memilih data dari grafik

1. Pastikan ikon panah aktif di bagian **Zoom/Select**. Seret kotak yang melingkupi semua titik biru di kiri bawah.

    <figure markdown="span">
      [![Scatter Plot dengan semua titik setosa dilingkari kuning sebagai tanda terpilih](../assets/images/bab-03/11-seleksi-setosa.png)](../assets/images/bab-03/11-seleksi-setosa.png)
      <figcaption>Gambar 3.11. Kelompok setosa terpilih</figcaption>
    </figure>

    Titik terpilih diberi lingkaran kuning. Angka keluaran di bagian bawah berubah menjadi **50 | 150 | 2**: 50 titik terpilih, 150 data seluruhnya, dan 2 feature yang dipakai sebagai sumbu.

2. Tutup jendela **Scatter Plot**. Seret dari sisi kanan **Scatter Plot** ke area kosong, ketik `data table`, lalu tekan ++enter++.

    <figure markdown="span">
      [![Scatter Plot terhubung ke Data Table (1) dengan label Selected Data ke Data](../assets/images/bab-03/12-tabel-kedua.png)](../assets/images/bab-03/12-tabel-kedua.png)
      <figcaption>Gambar 3.12. Hasil seleksi dikirim ke tabel kedua</figcaption>
    </figure>

    Label **Selected Data → Data** berarti hanya data terpilih yang dikirim, dan tabel menerimanya sebagai data utama.

3. Klik dua kali **garis** antara **Scatter Plot** dan **Data Table (1)** untuk melihat rincian sinyalnya.

    <figure markdown="span">
      [![Dialog Edit Links menghubungkan Selected Data di Scatter Plot ke Data di Data Table (1)](../assets/images/bab-03/13-edit-links.png)](../assets/images/bab-03/13-edit-links.png)
      <figcaption>Gambar 3.13. Dialog Edit Links</figcaption>
    </figure>

    Di sini Anda bisa menentukan keluaran mana yang masuk ke masukan mana. Untuk saat ini, klik **Cancel** agar tidak ada yang berubah.

### F. Memberi nama yang jelas

1. Klik widget **Data Table**, tekan ++f2++, ketik `Semua Data`, lalu tekan ++enter++. Dengan cara yang sama, ubah **Data Table (1)** menjadi `Data Terpilih`.

    <figure markdown="span">
      [![Workflow dengan nama widget Semua Data dan Data Terpilih](../assets/images/bab-03/14-nama-widget-baru.png)](../assets/images/bab-03/14-nama-widget-baru.png)
      <figcaption>Gambar 3.14. Nama widget yang menjelaskan isinya</figcaption>
    </figure>

    Nama yang jelas sangat membantu saat workflow sudah berisi banyak widget.

2. Klik dua kali **Data Terpilih** untuk memeriksa hasil seleksi.

    <figure markdown="span">
      [![Jendela Data Terpilih berisi 50 baris Iris-setosa dengan kolom tambahan Group](../assets/images/bab-03/15-data-terpilih.png)](../assets/images/bab-03/15-data-terpilih.png)
      <figcaption>Gambar 3.15. Hanya 50 bunga setosa yang diterima</figcaption>
    </figure>

### G. Menyimpan dan membuka kembali

1. Pilih **File > Save**, atau tekan ++cmd+s++ di macOS dan ++ctrl+s++ di Windows. Beri nama `bab-03-workflow-pertama`, lalu simpan. Judul jendela berubah menjadi nama berkasnya.

    <figure markdown="span">
      [![Judul jendela Orange menampilkan bab-03-workflow-pertama.ows](../assets/images/bab-03/16-workflow-tersimpan.png)](../assets/images/bab-03/16-workflow-tersimpan.png)
      <figcaption>Gambar 3.16. Workflow yang sudah tersimpan</figcaption>
    </figure>

2. Untuk membukanya lagi, pilih **File > Open** dan pilih berkas `.ows` tersebut. Susunan widget, nama, sumbu grafik, dan titik yang dipilih akan kembali seperti semula.

!!! warning "Berkas .ows tidak berisi data Anda"
    Berkas `.ows` menyimpan susunan dan pengaturan workflow, sedangkan widget **File** hanya menyimpan lokasi datanya. Jika Anda memakai data sendiri, sertakan juga berkas datanya saat berbagi workflow. Dataset Iris aman karena sudah tersedia di Orange.

## Membaca hasil

- **Setosa mudah dikenali.** Semua *Iris-setosa* memiliki mahkota kecil: panjang 1,0-1,9 cm dan lebar 0,1-0,6 cm. Tidak ada spesies lain di wilayah itu, sehingga 50 titik yang dipilih semuanya setosa.
- **Versicolor dan virginica berdekatan.** Keduanya bertemu di sekitar panjang mahkota 5 cm dan lebar 1,5-1,8 cm. Bunga di wilayah ini lebih sulit dibedakan.
- **Pilihan sumbu penting.** Data yang sama terlihat bercampur pada ukuran sepal, tetapi lebih terpisah pada ukuran petal.
- **Kolom `Group` adalah tambahan dari Orange.** Nilai `G1` menandai kelompok seleksi pertama. Kolom ini menjadi *meta*, yaitu keterangan yang bukan feature maupun target.

Workflow ini juga interaktif. Pilih titik lain di **Scatter Plot**, dan isi **Data Terpilih** langsung berubah.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Tabel kedua menampilkan **No data.** | Belum ada titik yang dipilih | Pilih titik di **Scatter Plot** |
| Tabel kedua berisi semua data | Koneksi memakai sinyal **Data** | Klik dua kali garisnya, lalu hubungkan **Selected Data** ke **Data** |
| Dua widget tidak bisa dihubungkan | Ditarik dari sisi yang salah atau sinyalnya tidak cocok | Tarik dari sisi kanan widget pengirim ke sisi kiri widget penerima |
| Seretan menggeser atau memperbesar grafik | Alat geser atau zoom sedang aktif | Klik ikon panah di **Zoom/Select** |
| Hasil tidak ikut berubah | **Send Automatically** tidak dicentang | Centang opsi itu, atau klik tombol kirim di sebelahnya |
| Koneksi salah sambung | Garis terhubung ke widget yang keliru | Klik kanan garis, lalu pilih **Remove** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Kembalikan sumbu ke **sepal length** dan **sepal width**. Spesies mana yang masih mudah dipisahkan, dan mana yang bercampur?

    ??? success "Lihat jawaban"
        Dengan sumbu **sepal length** dan **sepal width**, *Iris-setosa* masih cukup terpisah. Titik *Iris-versicolor* dan *Iris-virginica* bercampur, jauh lebih banyak daripada pada sumbu **petal length** dan **petal width**.

2. Pakai lagi sumbu **petal length** dan **petal width**, lalu pilih semua titik dengan **petal width** di atas 1,7. Berapa baris yang masuk ke **Data Terpilih**, dan dari spesies apa saja?

    ??? success "Lihat jawaban"
        Seleksi berisi 46 baris: 45 *Iris-virginica* dan 1 *Iris-versicolor*. Jumlah Anda bisa berbeda jika batas bawah kotaknya tidak tepat di antara 1,7 dan 1,8.

3. Klik area kosong di grafik sampai tidak ada titik terpilih. Apa yang terjadi pada **Data Terpilih** dan **Semua Data**?

    ??? success "Lihat jawaban"
        Tabel **Data Terpilih** menampilkan **No data.** karena tidak ada titik yang terpilih, sehingga sinyal **Selected Data** kosong. Tabel **Semua Data** tetap berisi 150 baris karena menerima data langsung dari **File**.

4. Buka **Edit Links** antara **Scatter Plot** dan **Data Terpilih**. Hapus koneksi lama dengan **Clear All**, hubungkan **Data** ke **Data**, lalu klik **OK**. Apa bedanya?

    ??? success "Lihat jawaban"
        Tabel **Data Terpilih** menerima seluruh 150 baris, bukan hanya titik yang dipilih, karena keluaran **Data** pada **Scatter Plot** berisi semua data.

## Ringkasan

- Workflow disusun dari widget yang dihubungkan, dan data mengalir dari kiri ke kanan.
- **File** memuat data, **Data Table** menampilkan isinya, dan **Scatter Plot** memperlihatkan hubungan dua kolom.
- Satu keluaran dapat dikirim ke beberapa widget.
- Sinyal menentukan isi yang dikirim: **Selected Data** hanya yang dipilih, **Data** seluruhnya.
- Perubahan pada satu widget diteruskan ke widget sesudahnya.

Buka berkas ini di Orange lewat **File > Open** untuk mencocokkan hasil Anda.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-03-workflow-pertama.ows){ .md-button .md-button--primary download="bab-03-workflow-pertama.ows" }

**Bab berikutnya:** [Bab 4: Mengelola Workflow](bab-04-mengelola-workflow.md)
