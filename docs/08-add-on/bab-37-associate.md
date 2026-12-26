# Bab 37: Associate

**Tingkat:** Mahir · **Prasyarat:** [Bab 17](../04-persiapan-data/bab-17-transformasi.md) dan [Bab 33](bab-33-addon-dan-explain.md) · **Add-on:** Associate 1.4.0 · **Versi yang dipakai:** Orange 3.41.0 di macOS

"Pelanggan yang membeli ini juga membeli itu." Kalimat seperti ini berasal dari **aturan asosiasi**, yaitu pola barang yang sering muncul bersama. Di bab ini, Anda mencarinya sendiri dari data transaksi.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- menemukan kelompok barang yang sering dibeli bersama
- membaca *support*, *confidence*, dan *lift*
- menyiapkan data transaksi untuk dicari polanya
- memilih aturan yang benar-benar berguna

## Konsep singkat

- **Itemset** adalah sekelompok barang, misalnya {popok, bir}.
- **Aturan** berbentuk **jika → maka**, misalnya popok → bir. Bagian kiri disebut ***antecedent***, bagian kanan ***consequent***.

Setiap aturan dinilai dengan tiga ukuran. Contohnya memakai lima transaksi yang akan Anda buka di langkah A:

| Ukuran | Pertanyaan yang dijawab | Popok → bir |
|---|---|---|
| ***Support*** | Seberapa sering keduanya dibeli bersama? | 3 dari 5 transaksi = 0,6 |
| ***Confidence*** | Dari pembeli popok, berapa yang juga membeli bir? | 3 dari 4 = 0,75 |
| ***Lift*** | Berapa kali lebih sering dibanding biasanya? | 0,75 ÷ 0,6 = 1,25 |

*Lift* membandingkan *confidence* dengan kebiasaan umum. Dari semua transaksi, 0,6 berisi bir. Di antara pembeli popok, angkanya 0,75, jadi lebih tinggi dari biasanya.

- **Lebih dari 1:** lebih sering dibeli bersama daripada kebetulan
- **Sekitar 1:** tidak ada hubungan
- **Kurang dari 1:** justru lebih jarang dibeli bersama

## Dataset

Kedua data ada di katalog **Datasets** Orange:

| Data | Isi |
|---|---|
| *Market Basket* | 5 transaksi dan 6 barang. Contoh buatan untuk belajar |
| *Online Retail* | 914 transaksi dan 47 jenis barang dari toko hadiah daring di Inggris. Bersumber dari UCI ML Repository |

Setiap baris adalah satu transaksi dan setiap kolom adalah satu barang. Tanda `?` berarti barang itu tidak dibeli. Tidak ada target, karena kita mencari pola, bukan menebak.

## Langkah praktik

### A. Berlatih dengan lima transaksi

1. Pasang add-on **Associate** lewat **Options > Add-ons...**, lalu buka ulang Orange. Caranya sama dengan [Bab 33](bab-33-addon-dan-explain.md#a-memasang-add-on).

2. Tambahkan widget **Datasets** dan beri nama `Keranjang`. Cari `Market Basket`, lalu klik dua kali barisnya.

    <figure markdown="span">
      [![Widget Datasets dengan Market Basket terpilih](../assets/images/bab-37/01-market-basket.png)](../assets/images/bab-37/01-market-basket.png)
      <figcaption>Gambar 37.1. Memilih data latihan</figcaption>
    </figure>

3. Hubungkan `Keranjang` ke **Data Table** dan beri nama `Isi Keranjang`.

    <figure markdown="span">
      [![Data Table berisi 5 transaksi dan 6 barang](../assets/images/bab-37/02-isi-keranjang.png)](../assets/images/bab-37/02-isi-keranjang.png)
      <figcaption>Gambar 37.2. Lima transaksi; tanda tanya berarti tidak dibeli</figcaption>
    </figure>

    Transaksi pertama berisi roti (*Bread*) dan susu (*Milk*). Panel kiri disembunyikan supaya semua kolom terlihat.

4. Hubungkan `Keranjang` ke **Frequent Itemsets** dan beri nama `Itemset Kecil`. Geser **Minimal support** ke `40%`, lalu centang kotak di sebelah **Find Itemsets**.

    <figure markdown="span">
      [![Frequent Itemsets: 17 itemset dengan support minimal 40%](../assets/images/bab-37/03-itemset-kecil.png)](../assets/images/bab-37/03-itemset-kecil.png)
      <figcaption>Gambar 37.3. Kelompok barang yang sering dibeli</figcaption>
    </figure>

    Daftarnya bertingkat. `Milk=1` di bawah `Bread=1` berarti roti dan susu dibeli bersama, yaitu di 3 transaksi atau 60%.

5. Hubungkan `Keranjang` ke **Association Rules** dan beri nama `Aturan Kecil`. Atur **Min. supp.** `40%` dan **Min. conf.** `70%`, lalu klik **Find Rules**. Klik judul kolom **Lift** untuk mengurutkan.

    <figure markdown="span">
      [![Association Rules: 15 aturan, diurutkan menurut lift](../assets/images/bab-37/04-aturan-kecil.png)](../assets/images/bab-37/04-aturan-kecil.png)
      <figcaption>Gambar 37.4. Aturan dari lima transaksi</figcaption>
    </figure>

    Cari baris `Diapers=1` → `Beer=1`. Nilainya sama dengan hitungan di tabel konsep: 0,600, 0,750, dan 1,250.

### B. Menyiapkan data toko

1. Tambahkan **Datasets** kedua dan beri nama `Toko`. Cari `Online Retail`, lalu klik dua kali barisnya.

    <figure markdown="span">
      [![Widget Datasets dengan Online Retail terpilih](../assets/images/bab-37/05-online-retail.png)](../assets/images/bab-37/05-online-retail.png)
      <figcaption>Gambar 37.5. Memilih data toko</figcaption>
    </figure>

    Isi kolomnya jumlah barang, misalnya 2 botol. Widget Associate membutuhkan data kategorikal, jadi jumlahnya kita ubah menjadi "dibeli".

2. Hubungkan `Toko` ke **Discretize**. Klik **General preset** di baris paling atas, pilih **Custom**, lalu ketik `0.5`.

    <figure markdown="span">
      [![Discretize dengan pengaturan umum Custom 0.5](../assets/images/bab-37/06-discretize.png)](../assets/images/bab-37/06-discretize.png)
      <figcaption>Gambar 37.6. Mengubah jumlah barang menjadi dibeli</figcaption>
    </figure>

    Semua jumlah menjadi `≥ 0.5`, artinya **dibeli**. Barang yang tidak dibeli tetap `?`.

### C. Mencari pola belanja

1. Hubungkan **Discretize** ke **Frequent Itemsets**. Atur **Minimal support** `5%`, lalu centang kotak di sebelah **Find Itemsets**.

    <figure markdown="span">
      [![Frequent Itemsets: Bottle ada di 262 transaksi atau 28,67%](../assets/images/bab-37/07-frequent-itemsets.png)](../assets/images/bab-37/07-frequent-itemsets.png)
      <figcaption>Gambar 37.7. Barang yang paling sering dibeli</figcaption>
    </figure>

    Barang terlaris adalah `Bottle`, yang ada di 262 transaksi (28,67%).

2. Hubungkan **Discretize** ke **Association Rules**. Atur **Min. supp.** `5%` dan **Min. conf.** `50%`, klik **Find Rules**, lalu urutkan menurut **Lift**.

    <figure markdown="span">
      [![Association Rules: 18 aturan, lift tertinggi 2,824](../assets/images/bab-37/08-association-rules.png)](../assets/images/bab-37/08-association-rules.png)
      <figcaption>Gambar 37.8. Aturan dari data toko</figcaption>
    </figure>

    Panel kiri disembunyikan supaya semua kolom terlihat. Ada 18 aturan. Yang teratas: pembeli bingkai (`Frame`) dan botol (`Bottle`) cenderung membeli tempat lilin kecil (`T-light Holder`).

3. Klik aturan teratas. Hubungkan **Association Rules** ke **Data Table** dan beri nama `Transaksi`.

    <figure markdown="span">
      [![Data Table berisi 50 transaksi yang cocok dengan aturan](../assets/images/bab-37/09-transaksi.png)](../assets/images/bab-37/09-transaksi.png)
      <figcaption>Gambar 37.9. Transaksi yang cocok dengan satu aturan</figcaption>
    </figure>

    Tabel ini berisi 50 transaksi yang memuat ketiga barang tersebut.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-37/10-kanvas-akhir.png)](../assets/images/bab-37/10-kanvas-akhir.png)
  <figcaption>Gambar 37.10. Workflow akhir</figcaption>
</figure>

## Membaca hasil

Aturan teratas, `Frame` dan `Bottle` → `T-light Holder`, dibaca seperti ini:

| Kolom | Nilai | Arti |
|---|---|---|
| **Supp** | 0,055 | Ketiganya ada di 5,5% transaksi |
| **Conf** | 0,735 | 73,5% pembeli bingkai dan botol juga membeli tempat lilin |
| **Lift** | 2,824 | 2,8 kali lebih sering dibanding pembeli pada umumnya |

- **Confidence tinggi saja tidak cukup.** Di `Aturan Kecil`, roti → susu punya *confidence* 0,75, tetapi *lift* hanya 0,938. Susu memang dibeli hampir semua orang, dan pembeli roti malah sedikit lebih jarang membelinya.
- **Arah aturan berpengaruh.** `Beer` → `Diapers` punya *confidence* 1, sedangkan `Diapers` → `Beer` hanya 0,75. *Lift*-nya sama.
- **Aturan bukan sebab-akibat.** Kita hanya tahu barangnya dibeli bersama, bukan alasannya.
- **Cocokkan dengan kebutuhan.** Aturan bisa dipakai untuk menata rak, membuat paket, atau memberi rekomendasi. Uji dulu dalam skala kecil.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Pesan *Discrete features required but data has none* | Semua kolomnya numerik | Ubah dulu dengan **Discretize** |
| Tidak ada aturan yang muncul | **Min. supp.** atau **Min. conf.** terlalu tinggi | Turunkan perlahan |
| Aturannya ribuan | **Min. supp.** terlalu rendah | Naikkan, lalu urutkan menurut **Lift** |
| Aturan berisi barang yang *tidak* dibeli | Barang yang tidak dibeli dicatat sebagai `0` atau `tidak` | Kosongkan nilainya supaya dibaca sebagai `?` |
| *Lift* tinggi, tetapi tidak bisa diandalkan | Hanya didukung sedikit transaksi | Periksa **Supp** dan jumlah transaksinya |
| **Association Rules** kosong setelah berkas dibuka | Aturan tidak dicari otomatis | Klik **Find Rules** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Dari `Isi Keranjang`, hitung sendiri *support*, *confidence*, dan *lift* untuk `Bread` → `Milk`.

    ??? success "Lihat jawaban"
        *Support* 3 ÷ 5 = 0,6. *Confidence* 3 ÷ 4 = 0,75. *Lift* 0,75 ÷ 0,8 = 0,9375, tertulis 0,938 di Orange.

2. Di **Association Rules**, naikkan **Min. conf.** menjadi `70%` dan klik **Find Rules**. Berapa aturan yang tersisa?

    ??? success "Lihat jawaban"
        4 aturan. *Confidence* tertingginya 0,797: `T-light Holder` dan `Hand warmer` → `Bottle`.

3. Kembalikan ke `50%`. Ketik `Bottle` di **Contains** pada kotak **Filter by Consequent**. Berapa aturan yang berujung pada pembelian botol?

    ??? success "Lihat jawaban"
        12 dari 18 aturan. Ini wajar karena botol adalah barang terlaris.

4. Turunkan **Min. supp.** menjadi `3%` dan klik **Find Rules**. Apa yang terjadi pada jumlah aturan dan *lift* tertinggi?

    ??? success "Lihat jawaban"
        Aturannya melonjak dari 18 menjadi 198, dan *lift* tertinggi naik menjadi 5,775. Namun, aturan itu hanya didukung 3,2% transaksi, atau 29 transaksi.

5. Muat `titanic.tab` dengan **File**, lalu hubungkan ke **Association Rules** baru. Centang **Induce only classification rules**, lalu atur **Min. supp.** `5%` dan **Min. conf.** `70%`. Siapa yang paling mungkin selamat?

    ??? success "Lihat jawaban"
        Perempuan di kelas satu. *Confidence*-nya 0,972 dan *lift*-nya 3,010. Aturan asosiasi ternyata bisa dipakai di luar data belanja.

## Ringkasan

- **Frequent Itemsets** mencari barang yang sering muncul bersama, dan **Association Rules** mengubahnya menjadi aturan jika → maka.
- *Support* menunjukkan seberapa sering, *confidence* seberapa pasti, dan *lift* seberapa istimewa.
- Utamakan aturan dengan *lift* di atas 1 dan jumlah transaksi yang cukup.
- Data numerik perlu diubah menjadi kategorikal lebih dulu, misalnya dengan **Discretize**.

Untuk mencocokkan hasil, pasang add-on **Associate** terlebih dahulu, lalu buka berkas workflow berikut di Orange lewat **File > Open**. Klik **Find Rules** di kedua widget **Association Rules** untuk memunculkan aturannya.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-37-associate.ows){ .md-button .md-button--primary download="bab-37-associate.ows" }

**Bab berikutnya:** [Bab 38: Geo dan Network](bab-38-geo-dan-network.md).
