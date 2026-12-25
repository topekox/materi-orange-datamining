# Bab 6: Tipe dan Peran Variabel

**Tingkat:** Pemula · **Prasyarat:** [Bab 5](bab-05-memuat-data.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Orange memperlakukan setiap kolom berdasarkan dua hal: **tipe** (isinya apa) dan **peran** (dipakai untuk apa). Jika salah satunya keliru, grafik dan model bisa menyesatkan, atau tidak jalan sama sekali. Di bab ini Anda mengenali keduanya, mengubahnya, dan melihat langsung akibatnya.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- membedakan empat tipe kolom: numerik, kategorikal, teks, dan waktu
- membedakan peran *feature*, *target*, dan *meta*
- mengubah tipe dan peran di widget **File**
- menjelaskan mengapa angka tidak selalu bertipe numerik
- mengatasi pesan "tidak ada target" pada widget model

## Konsep singkat

Di Orange, kolom disebut **variabel**. Kedua istilah ini berarti sama di materi ini.

### Tipe: isi kolomnya apa?

| Ikon | Tipe | Isinya | Contoh |
|---|---|---|---|
| **N** merah | **numeric** | Angka yang bisa dihitung | harga, berat, umur |
| **C** hijau | **categorical** | Pilihan dari daftar yang terbatas | kategori, metode bayar |
| **S** hitam | **text** | Tulisan bebas | nama, alamat, ulasan |
| **T** biru | **datetime** | Tanggal atau waktu | tanggal transaksi |

Cara mudah membedakan numerik dan kategorikal: **apakah rata-ratanya bermakna?** Rata-rata harga bermakna. Rata-rata kode pos tidak, walaupun isinya angka.

### Peran: kolomnya dipakai untuk apa?

| Peran | Kegunaan | Dipakai model? |
|---|---|---|
| **feature** | Ciri yang dipakai untuk menganalisis atau memprediksi | Ya, sebagai masukan |
| **target** | Yang ingin diprediksi | Ya, sebagai jawaban |
| **meta** | Keterangan tambahan, misalnya nama atau nomor identitas | Tidak |
| **skip** | Kolom tidak dimuat sama sekali | Tidak |

Tipe target menentukan jenis masalahnya: target kategorikal berarti **klasifikasi**, sedangkan target numerik berarti **regresi**.

## Dataset

**Zoo** adalah dataset bawaan Orange berisi 101 hewan. Tidak ada nilai yang kosong.

| Kolom | Tipe | Peran | Isi |
|---|---|---|---|
| `name` | teks | meta | Nama hewan |
| `type` | kategorikal | target | Kelompok hewan, 7 pilihan: *mammal*, *bird*, *fish*, dan lainnya |
| `legs` | kategorikal | feature | Jumlah kaki: 0, 2, 4, 5, 6, atau 8 |
| 15 kolom lain | kategorikal | feature | Ciri ya/tidak, misalnya `hair` (1 = berambut, 0 = tidak) |

Untuk mengenali tipe, bab ini juga memakai `penjualan-toko.csv` dari [Bab 5](bab-05-memuat-data.md#dataset).

## Langkah praktik

### A. Mengenali empat tipe kolom

1. Tambahkan widget **File** dan muat `penjualan-toko.csv`. Lihat bagian **Columns**.

    <figure markdown="span">
      [![Widget File dengan delapan kolom data penjualan bertipe datetime, numeric, categorical, dan text](../assets/images/bab-06/01-empat-tipe-kolom.png)](../assets/images/bab-06/01-empat-tipe-kolom.png)
      <figcaption>Gambar 6.1. Empat tipe kolom pada data penjualan</figcaption>
    </figure>

    Keempat tipe ada di sini. Orange menebaknya dari isi kolom, sehingga tebakannya bisa salah. Kolom `kode_produk` dianggap angka, padahal kode.

    !!! warning "Tanggal Indonesia tidak dikenali"
        Orange mengenali tanggal seperti `2026-11-02` (tahun-bulan-hari). Tanggal seperti `02/11/2026` terbaca sebagai teks. Ubah formatnya di Excel atau aplikasi asalnya sebelum dimuat.

### B. Melihat peran kolom

1. Tambahkan widget **File** baru, ganti namanya menjadi `Data Zoo`, lalu muat `zoo.tab` lewat **Browse documentation datasets**.

2. Gulir **Columns** sampai bawah. Baris abu-abu adalah target, dan baris krem adalah meta. Baris putih adalah feature.

    <figure markdown="span">
      [![Bagian Columns data Zoo: type berperan target, name berperan meta, sisanya feature](../assets/images/bab-06/02-peran-kolom-zoo.png)](../assets/images/bab-06/02-peran-kolom-zoo.png)
      <figcaption>Gambar 6.2. Peran kolom pada data Zoo</figcaption>
    </figure>

3. Hubungkan **Data Zoo** ke **Data Table**, lalu buka tabelnya. Warna yang sama dipakai di sini.

    <figure markdown="span">
      [![Data Table dengan kolom type berwarna abu-abu dan name berwarna krem](../assets/images/bab-06/03-tabel-zoo.png)](../assets/images/bab-06/03-tabel-zoo.png)
      <figcaption>Gambar 6.3. Target dan meta diberi warna di Data Table</figcaption>
    </figure>

    Target dan meta selalu diletakkan di kiri, di mana pun posisi aslinya di berkas.

### C. Mengubah tipe kolom

Kolom `legs` berisi angka, tetapi bertipe kategorikal. Apa bedanya jika diubah menjadi numerik?

1. Hubungkan **Data Zoo** ke **Distributions** dan buka jendelanya. Pilih `legs` di **Variable**, lalu ubah **Split by** menjadi **(None)**.

    <figure markdown="span">
      [![Grafik batang legs dengan enam label berjarak sama: 0, 2, 4, 5, 6, 8](../assets/images/bab-06/04-legs-kategorikal.png)](../assets/images/bab-06/04-legs-kategorikal.png)
      <figcaption>Gambar 6.4. legs sebagai kategori, jarak antar-label sama</figcaption>
    </figure>

    Setiap angka diperlakukan sebagai label. Perhatikan sumbu bawahnya: jarak antara 2 dan 4 sama dengan jarak antara 4 dan 5.

2. Buka **Data Zoo**. Pada baris `legs`, klik dua kali **categorical**, lalu pilih **numeric**. Barisnya tercetak tebal. Klik **Apply**.

    <figure markdown="span">
      [![Baris legs tercetak tebal dengan tipe numeric dan tombol Apply aktif](../assets/images/bab-06/05-mengubah-tipe-legs.png)](../assets/images/bab-06/05-mengubah-tipe-legs.png)
      <figcaption>Gambar 6.5. Mengubah tipe legs menjadi numeric</figcaption>
    </figure>

3. Buka lagi **Distributions**. Pilih `legs` dan pilih lagi **(None)** jika **Split by** kembali ke `type`.

    <figure markdown="span">
      [![Histogram legs pada garis bilangan 0 sampai 8 dengan celah di 1, 3, dan 7](../assets/images/bab-06/06-legs-numerik.png)](../assets/images/bab-06/06-legs-numerik.png)
      <figcaption>Gambar 6.6. legs sebagai angka, sumbunya garis bilangan</figcaption>
    </figure>

    Sumbunya sekarang berupa garis bilangan. Angka 1, 3, dan 7 terlihat kosong karena tidak ada hewan dengan jumlah kaki itu. Pilihan **Fitted distribution** dan **Bin width** juga aktif, karena keduanya hanya berlaku untuk angka.

4. Kembalikan `legs` menjadi **categorical** dan klik **Apply** sebelum melanjutkan ke bagian D.

!!! note "Pilihan tipe bisa terbatas"
    Jika isi kolom bukan angka, **numeric** dan **datetime** tidak tersedia di daftar. Kolom seperti itu harus dibersihkan dulu, atau diimpor ulang dengan pengaturan yang benar.

### D. Mengubah peran kolom

1. Hubungkan **Data Zoo** ke widget **Tree** (kategori **Model**). Widget ini membuat model pohon keputusan, dan akan dibahas di Bab 21. Untuk sekarang, perhatikan saja ikonnya: tidak ada tanda kesalahan.

2. Buka **Data Zoo**. Pada baris `type`, klik dua kali **target**, pilih **meta**, lalu klik **Apply**.

    <figure markdown="span">
      [![Baris type tercetak tebal dengan peran meta](../assets/images/bab-06/07-target-menjadi-meta.png)](../assets/images/bab-06/07-target-menjadi-meta.png)
      <figcaption>Gambar 6.7. Mengubah peran type menjadi meta</figcaption>
    </figure>

3. Lihat kanvas. **Tree** kini diberi tanda seru merah.

    <figure markdown="span">
      [![Kanvas dengan Data Zoo terhubung ke Tabel Zoo, Distributions, dan Tree; Tree bertanda seru merah](../assets/images/bab-06/08-tree-tanpa-target.png)](../assets/images/bab-06/08-tree-tanpa-target.png)
      <figcaption>Gambar 6.8. Tree menandai kesalahan karena tidak ada target</figcaption>
    </figure>

    Arahkan mouse ke tanda itu untuk membaca pesannya: **Data has no target variable. Select one with the Select Columns widget.** Model tidak tahu apa yang harus diprediksi.

4. Buka **Data Table**. Bagian **Info** menulis **No target variable**, dan `type` sekarang berwarna krem.

    <figure markdown="span">
      [![Data Table dengan info No target variable dan dua kolom meta](../assets/images/bab-06/09-tabel-tanpa-target.png)](../assets/images/bab-06/09-tabel-tanpa-target.png)
      <figcaption>Gambar 6.9. Data tanpa target di Data Table</figcaption>
    </figure>

5. Kembalikan `type` menjadi **target** dan klik **Apply**. Tanda kesalahannya hilang.

    Selain di **File**, peran juga bisa diubah dengan widget **Select Columns**, seperti yang disarankan pesan tadi. Widget itu dibahas di Bab 8.

## Membaca hasil

Pada data ini, `legs` sebagai angka maupun kategori sama-sama bisa dibenarkan. Pilihannya bergantung pada pertanyaan Anda:

| Jika Anda ingin... | Pakai tipe |
|---|---|
| Menghitung rata-rata atau melihat jarak antar-nilai | **numeric** |
| Menganggap setiap jumlah kaki sebagai kelompok tersendiri | **categorical** |

Untuk kasus umum, pakai panduan ini:

| Kolom | Tipe | Peran yang wajar |
|---|---|---|
| Nama, alamat, nomor pelanggan | teks | meta |
| Kode pos, kode cabang | kategorikal atau teks | feature atau meta |
| Kepuasan 1 sampai 5 | numerik atau kategorikal | feature |
| Harga, umur, berat | numerik | feature |
| Yang ingin diprediksi | kategorikal atau numerik | target |

Nomor identitas jangan dijadikan **feature**. Setiap baris punya nomor yang berbeda, sehingga model bisa "menghafal" baris alih-alih mempelajari polanya.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Widget model menampilkan **Data has no target variable** | Belum ada kolom dengan peran target | Ubah perannya menjadi **target**, lalu klik **Apply** |
| Perubahan tidak berpengaruh | **Apply** belum diklik | Klik **Apply** |
| Pilihan **numeric** tidak ada | Kolom berisi tulisan, misalnya `5,0` | Impor dengan **CSV File Import** dan atur **Decimal** |
| Kode sudah diubah menjadi teks, tetapi nolnya tetap hilang | Kode sudah terbaca sebagai angka lebih dulu | Atur tipe **Text** di **CSV File Import** |
| Tanggal terbaca sebagai teks | Formatnya bukan tahun-bulan-hari | Ubah menjadi `2026-11-02` di aplikasi asalnya |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Tentukan tipe dan peran yang wajar untuk memprediksi apakah pelanggan akan berhenti berlangganan: (a) nomor pelanggan, (b) lama berlangganan dalam bulan, (c) jenis paket, (d) berhenti (ya/tidak).

    ??? success "Lihat jawaban"
        (a) Teks, meta. (b) Numerik, feature. (c) Kategorikal, feature. (d) Kategorikal, target. Karena targetnya kategorikal, ini masalah klasifikasi.

2. Di **Data Zoo**, ubah peran `name` menjadi **skip** dan klik **Apply**. Apa yang berubah di **Data Table**?

    ??? success "Lihat jawaban"
        Kolom `name` hilang, dan **Info** menulis **No meta attributes**. Jumlah barisnya tetap 101 dan jumlah feature tetap 16.

3. Kembalikan `name` menjadi **meta**. Lalu ubah `type` menjadi **feature**, serta `legs` menjadi **numeric** dengan peran **target**. Apa yang tertulis di **Info** pada **Data Table**, dan apa artinya?

    ??? success "Lihat jawaban"
        **Info** menulis **Numeric outcome**. Targetnya kini angka, sehingga masalahnya berubah dari klasifikasi menjadi regresi. Klik **Reset** lalu **Apply** untuk mengembalikan semuanya.

4. Muat `penjualan-toko.csv` di **File**, lalu ubah tipe `kode_produk` menjadi **text**. Apa isi baris pertamanya?

    ??? success "Lihat jawaban"
        Tetap `101`, bukan `00101`. Nolnya sudah hilang saat Orange membacanya sebagai angka. Untuk mempertahankannya, atur tipenya sejak impor, seperti di Bab 5.

## Ringkasan

- **Tipe** menjelaskan isi kolom: numerik, kategorikal, teks, atau waktu.
- **Peran** menjelaskan kegunaannya: feature, target, meta, atau skip.
- Angka belum tentu numerik. Tanyakan apakah rata-ratanya bermakna.
- Model memerlukan target, dan tipe target menentukan klasifikasi atau regresi.
- Perubahan di **File** baru berlaku setelah **Apply** diklik.

Buka berkas ini di Orange lewat **File > Open** untuk mencocokkan hasil Anda. Di dalamnya, `legs` sudah bertipe numerik.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-06-tipe-dan-peran-variabel.ows){ .md-button .md-button--primary download="bab-06-tipe-dan-peran-variabel.ows" }

**Bab berikutnya:** [Bab 7: Memeriksa Data](bab-07-memeriksa-data.md).
