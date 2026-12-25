# Bab 9: Menyimpan Hasil

**Tingkat:** Pemula · **Prasyarat:** [Bab 8](bab-08-memilih-data.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Setelah data dipilih dan dirapikan, Anda mungkin ingin memakainya lagi, membukanya di Excel, atau mengirimkannya ke orang lain. Di bab ini Anda menyimpan data ke berkas, lalu memuatnya kembali untuk melihat apa yang bertahan dan apa yang hilang.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- menyimpan data dengan widget **Save Data**
- memilih format berkas yang sesuai kebutuhan
- menjaga tipe dan peran kolom saat menyimpan
- memakai penyimpanan otomatis dengan aman

## Konsep singkat

### Workflow dan data disimpan terpisah

| Yang disimpan | Caranya | Isinya |
|---|---|---|
| **Workflow** (`.ows`) | **File > Save** | Widget, koneksi, dan pengaturannya |
| **Data** (`.tab`, `.csv`, dan lainnya) | Widget **Save Data** | Baris dan kolom |

Berkas `.ows` tidak menyimpan isi data hasil olahan. Saat dibuka, Orange memuat data asal lalu menjalankan ulang langkahnya.

### Format yang tersedia

| Format | Cocok untuk | Bisa dibuka di Excel? |
|---|---|---|
| **Tab-separated values** (`.tab`) | Dipakai lagi di Orange | Perlu diimpor |
| **Comma-separated values** (`.csv`) | Dipakai di aplikasi lain | Ya, periksa pemisah kolomnya |
| **Microsoft Excel spreadsheet** (`.xlsx`) | Dibagikan ke pengguna Excel | Ya |
| **Pickled Orange data** (`.pkl`) | Dipakai lagi di Orange atau Python | Tidak |

Tiga format selain Excel juga punya versi **Compressed** (`.gz`) yang ukurannya lebih kecil.

!!! warning "Jangan membuka `.pkl` dari sumber yang tidak dikenal"
    Berkas `.pkl` bisa berisi perintah yang dijalankan saat dibuka. Untuk berbagi data, pakai `.csv` atau `.xlsx`.

### Keterangan tipe

Berkas teks biasa hanya berisi nama kolom dan nilainya. Orange dapat menambahkan dua baris di bawah nama kolom untuk mencatat **tipe** dan **peran**:

```text
diameter narrowing   age          gender
0 1                  continuous   female male
class
0                    63           male
```

Baris kedua berisi tipe, dan baris ketiga berisi peran. *Continuous* berarti numerik, dan *class* berarti target.

## Dataset

Bab ini memakai **Heart Disease**, dataset bawaan Orange berisi 303 pasien, 13 feature, dan target `diameter narrowing`. Enam pasien memiliki nilai kosong. Kolomnya dijelaskan di [Bab 7](bab-07-memeriksa-data.md#dataset).

## Langkah praktik

Buat folder baru di komputer Anda, misalnya `latihan`, untuk menampung berkas dari bab ini.

### A. Menyiapkan data

1. Tambahkan widget **File**, ganti namanya menjadi `Data Jantung`, lalu muat `heart_disease.tab`. Hubungkan ke **Select Rows**, lalu atur syaratnya menjadi **All variables** dan **are defined**.

    <figure markdown="span">
      [![Select Rows dengan syarat All variables are defined, 297 baris cocok dan 6 tidak](../assets/images/bab-09/01-data-lengkap.png)](../assets/images/bab-09/01-data-lengkap.png)
      <figcaption>Gambar 9.1. Memilih baris yang datanya lengkap</figcaption>
    </figure>

    Sebanyak 297 pasien datanya lengkap. Inilah data yang akan disimpan.

### B. Menyimpan ke berkas

1. Hubungkan **Select Rows** ke **Save Data**, lalu buka jendelanya.

    <figure markdown="span">
      [![Widget Save Data dengan opsi keterangan tipe tercentang dan tombol Save serta Save as](../assets/images/bab-09/02-save-data.png)](../assets/images/bab-09/02-save-data.png)
      <figcaption>Gambar 9.2. Widget Save Data menerima 297 baris</figcaption>
    </figure>

    Angka 297 di bawah adalah jumlah baris yang diterima. Belum ada yang tersimpan.

2. Klik **Save as ...**. Pilih folder `latihan`, isi nama `pasien-lengkap`, pilih format **Tab-separated values (\*.tab)**, lalu simpan.

    <figure markdown="span">
      [![Tombol di Save Data berubah menjadi Save as pasien-lengkap.tab](../assets/images/bab-09/03-tersimpan.png)](../assets/images/bab-09/03-tersimpan.png)
      <figcaption>Gambar 9.3. Nama berkas tampil di tombol</figcaption>
    </figure>

    Tombol kiri kini menampilkan nama berkasnya. Klik tombol itu untuk menyimpan ulang ke berkas yang sama. Untuk nama atau format lain, pakai **Save as ...**.

### C. Memeriksa hasilnya

Cara terbaik memastikan data tersimpan dengan benar adalah memuatnya kembali.

1. Tambahkan widget **File** baru, ganti namanya menjadi `Muat Ulang`. Klik **...**, lalu buka `pasien-lengkap.tab`. Gulir **Columns** sampai bawah.

    <figure markdown="span">
      [![Widget File memuat pasien-lengkap.tab, diameter narrowing tetap berperan target](../assets/images/bab-09/04-muat-tab.png)](../assets/images/bab-09/04-muat-tab.png)
      <figcaption>Gambar 9.4. Peran target ikut tersimpan</figcaption>
    </figure>

    Isinya 297 baris dan 13 feature, dan `diameter narrowing` tetap berperan **target**.

    Judul "Heart Disease dataset" berasal dari berkas `pasien-lengkap.tab.metadata`, yang dibuat otomatis di folder yang sama. Isinya keterangan dataset. Datanya tetap bisa dibuka tanpa berkas itu.

### D. Menyimpan tanpa keterangan tipe

1. Buka **Save Data**. Hapus centang **Add type annotations to header**. Klik **Save as ...**, pilih format **Comma-separated values (\*.csv)**, lalu simpan sebagai `pasien-lengkap`.

    <figure markdown="span">
      [![Save Data tanpa keterangan tipe, tombolnya Save as pasien-lengkap.csv](../assets/images/bab-09/05-tanpa-keterangan.png)](../assets/images/bab-09/05-tanpa-keterangan.png)
      <figcaption>Gambar 9.5. Menyimpan CSV tanpa keterangan tipe</figcaption>
    </figure>

2. Buka **Muat Ulang**, klik **...**, lalu buka `pasien-lengkap.csv`.

    <figure markdown="span">
      [![Widget File memuat pasien-lengkap.csv dengan pesan Data has no target variable](../assets/images/bab-09/06-muat-csv.png)](../assets/images/bab-09/06-muat-csv.png)
      <figcaption>Gambar 9.6. Peran target hilang</figcaption>
    </figure>

    Barisnya tetap 297, tetapi sekarang ada 14 feature dan tertulis **Data has no target variable**. Orange menebak tipe dari isinya, tetapi tidak tahu kolom mana yang menjadi target.

    Anda bisa memperbaikinya dengan mengubah peran `diameter narrowing` menjadi **target**, lalu klik **Apply**.

    Widget **File** mengingat perubahan ini. Jika Anda lalu memuat berkas lain dengan kolom yang sama di widget itu, perannya bisa ikut menjadi **target** walaupun berkasnya tidak menyimpan keterangan tipe.

### E. Menyimpan otomatis

1. Buka **Save Data**. Centang lagi **Add type annotations to header**, lalu simpan ulang sebagai `pasien-lengkap.tab` lewat **Save as ...**.

2. Centang **Autosave when receiving new data**.

    <figure markdown="span">
      [![Save Data dengan opsi Autosave when receiving new data tercentang](../assets/images/bab-09/07-autosave.png)](../assets/images/bab-09/07-autosave.png)
      <figcaption>Gambar 9.7. Penyimpanan otomatis aktif</figcaption>
    </figure>

    Mulai sekarang, berkas ditulis ulang setiap kali data yang masuk berubah.

    !!! warning "Isi lama tertimpa tanpa pertanyaan"
        Saat syarat di **Select Rows** diubah menjadi `gender` **is** `female`, isi berkas langsung berubah dari 297 menjadi 97 baris. Hapus centang ini jika Anda sedang mencoba-coba.

3. Hapus centang **Autosave when receiving new data**. Workflow Anda sekarang seperti ini:

    <figure markdown="span">
      [![Kanvas: Data Jantung, Select Rows, dan Save Data terhubung; widget Muat Ulang terpisah](../assets/images/bab-09/08-kanvas-akhir.png)](../assets/images/bab-09/08-kanvas-akhir.png)
      <figcaption>Gambar 9.8. Workflow akhir</figcaption>
    </figure>

    **Muat Ulang** tidak terhubung karena membaca berkas dari folder, bukan dari widget lain.

## Membaca hasil

Data yang sama disimpan dalam beberapa cara, lalu dimuat kembali:

| Berkas | Keterangan tipe | Target setelah dimuat | Ukuran |
|---|---|---|---:|
| `.tab` | Ya | Tetap ada | 24.269 byte |
| `.csv` | Ya | Tetap ada | 24.269 byte |
| `.csv` | Tidak | Hilang | 23.993 byte |
| `.xlsx` | Ya | Tetap ada | 21.768 byte |
| `.xlsx` | Tidak | Hilang | 21.555 byte |
| `.pkl` | Tidak berlaku | Tetap ada | 38.196 byte |
| `.tab.gz` | Ya | Tetap ada | 4.045 byte |

Yang menentukan bukan ekstensinya, melainkan **keterangan tipe**. Ukuran di komputer Anda bisa sedikit berbeda.

Pakai panduan ini:

| Tujuan | Format | Keterangan tipe |
|---|---|---|
| Dipakai lagi di Orange | `.tab` | Ya |
| Dibuka di Excel atau aplikasi lain | `.xlsx` atau `.csv` | Tidak, agar tidak ada dua baris tambahan |

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Ada dua baris aneh di bawah nama kolom saat dibuka di Excel | Keterangan tipe ikut disimpan | Hapus centang **Add type annotations to header**, lalu simpan ulang |
| Target hilang setelah dimuat kembali | Disimpan tanpa keterangan tipe | Atur perannya di **File**, atau simpan ulang dengan keterangan tipe |
| Isi berkas berubah sendiri | **Autosave when receiving new data** aktif | Hapus centangnya, lalu simpan ulang |
| **File name is not set** | Penyimpanan otomatis aktif sebelum berkas diberi nama | Klik **Save as ...** |
| Semua isi CSV masuk ke satu kolom di Excel | Excel memakai pengaturan Indonesia, dengan titik koma sebagai pemisah | Simpan sebagai `.xlsx` |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Pilih format dan opsi keterangan tipe untuk: (a) dikirim ke rekan yang memakai Excel, (b) dipakai lagi di Orange minggu depan.

    ??? success "Lihat jawaban"
        (a) `.xlsx` tanpa keterangan tipe. (b) `.tab` dengan keterangan tipe, supaya tipe dan peran kolom tidak perlu diatur ulang.

2. Buat workflow baru. Muat `zoo.tab` di **File**, lalu simpan dengan **Save Data** sebagai `hewan.csv` **tanpa** keterangan tipe. Muat kembali. Apa yang terjadi pada peran `type` dan tipe `legs`?

    ??? success "Lihat jawaban"
        `type` berubah dari **target** menjadi **feature**. `legs` berubah dari **categorical** menjadi **numeric**, karena isinya angka. Kolom `name` tetap **text** dan **meta**.

3. Simpan ulang `hewan.csv` **dengan** keterangan tipe, lalu muat kembali. Apa bedanya?

    ??? success "Lihat jawaban"
        `type` kembali menjadi **target** dan `legs` kembali **categorical**. Formatnya sama-sama CSV, jadi yang menentukan adalah keterangan tipenya.

## Ringkasan

- **File > Save** menyimpan workflow, sedangkan **Save Data** menyimpan data.
- Keterangan tipe menjaga tipe dan peran kolom.
- Pakai `.tab` untuk Orange, dan `.xlsx` atau `.csv` tanpa keterangan tipe untuk aplikasi lain.
- **Autosave** menimpa berkas lama tanpa bertanya.
- Muat kembali berkasnya untuk memastikan hasilnya benar.

Buka berkas ini di Orange lewat **File > Open** untuk mencocokkan hasil Anda. Isinya sampai bagian B; nama berkas belum diatur, jadi klik **Save as ...** untuk menyimpan ke folder Anda.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-09-menyimpan-hasil.ows){ .md-button .md-button--primary download="bab-09-menyimpan-hasil.ows" }

Dengan ini, Bagian 2 selesai: Anda sudah bisa memuat, memeriksa, memilih, dan menyimpan data.

**Bab berikutnya:** [Bab 10: Distribusi](../03-visualisasi/bab-10-distribusi.md).
