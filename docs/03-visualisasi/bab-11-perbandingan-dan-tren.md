# Bab 11: Perbandingan dan Tren

**Tingkat:** Pemula-Menengah · **Prasyarat:** [Bab 10](bab-10-distribusi.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Menu apa yang paling laku? Kapan penjualannya naik dan turun? Pertanyaan pertama adalah **perbandingan**, dan yang kedua adalah **tren**. Di bab ini Anda menjawab keduanya dengan **Bar Plot** dan **Line Plot**.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- membandingkan nilai antarbaris dengan **Bar Plot**
- memberi nama dan warna pada batang
- melihat perubahan antarwaktu dengan **Line Plot**
- menyusun tabel yang cocok untuk **Line Plot**

## Konsep singkat

| Widget | Satu baris data menjadi | Pakai untuk |
|---|---|---|
| **Bar Plot** | Satu batang | Membandingkan nilai satu kolom |
| **Line Plot** | Satu garis yang melewati semua kolom numerik | Melihat perubahan dari kolom ke kolom |

**Tren** adalah arah perubahan dari waktu ke waktu: naik, turun, atau tetap. Jika naik turunnya berulang pada waktu yang sama setiap tahun, polanya disebut **musiman**.

### Bentuk tabel untuk Line Plot

**Line Plot** menaruh **nama kolom** di sumbu mendatar. Karena itu, setiap waktu harus menjadi satu kolom, dan urutan kolomnya harus benar:

```text
menu      kategori          Jan   Feb   Mar   ...
Es Kopi   Minuman dingin    293   304   372   ...
Es Teh    Minuman dingin    235   260   303   ...
```

Bentuk ini disebut **format lebar**. Data yang bulannya ditulis ke bawah dalam satu kolom perlu diubah dulu. Caranya dibahas di [Bab 19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md).

## Dataset

Bab ini memakai **Penjualan kedai**, data simulasi yang dibuat untuk materi ini. Isinya jumlah porsi yang terjual dari 12 menu selama 12 bulan, tanpa target.

[:material-download: Unduh penjualan-kedai.csv](../assets/datasets/penjualan-kedai.csv){ .md-button download="penjualan-kedai.csv" }

| Kolom | Tipe | Isi |
|---|---|---|
| `menu` | teks, meta | Nama menu |
| `kategori` | kategorikal | Makanan, Minuman dingin, atau Minuman hangat |
| `Jan` sampai `Des` | numerik | Porsi terjual pada bulan itu |

## Langkah praktik

### A. Memuat data

1. Tambahkan widget **File** dan ganti namanya menjadi `Data Kedai`. Klik **...**, lalu buka `penjualan-kedai.csv`.

    <figure markdown="span">
      [![Widget File memuat penjualan-kedai.csv: 12 instances, kategori bertipe categorical, dan bulan bertipe numeric](../assets/images/bab-11/01-widget-file.png)](../assets/images/bab-11/01-widget-file.png)
      <figcaption>Gambar 11.1. Data penjualan kedai di widget File</figcaption>
    </figure>

    Ada 12 baris. Setiap bulan bertipe **numeric**, sehingga bisa digambar.

### B. Membandingkan dengan Bar Plot

1. Hubungkan **Data Kedai** ke **Bar Plot** dan buka jendelanya. Pilih `Agu` di **Values** dan `menu` di **Annotations**.

    <figure markdown="span">
      [![Bar Plot penjualan Agustus untuk 12 menu; Es Kopi tertinggi dan Jahe terendah](../assets/images/bab-11/02-bar-agustus.png)](../assets/images/bab-11/02-bar-agustus.png)
      <figcaption>Gambar 11.2. Penjualan setiap menu pada bulan Agustus</figcaption>
    </figure>

    Tinggi batang menunjukkan porsi yang terjual pada bulan Agustus. `Es Kopi` tertinggi dengan 568 porsi, dan `Jahe` terendah dengan 95 porsi.

2. Ubah **Color** menjadi `kategori`.

    <figure markdown="span">
      [![Bar Plot penjualan Agustus dengan warna menurut kategori; minuman dingin berwarna merah](../assets/images/bab-11/03-bar-kategori.png)](../assets/images/bab-11/03-bar-kategori.png)
      <figcaption>Gambar 11.3. Batang diwarnai menurut kategori</figcaption>
    </figure>

    Sekarang polanya terlihat: pada bulan Agustus, tiga menu terlaris semuanya minuman dingin.

    !!! tip "Mengumpulkan batang per kategori"
        Pada data ini menu sudah berurutan menurut kategori. Jika data Anda belum berurutan, pilih kategorinya di **Group by** supaya batangnya dikumpulkan.

### C. Melihat tren dengan Line Plot

1. Hubungkan **Data Kedai** ke **Line Plot** dan buka jendelanya.

    <figure markdown="span">
      [![Line Plot dengan Range dan Mean: garis rata-rata cukup datar di tengah area abu-abu yang lebar](../assets/images/bab-11/04-line-awal.png)](../assets/images/bab-11/04-line-awal.png)
      <figcaption>Gambar 11.4. Rata-rata dan rentang semua menu</figcaption>
    </figure>

    Garis tebal adalah rata-rata semua menu (**Mean**), dan area abu-abu adalah rentangnya (**Range**). Rata-ratanya hampir datar, seolah penjualan stabil sepanjang tahun.

2. Hapus centang **Range** dan **Mean**, lalu centang **Lines**. Seret kursor memotong garis paling atas di bulan Agustus.

    <figure markdown="span">
      [![Line Plot dengan Lines; garis Es Kopi terpilih dan tampak lebih tebal, puncaknya pada bulan Agustus](../assets/images/bab-11/05-line-pilih.png)](../assets/images/bab-11/05-line-pilih.png)
      <figcaption>Gambar 11.5. Satu garis untuk setiap menu, dengan Es Kopi terpilih</figcaption>
    </figure>

    Setiap garis adalah satu menu. Garis yang terpotong akan terpilih dan menebal, dalam hal ini `Es Kopi`: naik dari 293 porsi di Januari sampai 568 di Agustus, lalu turun ke 288 di Desember.

3. Hapus centang **Lines**, centang **Mean**, lalu pilih `kategori` di **Group by**.

    <figure markdown="span">
      [![Line Plot rata-rata per kategori: minuman dingin memuncak di Agustus, minuman hangat turun di tengah tahun, makanan naik perlahan](../assets/images/bab-11/06-line-kategori.png)](../assets/images/bab-11/06-line-kategori.png)
      <figcaption>Gambar 11.6. Tren rata-rata setiap kategori</figcaption>
    </figure>

    Pola yang tadi tersembunyi kini jelas:

    - **Minuman dingin** memuncak di Agustus.
    - **Minuman hangat** berkebalikan, paling rendah di Agustus.
    - **Makanan** naik perlahan hampir sepanjang tahun.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas: Data Kedai terhubung ke Bar Plot dan Line Plot](../assets/images/bab-11/07-kanvas-akhir.png)](../assets/images/bab-11/07-kanvas-akhir.png)
  <figcaption>Gambar 11.7. Workflow akhir</figcaption>
</figure>

## Membaca hasil

**Rata-rata gabungan bisa menyembunyikan pola.** Di Gambar 11.4 garisnya hampir datar karena kenaikan minuman dingin tertutup penurunan minuman hangat. Setelah dikelompokkan, keduanya terlihat berlawanan:

| Kategori | Rata-rata Januari | Rata-rata Agustus | Rata-rata Desember |
|---|---:|---:|---:|
| Makanan | 158,25 | 212,5 | 232,75 |
| Minuman dingin | 205,75 | 402 | 202,75 |
| Minuman hangat | 296,5 | 168,25 | 292,5 |

**Perhatikan awal sumbu tegak.** Sumbu **Bar Plot** pada gambar di atas dimulai dari 0, sehingga tinggi batang bisa dibandingkan langsung. Sumbu **Line Plot** tidak selalu dimulai dari 0. Di Gambar 11.6 sumbunya mulai sekitar 150, sehingga perubahannya tampak lebih tajam. Baca angkanya, bukan hanya kemiringannya.

**Satu tahun belum membuktikan musiman.** Polanya mirip musiman, tetapi Anda perlu data beberapa tahun untuk memastikannya.

**Arti Range.** Di Orange 3.41.0, keterangan yang muncul pada opsi **Range** menyebut persentil 10 sampai 90. Areanya sebenarnya digambar dari nilai terkecil sampai terbesar.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Batang hanya bernomor atau tanpa nama | **Annotations** belum dipilih | Pilih kolom nama, misalnya `menu` |
| **Data has too many instances. Only first 200 are shown.** | **Bar Plot** hanya menggambar 200 baris pertama | Saring atau ringkas data lebih dulu |
| Urutan bulan di **Line Plot** salah | Urutan kolom di berkas salah | Atur urutan kolomnya dengan **Select Columns** |
| **Line Plot** naik turun tajam tanpa makna | Kolomnya berbeda satuan, misalnya umur dan kolesterol | Pakai hanya kolom dengan satuan yang sama |
| Area grafik **Line Plot** kosong | Semua opsi di **Display** tidak dicentang | Centang **Lines** atau **Mean** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Di **Bar Plot**, ganti **Values** menjadi `Jan`. Menu apa yang paling laku, dan termasuk kategori apa?

    ??? success "Lihat jawaban"
        `Kopi Hitam` dengan 408 porsi, termasuk minuman hangat. Pada bulan Agustus juaranya `Es Kopi`.

2. Berdasarkan Gambar 11.6, stok apa yang sebaiknya ditambah kedai menjelang Agustus, dan apa yang dikurangi?

    ??? success "Lihat jawaban"
        Tambah bahan minuman dingin dan kurangi bahan minuman hangat. Ini contoh mengubah informasi menjadi insight, seperti di [Bab 1](../01-pengenalan/bab-01-pengenalan-data-mining.md#dari-data-menjadi-insight).

3. Muat `iris.tab`, hubungkan ke **Line Plot**, lalu tampilkan **Mean** menurut `iris`. Kolom apa yang paling membedakan ketiga spesies?

    ??? success "Lihat jawaban"
        `petal length`. Rata-ratanya 1,46 (setosa), 4,26 (versicolor), dan 5,55 (virginica). Di sini garisnya bukan tren, karena keempat kolomnya bukan urutan waktu. Garis itu hanya membandingkan **profil** setiap spesies.

4. Mengapa `heart_disease.tab` kurang cocok untuk **Line Plot**?

    ??? success "Lihat jawaban"
        Kolomnya berbeda satuan dan tidak berurutan, misalnya umur, tekanan darah, dan kolesterol. Naik turunnya garis tidak punya arti.

## Ringkasan

- **Bar Plot** membandingkan baris; **Line Plot** menunjukkan perubahan dari kolom ke kolom.
- **Line Plot** memerlukan format lebar dengan urutan dan satuan kolom yang sesuai.
- Rata-rata gabungan bisa menyembunyikan pola. Coba kelompokkan datanya.
- Periksa awal sumbu tegak sebelum menilai besar perubahan.

Simpan berkas ini di folder yang sama dengan `penjualan-kedai.csv`, lalu buka di Orange lewat **File > Open** untuk mencocokkan hasil Anda.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-11-perbandingan-dan-tren.ows){ .md-button .md-button--primary download="bab-11-perbandingan-dan-tren.ows" }

**Bab berikutnya:** [Bab 12: Hubungan Numerik](bab-12-hubungan-numerik.md).
