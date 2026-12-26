# Bab 19: Menggabungkan dan Meringkas

**Tingkat:** Menengah · **Prasyarat:** [Bab 18](bab-18-rekayasa-fitur.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Data sering tersebar di beberapa berkas, atau bentuknya tidak cocok dengan pertanyaan Anda. Di bab ini Anda menumpuk dan menggabungkan tabel, meringkasnya, lalu mengubah bentuknya.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- menumpuk tabel yang kolomnya sama
- menempelkan kolom dari tabel lain berdasarkan kunci
- meringkas data per kelompok
- mengubah format lebar ke panjang, dan sebaliknya
- menukar baris dengan kolom

## Konsep singkat

| Operasi | Arti | Widget |
|---|---|---|
| Menumpuk | Menambah **baris** | **Concatenate** |
| Menggabungkan | Menambah **kolom** dari tabel lain | **Merge Data** |
| Meringkas | Satu baris per kelompok | **Group by**, **Pivot Table** |
| Melebur | Banyak kolom menjadi satu kolom panjang | **Melt** |
| Membalik | Baris menjadi kolom | **Transpose** |

**Kunci** adalah kolom yang dipakai untuk mencocokkan baris dari dua tabel, misalnya nama menu. **Format lebar** menyimpan satu bulan per kolom, sedangkan **format panjang** menyimpan satu angka per baris.

## Dataset

Bab ini memakai data simulasi yang dibuat untuk materi ini:

| Berkas | Isi |
|---|---|
| `penjualan-kedai.csv` | Porsi terjual 12 menu per bulan (dari [Bab 11](../03-visualisasi/bab-11-perbandingan-dan-tren.md)) |
| `menu-baru.csv` | 4 menu tambahan dengan kolom yang sama |
| `harga-menu.csv` | Harga 15 menu. Harga `Kentang` sengaja tidak ada |

[:material-download: penjualan-kedai.csv](../assets/datasets/penjualan-kedai.csv){ .md-button download="penjualan-kedai.csv" }
[:material-download: menu-baru.csv](../assets/datasets/menu-baru.csv){ .md-button download="menu-baru.csv" }
[:material-download: harga-menu.csv](../assets/datasets/harga-menu.csv){ .md-button download="harga-menu.csv" }

## Langkah praktik

### A. Menumpuk dengan Concatenate

1. Tambahkan tiga widget **File** bernama `Data Kedai`, `Menu Baru`, dan `Harga Menu`. Buka berkas yang sesuai dengan tombol **...**.

2. Hubungkan `Data Kedai` dan `Menu Baru` ke **Concatenate**, lalu buka jendelanya.

    <figure markdown="span">
      [![Concatenate: dua tabel masuk, 12 dan 4 baris, keluar 16 baris](../assets/images/bab-19/01-concatenate.png)](../assets/images/bab-19/01-concatenate.png)
      <figcaption>Gambar 19.1. Menumpuk dua tabel</figcaption>
    </figure>

    Di bagian bawah, `12 4` adalah jumlah baris yang masuk dan `16` adalah hasilnya. Kedua tabel punya kolom yang sama, sehingga barisnya tinggal ditumpuk.

### B. Menempelkan harga dengan Merge Data

1. Hubungkan **Concatenate** ke **Merge Data**, lalu hubungkan `Harga Menu` ke **Merge Data**. Buka jendelanya.

    <figure markdown="span">
      [![Merge Data: Append columns from Extra data dengan menu cocok dengan menu](../assets/images/bab-19/02-merge.png)](../assets/images/bab-19/02-merge.png)
      <figcaption>Gambar 19.2. Mencocokkan baris lewat kolom menu</figcaption>
    </figure>

    Tabel pertama masuk sebagai **Data** dan tabel harga sebagai **Extra Data**. Di **Row matching**, pastikan `menu` cocok dengan `menu`.

2. Hubungkan **Merge Data** ke **Data Table** bernama `Menu dan Harga`.

    <figure markdown="span">
      [![Data Table: 16 menu dengan penjualan bulanan dan harga; harga Kentang kosong bertanda tanya](../assets/images/bab-19/03-menu-harga.png)](../assets/images/bab-19/03-menu-harga.png)
      <figcaption>Gambar 19.3. Harga sudah menempel pada setiap menu</figcaption>
    </figure>

    Semua 16 menu tetap ada. `Kentang` tidak punya harga, jadi selnya berisi `?` (kosong). Tanda `<` di tepi kiri membuka kembali panel informasi, yang di gambar ini disembunyikan.

### C. Meringkas dengan Group by

1. Hubungkan **Merge Data** ke **Group by**. Di daftar **Group by** sebelah kiri, klik `kategori`.

2. Di tabel kanan, klik baris `kategori` lalu hapus centang **Mode**. Lakukan hal yang sama pada `menu`: hapus centang **Concatenate**.

3. Klik baris `Jan`, tahan **Shift**, lalu klik baris `Des`. Centang **Sum** dan hapus centang **Mean**.

    <figure markdown="span">
      [![Group by dikelompokkan menurut kategori dengan Sum untuk setiap bulan](../assets/images/bab-19/04-group-by.png)](../assets/images/bab-19/04-group-by.png)
      <figcaption>Gambar 19.4. Memilih ringkasan untuk setiap kolom</figcaption>
    </figure>

    Baris `harga` dibiarkan memakai **Mean**.

4. Hubungkan **Group by** ke **Data Table** bernama `Per Kategori`.

    <figure markdown="span">
      [![Data Table berisi tiga kategori dengan jumlah porsi per bulan dan rata-rata harga](../assets/images/bab-19/05-per-kategori.png)](../assets/images/bab-19/05-per-kategori.png)
      <figcaption>Gambar 19.5. Total porsi per kategori</figcaption>
    </figure>

    Minuman dingin memuncak pada Agustus (2.053 porsi), sedangkan minuman hangat justru paling rendah pada bulan itu (673). Rata-rata harga minuman dingin paling tinggi, yaitu 14.000.

### D. Format panjang dengan Melt

1. Hubungkan `Data Kedai` ke **Melt**. Pastikan **Unique Row Identifier** adalah `menu`. Di **Item** ketik `bulan`, dan di **Value** ketik `porsi`.

    <figure markdown="span">
      [![Melt: menu sebagai pengenal, nama fitur baru bulan dan porsi](../assets/images/bab-19/06-melt.png)](../assets/images/bab-19/06-melt.png)
      <figcaption>Gambar 19.6. Mengatur Melt</figcaption>
    </figure>

2. Hubungkan **Melt** ke **Data Table** bernama `Format Panjang`.

    <figure markdown="span">
      [![Data Table format panjang berisi 144 baris dengan kolom porsi, menu, dan bulan](../assets/images/bab-19/07-format-panjang.png)](../assets/images/bab-19/07-format-panjang.png)
      <figcaption>Gambar 19.7. Format panjang: satu angka per baris</figcaption>
    </figure>

    Kini ada 144 baris: 12 menu × 12 bulan. Kolom `kategori` tidak ikut karena **Ignore non-numeric features** tercentang.

### E. Kembali lebar dengan Pivot Table

1. Hubungkan **Melt** ke **Pivot Table**. Pilih `menu` di **Rows**, `bulan` di **Columns**, dan `porsi` di **Values**. Di **Aggregations**, centang **Sum** dan hapus centang **Count**.

    <figure markdown="span">
      [![Pivot Table: menu sebagai baris, bulan sebagai kolom, dan Sum dari porsi](../assets/images/bab-19/08-pivot.png)](../assets/images/bab-19/08-pivot.png)
      <figcaption>Gambar 19.8. Kembali ke format lebar, lengkap dengan total</figcaption>
    </figure>

    Angkanya sama dengan data awal. **Pivot Table** juga menambahkan **Total**: Es Kopi terlaris dengan 5.123 porsi setahun.

### F. Membalik tabel dengan Transpose

1. Hubungkan `Data Kedai` ke **Select Columns**. Pindahkan `kategori` ke **Ignored** dengan tombol `<`, atau seret.

    <figure markdown="span">
      [![Select Columns: kategori dipindahkan ke Ignored](../assets/images/bab-19/09-select-columns.png)](../assets/images/bab-19/09-select-columns.png)
      <figcaption>Gambar 19.9. Membuang kolom kategori</figcaption>
    </figure>

    **Transpose** hanya bisa membalik angka dengan baik. Tanpa langkah ini, kategori akan diubah menjadi kode angka.

2. Hubungkan **Select Columns** ke **Transpose**. Pilih **From column** dan pastikan isinya `menu`.

    <figure markdown="span">
      [![Transpose dengan nama kolom diambil dari menu](../assets/images/bab-19/10-transpose.png)](../assets/images/bab-19/10-transpose.png)
      <figcaption>Gambar 19.10. Mengatur Transpose</figcaption>
    </figure>

3. Hubungkan **Transpose** ke **Data Table** bernama `Per Bulan`.

    <figure markdown="span">
      [![Data Table setelah dibalik: baris berisi bulan dan kolom berisi menu](../assets/images/bab-19/11-per-bulan.png)](../assets/images/bab-19/11-per-bulan.png)
      <figcaption>Gambar 19.11. Baris dan kolom sudah bertukar</figcaption>
    </figure>

    Sekarang setiap baris adalah satu bulan dan setiap kolom adalah satu menu.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir berisi alur Melt dan Pivot Table, Select Columns dan Transpose, serta Concatenate, Merge Data, dan Group by](../assets/images/bab-19/12-kanvas-akhir.png)](../assets/images/bab-19/12-kanvas-akhir.png)
  <figcaption>Gambar 19.12. Workflow akhir</figcaption>
</figure>

## Membaca hasil

**Perhatikan jumlah baris.** Cara tercepat memeriksa hasil penggabungan adalah membandingkan jumlah baris sebelum dan sesudahnya. Jika berkurang, ada kunci yang tidak cocok. Jika bertambah, mungkin ada kunci ganda.

**Tiga pilihan di Merge Data**

| Pilihan | Hasil |
|---|---|
| **Append columns from Extra data** | Semua baris **Data** dipertahankan |
| **Find matching pairs of rows** | Hanya baris yang ada di kedua tabel |
| **Concatenate tables** | Semua baris dari kedua tabel |

**Group by atau Pivot Table?** **Group by** menghasilkan tabel dengan banyak pilihan ringkasan untuk tiap kolom. **Pivot Table** menyusun dua kolom kategori menjadi baris dan kolom, seperti tabel pivot di spreadsheet.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Harga kosong di banyak baris | Penulisan kunci berbeda, misalnya `Es teh` dan `Es Teh` | Samakan penulisannya, misalnya dengan **Edit Domain** |
| Muncul kolom `menu (1)` dan `menu (2)` | Di satu berkas `menu` terbaca kategori, di berkas lain teks | Samakan tipenya di **File** |
| Kolom ringkasan terlalu banyak | **Group by** meringkas semua kolom | Hapus centang pada kolom yang tidak perlu |
| **Pivot Table** kosong | **Columns** belum dipilih | Pilih kolom di **Columns** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di **Merge Data**, pilih **Find matching pairs of rows**. Berapa baris di `Menu dan Harga`, dan menu mana yang hilang?

    ??? success "Lihat jawaban"
        15 baris. `Kentang` hilang karena tidak ada di tabel harga.

2. Menurut **Total** di **Pivot Table**, bulan apa yang penjualannya paling tinggi?

    ??? success "Lihat jawaban"
        September, 3.150 porsi.

3. Hubungkan **Concatenate** ke **Melt** yang baru. Berapa baris hasilnya?

    ??? success "Lihat jawaban"
        192 baris, yaitu 16 menu × 12 bulan.

4. Toko Anda punya tabel transaksi dan tabel pelanggan. Widget apa yang dipakai untuk menambahkan kota pelanggan ke setiap transaksi, dan apa kuncinya?

    ??? success "Lihat jawaban"
        **Merge Data**, dengan transaksi sebagai **Data**, pelanggan sebagai **Extra Data**, dan kode pelanggan sebagai kunci.

## Ringkasan

- **Concatenate** menambah baris, **Merge Data** menambah kolom.
- **Group by** dan **Pivot Table** meringkas data.
- **Melt** mengubah format lebar menjadi panjang, dan **Pivot Table** bisa membaliknya.
- **Transpose** menukar baris dengan kolom.

Dengan ini Bagian 4 selesai. Simpan berkas workflow di folder yang sama dengan ketiga berkas CSV, lalu buka di Orange lewat **File > Open** untuk mencocokkan hasil Anda.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-19-menggabungkan.ows){ .md-button .md-button--primary download="bab-19-menggabungkan.ows" }

**Bab berikutnya:** [Bab 20: Konsep Pemodelan](../05-supervised-learning/bab-20-konsep-pemodelan.md).
