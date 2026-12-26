# Bab 42: Proyek 4, Segmentasi Pelanggan

**Tingkat:** Mahir · **Prasyarat:** [Bab 18](../04-persiapan-data/bab-18-rekayasa-fitur.md), [Bab 19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md), dan [Bab 27](../06-unsupervised-learning/bab-27-k-means.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Sebuah grosir punya 440 pelanggan dan ingin membuat penawaran yang berbeda untuk setiap jenis pelanggan. Masalahnya, tidak ada kolom yang memberi tahu jenis itu. Anda akan menemukannya dari kebiasaan belanja mereka.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- menyiapkan data belanja supaya klasternya berguna
- memilih jumlah segmen dengan skor **dan** pertimbangan bisnis
- memberi nama pada segmen berdasarkan profilnya
- mengubah segmen menjadi usulan tindakan

## Konsep singkat

**Segmentasi** adalah membagi pelanggan menjadi beberapa kelompok yang mirip. Tidak ada jawaban benar yang bisa dicocokkan, jadi hasilnya dinilai dari kegunaannya.

Dua pelanggan bisa dibandingkan dengan dua cara:

| Cara | Pertanyaan | Contoh |
|---|---|---|
| **Jumlah belanja** | Seberapa banyak belanjanya? | Restoran besar dan warung kecil berbeda |
| **Porsi belanja** | Untuk apa uangnya dipakai? | Keduanya bisa mirip jika sama-sama membeli banyak sayur |

**Porsi** adalah persentase satu jenis barang dari total belanja pelanggan. Kita akan mencoba keduanya.

## Dataset

**Wholesale Customers**: belanja setahun 440 pelanggan sebuah grosir di Portugal. Satu baris mewakili satu pelanggan. Tidak ada nilai kosong.

| Kolom | Arti |
|---|---|
| `Saluran` | Jenis usaha: `hotel-restoran` (298) atau `ritel` (142) |
| `Wilayah` | `Lisabon`, `Porto`, atau `lainnya` |
| `Segar`, `Susu`, `Kelontong`, `Beku`, `Deterjen Kertas`, `Delikatesen` | Belanja setahun per jenis barang, dalam satuan uang |

[:material-download: Unduh pelanggan-grosir.csv](../assets/datasets/pelanggan-grosir.csv){ .md-button download="pelanggan-grosir.csv" }

Sumber: Cardoso, M. (2013). *Wholesale customers*. UCI Machine Learning Repository. [doi.org/10.24432/C5030X](https://doi.org/10.24432/C5030X). Lisensi [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Perubahan: nama kolom diterjemahkan, dan kode angka `Saluran` serta `Wilayah` diganti dengan namanya. Angka belanjanya tidak diubah.

## Langkah praktik

### A. Merumuskan masalah

- **Pertanyaan:** ada berapa jenis pelanggan, dan apa kebiasaan belanja masing-masing?
- **Dipakai untuk:** menyusun penawaran per segmen.
- **Syarat:** setiap segmen harus mudah dijelaskan dan cukup besar untuk ditangani.

### B. Memahami data

1. Tambahkan widget **File** dan beri nama `Pelanggan`. Buka `pelanggan-grosir.csv`. Ubah **Role** `Saluran` dan `Wilayah` menjadi **meta**, lalu klik **Apply**.

    <figure markdown="span">
      [![Widget File dengan 440 pelanggan, Saluran dan Wilayah sebagai meta](../assets/images/bab-42/01-file.png)](../assets/images/bab-42/01-file.png)
      <figcaption>Gambar 42.1. Data pelanggan grosir</figcaption>
    </figure>

    Kolom **meta** tidak ikut dihitung saat membuat klaster. `Saluran` kita simpan untuk memeriksa hasilnya nanti.

2. Hubungkan `Pelanggan` ke **Distributions** dan pilih `Segar`.

    <figure markdown="span">
      [![Distributions Segar yang menumpuk di nilai kecil](../assets/images/bab-42/02-distributions.png)](../assets/images/bab-42/02-distributions.png)
      <figcaption>Gambar 42.2. Belanja barang segar</figcaption>
    </figure>

    Kebanyakan pelanggan belanja sedikit, dan segelintir belanja sangat banyak. Kolom lain juga berbentuk seperti ini.

### C. Mencoba tanpa persiapan

1. Hubungkan `Pelanggan` ke **k-Means** dan beri nama `Coba Langsung`. Pilih **From** `2` **to** `8`.

    <figure markdown="span">
      [![k-Means pada data asli dengan skor 0,567 untuk 2 klaster](../assets/images/bab-42/03-coba-langsung.png)](../assets/images/bab-42/03-coba-langsung.png)
      <figcaption>Gambar 42.3. Skor tanpa persiapan</figcaption>
    </figure>

    Skor terbaik adalah 0,567 untuk 2 klaster. Kelihatannya bagus.

2. Hubungkan `Coba Langsung` ke **Scatter Plot** dan beri nama `Cek Langsung`. Pilih `Kelontong` di **Axis x**, `Deterjen Kertas` di **Axis y**, dan `Cluster` di **Color**.

    <figure markdown="span">
      [![Scatter Plot Kelontong dan Deterjen Kertas menurut klaster](../assets/images/bab-42/04-cek-langsung.png)](../assets/images/bab-42/04-cek-langsung.png)
      <figcaption>Gambar 42.4. Sebagian besar pelanggan menumpuk di C2</figcaption>
    </figure>

    `C1` berisi 49 pelanggan yang belanjanya besar, terutama untuk kelontong, susu, serta deterjen dan kertas. Sisanya, 391 pelanggan, menumpuk di `C2`. Hampir 9 dari 10 pelanggan berada di satu kelompok, jadi kita belum tahu perbedaan kebiasaan mereka.

### D. Menghitung porsi belanja

1. Hubungkan `Pelanggan` ke **Aggregate Columns**. Pilih **All**, **Sum** di **Operation**, dan isi **Output variable name** dengan `Total`.

    <figure markdown="span">
      [![Aggregate Columns menjumlahkan semua kolom menjadi Total](../assets/images/bab-42/05-aggregate-columns.png)](../assets/images/bab-42/05-aggregate-columns.png)
      <figcaption>Gambar 42.5. Menghitung total belanja</figcaption>
    </figure>

2. Hubungkan **Aggregate Columns** ke **Formula**. Klik **New > Numeric** untuk membuat enam kolom porsi, misalnya `% Segar` dengan rumus `100 * Segar / Total`. Terakhir, klik **Send**.

    <figure markdown="span">
      [![Formula dengan enam kolom porsi](../assets/images/bab-42/06-formula.png)](../assets/images/bab-42/06-formula.png)
      <figcaption>Gambar 42.6. Menghitung porsi belanja</figcaption>
    </figure>

    Spasi pada nama kolom ditulis sebagai garis bawah di rumus: `Deterjen_Kertas`.

3. Hubungkan **Formula** ke **Select Columns**. Sisakan enam kolom porsi di **Features**, dan pindahkan kolom lain ke **Metas**.

    <figure markdown="span">
      [![Select Columns dengan enam kolom porsi sebagai Features](../assets/images/bab-42/07-select-columns.png)](../assets/images/bab-42/07-select-columns.png)
      <figcaption>Gambar 42.7. Memilih kolom porsi</figcaption>
    </figure>

### E. Membuat segmen

1. Hubungkan **Select Columns** ke **k-Means** kedua dan beri nama `Segmen`. Pilih **From** `2` **to** `8` dan hapus centang **Normalize columns**. Lalu klik baris `4`.

    <figure markdown="span">
      [![k-Means pada porsi belanja dengan 4 klaster terpilih](../assets/images/bab-42/08-segmen.png)](../assets/images/bab-42/08-segmen.png)
      <figcaption>Gambar 42.8. Memilih empat segmen</figcaption>
    </figure>

    **Normalize columns** tidak perlu, karena semua kolom sudah memakai satuan yang sama, yaitu persen.

Skor tertinggi adalah 0,482 untuk 2 segmen. Mengapa kita memilih 4? Dua segmen terlalu kasar untuk menyusun penawaran. Di antara pilihan yang lebih rinci, 4 punya skor tertinggi (0,370). Skor ini sedang saja, artinya batas antarsegmen tidak tegas.

### F. Membaca profil segmen

1. Hubungkan `Segmen` ke **Group by** dan pilih `Cluster` di kiri. Di tabel kanan, pilih keenam kolom porsi dan centang hanya **Mean**. Untuk `Total`, centang hanya **Median** dan **Count defined**. Kosongkan kolom lain.

    <figure markdown="span">
      [![Group by menurut Cluster dengan Mean untuk kolom porsi](../assets/images/bab-42/09-group-by.png)](../assets/images/bab-42/09-group-by.png)
      <figcaption>Gambar 42.9. Meringkas setiap segmen</figcaption>
    </figure>

2. Hubungkan **Group by** ke **Transpose**. Pilih **Generic** dan ketik `Segmen`. Widget ini menukar baris dan kolom supaya tabelnya mudah dibandingkan.

    <figure markdown="span">
      [![Transpose dengan awalan Segmen](../assets/images/bab-42/10-transpose.png)](../assets/images/bab-42/10-transpose.png)
      <figcaption>Gambar 42.10. Menukar baris dan kolom</figcaption>
    </figure>

3. Hubungkan **Transpose** ke **Data Table** dan beri nama `Profil Segmen`.

    <figure markdown="span">
      [![Tabel rata-rata porsi belanja empat segmen](../assets/images/bab-42/11-profil-segmen.png)](../assets/images/bab-42/11-profil-segmen.png)
      <figcaption>Gambar 42.11. Profil setiap segmen</figcaption>
    </figure>

    Bacalah per kolom dan cari angka yang menonjol:

    | Segmen | Ciri | Nama | Jumlah |
    |---|---|---|---|
    | `C1` | 67% belanja untuk barang segar | Pembeli Segar | 135 |
    | `C2` | 39% kelontong, 26% susu, 15% deterjen dan kertas | Toko Kelontong | 142 |
    | `C3` | Tidak ada yang dominan | Campuran | 99 |
    | `C4` | 32% makanan beku, jauh di atas segmen lain | Pembeli Beku | 64 |

### G. Memberi nama dan memeriksa

1. Hubungkan `Segmen` ke **Edit Domain** dan beri nama `Nama Segmen`. Pilih `Cluster`, klik dua kali setiap nilai di **Values** untuk mengganti namanya, lalu klik **Apply**.

    <figure markdown="span">
      [![Edit Domain mengganti nama C1 sampai C4](../assets/images/bab-42/12-nama-segmen.png)](../assets/images/bab-42/12-nama-segmen.png)
      <figcaption>Gambar 42.12. Memberi nama segmen</figcaption>
    </figure>

2. Hubungkan `Nama Segmen` ke **Pivot Table**. Pilih `Cluster` di **Rows** dan `Saluran` di **Columns**.

    <figure markdown="span">
      [![Pivot Table segmen dan saluran](../assets/images/bab-42/13-pivot.png)](../assets/images/bab-42/13-pivot.png)
      <figcaption>Gambar 42.13. Segmen dibandingkan dengan jenis usaha</figcaption>
    </figure>

    `Saluran` tidak dipakai saat membuat segmen, tetapi hasilnya cocok. Hampir semua Pembeli Segar (130 dari 135) dan Pembeli Beku (60 dari 64) adalah hotel atau restoran. Dua pertiga Toko Kelontong (94 dari 142) adalah ritel.

3. Hubungkan `Nama Segmen` ke **Scatter Plot** dan beri nama `Peta Segmen`. Pilih `% Segar` dan `% Kelontong` sebagai sumbu, dan `Cluster` di **Color**.

    <figure markdown="span">
      [![Scatter Plot porsi segar dan kelontong diwarnai menurut segmen](../assets/images/bab-42/14-peta-segmen.png)](../assets/images/bab-42/14-peta-segmen.png)
      <figcaption>Gambar 42.14. Peta empat segmen</figcaption>
    </figure>

    Segmen menempati daerah yang berbeda, tetapi titik di perbatasannya bercampur. Pembeli Beku tersebar di sini karena cirinya, `% Beku`, tidak ada di kedua sumbu.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir proyek](../assets/images/bab-42/15-kanvas-akhir.png)](../assets/images/bab-42/15-kanvas-akhir.png)
  <figcaption>Gambar 42.15. Workflow akhir</figcaption>
</figure>

## Membaca hasil

!!! example "Laporan singkat"
    **Pertanyaan.** Ada berapa jenis pelanggan, dan apa kebiasaan belanjanya?

    **Data.** Belanja setahun 440 pelanggan untuk enam jenis barang.

    **Hasil.** Ada empat segmen yang mudah dijelaskan: Pembeli Segar, Toko Kelontong, Campuran, dan Pembeli Beku.

    **Usulan.**

    - **Pembeli Segar:** jadwal pengiriman pagi yang tetap.
    - **Toko Kelontong:** harga khusus untuk pembelian per dus.
    - **Pembeli Beku:** paket langganan makanan beku.
    - **Campuran:** tawarkan paket gabungan, lalu amati kebiasaannya.

    **Keterbatasan.** Batas antarsegmen tidak tegas. Usulan di atas adalah dugaan yang perlu dicoba dulu pada sebagian pelanggan.

Tiga hal yang perlu diingat:

- **Skor tertinggi belum tentu paling berguna.** Skor 0,567 di awal hanya memisahkan 49 pelanggan besar dan menumpuk sisanya di satu kelompok.
- **Persiapan data menentukan jenis segmen.** Data jumlah menjawab "seberapa besar", data porsi menjawab "belanja apa".
- **Nama segmen dibuat oleh Anda.** Widget hanya memberi `C1` sampai `C4`. Nama yang baik berasal dari profilnya.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Skor `Coba Langsung` berbeda dari gambar | `Saluran` dan `Wilayah` masih **feature** | Ubah menjadi **meta** di `Pelanggan` |
| **Formula** menampilkan kesalahan | Nama kolom ditulis dengan spasi | Tulis `Deterjen_Kertas` |
| Segmen masih mengikuti besar belanja | Kolom jumlah atau `Total` masih di **Features** | Pindahkan ke **Metas** |
| **Pivot Table** masih menampilkan `C1` sampai `C4` | Belum klik **Apply** di `Nama Segmen` | Klik **Apply** |
| Nama segmen tidak cocok dengan isinya | Urutan `C1` sampai `C4` berubah setelah pengaturan diganti | Lihat lagi `Profil Segmen`, lalu sesuaikan namanya |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di `Segmen`, klik baris `3`. Lihat `Profil Segmen`. Segmen mana yang hilang?

    ??? success "Lihat jawaban"
        Pembeli Beku. Isinya sekarang 132, 164, dan 144 pelanggan. Segmen ketiga menjadi campuran dengan porsi makanan beku 18%, sehingga penawaran khusus makanan beku sulit diarahkan.

2. Di **Pivot Table**, pilih `Total` di **Values** dan centang **Sum**. Segmen mana yang paling banyak menyumbang penjualan?

    ??? success "Lihat jawaban"
        Toko Kelontong: 5.608.152 dari 14.619.500, atau 38%. Pembeli Segar menyusul dengan 4.310.991 (29%).

3. Di `Segmen`, centang **Normalize columns**. Apa yang terjadi pada skornya?

    ??? success "Lihat jawaban"
        Skor untuk 4 segmen turun dari 0,370 menjadi 0,344, dan untuk 2 segmen dari 0,482 menjadi 0,378. Setelah dinormalisasi, barang yang porsinya kecil seperti `Delikatesen` ikut berpengaruh sama besar.

4. Di **Pivot Table**, ganti **Columns** menjadi `Wilayah`. Apakah Pembeli Beku terpusat di satu wilayah?

    ??? success "Lihat jawaban"
        Tidak terlalu. Ada 13 dari 77 pelanggan di Lisabon (17%), 11 dari 47 di Porto (23%), dan 40 dari 316 di wilayah lain (13%). Porto sedikit lebih tinggi, tetapi jumlahnya kecil.

5. Pelanggan baru belanja 20.000: segar 2.000, susu 5.000, kelontong 9.000, beku 500, deterjen dan kertas 3.000, delikatesen 500. Masuk segmen mana?

    ??? success "Lihat jawaban"
        Toko Kelontong. Porsinya 10% segar, 25% susu, 45% kelontong, 2,5% beku, 15% deterjen dan kertas, dan 2,5% delikatesen. Ini paling dekat dengan profil `C2`.

## Ringkasan

- Segmentasi mencari kelompok yang berguna, bukan jawaban yang benar.
- Ubah jumlah menjadi porsi jika yang ingin diketahui adalah kebiasaan belanja.
- Pilih jumlah segmen dengan skor dan pertimbangan kegunaan.
- Periksa segmen dengan kolom yang tidak dipakai saat membuatnya.

Untuk mencocokkan hasil, simpan berkas workflow berikut di folder yang sama dengan `pelanggan-grosir.csv`, lalu buka di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-42-proyek-segmentasi-pelanggan.ows){ .md-button .md-button--primary download="bab-42-proyek-segmentasi-pelanggan.ows" }

**Bab berikutnya:** [Bab 43: Proyek 5, Pelanggan Berhenti](bab-43-proyek-pelanggan-berhenti.md).
