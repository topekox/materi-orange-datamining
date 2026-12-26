# Bab 26: Jarak dan Hierarchical Clustering

**Tingkat:** Menengah · **Prasyarat:** [Bab 25](../05-supervised-learning/bab-25-prediksi-data-baru.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Sampai Bab 25, model belajar dari jawaban yang sudah ada. Sekarang tidak ada jawaban. Kita hanya punya data, dan ingin tahu **kelompok apa yang terbentuk dengan sendirinya**.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- menghitung jarak antarbaris dengan **Distances**
- membaca **Distance Matrix** dan **Distance Map**
- membuat klaster dengan **Hierarchical Clustering** dan membaca dendrogram
- memeriksa apakah klaster itu masuk akal

## Konsep singkat

**Klaster** adalah kelompok baris yang mirip satu sama lain. Proses mencarinya disebut *clustering*.

**Jarak** mengukur ketidakmiripan dua baris. Jarak 0 berarti semua fiturnya sama.

| Pilihan jarak | Kapan dipakai |
|---|---|
| **Euclidean (normalized)** | Pilihan awal yang baik; skala setiap kolom disamakan dulu |
| **Manhattan (normalized)** | Mirip Euclidean, tetapi kurang terpengaruh satu selisih yang besar |
| **Cosine** | Yang penting polanya, bukan besarnya, misalnya data teks |
| **Jaccard** | Data ya/tidak |

***Hierarchical clustering*** mulai dengan menganggap setiap baris sebagai klaster sendiri, lalu terus menggabungkan dua klaster terdekat sampai tinggal satu. Urutan penggabungannya digambar sebagai pohon yang disebut **dendrogram**.

**Linkage** menentukan cara mengukur jarak antara dua klaster:

| Linkage | Jarak dua klaster | Sifat |
|---|---|---|
| **Single** | Pasangan terdekat | Sering membentuk satu klaster besar dan beberapa sisa |
| **Average** | Rata-rata semua pasangan | Jalan tengah |
| **Complete** | Pasangan terjauh | Klaster cenderung padat |
| **Ward** | Kenaikan keragaman di dalam klaster | Klaster cenderung padat dan seimbang; pilihan awal yang baik |

## Dataset

`zoo` adalah dataset bawaan Orange berisi 101 hewan.

| Kolom | Arti |
|---|---|
| `hair`, `feathers`, `eggs`, `milk`, dan seterusnya | 16 ciri, misalnya berambut, berbulu, bertelur, menyusui |
| `name` | Nama hewan (meta) |
| `type` | Jenis hewan (target): 7 jenis, misalnya `mammal` dan `bird` |

**Distances** hanya memakai 16 ciri itu. Kolom `type` tidak ikut dihitung, sehingga bisa kita pakai untuk memeriksa hasilnya.

## Langkah praktik

### A. Mengukur jarak

Kita mulai dengan 15 hewan agar mudah dibaca.

1. Tambahkan **File** bernama `Hewan` dan pilih `zoo`. Hubungkan ke **Data Sampler**. Pilih **Fixed sample size** dengan nilai `15`, lalu klik **Sample Data**.

    <figure markdown="span">
      [![Data Sampler dengan Fixed sample size 15, keluaran 15 dan 86 baris](../assets/images/bab-26/01-data-sampler.png)](../assets/images/bab-26/01-data-sampler.png)
      <figcaption>Gambar 26.1. Mengambil 15 hewan sebagai contoh</figcaption>
    </figure>

2. Hubungkan **Data Sampler** ke **Distances** bernama `Jarak Contoh`. Pilih **Rows** dan **Euclidean (normalized)**.

    <figure markdown="span">
      [![Distances dengan Compare Rows dan Euclidean (normalized)](../assets/images/bab-26/02-distances.png)](../assets/images/bab-26/02-distances.png)
      <figcaption>Gambar 26.2. Memilih cara mengukur jarak</figcaption>
    </figure>

3. Hubungkan `Jarak Contoh` ke **Distance Matrix**. Di **Labels**, pilih `name`.

    <figure markdown="span">
      [![Distance Matrix 15 hewan, misalnya puma dan lion 0,000](../assets/images/bab-26/03-distance-matrix.png)](../assets/images/bab-26/03-distance-matrix.png)
      <figcaption>Gambar 26.3. Jarak antara setiap pasangan hewan</figcaption>
    </figure>

    Jarak `puma` dan `lion` adalah 0,000 karena 16 cirinya sama. Pasangan terjauh adalah `honeybee` (lebah madu) dan `porpoise` (sejenis lumba-lumba), yaitu 3,742.

### B. Melihat jarak sebagai warna

1. Hubungkan `Jarak Contoh` ke **Distance Map**. Di **Element Sorting**, pilih **Clustering with ordered leaves**. Di **Annotations**, pilih `name`.

    <figure markdown="span">
      [![Distance Map: kotak biru tua untuk hewan yang mirip](../assets/images/bab-26/04-distance-map.png)](../assets/images/bab-26/04-distance-map.png)
      <figcaption>Gambar 26.4. Jarak dalam bentuk warna</figcaption>
    </figure>

    Biru tua berarti mirip, kuning berarti berbeda. Hewan yang mirip diletakkan berdekatan, sehingga kelompoknya tampak sebagai **kotak biru** di sepanjang garis diagonal. Kotak terbesar berisi mamalia darat.

### C. Membuat dendrogram

1. Hubungkan `Jarak Contoh` ke **Hierarchical Clustering** bernama `Dendrogram Contoh`. Di **Linkage**, pilih **Ward**. Di **Annotations**, pilih `name`. Di **Selection**, pilih **Top N** dengan nilai `3`.

    <figure markdown="span">
      [![Dendrogram 15 hewan dengan tiga klaster C1, C2, dan C3](../assets/images/bab-26/05-dendrogram.png)](../assets/images/bab-26/05-dendrogram.png)
      <figcaption>Gambar 26.5. Dendrogram dengan tiga klaster</figcaption>
    </figure>

    Baca dari kanan ke kiri. Titik pertemuan dua cabang menunjukkan jarak saat keduanya digabungkan: semakin ke kiri, semakin berbeda. `cheetah`, `leopard`, `puma`, dan `lion` bergabung di jarak 0.

    `porpoise` adalah mamalia, tetapi masuk ke C3 bersama `dogfish` (hiu kecil). Dari ciri yang dicatat, keduanya memang mirip: hidup di air dan bersirip.

### D. Mengelompokkan semua hewan

1. Hubungkan `Hewan` ke **Distances** kedua bernama `Jarak Semua`, lalu ke **Hierarchical Clustering** baru. Pilih **Ward**, `name`, dan **Top N** `4`. Di **Pruning**, pilih **Max depth** dengan nilai `4`.

    <figure markdown="span">
      [![Dendrogram 101 hewan yang diringkas, dengan empat klaster](../assets/images/bab-26/06-semua-hewan.png)](../assets/images/bab-26/06-semua-hewan.png)
      <figcaption>Gambar 26.6. Empat klaster dari 101 hewan</figcaption>
    </figure>

    **Pruning** hanya meringkas gambar, bukan mengubah klaster. Itu sebabnya satu baris berisi beberapa nama. Peringatan di bawah hanya memberi tahu bahwa warna jenis hewan tidak ditampilkan saat gambar diringkas.

### E. Memeriksa klaster

1. Hubungkan **Hierarchical Clustering** ke **Pivot Table**. Pilih `Cluster` di **Rows**, `type` di **Columns**, dan **(None)** di **Values**. Centang **Count**.

    <figure markdown="span">
      [![Pivot Table: C1 41 mamalia, C2 20 burung dan 1 reptil, C3 13 ikan, C4 26 hewan lain](../assets/images/bab-26/07-pivot.png)](../assets/images/bab-26/07-pivot.png)
      <figcaption>Gambar 26.7. Klaster dibandingkan dengan jenis hewan</figcaption>
    </figure>

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-26/08-kanvas-akhir.png)](../assets/images/bab-26/08-kanvas-akhir.png)
  <figcaption>Gambar 26.8. Workflow akhir</figcaption>
</figure>

## Membaca hasil

| Klaster | Isi | Nama yang cocok |
|---|---|---|
| C1 | 41 mamalia | Mamalia |
| C2 | 20 burung dan 1 reptil | Burung |
| C3 | 13 ikan | Ikan |
| C4 | 10 invertebrata, 8 serangga, 4 amfibi, 4 reptil | Campuran |

- Tanpa pernah melihat `type`, metode ini memisahkan mamalia, burung, dan ikan **hampir sempurna**.
- Satu reptil di C2 adalah `tortoise` (kura-kura). Ia bertelur, bernapas dengan paru-paru, dan tidak bergigi, seperti burung.
- C4 adalah sisa yang beragam. Kelompok seperti ini perlu dipecah lagi (lihat Latihan 3).
- Dengan seluruh data, `porpoise` kini berada di klaster mamalia. Hasil dari 15 baris belum tentu berlaku untuk semua data.

Orange hanya memberi nama C1, C2, dan seterusnya. **Memberi arti pada klaster adalah tugas Anda.** Pada data nyata biasanya tidak ada kolom seperti `type`, jadi periksa klaster dengan melihat ciri-ciri anggotanya.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Klaster ditentukan oleh satu kolom saja | Skala kolom itu jauh lebih besar | Pakai jarak dengan akhiran **(normalized)** |
| Satu klaster raksasa dan beberapa klaster berisi satu baris | Memakai **Single** | Coba **Ward** atau **Average** |
| Label berupa angka, bukan nama | **Annotations** belum diatur | Pilih kolom nama |
| Yang dikelompokkan justru kolomnya | **Compare** diatur ke **Columns** | Pilih **Rows** |
| Proses lambat atau kehabisan memori | Jarak dihitung untuk setiap pasangan baris | Ambil sampel, atau pakai k-Means (Bab 27) |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di **Distance Matrix**, hewan apa yang paling dekat dengan `honeybee`, dan berapa jaraknya?

    ??? success "Lihat jawaban"
        `wasp` (tawon), dengan jarak 1,000.

2. Di **Hierarchical Clustering**, ubah **Linkage** menjadi **Single**. Apa yang terjadi pada keempat klaster?

    ??? success "Lihat jawaban"
        Hasilnya timpang. Satu klaster berisi 76 hewan, termasuk semua mamalia dan ikan. Dua klaster hanya berisi satu hewan, yaitu `scorpion` dan `seasnake`. Klaster keempat berisi 20 burung dan 1 reptil.

3. Kembalikan ke **Ward**, lalu ubah **Top N** menjadi `7`. C4 terpecah menjadi apa saja? Adakah kelompok lain yang ikut terpecah?

    ??? success "Lihat jawaban"
        C4 terpecah menjadi tiga: 8 serangga dan 2 invertebrata; 7 invertebrata; serta 4 amfibi, 4 reptil, dan 1 invertebrata. Mamalia juga terpecah menjadi 22 dan 19.

4. Data pelanggan berisi umur (20 sampai 60) dan belanja setahun dalam rupiah (misalnya 5.000.000). Mengapa sebaiknya memakai **Euclidean (normalized)**?

    ??? success "Lihat jawaban"
        Karena angka belanja jauh lebih besar. Tanpa normalisasi, umur hampir tidak berpengaruh pada jarak.

## Ringkasan

- **Distances** menghitung ketidakmiripan antarbaris. Mulailah dengan **Euclidean (normalized)**.
- **Distance Map** menunjukkan kelompok sebagai kotak warna di sepanjang diagonal.
- Dendrogram menunjukkan urutan penggabungan. Pilih jumlah klaster lewat **Top N**.
- **Linkage** sangat memengaruhi hasil. **Ward** adalah pilihan awal yang baik.
- Klaster baru berguna setelah Anda memeriksa isinya dan memberinya arti.

Untuk mencocokkan hasil, buka berkas workflow berikut di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-26-hierarchical-clustering.ows){ .md-button .md-button--primary download="bab-26-hierarchical-clustering.ows" }

**Bab berikutnya:** [Bab 27: k-Means dan Evaluasi Klaster](bab-27-k-means.md).
