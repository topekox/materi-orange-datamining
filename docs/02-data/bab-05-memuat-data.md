# Bab 5: Memuat Data

**Tingkat:** Pemula · **Prasyarat:** [Bab 3](../01-pengenalan/bab-03-workflow-pertama.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Sejauh ini Anda memakai data bawaan Orange. Di bab ini Anda memuat data dari sumber lain, termasuk berkas CSV dengan format yang umum di Indonesia: titik koma sebagai pemisah kolom dan koma sebagai tanda desimal.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- memilih widget yang tepat untuk setiap sumber data
- memuat data dengan **File**, dari komputer maupun alamat web
- mengatur pemisah, desimal, dan tipe kolom dengan **CSV File Import**
- mengunduh data contoh dengan **Datasets**
- memeriksa apakah data terbaca dengan benar

## Konsep singkat

Ada empat widget untuk memuat data, semuanya di kategori **Data**:

| Widget | Pakai saat | Butuh internet |
|---|---|---|
| **File** | Datanya berupa Excel, `.tab`, atau CSV yang formatnya sederhana | Hanya untuk URL |
| **CSV File Import** | CSV perlu diatur: pemisah, desimal, atau tipe kolom | Tidak |
| **Datasets** | Anda mencari data contoh untuk belajar | Ya |
| **SQL Table** | Datanya ada di server basis data | Tergantung letak server |

**CSV** (*comma-separated values*) adalah berkas teks berisi tabel. Setiap baris teks adalah satu baris data, dan antar-kolom dipisahkan sebuah karakter. Namanya "koma", tetapi pemisahnya bisa berbeda:

```text
Format internasional:  Beras Premium,3,5.0
Format Indonesia:      Beras Premium;3;5,0
```

Isinya sama, tetapi aplikasi harus tahu format mana yang dipakai. Jika salah, angka `5,0` bisa terbaca sebagai teks.

## Dataset

| Dataset | Asal | Baris | Kolom | Target |
|---|---|---:|---:|---|
| **Iris** | Bawaan Orange | 150 | 5 | **iris** |
| **Penjualan toko** | Data simulasi untuk materi ini | 12 | 8 | Tidak ada |
| **Advertising** | Diunduh lewat **Datasets** | 200 | 4 | **sales** |

Unduh data penjualan sebelum mulai:

[:material-download: Unduh penjualan-toko.csv](../assets/datasets/penjualan-toko.csv){ .md-button download="penjualan-toko.csv" }

Arti kolomnya:

| Kolom | Isi |
|---|---|
| `tanggal` | Tanggal transaksi |
| `kode_produk` | Kode lima digit, misalnya `00101` |
| `produk`, `kategori` | Nama dan kelompok barang |
| `jumlah` | Banyaknya barang. Satu nilai sengaja dikosongkan |
| `harga_satuan` | Harga dalam rupiah |
| `berat_kg` | Berat per barang, dengan koma desimal |
| `metode_bayar` | Tunai, QRIS, atau Debit. Satu nilai sengaja dikosongkan |

## Langkah praktik

### A. Memuat berkas dengan File

1. Tambahkan widget **File**, lalu klik dua kali untuk membukanya. Dataset Iris biasanya sudah terpilih.

    <figure markdown="span">
      [![Jendela File memuat dataset Iris dengan lima kolom](../assets/images/bab-05/01-file-iris.png)](../assets/images/bab-05/01-file-iris.png)
      <figcaption>Gambar 5.1. Widget File dengan dataset Iris</figcaption>
    </figure>

2. Kenali bagian-bagiannya:

    | Bagian | Kegunaan |
    |---|---|
    | **File** | Memilih berkas. Tombol **...** mencari berkas di komputer, dan **Reload** membaca ulang berkas yang sudah berubah |
    | **URL** | Memuat berkas dari alamat web |
    | **File Type** | Biarkan pada **Determine type from the file extension**, kecuali Orange salah mengenali jenisnya |
    | **Info** | Jumlah baris, kolom, dan nilai kosong |
    | **Columns** | Nama, tipe, dan peran setiap kolom |

    !!! tip "Berkas Excel"
        **File** bisa membaca `.xlsx` dan `.xls`. Jika berkasnya memiliki beberapa lembar, pilihan **Sheet** muncul untuk menentukan lembar yang dimuat.

### B. Memuat data dari alamat web

1. Masih di widget **File**, pilih **URL**. Ketik `https://datasets.biolab.si/core/iris.tab`, lalu tekan ++enter++.

    <figure markdown="span">
      [![Widget File dengan pilihan URL aktif dan alamat iris.tab](../assets/images/bab-05/02-file-url.png)](../assets/images/bab-05/02-file-url.png)
      <figcaption>Gambar 5.2. Memuat Iris dari alamat web</figcaption>
    </figure>

    Alamatnya harus langsung menuju berkas data, bukan halaman web yang menampilkan data itu.

### C. Mencoba CSV Indonesia di File

1. Pilih **File**, klik **...**, lalu buka `penjualan-toko.csv`.

    <figure markdown="span">
      [![Widget File memuat penjualan-toko.csv; berat_kg bertipe text dan kode_produk bertipe numeric](../assets/images/bab-05/03-csv-di-widget-file.png)](../assets/images/bab-05/03-csv-di-widget-file.png)
      <figcaption>Gambar 5.3. CSV penjualan di File: berat_kg menjadi text, kode_produk menjadi numeric</figcaption>
    </figure>

2. Periksa bagian **Columns**. Pemisah titik koma dikenali, dan ke-12 baris termuat. Namun, ada dua kolom yang salah:

    | Kolom | Terbaca sebagai | Akibatnya |
    |---|---|---|
    | `berat_kg` | **text** | `5,0` dianggap tulisan, sehingga tidak bisa dihitung |
    | `kode_produk` | **numeric** | `00101` berubah menjadi `101` |

    Tidak ada pesan kesalahan. Karena itu, biasakan memeriksa **Columns** setiap kali memuat data.

3. Coba juga mengubah peran kolom. Klik dua kali **feature** pada baris `kategori`, pilih **target**, lalu klik **Apply**.

    <figure markdown="span">
      [![Baris kategori tercetak tebal dengan peran target dan tombol Apply aktif](../assets/images/bab-05/04-mengubah-peran.png)](../assets/images/bab-05/04-mengubah-peran.png)
      <figcaption>Gambar 5.4. Mengubah peran kategori menjadi target</figcaption>
    </figure>

    Baris yang diubah tercetak tebal. Perubahan baru dikirim setelah **Apply** diklik, sedangkan **Reset** mengembalikannya. Tipe dan peran kolom dibahas lengkap di Bab 6.

    Widget **File** tidak punya pengaturan tanda desimal. Untuk berkas seperti ini, pakai **CSV File Import** di bagian D.

### D. Mengatur impor dengan CSV File Import

1. Tambahkan widget **CSV File Import** dan buka jendelanya. Klik **...**, lalu pilih `penjualan-toko.csv`. Dialog **Import Options** terbuka.

    <figure markdown="span">
      [![Dialog Import Options dengan pemisah Comma dan pratinjau dua kolom yang berantakan](../assets/images/bab-05/05-opsi-impor-awal.png)](../assets/images/bab-05/05-opsi-impor-awal.png)
      <figcaption>Gambar 5.5. Pengaturan awal, kolom masih menyatu</figcaption>
    </figure>

    Pratinjau di bawah masih berantakan: beberapa kolom menyatu karena pemisahnya dianggap koma.

2. Ubah **Cell delimiter** menjadi **Semicolon**. Pratinjau langsung menampilkan delapan kolom.

3. Ubah **Decimal** menjadi koma (`,`).

4. Klik kepala kolom **2** (`kode_produk`) di pratinjau, lalu ubah **Column type** menjadi **Text**. Ikon **S** muncul di kepala kolomnya.

    <figure markdown="span">
      [![Dialog Import Options dengan pemisah Semicolon, desimal koma, dan kolom kode_produk bertipe Text](../assets/images/bab-05/06-opsi-impor-siap.png)](../assets/images/bab-05/06-opsi-impor-siap.png)
      <figcaption>Gambar 5.6. Pengaturan yang benar, delapan kolom terpisah</figcaption>
    </figure>

    Kode, nomor telepon, dan NIK sebaiknya selalu dimuat sebagai teks. Bentuknya angka, tetapi tidak untuk dihitung, dan nol di depannya harus dipertahankan.

5. Pastikan baris pertama berwarna abu-abu, artinya dipakai sebagai nama kolom. Klik **OK**.

    <figure markdown="span">
      [![Widget CSV File Import menampilkan 12 rows, 6 features, 2 metas](../assets/images/bab-05/07-hasil-impor.png)](../assets/images/bab-05/07-hasil-impor.png)
      <figcaption>Gambar 5.7. Berkas berhasil diimpor</figcaption>
    </figure>

6. Hubungkan **CSV File Import** ke **Data Table**, lalu buka tabelnya.

    <figure markdown="span">
      [![Data Table berisi 12 baris penjualan dengan kode 00101 dan berat 0.9](../assets/images/bab-05/08-tabel-penjualan.png)](../assets/images/bab-05/08-tabel-penjualan.png)
      <figcaption>Gambar 5.8. Kode dan berat terbaca dengan benar</figcaption>
    </figure>

    Panel kiri pada gambar dilipat supaya semua kolom terlihat. Klik tanda panah di tepinya untuk melipat atau membukanya.

Untuk memperbaiki pengaturan, klik **Import Options...** di widget. Berkas tidak perlu dipilih ulang.

### E. Mengunduh data contoh dengan Datasets

1. Tambahkan widget **Datasets** dan buka jendelanya. Tunggu sampai daftarnya muncul. Daftar ini diambil dari internet, sehingga isinya bisa berubah.

    <figure markdown="span">
      [![Daftar dataset daring beserta ukuran, jumlah baris, dan targetnya](../assets/images/bab-05/09-daftar-datasets.png)](../assets/images/bab-05/09-daftar-datasets.png)
      <figcaption>Gambar 5.9. Daftar dataset di widget Datasets</figcaption>
    </figure>

2. Ketik `Advertising` di kotak pencarian, lalu klik barisnya. Penjelasan dan sumber datanya tampil di **Description**.

3. Klik dua kali baris itu, atau tekan ++enter++, untuk mengunduhnya. Bulatan hijau di kiri menandakan dataset sudah tersimpan di komputer.

    <figure markdown="span">
      [![Dataset Advertising dengan bulatan hijau dan deskripsinya](../assets/images/bab-05/10-dataset-terunduh.png)](../assets/images/bab-05/10-dataset-terunduh.png)
      <figcaption>Gambar 5.10. Advertising sudah terunduh</figcaption>
    </figure>

4. Hubungkan **Datasets** ke **Data Table** baru, lalu buka tabelnya.

    <figure markdown="span">
      [![Data Table berisi 200 baris data Advertising dengan target sales](../assets/images/bab-05/11-tabel-advertising.png)](../assets/images/bab-05/11-tabel-advertising.png)
      <figcaption>Gambar 5.11. Isi dataset Advertising</figcaption>
    </figure>

    !!! warning "Periksa ukurannya"
        Kolom **Size** menunjukkan ukuran unduhan. Sebagian dataset berukuran ratusan megabita.

### F. Mengenal SQL Table

**SQL Table** mengambil data langsung dari server **PostgreSQL** atau **SQL Server**. Bagian ini hanya pengenalan. Anda boleh melewatinya jika tidak memakai basis data.

<figure markdown="span">
  [![Widget SQL Table dengan pesan Please install a backend to use this widget](../assets/images/bab-05/12-sql-table.png)](../assets/images/bab-05/12-sql-table.png)
  <figcaption>Gambar 5.12. SQL Table sebelum modul basis data dipasang</figcaption>
</figure>

Pada Orange yang baru dipasang, widget ini menampilkan **Please install a backend to use this widget.** Artinya, modul penghubung ke basis data belum ada: `psycopg2` untuk PostgreSQL, atau `pymssql` untuk SQL Server.

Setelah modul terpasang, isiannya adalah:

| Isian | Diisi dengan |
|---|---|
| **Server** | Alamat server |
| **Database[/Schema]** | Nama basis data, boleh diikuti nama skema |
| **Username** dan **Password** | Akun basis data, sebaiknya yang hanya bisa membaca |
| **Table** atau **Custom SQL** | Tabel yang dipilih, atau perintah SQL Anda sendiri |

!!! tip "Cara yang lebih mudah"
    Ekspor tabelnya ke CSV dari aplikasi basis data Anda, lalu muat dengan **CSV File Import**.

## Membaca hasil

Workflow akhirnya terdiri dari tiga sumber data, masing-masing dengan tabelnya. Di sini **File** sudah dikembalikan ke `iris.tab`, dan tabelnya diberi nama supaya mudah dibedakan.

<figure markdown="span">
  [![Kanvas berisi File, CSV File Import, dan Datasets yang masing-masing terhubung ke Data Table](../assets/images/bab-05/13-kanvas-akhir.png)](../assets/images/bab-05/13-kanvas-akhir.png)
  <figcaption>Gambar 5.13. Workflow akhir dengan tiga sumber data</figcaption>
</figure>

Bandingkan hasil dua widget untuk berkas penjualan yang sama:

| Yang diperiksa | **File** | **CSV File Import** |
|---|---|---|
| Kode beras | `101` | `00101` |
| Berat beras | teks `5,0` | angka 5 |
| Jumlah baris | 12 | 12 |

Tanda `?` di **Data Table** berarti nilainya kosong. Ada dua: `jumlah` di baris 8 dan `metode_bayar` di baris 11. Orange menulis desimal dengan titik, sehingga `0,9` tampil sebagai `0.9`.

**Setiap kali memuat data, periksa empat hal:**

1. Apakah jumlah barisnya sesuai?
2. Apakah nama kolomnya benar, bukan berisi data?
3. Apakah kolom angka terbaca sebagai angka?
4. Apakah kode masih utuh, dan nilai kosongnya wajar?

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Beberapa kolom menyatu | Pemisah kolom salah | Ubah **Cell delimiter** di **Import Options** |
| Kolom angka terbaca sebagai teks | Tanda desimal tidak cocok | Ubah **Decimal** menjadi koma |
| Nol di depan kode hilang | Kode terbaca sebagai angka | Ubah **Column type** menjadi **Text** |
| Perubahan peran tidak berpengaruh | **Apply** belum diklik | Klik **Apply** di widget **File** |
| Berkas sudah diubah, tetapi datanya masih lama | Orange belum membaca ulang | Klik **Reload** |
| Muncul **Unexpected error** di **CSV File Import** saat workflow dibuka | Berkas CSV dipindahkan atau tidak ikut disalin | Simpan CSV dan `.ows` di folder yang sama |
| Daftar **Datasets** kosong | Tidak ada internet | Periksa koneksi, lalu buka ulang widgetnya |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Di **Import Options**, kembalikan **Decimal** menjadi titik dan klik **OK**. Apa yang berubah di **Data Table**?

    ??? success "Lihat jawaban"
        `berat_kg` terbaca sebagai teks dan pindah ke kelompok kolom meta di sebelah kiri. Info tabel berubah dari 6 *features* dan 2 *meta attributes* menjadi 5 dan 3.

2. Kembalikan **Decimal** ke koma, lalu ubah **Column type** `kode_produk` menjadi **Auto**. Apa isi `kode_produk` di baris pertama?

    ??? success "Lihat jawaban"
        `101`, bukan `00101`. Orange menganggapnya angka, sehingga nol di depannya hilang.

3. Widget apa yang Anda pakai untuk: (a) berkas Excel dengan tiga lembar, (b) CSV dari kasir dengan pemisah titik koma dan desimal koma, (c) mencari data untuk berlatih?

    ??? success "Lihat jawaban"
        (a) **File**, lalu pilih lembarnya di **Sheet**. (b) **CSV File Import**. (c) **Datasets**.

4. Lihat Gambar 5.9. Berapa baris dan kolom pada dataset **HDI**, dan apakah cocok untuk latihan prediksi yang membutuhkan target?

    ??? success "Lihat jawaban"
        188 baris dan 54 kolom. Kolom **Target** berisi **none**, jadi target harus ditentukan sendiri dulu sebelum dataset ini dipakai untuk prediksi.

## Ringkasan

- **File** cocok untuk Excel, `.tab`, dan CSV sederhana, dari komputer maupun URL.
- **CSV File Import** dipakai saat pemisah, desimal, atau tipe kolom perlu diatur.
- **Datasets** menyediakan data contoh dari internet, dan **SQL Table** membaca basis data.
- Data yang termuat tanpa pesan kesalahan belum tentu benar. Selalu periksa tipe kolomnya.

Simpan berkas ini di folder yang sama dengan `penjualan-toko.csv`, lalu buka di Orange lewat **File > Open** untuk mencocokkan hasil Anda. Data Advertising memerlukan internet saat pertama kali dibuka.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-05-memuat-data.ows){ .md-button .md-button--primary download="bab-05-memuat-data.ows" }

**Bab berikutnya:** [Bab 6: Tipe dan Peran Variabel](bab-06-tipe-dan-peran-variabel.md).
