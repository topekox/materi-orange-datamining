# Bab 29: Reduksi Dimensi

**Tingkat:** Menengah · **Prasyarat:** [Bab 28](bab-28-clustering-lain.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Data dengan 2 kolom mudah digambar. Bagaimana dengan 79 kolom? **Reduksi dimensi** meringkas banyak kolom menjadi beberapa kolom baru, dengan mempertahankan sebanyak mungkin informasinya. Hasilnya bisa digambar atau dipakai sebagai masukan model.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- meringkas kolom dengan **PCA** dan memilih jumlah komponen
- membuat peta data dengan **t-SNE**, **MDS**, dan **Manifold Learning**
- membaca peta itu tanpa salah tafsir
- melihat hubungan antarkategori dengan **Correspondence Analysis**

## Konsep singkat

**Dimensi** adalah jumlah kolom fitur. Data dengan 79 fitur berarti berdimensi 79.

| Metode | Yang dipertahankan | Cocok untuk |
|---|---|---|
| **PCA** | Arah dengan keragaman terbesar | Meringkas kolom, masukan model |
| **t-SNE** | Siapa bertetangga dengan siapa | Melihat kelompok |
| **MDS** | Jarak antarbaris | Peta dari jarak apa pun |
| **Manifold Learning** | Bentuk data yang melengkung (tergantung metodenya) | Data yang polanya tidak lurus |
| **Correspondence Analysis** | Hubungan antarkategori | Kolom kategorikal |

**PCA** (*Principal Component Analysis*) membuat kolom baru yang disebut **komponen**: PC1, PC2, dan seterusnya. PC1 menangkap keragaman terbesar, PC2 terbesar berikutnya. Setiap komponen adalah gabungan dari semua kolom asli.

## Dataset

| Dataset | Isi | Target |
|---|---|---|
| `brown-selected` (bawaan Orange) | 186 gen ragi dengan 79 kolom hasil percobaan | `function`: `Ribo` (121 gen), `Proteas` (35), `Resp` (30) |
| `titanic` (bawaan Orange) | 2.201 orang di kapal Titanic | `survived` |

Anda tidak perlu paham biologi untuk mengikuti bab ini. Anggap saja `function` adalah tiga jenis gen. Warna di peta memakai kolom ini, tetapi keempat metode **tidak memakainya** untuk membuat peta.

## Langkah praktik

### A. PCA

1. Tambahkan **File** bernama `Gen` dan pilih `brown-selected`. Hubungkan ke **PCA**. Hapus centang **Normalize variables**, lalu isi **Components** dengan `2`.

    <figure markdown="span">
      [![PCA dengan 2 komponen yang menjelaskan 65% keragaman](../assets/images/bab-29/01-pca.png)](../assets/images/bab-29/01-pca.png)
      <figcaption>Gambar 29.1. Memilih jumlah komponen</figcaption>
    </figure>

    Garis merah menunjukkan keragaman yang ditangkap setiap komponen, dan garis hijau adalah jumlahnya. **Dua komponen menjelaskan 65% keragaman dari 79 kolom.** Garis merah turun tajam lalu mendatar, jadi komponen berikutnya hanya menambah sedikit.

    Normalisasi dimatikan karena semua kolom diukur dengan skala yang sama. Jika satuannya berbeda, biarkan tercentang.

2. Hubungkan **PCA** ke **Scatter Plot** bernama `Peta PCA`. Pilih `PC1`, `PC2`, dan `function` untuk **Color**.

    <figure markdown="span">
      [![Scatter Plot PC1 dan PC2 dengan tiga kelompok gen](../assets/images/bab-29/02-peta-pca.png)](../assets/images/bab-29/02-peta-pca.png)
      <figcaption>Gambar 29.2. Peta dari PCA</figcaption>
    </figure>

    Ketiga jenis gen terpisah, padahal grafik ini hanya memakai 2 kolom. Jika legenda menutupi titik, geser legendanya dengan mouse.

### B. t-SNE

1. Hubungkan `Gen` ke **t-SNE**. Tunggu sampai selesai, lalu pilih `function` untuk **Color**.

    <figure markdown="span">
      [![t-SNE dengan tiga kelompok gen](../assets/images/bab-29/03-t-sne.png)](../assets/images/bab-29/03-t-sne.png)
      <figcaption>Gambar 29.3. Peta dari t-SNE</figcaption>
    </figure>

    **t-SNE** menaruh gen yang mirip berdekatan. **Perplexity** kira-kira berarti jumlah tetangga yang diperhatikan setiap titik.

### C. MDS

1. Hubungkan `Gen` ke **MDS**. Tunggu sampai selesai, lalu pilih `function` untuk **Color**.

    <figure markdown="span">
      [![MDS dengan tiga kelompok gen dan Kruskal Stress 0,197](../assets/images/bab-29/04-mds.png)](../assets/images/bab-29/04-mds.png)
      <figcaption>Gambar 29.4. Peta dari MDS</figcaption>
    </figure>

    **MDS** berusaha membuat jarak di peta semirip mungkin dengan jarak aslinya. Garis abu-abu menghubungkan pasangan yang paling mirip. **Kruskal Stress** (0,197) mengukur besarnya penyimpangan: semakin kecil, semakin setia petanya.

### D. Manifold Learning

1. Hubungkan `Gen` ke **Manifold Learning**. Di **Method**, pilih **Isomap**.

    <figure markdown="span">
      [![Manifold Learning dengan metode Isomap, 5 tetangga, 2 komponen](../assets/images/bab-29/05-manifold.png)](../assets/images/bab-29/05-manifold.png)
      <figcaption>Gambar 29.5. Memilih metode Isomap</figcaption>
    </figure>

2. Hubungkan **Manifold Learning** ke **Scatter Plot** bernama `Peta Isomap`. Pilih `C0`, `C1`, dan `function` untuk **Color**.

    <figure markdown="span">
      [![Scatter Plot C0 dan C1 dengan tiga kelompok gen](../assets/images/bab-29/06-peta-isomap.png)](../assets/images/bab-29/06-peta-isomap.png)
      <figcaption>Gambar 29.6. Peta dari Isomap</figcaption>
    </figure>

    **Isomap** mengukur jarak dengan "berjalan" dari tetangga ke tetangga, sehingga bisa mengikuti bentuk yang melengkung. Menu **Method** juga berisi metode lain, misalnya **Locally Linear Embedding**.

### E. Correspondence Analysis

1. Tambahkan **File** bernama `Penumpang` dan pilih `titanic`. Hubungkan ke **Correspondence Analysis**. Di **Variables**, pilih keempat kolom (tahan ++cmd++ di macOS atau ++ctrl++ di Windows sambil mengeklik).

    <figure markdown="span">
      [![Correspondence Analysis Titanic: yes dekat female dan first, no dekat male dan crew](../assets/images/bab-29/07-correspondence.png)](../assets/images/bab-29/07-correspondence.png)
      <figcaption>Gambar 29.7. Hubungan kategori penumpang Titanic</figcaption>
    </figure>

    Setiap titik adalah satu kategori, bukan satu orang. Kategori yang sering muncul bersama cenderung berdekatan atau searah dari titik nol.

    - `yes` (selamat) searah dengan `female` dan `first` (kelas satu).
    - `no` (tidak selamat) dekat dengan `male` dan `crew` (awak kapal).

    Polanya cocok dengan data: 73% perempuan selamat, sedangkan laki-laki hanya 21%.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-29/08-kanvas-akhir.png)](../assets/images/bab-29/08-kanvas-akhir.png)
  <figcaption>Gambar 29.8. Workflow akhir</figcaption>
</figure>

## Membaca hasil

Keempat peta gen terlihat berbeda, tetapi ceritanya sama: ada **tiga kelompok**, dan `Ribo` paling terpisah. Kesimpulan yang muncul di beberapa metode lebih bisa dipercaya.

**Yang boleh dan tidak boleh dibaca dari peta:**

| | PCA | t-SNE |
|---|---|---|
| Titik berdekatan berarti mirip | Umumnya ya | Ya |
| Jarak antarkelompok bermakna | Ya, sejauh keragaman yang ditangkap | **Tidak selalu** |
| Lebar kelompok bermakna | Ya | **Tidak** |
| Sumbu punya arti | Ya, PC1 dan PC2 | Tidak |

Di `Peta PCA`, `Ribo` tampak rapat. Di **t-SNE**, kelompok yang sama tampak lebar. Datanya sama: **t-SNE** memang meratakan kepadatan titik.

**Kapan memakai yang mana?** Mulailah dengan **PCA** karena cepat, hasilnya selalu sama, dan bisa diterapkan ke data baru. Pakai **t-SNE** untuk melihat kelompok yang tidak tampak di **PCA**.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| PC1 hanya mengikuti satu kolom | Satuan kolom berbeda-beda | Centang **Normalize variables** |
| Dua komponen menjelaskan sedikit keragaman | Informasinya tersebar di banyak kolom | Tambah komponen, dan jangan menyimpulkan dari dua komponen saja |
| Jarak antarkelompok di **t-SNE** ditafsirkan sebagai kemiripan | **t-SNE** hanya menjaga tetangga dekat | Periksa dengan **PCA** atau **MDS** |
| **t-SNE** tidak berubah setelah pengaturan diganti | Belum dijalankan ulang | Klik **Start** |
| Label **Correspondence Analysis** bertumpuk dalam satu garis | Hanya memakai dua kolom, dan salah satunya berisi dua kategori | Tambah kolom |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di **PCA**, berapa komponen yang dibutuhkan untuk menjelaskan 80% keragaman?

    ??? success "Lihat jawaban"
        6 komponen. Artinya 79 kolom bisa diringkas menjadi 6 dengan kehilangan sekitar 20% keragaman.

2. Centang **Normalize variables** dan tetap pakai 2 komponen. Berapa keragaman yang dijelaskan sekarang?

    ??? success "Lihat jawaban"
        Sekitar 35%, turun dari 65%. Setelah dinormalisasi, semua kolom mendapat bobot yang sama, termasuk kolom yang nilainya hampir tidak berubah.

3. Di peta **t-SNE**, kelompok A berjarak dua kali lebih jauh dari B dibandingkan dari C. Bolehkah disimpulkan bahwa A lebih mirip C?

    ??? success "Lihat jawaban"
        Tidak. Jarak antarkelompok di **t-SNE** tidak bisa dipakai seperti itu. Periksa dengan jarak aslinya, misalnya lewat **Distances** ([Bab 26](bab-26-hierarchical-clustering.md)) atau **MDS**.

4. Di **Correspondence Analysis**, kategori apa yang paling jauh dari kategori lain? Mengapa?

    ??? success "Lihat jawaban"
        `child`. Hanya ada 109 anak dari 2.201 orang, dan tidak ada anak di antara awak kapal, sehingga polanya berbeda dari kategori lain.

## Ringkasan

- **PCA** meringkas banyak kolom menjadi beberapa komponen. Lihat keragaman yang dijelaskan untuk memilih jumlahnya.
- **t-SNE** bagus untuk melihat kelompok, tetapi jarak antarkelompok dan lebarnya jangan ditafsirkan.
- **MDS** menjaga jarak, dan **Isomap** mengikuti bentuk yang melengkung.
- **Correspondence Analysis** memetakan hubungan antarkategori.
- Bandingkan beberapa metode sebelum menarik kesimpulan.

Untuk mencocokkan hasil, buka berkas workflow berikut di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-29-reduksi-dimensi.ows){ .md-button .md-button--primary download="bab-29-reduksi-dimensi.ows" }

**Bab berikutnya:** [Bab 30: Ensemble dan Neural Network](../07-teknik-lanjutan/bab-30-ensemble-neural-network.md).
