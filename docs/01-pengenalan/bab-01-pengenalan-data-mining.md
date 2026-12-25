# Bab 1: Pengenalan Data Mining

**Tingkat:** Pemula · **Prasyarat:** tidak ada · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0

Bab ini menjelaskan apa itu data mining, masalah apa saja yang bisa diselesaikan, dan bagaimana urutan kerjanya. Bab ini lebih banyak berisi konsep. Jika Orange belum terpasang, cukup baca dan perhatikan gambarnya. Pemasangan dibahas di [Bab 2](bab-02-instalasi-dan-antarmuka.md).

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- menjelaskan data mining dengan bahasa sendiri
- membaca susunan data: baris, kolom, feature, dan target
- membedakan klasifikasi, regresi, dan clustering
- menentukan jenis masalah dari sebuah pertanyaan
- menyebutkan enam tahap CRISP-DM dan isinya

## Apa itu data mining?

**Data mining** adalah proses menemukan pola yang berguna dari data, lalu memakainya untuk memahami sesuatu atau mengambil keputusan.

Bayangkan sebuah toko yang mencatat semua penjualannya. Catatan itu baru berupa data. Data mining membantu menjawab pertanyaan seperti:

- Pelanggan mana yang kebiasaan belanjanya mirip?
- Berapa kira-kira penjualan bulan depan?
- Barang apa yang sering dibeli bersamaan?

Pola yang ditemukan harus **berguna** dan **berlaku pada data baru**, bukan sekadar kebetulan pada data lama.

### Bedanya dengan istilah lain

| Istilah | Fokus utama | Contoh |
|---|---|---|
| **Statistika** | Meringkas data dan menguji dugaan | Apakah rata-rata nilai dua kelas berbeda? |
| **Machine learning** | Metode agar komputer belajar pola dari data | Algoritma pohon keputusan |
| **Data mining** | Proses menemukan pola berguna, sering memakai machine learning | Mencari ciri pelanggan yang akan berhenti |
| **Data science** | Bidang yang lebih luas, dari pengumpulan data sampai penerapan | Membangun sistem rekomendasi dari awal |

Batas antara istilah ini tidak kaku. Dalam praktik, keempatnya sering dipakai bersama.

### Di mana Orange berperan?

Biasanya data mining dikerjakan dengan menulis kode. Di **Orange**, setiap langkah berupa kotak bernama **widget** yang dihubungkan di layar. Anda bisa memusatkan perhatian pada data dan maknanya, tanpa harus belajar bahasa pemrograman lebih dulu.

## Mengenal bentuk data

Sebagian besar data di materi ini berbentuk tabel. Berikut data pasien jantung (**Heart Disease**) yang tersedia di Orange:

<figure markdown="span">
  [![Tabel data pasien jantung berisi kolom diameter narrowing, age, gender, chest pain, rest SBP, dan cholesterol](../assets/images/bab-01/01-data-table-jantung.png)](../assets/images/bab-01/01-data-table-jantung.png)
  <figcaption>Gambar 1.1. Data 303 pasien di widget Data Table</figcaption>
</figure>

| Istilah | Arti | Pada gambar |
|---|---|---|
| **Instance** (baris) | Satu objek yang diamati | Satu pasien, seluruhnya 303 |
| **Variabel** (kolom) | Satu keterangan tentang objek | `age`, `gender`, `cholesterol` |
| **Feature** | Kolom yang menjelaskan objek | 13 kolom, dari umur sampai hasil pemeriksaan |
| **Target** | Kolom yang ingin diprediksi | `diameter narrowing`, kolom berlatar abu-abu |
| **Missing data** | Nilai yang kosong | 0,2% dari data |

Contoh membaca baris pertama: pasien laki-laki berumur 63 tahun, tekanan darah saat istirahat 145, kolesterol 233, dan nilai targetnya 0. Pada kolom target, 1 berarti ada penyempitan pembuluh darah jantung dan 0 berarti tidak.

Isi kolom juga punya tipe:

- **Numerik**: angka yang bisa dihitung, misalnya umur dan kolesterol.
- **Kategorikal**: pilihan yang terbatas, misalnya `male` dan `female`.
- **Teks** dan **waktu**: misalnya komentar dan tanggal.

!!! tip "Angka tidak selalu numerik"
    Nilai 0 dan 1 pada `diameter narrowing` adalah kategori, bukan jumlah. Begitu juga kode pos dan nomor telepon: isinya angka, tetapi tidak masuk akal untuk dirata-ratakan.

## Jenis masalah data mining

Cara termudah menentukan jenis masalah adalah bertanya: **apakah ada target yang ingin diprediksi?**

```mermaid
flowchart TD
    A{Ada target?} -->|Ya| B{Tipe target?}
    A -->|Tidak| C{Apa yang dicari?}
    B -->|Kategori| D[Klasifikasi]
    B -->|Angka| E[Regresi]
    C -->|Kelompok yang mirip| F[Clustering]
    C -->|Hal yang muncul bersama| G[Asosiasi]
    C -->|Data yang tidak wajar| H[Deteksi anomali]
```

- **Supervised learning** (belajar dengan contoh jawaban): datanya punya target. Contohnya klasifikasi dan regresi.
- **Unsupervised learning** (belajar tanpa contoh jawaban): datanya tidak punya target, atau targetnya sengaja tidak dipakai. Contohnya clustering.

| Jenis | Pertanyaan khas | Contoh | Dibahas di |
|---|---|---|---|
| **Klasifikasi** | Termasuk kategori apa? | Email ini spam atau bukan? | Bab 21-22 |
| **Regresi** | Berapa nilainya? | Berapa harga rumah ini? | Bab 23 |
| **Clustering** | Siapa yang mirip dengan siapa? | Ada berapa kelompok pelanggan? | Bab 26-28 |
| **Asosiasi** | Apa yang sering muncul bersama? | Barang apa yang dibeli bersama roti? | Bab 37 |
| **Deteksi anomali** | Mana yang tidak biasa? | Transaksi mana yang mencurigakan? | Bab 16 |

## Melihat contohnya di Orange

Workflow berikut berisi tiga jenis masalah yang paling sering ditemui. Jika Orange sudah terpasang, Anda bisa mengikutinya. Jika belum, amati gambarnya.

1. Unduh [workflow contoh Bab 1](../assets/workflows/bab-01-tiga-jenis-masalah.ows){ download="bab-01-tiga-jenis-masalah.ows" }, lalu buka lewat **File > Open** di Orange.

    <figure markdown="span">
      [![Workflow berisi tiga jalur: Regresi Harga Rumah, Klasifikasi Pohon, dan Clustering Kelompok](../assets/images/bab-01/02-workflow-contoh.png)](../assets/images/bab-01/02-workflow-contoh.png)
      <figcaption>Gambar 1.2. Tiga jenis masalah dalam satu workflow</figcaption>
    </figure>

    Data mengalir dari kiri ke kanan. Klik dua kali sebuah widget untuk melihat isinya. Anda belum perlu memahami cara membuatnya.

2. **Regresi.** Klik dua kali **Regresi: Harga Rumah**. Setiap titik adalah satu wilayah di Boston.

    <figure markdown="span">
      [![Scatter Plot jumlah kamar terhadap harga rumah dengan garis regresi naik dan r = 0.70](../assets/images/bab-01/03-regresi-harga-rumah.png)](../assets/images/bab-01/03-regresi-harga-rumah.png)
      <figcaption>Gambar 1.3. Regresi: memperkirakan harga dari rata-rata jumlah kamar</figcaption>
    </figure>

    - Sumbu x, `RM`, adalah rata-rata jumlah kamar. Sumbu y, `MEDV`, adalah nilai tengah harga rumah dalam ribuan dolar.
    - Garisnya naik: makin banyak kamar, harga cenderung makin tinggi.
    - **r = 0.70** adalah korelasi, yaitu ukuran kekuatan hubungan. Nilai 0 berarti tidak ada hubungan garis lurus, sedangkan 1 berarti semua titik tepat pada garis yang naik.

    Targetnya berupa **angka**, sehingga ini regresi.

3. **Klasifikasi.** Klik dua kali **Klasifikasi: Pohon**. Model ini menebak spesies bunga iris dari ukuran mahkotanya.

    <figure markdown="span">
      [![Pohon keputusan dengan percabangan petal length dan petal width menuju tiga spesies iris](../assets/images/bab-01/04-klasifikasi-pohon.png)](../assets/images/bab-01/04-klasifikasi-pohon.png)
      <figcaption>Gambar 1.4. Klasifikasi: menebak spesies dengan pohon keputusan</figcaption>
    </figure>

    Baca dari atas ke bawah seperti rangkaian pertanyaan:

    - Panjang mahkota (`petal length`) paling besar 1,9 cm? Hasilnya *Iris-setosa*, benar untuk 50 dari 50 bunga di cabang itu.
    - Lebih dari 1,9 cm? Periksa lebarnya (`petal width`). Jika lebih dari 1,7 cm, hasilnya *Iris-virginica*, benar untuk 45 dari 46 bunga.

    Targetnya berupa **kategori**, sehingga ini klasifikasi.

4. **Clustering.** Klik dua kali **Clustering: Kelompok**. Kali ini komputer **tidak diberi tahu** spesiesnya. Metode **k-Means** hanya diminta membagi bunga menjadi tiga kelompok berdasarkan keempat ukurannya.

    <figure markdown="span">
      [![Scatter Plot bunga iris yang diwarnai menurut klaster C1, C2, dan C3](../assets/images/bab-01/05-clustering-kmeans.png)](../assets/images/bab-01/05-clustering-kmeans.png)
      <figcaption>Gambar 1.5. Clustering: tiga kelompok yang ditemukan tanpa melihat spesies</figcaption>
    </figure>

    Setelah dibandingkan dengan spesies aslinya, hasilnya seperti ini:

    | Klaster | setosa | versicolor | virginica |
    |---|---:|---:|---:|
    | **C1** | 0 | 39 | 14 |
    | **C2** | 50 | 0 | 0 |
    | **C3** | 0 | 11 | 36 |

    Kelompok C2 persis berisi semua setosa. Dua spesies lain masih tercampur karena ukurannya memang mirip. Nama `C1`, `C2`, dan `C3` hanya label. Urutannya tidak punya arti.

## Alur kerja CRISP-DM

Agar pekerjaan tidak berantakan, banyak proyek memakai **CRISP-DM** (*Cross-Industry Standard Process for Data Mining*), yaitu panduan kerja dengan enam tahap.

```mermaid
flowchart TD
    A[1. Pemahaman Bisnis] --> B[2. Pemahaman Data]
    B --> C[3. Persiapan Data]
    C --> D[4. Pemodelan]
    D --> E[5. Evaluasi]
    E --> F[6. Penerapan]
    B -.-> A
    D -.-> C
    E -.-> A
```

Garis putus-putus menunjukkan bahwa Anda boleh kembali ke tahap sebelumnya. Itu wajar, bukan tanda kegagalan.

| Tahap | Pertanyaan utama | Contoh widget Orange |
|---|---|---|
| **1. Pemahaman bisnis** (*Business Understanding*) | Masalah apa yang ingin diselesaikan? Apa ukuran keberhasilannya? | Belum memakai widget |
| **2. Pemahaman data** (*Data Understanding*) | Data apa yang tersedia? Seperti apa isinya? | **File**, **Data Table**, **Distributions** |
| **3. Persiapan data** (*Data Preparation*) | Apa yang perlu dibersihkan atau diubah? | **Impute**, **Select Columns**, **Merge Data** |
| **4. Pemodelan** (*Modeling*) | Metode apa yang cocok? | **Tree**, **Linear Regression**, **k-Means** |
| **5. Evaluasi** (*Evaluation*) | Apakah hasilnya cukup baik dan menjawab masalah? | **Test and Score**, **Confusion Matrix** |
| **6. Penerapan** (*Deployment*) | Bagaimana hasilnya dipakai? | **Predictions**, **Save Model** |

### Contoh: toko daring

Ini contoh rekaan untuk menggambarkan keenam tahap.

1. **Pemahaman bisnis.** Banyak pelanggan berhenti berbelanja. Toko ingin tahu siapa yang berisiko berhenti supaya bisa dihubungi lebih awal.
2. **Pemahaman data.** Tim mengumpulkan riwayat belanja dan menemukan sebagian umur pelanggan kosong.
3. **Persiapan data.** Umur yang kosong ditangani, lalu dibuat kolom baru: jumlah hari sejak belanja terakhir.
4. **Pemodelan.** Target berisi "berhenti" atau "tetap", jadi dipilih metode klasifikasi.
5. **Evaluasi.** Model diuji pada pelanggan yang belum pernah dilihatnya. Tim juga memeriksa apakah hasilnya masuk akal.
6. **Penerapan.** Setiap minggu model memberi daftar pelanggan berisiko kepada tim layanan.

!!! tip "Mulai dari pertanyaan"
    Metode yang canggih tidak menolong jika pertanyaannya keliru. Tulis masalah Anda dalam satu kalimat sebelum membuka data.

## Memakai data dengan bertanggung jawab

- **Lindungi data pribadi.** Pakai hanya data yang memang boleh dipakai, dan hapus identitas yang tidak diperlukan.
- **Waspadai bias.** Model belajar dari data lama. Jika data lama tidak adil, hasilnya bisa ikut tidak adil.
- **Hubungan bukan berarti sebab.** Pada contoh rumah, kamar dan harga memang berhubungan. Itu tidak membuktikan bahwa menambah kamar pasti menaikkan harga sebesar garis tersebut.
- **Manusia tetap memutuskan.** Untuk hal penting seperti kesehatan, hasil model hanya bahan pertimbangan.

## Kesalahan umum

| Kesalahan | Akibatnya | Sebaiknya |
|---|---|---|
| Langsung memilih algoritma | Hasil tidak menjawab masalah | Rumuskan pertanyaan lebih dulu |
| Mengira setiap angka bertipe numerik | Rata-rata kode pos ikut dihitung | Periksa arti setiap kolom |
| Menukar klasifikasi dengan clustering | Mencari target yang tidak ada | Periksa apakah ada contoh jawaban |
| Menilai model dari data yang dipakai belajar | Model terlihat lebih baik dari kenyataannya | Uji pada data lain (Bab 24) |
| Menganggap korelasi sebagai sebab-akibat | Keputusan yang keliru | Cari bukti tambahan |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Tentukan jenis masalahnya: (a) memperkirakan suhu besok, (b) menentukan apakah pinjaman akan lunas atau macet, (c) mengelompokkan pembaca berita menurut minat, (d) menemukan barang yang sering dibeli bersama.

    ??? success "Lihat jawaban"
        (a) Regresi, karena suhu berupa angka. (b) Klasifikasi, karena hasilnya kategori lunas atau macet. (c) Clustering, karena kelompoknya belum diketahui. (d) Asosiasi.

2. Sebuah sekolah ingin memprediksi kelulusan siswa. Datanya berisi nama, kehadiran, rata-rata nilai, dan status lulus. Mana target, mana feature, dan kolom apa yang sebaiknya tidak dipakai untuk memprediksi?

    ??? success "Lihat jawaban"
        Targetnya status lulus. Feature-nya kehadiran dan rata-rata nilai. Nama tidak dipakai karena hanya identitas, tidak menjelaskan kelulusan, dan termasuk data pribadi.

3. Pakai pohon keputusan pada bagian klasifikasi. Apa spesies bunga dengan panjang mahkota 5,5 cm dan lebar mahkota 2,0 cm?

    ??? success "Lihat jawaban"
        *Iris-virginica*. Panjangnya lebih dari 1,9 cm, sehingga masuk ke cabang kanan. Lebarnya lebih dari 1,7 cm, sehingga sampai pada *Iris-virginica*.

4. Pada tahap CRISP-DM mana kegiatan ini dilakukan: (a) mengisi nilai yang kosong, (b) menyepakati target penurunan jumlah pelanggan berhenti, (c) menguji model pada data yang belum pernah dilihat?

    ??? success "Lihat jawaban"
        (a) Persiapan data. (b) Pemahaman bisnis. (c) Evaluasi.

## Ringkasan

- Data mining mencari pola yang berguna dan berlaku pada data baru.
- Tabel terdiri dari baris (instance) dan kolom (variabel). Kolom bisa berperan sebagai feature atau target.
- Target kategori berarti klasifikasi, target angka berarti regresi, dan tanpa target bisa berarti clustering.
- CRISP-DM punya enam tahap dan boleh diulang: pemahaman bisnis, pemahaman data, persiapan data, pemodelan, evaluasi, penerapan.
- Hasil model perlu diperiksa dan dipakai dengan bertanggung jawab.

Buka berkas ini di Orange lewat **File > Open** untuk melihat contohnya langsung.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-01-tiga-jenis-masalah.ows){ .md-button .md-button--primary download="bab-01-tiga-jenis-masalah.ows" }

**Bab berikutnya:** [Bab 2: Instalasi dan Antarmuka](bab-02-instalasi-dan-antarmuka.md).
