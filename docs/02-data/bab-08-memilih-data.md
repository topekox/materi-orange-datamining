# Bab 8: Memilih Data

**Tingkat:** Pemula · **Prasyarat:** [Bab 7](bab-07-memeriksa-data.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Tidak semua data perlu dipakai. Kadang Anda hanya butuh beberapa kolom, kelompok pasien tertentu, atau sebagian baris yang diambil acak. Di bab ini Anda memilih data dengan empat widget, tanpa mengubah berkas aslinya.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- memilih kolom dengan **Select Columns**
- menyaring baris berdasarkan syarat dengan **Select Rows**
- mengambil sampel acak dengan **Data Sampler**
- mengambil satu baris per kelompok atau membuang duplikat dengan **Unique**

## Konsep singkat

| Widget | Memilih | Contoh |
|---|---|---|
| **Select Columns** | Kolom | Hanya umur, jenis kelamin, dan kolesterol |
| **Select Rows** | Baris yang memenuhi syarat | Pasien perempuan berumur 60 tahun ke atas |
| **Data Sampler** | Baris secara acak | 70% dari seluruh data |
| **Unique** | Satu baris dari setiap kelompok | Satu hewan untuk setiap jenis |

Keempatnya ada di kategori **Transform**.

**Sampel** adalah sebagian data yang diambil untuk mewakili keseluruhan. Pengambilannya diacak supaya tidak berat sebelah, misalnya hanya berisi baris-baris awal.

## Dataset

Bab ini memakai dua dataset bawaan Orange:

- **Heart Disease:** 303 pasien, 13 feature, dan target `diameter narrowing`. Kolomnya dijelaskan di [Bab 7](bab-07-memeriksa-data.md#dataset).
- **Zoo:** 101 hewan dengan target `type`, yaitu 7 jenis hewan. Kolomnya dijelaskan di [Bab 6](bab-06-tipe-dan-peran-variabel.md#dataset).

## Langkah praktik

### A. Memilih kolom dengan Select Columns

1. Tambahkan widget **File**, ganti namanya menjadi `Data Jantung`, lalu muat `heart_disease.tab`. Hubungkan ke **Select Columns** dan buka jendelanya.

    <figure markdown="span">
      [![Select Columns dengan 13 kolom di Features dan 1 kolom di Target](../assets/images/bab-08/01-select-columns-awal.png)](../assets/images/bab-08/01-select-columns-awal.png)
      <figcaption>Gambar 8.1. Keadaan awal Select Columns</figcaption>
    </figure>

    Kolom di kanan akan diteruskan, terbagi menurut perannya: **Features**, **Target**, dan **Metas**. Kolom di **Ignored** tidak diteruskan.

2. Di **Features**, klik `fasting blood sugar > 120`. Tahan ++cmd++ (di Windows ++ctrl++), lalu klik `rest ECG`, `exerc ind ang`, `ST by exercise`, `slope peak exc ST`, `major vessels colored`, dan `thal`.

    <figure markdown="span">
      [![Beberapa kolom di Features terpilih dan tombol panah mengarah ke kiri](../assets/images/bab-08/02-memilih-kolom.png)](../assets/images/bab-08/02-memilih-kolom.png)
      <figcaption>Gambar 8.2. Kolom yang tidak diperlukan dipilih</figcaption>
    </figure>

    Tombol di tengah berubah dari **>** menjadi **<**, karena kolom yang dipilih ada di sebelah kanan.

3. Klik tombol **<**. Ketujuh kolom pindah ke **Ignored**.

    <figure markdown="span">
      [![Tujuh kolom di Ignored dan enam kolom di Features](../assets/images/bab-08/03-kolom-diabaikan.png)](../assets/images/bab-08/03-kolom-diabaikan.png)
      <figcaption>Gambar 8.3. Tujuh kolom diabaikan, enam tersisa</figcaption>
    </figure>

    Anda juga bisa menyeret kolom dari satu kotak ke kotak lain. Menyeretnya ke **Target** atau **Metas** akan mengubah perannya.

### B. Memilih baris dengan Select Rows

1. Hubungkan **Select Columns** ke **Select Rows**, lalu buka jendelanya. Satu syarat sudah tersedia. Ubah menjadi `gender`, **is**, `female`.

2. Klik **Add Condition**. Atur syarat kedua menjadi `age`, **is at least**, lalu ketik `60` dan tekan ++enter++.

    <figure markdown="span">
      [![Select Rows dengan syarat gender is female dan age is at least 60](../assets/images/bab-08/04-dua-syarat.png)](../assets/images/bab-08/04-dua-syarat.png)
      <figcaption>Gambar 8.4. Dua syarat untuk memilih baris</figcaption>
    </figure>

    Baris harus memenuhi **semua** syarat. Angka keluaran di bagian bawah jendela, **39 | 264 | 303**, berarti 39 baris cocok, 264 tidak cocok, dan 303 baris seluruhnya.

3. Hubungkan **Select Rows** ke **Data Table**, ganti namanya menjadi `Pasien Terpilih`, lalu buka jendelanya.

    <figure markdown="span">
      [![Data Table berisi 39 baris, semuanya perempuan berumur 60 tahun ke atas](../assets/images/bab-08/05-pasien-terpilih.png)](../assets/images/bab-08/05-pasien-terpilih.png)
      <figcaption>Gambar 8.5. Pasien yang memenuhi kedua syarat</figcaption>
    </figure>

    Ada 39 pasien dengan 6 feature. Pilihan kolom dan baris sama-sama berlaku karena kedua widget dirangkai.

    !!! warning "Syarat yang kosong tidak menyaring apa pun"
        Jika nilai syarat belum diisi, semua baris tetap lolos. Selalu cocokkan jumlah baris di bagian bawah jendela.

### C. Mengambil sampel dengan Data Sampler

1. Hubungkan **Data Jantung** ke **Data Sampler**, lalu buka jendelanya. Biarkan **Fixed proportion of data** pada **70 %**.

    <figure markdown="span">
      [![Data Sampler dengan Fixed proportion of data 70 % dan Replicable sampling tercentang](../assets/images/bab-08/06-data-sampler.png)](../assets/images/bab-08/06-data-sampler.png)
      <figcaption>Gambar 8.6. Mengambil 70% data secara acak</figcaption>
    </figure>

    Angka **213 | 90** di bawah berarti 213 baris masuk sampel dan 90 baris tersisa.

2. Hubungkan **Data Sampler** ke **Data Table**, ganti namanya menjadi `Sampel`, lalu buka jendelanya.

    <figure markdown="span">
      [![Data Table Sampel berisi 213 baris](../assets/images/bab-08/07-tabel-sampel.png)](../assets/images/bab-08/07-tabel-sampel.png)
      <figcaption>Gambar 8.7. Isi sampel</figcaption>
    </figure>

    Urutan barisnya berbeda dari data asli karena diambil acak.

3. Hubungkan **Data Sampler** ke **Data Table** lain dan ganti namanya menjadi `Sisa`. Klik dua kali garisnya. Di **Edit Links**, klik **Clear All**, tarik garis dari **Remaining Data** ke **Data**, lalu klik **OK**. Tabel ini berisi 90 baris yang tidak masuk sampel.

!!! note "Acak, tetapi bisa diulang"
    Selama **Replicable (deterministic) sampling** tercentang, sampelnya selalu sama setiap kali dijalankan. Karena itu, angka Anda sama dengan materi ini. Hapus centangnya jika Anda ingin sampel yang berbeda setiap kali menekan **Sample Data**.

### D. Mengambil satu baris per kelompok dengan Unique

1. Tambahkan widget **File** baru, ganti namanya menjadi `Data Zoo`, lalu muat `zoo.tab`. Hubungkan ke **Unique** dan buka jendelanya.

2. Di **Group by**, semua kolom awalnya terpilih. Gulir ke bawah, lalu klik `type` supaya hanya kolom itu yang terpilih.

    <figure markdown="span">
      [![Widget Unique dengan type terpilih di Group by dan Last instance](../assets/images/bab-08/08-unique.png)](../assets/images/bab-08/08-unique.png)
      <figcaption>Gambar 8.8. Mengambil satu baris untuk setiap type</figcaption>
    </figure>

    **Last instance** berarti baris terakhir dari setiap kelompok yang diambil. Pilihan lainnya: baris pertama, tengah, acak, atau membuang semua baris yang punya kembaran.

3. Hubungkan **Unique** ke **Data Table**, ganti namanya menjadi `Satu per Jenis`, lalu buka jendelanya.

    <figure markdown="span">
      [![Data Table berisi tujuh hewan, satu untuk setiap jenis](../assets/images/bab-08/09-satu-per-jenis.png)](../assets/images/bab-08/09-satu-per-jenis.png)
      <figcaption>Gambar 8.9. Satu hewan untuk setiap jenis</figcaption>
    </figure>

    Dari 101 hewan, tersisa 7: satu untuk setiap `type`.

4. Workflow Anda sekarang seperti ini:

    <figure markdown="span">
      [![Kanvas dengan tiga alur: memilih kolom dan baris, mengambil sampel, dan Unique](../assets/images/bab-08/10-kanvas-akhir.png)](../assets/images/bab-08/10-kanvas-akhir.png)
      <figcaption>Gambar 8.10. Workflow akhir</figcaption>
    </figure>

## Membaca hasil

**Merangkai atau mencabangkan?** Pada alur pertama, **Select Rows** menerima hasil **Select Columns**, sehingga keduanya berlaku. **Data Sampler** terhubung langsung ke **Data Jantung**, sehingga tetap menerima 303 baris dan 13 feature.

**Data asli tidak berubah.** Widget hanya meneruskan data yang dipilih. Untuk membatalkan pilihan, ubah pengaturan widget atau hapus widgetnya.

**Apakah sampelnya mewakili?** Bandingkan proporsi targetnya:

| Data | Baris | Target = 1 | Persentase |
|---|---|---|---|
| Semua | 303 | 139 | 45,9% |
| Sampel | 213 | 96 | 45,1% |
| Sisa | 90 | 43 | 47,8% |

Proporsinya mirip, jadi sampel ini cukup mewakili. Agar proporsi target dijaga semirip mungkin, centang **Stratify sample (when possible)** lalu klik **Sample Data**. Hasilnya, target 1 menjadi 98 dari 213 baris, atau 46,0%.

Membagi data menjadi dua seperti ini akan dipakai lagi di Bab 20: satu bagian untuk melatih model, sisanya untuk mengujinya.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Kolom yang dicari tidak ada di **Select Rows** | Kolom itu ada di **Ignored** pada **Select Columns** | Kembalikan ke **Features**, atau tempatkan **Select Rows** sebelum **Select Columns** |
| Hasil **Select Rows** kosong | Syarat-syaratnya tidak mungkin terpenuhi bersamaan | Hapus syarat satu per satu dengan tombol **×** |
| Pengaturan **Data Sampler** diubah, hasilnya tetap | Sampel belum diambil ulang | Klik **Sample Data** |
| Tabel `Sisa` berisi 213 baris | Koneksi memakai **Data Sample** | Klik dua kali garisnya, lalu hubungkan **Remaining Data** |
| **Unique** tidak mengurangi baris | Semua kolom terpilih, termasuk nama yang selalu berbeda | Pilih hanya kolom yang menentukan kelompok |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Tampilkan pasien yang **tidak** memenuhi kedua syarat di bagian B. Berapa jumlahnya?

    ??? success "Lihat jawaban"
        264 pasien. Hubungkan **Select Rows** ke **Data Table** baru, buka **Edit Links**, lalu pakai **Unmatched Data**.

2. Hubungkan **Data Jantung** langsung ke **Select Rows** baru. Pilih **All variables** dengan syarat **are defined**. Berapa baris yang tersisa, dan apa artinya?

    ??? success "Lihat jawaban"
        297 baris. Ini adalah pasien yang datanya lengkap. Enam pasien lain memiliki nilai kosong, seperti yang ditemukan di Bab 7.

3. Di **Data Sampler**, ambil tepat 50 baris. Berapa isi `Sampel` dan `Sisa`?

    ??? success "Lihat jawaban"
        Isi **Instances** dengan 50. Pilihan **Fixed sample size** aktif otomatis. Klik **Sample Data**. `Sampel` berisi 50 baris dan `Sisa` 253 baris.

4. Ganti data di **Data Zoo** menjadi `titanic.tab`, dan pastikan semua kolom terpilih di **Unique**. Dari 2.201 penumpang, berapa baris yang tersisa? Mengapa sesedikit itu?

    ??? success "Lihat jawaban"
        24 baris. Titanic hanya memiliki empat kolom kategorikal, sehingga banyak penumpang memiliki isi baris yang sama. Hasil ini adalah 24 kombinasi yang ada, bukan 24 penumpang. Jangan membuang baris yang sama tanpa memastikan bahwa itu benar-benar duplikat.

## Ringkasan

- **Select Columns** memilih kolom dan bisa mengubah perannya.
- **Select Rows** menyaring baris. Baris harus memenuhi semua syarat.
- **Data Sampler** mengambil sampel acak, dan sisanya tersedia di **Remaining Data**.
- **Unique** mengambil satu baris dari setiap kelompok.
- Periksa jumlah baris di bagian bawah jendela setiap kali memilih data.

Buka berkas ini di Orange lewat **File > Open** untuk mencocokkan hasil Anda.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-08-memilih-data.ows){ .md-button .md-button--primary download="bab-08-memilih-data.ows" }

**Bab berikutnya:** [Bab 9: Menyimpan Hasil](bab-09-menyimpan-hasil.md).
