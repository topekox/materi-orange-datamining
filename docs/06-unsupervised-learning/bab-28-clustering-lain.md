# Bab 28: Metode Clustering Lain

**Tingkat:** Menengah · **Prasyarat:** [Bab 27](bab-27-k-means.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

**k-Means** bekerja baik untuk kelompok yang bulat. Bagaimana jika bentuknya melengkung, ada titik nyasar, atau jumlah klasternya tidak diketahui? Bab ini mengenalkan tiga metode lain: **DBSCAN**, **Louvain Clustering**, dan **Self-Organizing Map**.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- mengenali data yang tidak cocok untuk **k-Means**
- mengatur **DBSCAN** dan membaca titik pencilannya
- memakai **Louvain Clustering** tanpa menentukan jumlah klaster
- membaca peta dari **Self-Organizing Map**

## Konsep singkat

| Metode | Gagasan utama | Jumlah klaster | Pencilan |
|---|---|---|---|
| **k-Means** | Setiap baris masuk ke pusat terdekat | Ditentukan di awal | Tetap dimasukkan ke klaster |
| **DBSCAN** | Klaster adalah daerah yang padat | Ditemukan sendiri | Dipisahkan |
| **Louvain Clustering** | Baris yang bertetangga dihubungkan, lalu dicari kelompok yang rapat hubungannya | Ditemukan sendiri | Tetap dimasukkan ke klaster |
| **Self-Organizing Map** | Baris yang mirip diletakkan berdekatan di peta kotak-kotak | Tidak membuat klaster, tetapi menunjukkan polanya | Biasanya di sel sendiri |

**DBSCAN** punya dua pengaturan:

- **Neighborhood distance**: seberapa jauh dua titik masih dianggap bertetangga
- **Core point neighbors**: berapa tetangga yang dibutuhkan agar suatu tempat disebut padat

## Dataset

| Dataset | Isi | Target |
|---|---|---|
| `titik-lokasi.csv` | 246 titik dengan koordinat `x` dan `y`: dua kelompok melengkung dan 6 titik nyasar | Tidak ada |
| `iris` (bawaan Orange) | 150 bunga, 4 ukuran | Nama spesies, hanya untuk memeriksa hasil |

`titik-lokasi.csv` adalah **data simulasi** yang dibuat untuk materi ini.

[:material-download: Unduh titik-lokasi.csv](../assets/datasets/titik-lokasi.csv){ .md-button download="titik-lokasi.csv" }

## Langkah praktik

### A. Saat k-Means gagal

1. Tambahkan **File** bernama `Lokasi` dan buka `titik-lokasi.csv`. Hubungkan ke **k-Means**, lalu pilih **Fixed** dengan nilai `2`.

    <figure markdown="span">
      [![k-Means dengan Fixed 2](../assets/images/bab-28/01-k-means.png)](../assets/images/bab-28/01-k-means.png)
      <figcaption>Gambar 28.1. k-Means dengan dua klaster</figcaption>
    </figure>

2. Hubungkan **k-Means** ke **Scatter Plot** bernama `Hasil k-Means`. Pilih `x`, `y`, dan `Cluster` untuk **Color**.

    <figure markdown="span">
      [![Scatter Plot: k-Means memotong kedua lengkungan](../assets/images/bab-28/02-hasil-k-means.png)](../assets/images/bab-28/02-hasil-k-means.png)
      <figcaption>Gambar 28.2. k-Means memotong kedua lengkungan</figcaption>
    </figure>

    Mata kita melihat dua lengkungan. **k-Means** malah memotong keduanya, karena hanya melihat jarak ke titik pusat. Titik nyasar pun ikut dimasukkan ke klaster.

### B. DBSCAN

1. Hubungkan `Lokasi` ke **DBSCAN**. Isi **Neighborhood distance** dengan `0,33` (pada komputer berbahasa Inggris: `0.33`).

    <figure markdown="span">
      [![DBSCAN dengan Core point neighbors 4 dan Neighborhood distance 0,33](../assets/images/bab-28/03-dbscan.png)](../assets/images/bab-28/03-dbscan.png)
      <figcaption>Gambar 28.3. Mengatur DBSCAN lewat grafik jarak</figcaption>
    </figure>

    Grafiknya mengurutkan titik dari yang paling jauh dari tetangganya. Cari **tikungan tajam**: di sebelah kirinya titik yang terpencil, di sebelah kanannya titik yang padat. Letakkan garis hitam tepat setelah tikungan itu. Garisnya juga bisa digeser.

2. Hubungkan **DBSCAN** ke **Scatter Plot** bernama `Hasil DBSCAN` dengan pengaturan yang sama.

    <figure markdown="span">
      [![Scatter Plot: DBSCAN memisahkan kedua lengkungan, enam titik berwarna abu-abu](../assets/images/bab-28/04-hasil-dbscan.png)](../assets/images/bab-28/04-hasil-dbscan.png)
      <figcaption>Gambar 28.4. DBSCAN mengikuti bentuk data</figcaption>
    </figure>

    Kedua lengkungan kini utuh, masing-masing 120 titik. Enam titik **abu-abu** adalah pencilan. Nilai `Cluster`-nya kosong.

### C. Louvain Clustering

1. Tambahkan **File** bernama `Iris` dan pilih `iris`. Hubungkan ke **Louvain Clustering**. Jika tombol **Apply** aktif, klik tombol itu.

    <figure markdown="span">
      [![Louvain Clustering dengan k neighbors 30, menemukan 4 klaster](../assets/images/bab-28/05-louvain.png)](../assets/images/bab-28/05-louvain.png)
      <figcaption>Gambar 28.5. Louvain Clustering</figcaption>
    </figure>

    Widget ini menemukan **4 klaster** tanpa kita tentukan jumlahnya. **k neighbors** adalah jumlah tetangga yang dihubungkan untuk setiap bunga.

2. Hubungkan **Louvain Clustering** ke **Pivot Table**. Pilih `Cluster` di **Rows**, `iris` di **Columns**, dan **(None)** di **Values**. Centang **Count**.

    <figure markdown="span">
      [![Pivot Table: C1 50 setosa, C2 35, C3 34, dan C4 31 bunga](../assets/images/bab-28/06-pivot.png)](../assets/images/bab-28/06-pivot.png)
      <figcaption>Gambar 28.6. Klaster Louvain dibandingkan dengan spesies</figcaption>
    </figure>

    C1 berisi semua setosa. C2 hampir semuanya virginica, dan C4 hampir semuanya versicolor. C3 adalah campuran keduanya, yaitu bunga yang memang mirip.

### D. Self-Organizing Map

1. Hubungkan `Iris` ke **Self-Organizing Map**. Di **Color**, pilih `iris`, lalu centang **Show pie charts**.

    <figure markdown="span">
      [![Self-Organizing Map: setosa di atas, versicolor di tengah, virginica di bawah](../assets/images/bab-28/07-som.png)](../assets/images/bab-28/07-som.png)
      <figcaption>Gambar 28.7. Peta 150 bunga</figcaption>
    </figure>

    Setiap lingkaran adalah sekelompok bunga yang mirip, dan ukurannya menunjukkan jumlah bunga. Sel yang berdekatan berisi bunga yang mirip.

    Setosa terpisah oleh sel-sel kosong. Versicolor dan virginica bersebelahan, dan hanya dua sel yang berisi campuran keduanya. Warna hanya ditambahkan setelah peta jadi: widget ini tidak memakai nama spesies untuk menyusunnya.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-28/08-kanvas-akhir.png)](../assets/images/bab-28/08-kanvas-akhir.png)
  <figcaption>Gambar 28.8. Workflow akhir</figcaption>
</figure>

## Membaca hasil

| Pertanyaan Anda | Metode yang cocok |
|---|---|
| Saya tahu kira-kira berapa kelompoknya, dan datanya besar | **k-Means** |
| Saya ingin melihat bagaimana kelompok bergabung | **Hierarchical Clustering** |
| Bentuk kelompoknya tidak beraturan, atau ada banyak pencilan | **DBSCAN** |
| Saya tidak tahu jumlah kelompoknya dan kolomnya banyak | **Louvain Clustering** |
| Saya ingin melihat pola umum sebelum mengelompokkan | **Self-Organizing Map** |

- "Menemukan sendiri" bukan berarti tanpa pengaturan. **DBSCAN** bergantung pada jarak, dan **Louvain Clustering** bergantung pada jumlah tetangga (lihat Latihan 2 dan 3).
- Klaster dari metode berbeda bisa berbeda. Jika beberapa metode memberi kelompok yang serupa, Anda bisa lebih yakin. Pada `iris`, setosa selalu terpisah.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| **DBSCAN** memberi terlalu banyak klaster atau pencilan | **Neighborhood distance** terlalu kecil | Perbesar nilainya, lihat tikungan di grafik |
| **DBSCAN** hanya memberi satu klaster | **Neighborhood distance** terlalu besar | Perkecil nilainya |
| Nilai **Neighborhood distance** berubah sendiri | **DBSCAN** menghitungnya ulang setiap kali data masuk, dan menyesuaikannya ke jarak terdekat di grafik | Isi lagi nilainya |
| **Louvain Clustering** tidak berubah | Pengaturan baru belum diterapkan | Klik **Apply** |
| Kolom kategorikal tidak berpengaruh di **Self-Organizing Map** | Widget ini mengabaikan kolom kategorikal | Ubah dulu dengan **Continuize** ([Bab 17](../04-persiapan-data/bab-17-transformasi.md)) |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Mengapa enam titik nyasar punya klaster di `Hasil k-Means`, tetapi tidak di `Hasil DBSCAN`?

    ??? success "Lihat jawaban"
        **k-Means** selalu memasukkan setiap titik ke pusat terdekat. **DBSCAN** hanya menerima titik yang berada di daerah padat atau di tepinya.

2. Di **DBSCAN**, ubah **Neighborhood distance** menjadi `0,20`, lalu menjadi `0,60`. Apa yang terjadi?

    ??? success "Lihat jawaban"
        Dengan `0,20` ada 4 klaster dan 8 pencilan, karena lengkungannya terpecah. Dengan `0,60` nilainya disesuaikan menjadi 0,80, dan semua kelompok menyatu menjadi satu klaster berisi 241 titik dengan 5 pencilan.

3. Di **Louvain Clustering**, ubah **k neighbors** menjadi `10`, klik **Apply**, lalu coba `60`. Berapa klaster yang ditemukan?

    ??? success "Lihat jawaban"
        `10` memberi 9 klaster dan `60` memberi 3 klaster. Semakin banyak tetangga, semakin sedikit dan semakin besar klasternya.

4. Anda punya titik lokasi pesanan makanan di sebuah kota dan ingin menemukan daerah ramai, dengan mengabaikan pesanan yang terpencil. Metode mana yang cocok?

    ??? success "Lihat jawaban"
        **DBSCAN**, karena mencari daerah padat dengan bentuk apa pun dan memisahkan titik yang terpencil.

## Ringkasan

- **DBSCAN** menemukan klaster berbentuk apa pun dan memisahkan pencilan.
- **Louvain Clustering** menemukan jumlah klaster sendiri, tetapi dipengaruhi **k neighbors**.
- **Self-Organizing Map** membuat peta yang menunjukkan baris mana yang mirip.
- Tidak ada metode yang selalu terbaik. Pilih berdasarkan bentuk data dan pertanyaan Anda.

Untuk mencocokkan hasil, simpan berkas workflow berikut di folder yang sama dengan `titik-lokasi.csv`, lalu buka di Orange lewat **File > Open**. Setelah terbuka, isi lagi **Neighborhood distance** di **DBSCAN** dengan `0,33`, karena widget ini menghitung ulang nilainya saat data dimuat.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-28-clustering-lain.ows){ .md-button .md-button--primary download="bab-28-clustering-lain.ows" }

**Bab berikutnya:** [Bab 29: Reduksi Dimensi](bab-29-reduksi-dimensi.md).
