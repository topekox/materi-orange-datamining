# Bab 27: k-Means dan Evaluasi Klaster

**Tingkat:** Menengah · **Prasyarat:** [Bab 26](bab-26-hierarchical-clustering.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Bab 26 membuat klaster lewat dendrogram. Bab ini memakai **k-Means**, yang lebih cepat untuk data besar, lalu menjawab dua pertanyaan penting: berapa jumlah klaster yang tepat, dan apa arti setiap klaster?

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- membuat klaster dengan **k-Means**
- memilih jumlah klaster dengan nilai silhouette
- menemukan anggota yang kurang cocok di **Silhouette Plot**
- memberi arti pada klaster lewat pusat klaster dan **Box Plot**

## Konsep singkat

**Cara kerja k-Means**, dengan `k` sebagai jumlah klaster:

1. Letakkan `k` titik pusat.
2. Masukkan setiap baris ke pusat terdekat.
3. Pindahkan setiap pusat ke rata-rata anggotanya.
4. Ulangi langkah 2 dan 3 sampai tidak ada yang berubah.

Titik pusat ini disebut ***centroid***.

**Silhouette** mengukur seberapa cocok sebuah baris dengan klasternya, dibandingkan dengan klaster terdekat lainnya:

| Nilai | Arti |
|---|---|
| Mendekati 1 | Sangat cocok |
| Sekitar 0 | Berada di perbatasan dua klaster |
| Negatif | Mungkin salah klaster |

| | Hierarchical clustering | k-Means |
|---|---|---|
| Jumlah klaster | Bisa dipilih setelah melihat dendrogram | Ditentukan di awal |
| Data besar | Lambat | Cepat |
| Bentuk klaster | Tergantung linkage | Paling cocok untuk klaster yang bulat dan ukurannya mirip |

## Dataset

`iris` adalah dataset bawaan Orange berisi 150 bunga dari 3 spesies. Empat fiturnya adalah panjang dan lebar sepal serta petal, semuanya dalam **cm**. Targetnya, `iris` (nama spesies), tidak dipakai oleh **k-Means**. Kita hanya memakainya di akhir untuk memeriksa hasil.

## Langkah praktik

### A. Memilih jumlah klaster

1. Tambahkan **File** bernama `Iris` dan pilih `iris`. Hubungkan ke **k-Means**. Hapus centang **Normalize columns**, lalu pilih **From** `2` **to** `8`.

    <figure markdown="span">
      [![k-Means mencoba 2 sampai 8 klaster; nilai tertinggi 0,681 untuk 2 klaster](../assets/images/bab-27/01-jumlah-klaster.png)](../assets/images/bab-27/01-jumlah-klaster.png)
      <figcaption>Gambar 27.1. Nilai silhouette untuk 2 sampai 8 klaster</figcaption>
    </figure>

    Normalisasi dimatikan karena keempat kolom memakai satuan yang sama. Jika satuannya berbeda, biarkan tercentang.

    Nilai tertinggi adalah 0,681 untuk **2 klaster**, lalu 0,553 untuk 3 klaster.

2. Klik baris `3` untuk memakai tiga klaster.

    <figure markdown="span">
      [![k-Means dengan baris 3 terpilih, nilai 0,553](../assets/images/bab-27/02-pilih-tiga.png)](../assets/images/bab-27/02-pilih-tiga.png)
      <figcaption>Gambar 27.2. Memilih tiga klaster</figcaption>
    </figure>

    Kita sengaja memilih 3 agar bisa membandingkannya dengan ketiga spesies. Perbedaan antara 2 dan 3 dibahas di **Membaca hasil**.

### B. Melihat klaster

1. Hubungkan **k-Means** ke **Scatter Plot**. Pilih `petal length` untuk **Axis x**, `petal width` untuk **Axis y**, dan `Cluster` untuk **Color**.

    <figure markdown="span">
      [![Scatter Plot petal length dan petal width dengan tiga warna klaster](../assets/images/bab-27/03-scatter-plot.png)](../assets/images/bab-27/03-scatter-plot.png)
      <figcaption>Gambar 27.3. Tiga klaster pada Scatter Plot</figcaption>
    </figure>

    C2 terpisah jelas. C1 dan C3 bersentuhan, dan beberapa titiknya bercampur karena grafik ini hanya menampilkan dua dari empat fitur.

### C. Memeriksa mutu klaster

1. Hubungkan **k-Means** ke **Silhouette Plot**. Di **Grouping**, pilih `Cluster`. Geser **Bar width** ke `1` agar semua bunga terlihat.

    <figure markdown="span">
      [![Silhouette Plot: C1 0,417, C2 0,798, C3 0,451](../assets/images/bab-27/04-silhouette-plot.png)](../assets/images/bab-27/04-silhouette-plot.png)
      <figcaption>Gambar 27.4. Silhouette setiap bunga</figcaption>
    </figure>

    Setiap garis adalah satu bunga, dan angka di samping nama klaster adalah rata-ratanya. C2 (0,798) sangat baik. C1 (0,417) dan C3 (0,451) punya beberapa garis yang sangat pendek: itulah bunga di perbatasan kedua klaster.

### D. Memberi arti pada klaster

1. Hubungkan **k-Means** ke **Data Table** bernama `Pusat Klaster`. Klik dua kali garisnya, klik **Clear All**, lalu tarik garis dari **Centroids** ke **Data**.

    <figure markdown="span">
      [![Edit Links: Centroids terhubung ke Data](../assets/images/bab-27/05-edit-links.png)](../assets/images/bab-27/05-edit-links.png)
      <figcaption>Gambar 27.5. Mengirim pusat klaster ke tabel</figcaption>
    </figure>

2. Buka `Pusat Klaster`.

    <figure markdown="span">
      [![Data Table berisi tiga pusat klaster](../assets/images/bab-27/06-pusat-klaster.png)](../assets/images/bab-27/06-pusat-klaster.png)
      <figcaption>Gambar 27.6. Rata-rata setiap klaster</figcaption>
    </figure>

    Satu baris adalah rata-rata satu klaster. C2 punya petal paling kecil (1,464 cm), C3 paling besar (5,742 cm), dan C1 di tengah (4,394 cm). Kolom **Silhouette** di sini memakai skala yang berbeda, jadi jangan dibandingkan langsung dengan **Silhouette Plot**.

3. Hubungkan **k-Means** ke **Box Plot**. Pilih `petal length` di **Variable** dan `Cluster` di **Subgroups**.

    <figure markdown="span">
      [![Box Plot petal length: C2 1,464, C1 4,394, C3 5,742](../assets/images/bab-27/07-box-plot.png)](../assets/images/bab-27/07-box-plot.png)
      <figcaption>Gambar 27.7. Panjang petal di setiap klaster</figcaption>
    </figure>

    **Box Plot** menunjukkan bukan hanya rata-rata, tetapi juga sebarannya. C2 tidak bersinggungan dengan klaster lain, sedangkan C1 dan C3 sedikit tumpang tindih.

### E. Membandingkan dengan spesies

1. Hubungkan **k-Means** ke **Pivot Table**. Pilih `Cluster` di **Rows**, `iris` di **Columns**, dan **(None)** di **Values**. Centang **Count**.

    <figure markdown="span">
      [![Pivot Table: C1 48 versicolor dan 14 virginica, C2 50 setosa, C3 2 versicolor dan 36 virginica](../assets/images/bab-27/08-pivot.png)](../assets/images/bab-27/08-pivot.png)
      <figcaption>Gambar 27.8. Klaster dibandingkan dengan spesies</figcaption>
    </figure>

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-27/09-kanvas-akhir.png)](../assets/images/bab-27/09-kanvas-akhir.png)
  <figcaption>Gambar 27.9. Workflow akhir</figcaption>
</figure>

## Membaca hasil

| Klaster | Panjang petal rata-rata | Arti | Isi sebenarnya |
|---|---|---|---|
| C2 | 1,464 cm | Bunga berpetal kecil | 50 setosa |
| C1 | 4,394 cm | Bunga berpetal sedang | 48 versicolor, 14 virginica |
| C3 | 5,742 cm | Bunga berpetal besar | 36 virginica, 2 versicolor |

134 dari 150 bunga masuk ke klaster yang sesuai dengan spesiesnya, tanpa **k-Means** pernah melihat nama spesies.

**Jadi, 2 atau 3 klaster?** Nilai silhouette memilih 2, karena versicolor dan virginica memang sangat mirip. Ahli tanaman memilih 3, karena ada tiga spesies. Keduanya masuk akal:

- **Silhouette adalah petunjuk, bukan keputusan akhir.** Nilai ini hanya melihat angka, bukan tujuan Anda.
- Pilih jumlah klaster yang nilainya cukup baik **dan** bisa dijelaskan serta dipakai.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Klaster hanya mengikuti satu kolom | Satuan kolom berbeda-beda | Centang **Normalize columns** |
| Hasil **Silhouette Plot** berbeda dari **k-Means** | **k-Means** memakai data yang dinormalisasi, **Silhouette Plot** tidak | Normalkan dulu data dengan **Preprocess**, lalu matikan **Normalize columns** |
| **Silhouette Plot** mengelompokkan menurut spesies | **Grouping** masih memakai target | Pilih `Cluster` |
| `Pusat Klaster` berisi semua baris | Yang terkirim **Data** | Hubungkan **Centroids** |
| Klaster memanjang terpotong dua | **k-Means** cocok untuk klaster bulat | Coba **DBSCAN** (Bab 28) |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di **k-Means**, klik baris `2`. Menurut **Pivot Table**, spesies apa saja yang bergabung?

    ??? success "Lihat jawaban"
        Satu klaster berisi 50 setosa dan 3 versicolor. Klaster lainnya berisi 47 versicolor dan semua 50 virginica.

2. Centang **Normalize columns** dan pilih baris `3`. Apakah klasternya lebih sesuai dengan spesies?

    ??? success "Lihat jawaban"
        Tidak. Bunga yang sesuai turun dari 134 menjadi 125 (50 setosa, 39 versicolor, 36 virginica). Normalisasi memberi bobot lebih besar pada `sepal width`, yang kurang membedakan spesies.

3. Di **Silhouette Plot**, klaster mana yang paling banyak punya garis sangat pendek? Apa artinya?

    ??? success "Lihat jawaban"
        C1. Anggotanya paling banyak berada di perbatasan, yaitu bunga yang hampir sama dekatnya dengan C3.

4. Klaster pelanggan menghasilkan rata-rata: A belanja 12 kali setahun dengan nilai kecil, B belanja 2 kali dengan nilai besar. Beri nama yang mudah dipahami.

    ??? success "Lihat jawaban"
        Misalnya A "pelanggan rutin" dan B "pembeli besar sesekali". Nama yang baik menjelaskan perilaku, bukan nomor klaster.

## Ringkasan

- **k-Means** membagi data menjadi `k` klaster di sekitar titik pusat.
- Nilai silhouette membantu memilih `k`, tetapi tujuan Anda ikut menentukan.
- **Silhouette Plot** menunjukkan anggota yang kurang cocok.
- **Centroids** dan **Box Plot** membantu memberi arti pada setiap klaster.
- Perhatikan satuan kolom sebelum memutuskan memakai normalisasi atau tidak.

Untuk mencocokkan hasil, buka berkas workflow berikut di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-27-k-means.ows){ .md-button .md-button--primary download="bab-27-k-means.ows" }

**Bab berikutnya:** [Bab 28: Metode Clustering Lain](bab-28-clustering-lain.md).
