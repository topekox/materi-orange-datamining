# Bab 45: Proyek 7, Keranjang Belanja

**Tingkat:** Mahir · **Prasyarat:** [Bab 37](../08-add-on/bab-37-associate.md) dan [Bab 19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md) · **Add-on:** Associate · **Versi yang dipakai:** Orange 3.41.0 di macOS

Sebuah toko hadiah daring ingin menampilkan saran "sering dibeli bersama". Datanya masih berupa daftar transaksi mentah. Anda akan menyusunnya menjadi keranjang belanja, mencari aturannya, lalu memilih yang layak dipakai.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- membersihkan data transaksi mentah
- mengubah daftar transaksi menjadi keranjang belanja
- mencari aturan dan memilih yang berguna
- memeriksa apakah aturan bertahan dari waktu ke waktu

## Konsep singkat

Di Bab 37, setiap baris sudah berisi satu keranjang. Data toko sungguhan biasanya berbentuk **satu baris untuk satu barang**:

| Faktur | Barang |
|---|---|
| 101 | Piring |
| 101 | Gelas |
| 102 | Piring |

Untuk mencari aturan, bentuknya perlu diubah menjadi **satu baris untuk satu keranjang**:

| Faktur | Piring | Gelas |
|---|---|---|
| 101 | dibeli | dibeli |
| 102 | dibeli | ? |

*Support*, *confidence*, dan *lift* dijelaskan di [Bab 37](../08-add-on/bab-37-associate.md#konsep-singkat).

## Dataset

**Transaksi toko**: 8.557 baris penjualan toko hadiah daring asal Inggris kepada pembeli di Prancis, Desember 2010 sampai Desember 2011.

| Kolom | Arti |
|---|---|
| `Faktur` | Nomor faktur. Barang dengan nomor sama dibeli bersama |
| `Tanggal` | Tanggal transaksi |
| `Barang` | Nama barang dalam bahasa Inggris |
| `Jumlah` | Banyaknya barang. Angka negatif berarti pembatalan |

[:material-download: transaksi-toko.csv](../assets/datasets/transaksi-toko.csv){ .md-button download="transaksi-toko.csv" }

Sumber: Chen, D. (2015). *Online Retail*. UCI Machine Learning Repository. [doi.org/10.24432/C5BW33](https://doi.org/10.24432/C5BW33). Lisensi [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Perubahan: hanya transaksi dari Prancis dan empat kolom yang disimpan, nama kolom diterjemahkan, dan spasi berlebih di nama barang dirapikan. Kolom nomor pelanggan tidak disertakan.

## Langkah praktik

### A. Merumuskan masalah

- **Pertanyaan:** barang apa yang sebaiknya disarankan saat pembeli memilih barang tertentu?
- **Dipakai untuk:** saran di halaman barang dan paket penjualan.
- **Aturan yang dicari:** satu barang ke satu barang, cukup sering terjadi, dan *lift*-nya jauh di atas 1.

### B. Memuat transaksi

1. Pasang add-on **Associate** jika belum ada. Caranya sama dengan [Bab 33](../08-add-on/bab-33-addon-dan-explain.md#a-memasang-add-on).

2. Tambahkan widget **File** dan beri nama `Transaksi`. Buka `transaksi-toko.csv`. Ubah **Type** `Faktur` dan `Barang` menjadi **categorical** dan **Role** keduanya menjadi **feature**, lalu klik **Apply**.

    <figure markdown="span">
      [![Widget File dengan Faktur dan Barang sebagai categorical](../assets/images/bab-45/01-file.png)](../assets/images/bab-45/01-file.png)
      <figcaption>Gambar 45.1. Data transaksi toko</figcaption>
    </figure>

    Peringatan *Categorical variables with >100 values* wajar, karena ada ribuan jenis barang.

3. Hubungkan `Transaksi` ke **Data Table** dan beri nama `Isi Transaksi`.

    <figure markdown="span">
      [![Data Table: satu baris untuk satu barang di satu faktur](../assets/images/bab-45/02-isi-transaksi.png)](../assets/images/bab-45/02-isi-transaksi.png)
      <figcaption>Gambar 45.2. Data mentah: satu baris, satu barang</figcaption>
    </figure>

    Baris-baris pertama bernomor faktur sama, `536370`. Artinya semua barang itu dibeli sekaligus.

### C. Membersihkan data

1. Hubungkan `Transaksi` ke **Select Rows** dan beri nama `Penjualan`. Buat dua syarat: `Jumlah` **is greater than** `0`, dan `Barang` **is not** `POSTAGE`.

    <figure markdown="span">
      [![Select Rows dengan Jumlah lebih dari 0 dan Barang bukan POSTAGE](../assets/images/bab-45/03-penjualan.png)](../assets/images/bab-45/03-penjualan.png)
      <figcaption>Gambar 45.3. Menyisakan penjualan sungguhan</figcaption>
    </figure>

    Syarat pertama membuang 149 baris pembatalan. Syarat kedua membuang 300 baris ongkos kirim, yang dicatat seperti barang. Tersisa 8.108 baris.

2. Hubungkan `Penjualan` ke **Group by** dan beri nama `Hitung Barang`. Pilih `Barang` di **Group by**. Klik `Jumlah`, lalu sisakan **Count defined** saja. Kosongkan hitungan untuk kolom lain.

    <figure markdown="span">
      [![Group by Barang dengan Count defined pada Jumlah](../assets/images/bab-45/04-hitung-barang.png)](../assets/images/bab-45/04-hitung-barang.png)
      <figcaption>Gambar 45.4. Menghitung seberapa sering tiap barang dibeli</figcaption>
    </figure>

    Ada 1.559 jenis barang. Sebagian besar jarang dibeli, sehingga tidak bisa menjadi aturan.

3. Tambahkan **Merge Data**. Hubungkan `Penjualan` lebih dulu, lalu `Hitung Barang`. Pada **Row matching**, pilih `Barang` di kedua sisi.

    <figure markdown="span">
      [![Merge Data mencocokkan Barang dengan Barang](../assets/images/bab-45/05-merge-data.png)](../assets/images/bab-45/05-merge-data.png)
      <figcaption>Gambar 45.5. Menempelkan hitungan ke transaksi</figcaption>
    </figure>

    Setiap baris kini membawa kolom `Jumlah - Count defined`, yaitu berapa kali barang itu dibeli.

4. Hubungkan **Merge Data** ke **Select Rows** dan beri nama `Barang Laris`. Buat syarat `Jumlah - Count defined` **is at least** `20`.

    <figure markdown="span">
      [![Select Rows dengan Jumlah - Count defined minimal 20](../assets/images/bab-45/06-barang-laris.png)](../assets/images/bab-45/06-barang-laris.png)
      <figcaption>Gambar 45.6. Menyisakan barang laris</figcaption>
    </figure>

    Langkah ini juga wajib secara teknis: **Pivot Table** menolak kolom dengan 100 nilai atau lebih.

### D. Menyusun keranjang

1. Hubungkan `Barang Laris` ke **Pivot Table** dan beri nama `Keranjang`. Pilih `Faktur` di **Rows**, `Barang` di **Columns**, dan `Jumlah` di **Values**. Di **Aggregations**, sisakan **Max** saja.

    <figure markdown="span">
      [![Pivot Table: Faktur di baris dan Barang di kolom](../assets/images/bab-45/07-keranjang.png)](../assets/images/bab-45/07-keranjang.png)
      <figcaption>Gambar 45.7. Satu baris menjadi satu keranjang</figcaption>
    </figure>

    Sekarang satu baris adalah satu keranjang. Ada 339 keranjang dan 77 barang. Tanda `?` berarti barang itu tidak dibeli.

    ??? info "Mengapa Max, bukan Count?"
        **Count** mengisi barang yang tidak dibeli dengan `0`. Akibatnya, "tidak dibeli" ikut dihitung sebagai pola, dan jumlah polanya membengkak sampai ratusan ribu. **Max** membiarkannya kosong (`?`), dan itulah yang dibutuhkan widget Associate.

2. Hubungkan `Keranjang` ke **Select Columns** dan beri nama `Pilih Kolom`. Pindahkan `Aggregate` ke **Ignored** dan `Faktur` ke **Metas**.

    <figure markdown="span">
      [![Select Columns: Aggregate diabaikan dan Faktur menjadi meta](../assets/images/bab-45/08-pilih-kolom.png)](../assets/images/bab-45/08-pilih-kolom.png)
      <figcaption>Gambar 45.8. Menyisakan kolom barang</figcaption>
    </figure>

    `Aggregate` ditambahkan otomatis oleh **Pivot Table** dan isinya selalu `Max`. Jika dibiarkan, kolom ini dianggap barang yang selalu dibeli.

3. Hubungkan `Pilih Kolom` ke **Discretize**. Klik **General preset**, pilih **Custom**, lalu ketik `0.5`.

    <figure markdown="span">
      [![Discretize dengan Custom 0.5](../assets/images/bab-45/09-discretize.png)](../assets/images/bab-45/09-discretize.png)
      <figcaption>Gambar 45.9. Mengubah jumlah menjadi dibeli</figcaption>
    </figure>

    Semua jumlah berubah menjadi `≥ 0.5`, artinya **dibeli**.

### E. Mencari aturan

1. Hubungkan **Discretize** ke **Frequent Itemsets**. Atur **Minimal support** ke `7%`, lalu centang kotak di sebelah **Find Itemsets**.

    <figure markdown="span">
      [![Frequent Itemsets dengan 79 kelompok barang](../assets/images/bab-45/10-frequent-itemsets.png)](../assets/images/bab-45/10-frequent-itemsets.png)
      <figcaption>Gambar 45.10. Barang yang sering dibeli bersama</figcaption>
    </figure>

    Barang terlaris adalah lampu tidur kelinci (`RABBIT NIGHT LIGHT`), ada di 74 keranjang (21,83%). Batas 7% berarti sekitar 24 keranjang.

2. Hubungkan **Discretize** ke **Association Rules**. Atur **Min. supp.** `7%` dan **Min. conf.** `50%`. Di **Filter by Antecedent** dan **Filter by Consequent**, ubah **max** menjadi `1`. Klik **Find Rules**, lalu klik judul kolom **Lift** sampai angka terbesar ada di atas.

    <figure markdown="span">
      [![Association Rules berisi 30 aturan, diurutkan menurut Lift](../assets/images/bab-45/11-association-rules.png)](../assets/images/bab-45/11-association-rules.png)
      <figcaption>Gambar 45.11. Aturan satu barang ke satu barang</figcaption>
    </figure>

    Panel kiri disembunyikan supaya semua kolom terlihat. Ada 30 aturan.

3. Klik aturan `SET/6 RED SPOTTY PAPER PLATES` → `SET/6 RED SPOTTY PAPER CUPS`. Hubungkan **Association Rules** ke **Data Table** dan beri nama `Keranjang Cocok`.

    <figure markdown="span">
      [![Data Table berisi keranjang yang memuat piring dan gelas kertas](../assets/images/bab-45/12-keranjang-cocok.png)](../assets/images/bab-45/12-keranjang-cocok.png)
      <figcaption>Gambar 45.12. Keranjang yang cocok dengan satu aturan</figcaption>
    </figure>

    Tabel ini berisi 48 keranjang yang memuat piring dan gelas kertas. Panel kiri disembunyikan dan tabelnya digeser ke kanan.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir proyek](../assets/images/bab-45/13-kanvas-akhir.png)](../assets/images/bab-45/13-kanvas-akhir.png)
  <figcaption>Gambar 45.13. Workflow akhir</figcaption>
</figure>

Nama saluran di garis disembunyikan supaya gambarnya tidak penuh. Di layar Anda, namanya tetap terlihat. Garis putus-putus berarti belum ada aturan yang dipilih.

## Membaca hasil

Aturan-aturan itu terbagi menjadi dua kelompok:

| Kelompok | Contoh | *Conf* | *Lift* | Cocok untuk |
|---|---|---|---|---|
| **Saling melengkapi** | Piring kertas → gelas kertas | 0,960 | 6,027 | Paket pesta |
| | Piring kertas → serbet kertas | 0,800 | 5,215 | Paket pesta |
| **Varian barang yang sama** | Jam weker merah → jam weker hijau | 0,838 | 7,474 | Saran "warna lain" |
| | Alat makan anak Spaceboy → Dolly Girl | 0,926 | 11,210 | Saran "motif lain" |

*Lift* tertinggi justru dimiliki varian barang yang sama. Pembeli grosir mungkin mengambil semua warna untuk dijual lagi. Aturan yang paling berguna belum tentu ada di baris teratas.

!!! example "Laporan singkat"
    **Pertanyaan.** Barang apa yang sering dibeli bersama?

    **Data.** 339 keranjang berisi 77 barang laris, dari pembeli di Prancis.

    **Temuan.** Piring, gelas, dan serbet kertas merah sering dibeli bersama. Dari 50 keranjang yang berisi piring, 48 juga berisi gelas dan 40 juga berisi serbet.

    **Usulan.** Jual ketiganya sebagai satu paket pesta, dan tampilkan saran warna atau motif lain untuk jam weker dan alat makan anak.

    **Keterbatasan.** Datanya kecil dan hanya dari satu negara. Ke-48 keranjang itu berasal dari 22 pelanggan, jadi sebagian adalah pembelian berulang oleh pelanggan yang sama.

    **Langkah berikutnya.** Tampilkan saran ke sebagian pengunjung saja, lalu bandingkan penjualannya.

Dua hal yang perlu diingat:

- **Aturan bukan bukti sebab-akibat.** Kita belum tahu apakah saran akan menambah penjualan. Itu perlu dicoba.
- **Batas yang dipilih menentukan hasil.** Barang yang dibeli kurang dari 20 kali tidak pernah muncul, dan 48 dari 387 faktur tidak ikut dihitung karena tidak berisi barang laris.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Pesan *Selected variable has too many values* di **Pivot Table** | Barangnya 100 jenis atau lebih | Naikkan batas di `Barang Laris` |
| Aturan berisi `Aggregate=Max` | Kolom `Aggregate` belum dibuang | Pindahkan ke **Ignored** |
| Pencarian aturan sangat lama, atau aturannya berisi `< 0.5` | **Pivot Table** memakai **Count** | Ganti menjadi **Max** |
| `Faktur` tidak ada di pilihan **Pivot Table** | Tipenya masih **text** | Ubah menjadi **categorical** di `Transaksi` |
| **Association Rules** kosong setelah berkas dibuka | Aturan tidak dicari otomatis | Klik **Find Rules** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal, dan klik **Find Rules** setiap kali ada perubahan.

1. Naikkan **Min. conf.** menjadi `80%`. Berapa aturan yang tersisa?

    ??? success "Lihat jawaban"
        7 aturan. *Lift* terendahnya 5,215, jadi semuanya jauh di atas 1.

2. Pembeli memilih serbet kertas. Barang apa yang disarankan? Ketik `NAPKINS` di **Contains** pada **Filter by Antecedent**.

    ??? success "Lihat jawaban"
        Piring kertas dan gelas kertas. *Confidence* keduanya sama, 0,769, tetapi *lift* piring lebih tinggi (5,215 dibanding 4,829).

3. Hapus syarat `POSTAGE` di `Penjualan`. Apa yang terjadi pada aturannya?

    ??? success "Lihat jawaban"
        Jumlahnya naik dari 30 menjadi 54, dan 32 di antaranya berujung pada `POSTAGE`. *Confidence*-nya tinggi, tetapi *lift*-nya hanya 0,905 sampai 1,217. Ongkos kirim ada di hampir semua faktur, jadi aturannya tidak berguna.

4. Turunkan **Min. supp.** menjadi `3%`. Apa untung dan ruginya?

    ??? success "Lihat jawaban"
        Aturannya bertambah dari 30 menjadi 82, dan muncul pasangan baru: piring dan gelas kertas bermotif tengkorak dengan *lift* 12,327. Namun, aturan dengan *support* 3% hanya didukung sekitar 10 keranjang, jadi lebih mudah muncul karena kebetulan.

5. Apakah aturannya bertahan? Di `Barang Laris`, tambahkan syarat `Tanggal` **is below** 1 September 2011 dan catat aturannya. Lalu ganti menjadi **is at least**.

    ??? success "Lihat jawaban"
        Piring → gelas bertahan: *confidence* 0,946 di 199 keranjang sebelum September, dan 1,000 di 140 keranjang sesudahnya. Sebaliknya, jam weker dan alat makan anak, yang *lift*-nya tertinggi, baru muncul sejak September. Paket pesta adalah pilihan yang lebih aman.

## Ringkasan

- Data transaksi mentah perlu dibersihkan: buang pembatalan dan baris yang bukan barang.
- **Group by** dan **Merge Data** membantu menyisakan barang laris, lalu **Pivot Table** menyusunnya menjadi keranjang.
- Batasi aturan menjadi satu barang ke satu barang supaya mudah dipakai sebagai saran.
- Jangan hanya melihat *lift*. Periksa kegunaannya, jumlah pelanggannya, dan apakah aturannya bertahan.

Untuk mencocokkan hasil, pasang add-on **Associate**, simpan berkas workflow berikut di folder yang sama dengan `transaksi-toko.csv`, lalu buka di Orange lewat **File > Open**. Klik **Find Rules** di **Association Rules** untuk memunculkan aturannya.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-45-proyek-keranjang-belanja.ows){ .md-button .md-button--primary download="bab-45-proyek-keranjang-belanja.ows" }

**Bab berikutnya:** [Bab 46: Proyek 8, Klasifikasi Gambar](bab-46-proyek-klasifikasi-gambar.md).
