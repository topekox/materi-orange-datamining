# Bab 13: Hubungan Kategorikal

**Tingkat:** Pemula-Menengah · **Prasyarat:** [Bab 12](bab-12-hubungan-numerik.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Apakah perempuan lebih banyak yang selamat dari Titanic? Apakah kelas tiket berpengaruh? Kolom seperti jenis kelamin dan kelas tidak punya angka, jadi korelasi dari Bab 12 tidak bisa dipakai. Di bab ini Anda memakai **Mosaic Display**, **Sieve Diagram**, dan **Venn Diagram**.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- membandingkan proporsi antarkelompok dengan **Mosaic Display**
- menemukan kombinasi yang lebih sering atau lebih jarang dari dugaan dengan **Sieve Diagram**
- melihat irisan beberapa kelompok data dengan **Venn Diagram**

## Konsep singkat

| Widget | Pertanyaan yang dijawab |
|---|---|
| **Mosaic Display** | Berapa bagian dari setiap kelompok yang selamat? |
| **Sieve Diagram** | Kombinasi mana yang lebih sering atau lebih jarang dari dugaan? |
| **Venn Diagram** | Baris mana yang termasuk dalam beberapa kelompok sekaligus? |

**Jumlah dugaan** (*expected*) adalah jumlah yang akan muncul jika dua kolom tidak berhubungan. Contohnya, 32% dari semua orang di data ini selamat. Jika jenis kelamin tidak berpengaruh, sekitar 32% dari 470 perempuan juga akan selamat, yaitu 152 orang. Kenyataannya 344. Selisih sebesar itu menandakan ada hubungan.

## Dataset

**Titanic** berisi 2201 orang di kapal Titanic. Semua kolomnya kategorikal.

| Kolom | Isi |
|---|---|
| `status` | `crew` (awak kapal), `first`, `second`, atau `third` (kelas penumpang) |
| `age` | `adult` (dewasa) atau `child` (anak) |
| `sex` | `female` (perempuan) atau `male` (laki-laki) |
| `survived` (target) | `yes` (selamat) atau `no` (tidak) |

## Langkah praktik

### A. Membandingkan proporsi

1. Tambahkan widget **File** dan ganti namanya menjadi `Data Titanic`. Pilih `titanic.tab`.

    <figure markdown="span">
      [![Widget File memuat titanic.tab: 2201 instances, 3 features kategorikal, dan target survived](../assets/images/bab-13/01-widget-file.png)](../assets/images/bab-13/01-widget-file.png)
      <figcaption>Gambar 13.1. Dataset Titanic di widget File</figcaption>
    </figure>

2. Hubungkan **Data Titanic** ke **Mosaic Display** dan buka jendelanya. Pilih `sex` di daftar pertama dan **(None)** di daftar lainnya. Pastikan **Interior Coloring** berisi `survived`.

    <figure markdown="span">
      [![Mosaic Display menurut sex: kotak male jauh lebih lebar, tetapi bagian merah (selamat) lebih tinggi pada female](../assets/images/bab-13/02-mosaic-sex.png)](../assets/images/bab-13/02-mosaic-sex.png)
      <figcaption>Gambar 13.2. Keselamatan menurut jenis kelamin</figcaption>
    </figure>

    **Lebar kotak** menunjukkan jumlah orang, dan **warna merah** menunjukkan bagian yang selamat. Laki-laki jauh lebih banyak, tetapi hanya 21% yang selamat. Pada perempuan, 73%.

    Garis tipis di sisi kiri setiap kotak adalah pembanding: proporsi selamat di seluruh data.

3. Pilih `status` di daftar kedua.

    <figure markdown="span">
      [![Mosaic Display menurut sex dan status: perempuan kelas satu hampir seluruhnya merah](../assets/images/bab-13/03-mosaic-status.png)](../assets/images/bab-13/03-mosaic-status.png)
      <figcaption>Gambar 13.3. Keselamatan menurut jenis kelamin dan status</figcaption>
    </figure>

    Setiap kotak sekarang adalah kombinasi jenis kelamin dan status. Perempuan kelas satu hampir semuanya selamat, sedangkan pada perempuan kelas tiga kurang dari setengahnya.

### B. Membandingkan dengan dugaan

1. Hubungkan **Data Titanic** ke **Sieve Diagram** dan buka jendelanya. Pilih `survived` di daftar kiri dan `sex` di daftar kanan.

    <figure markdown="span">
      [![Sieve Diagram survived dan sex: perempuan selamat dan laki-laki tidak selamat berwarna biru, sisanya merah](../assets/images/bab-13/04-sieve.png)](../assets/images/bab-13/04-sieve.png)
      <figcaption>Gambar 13.4. Kombinasi yang lebih sering (biru) dan lebih jarang (merah) dari dugaan</figcaption>
    </figure>

    | Tampilan | Arti |
    |---|---|
    | Biru, garis rapat | Lebih banyak dari dugaan |
    | Merah, garis renggang | Lebih sedikit dari dugaan |
    | Warna makin pekat | Selisihnya makin besar |

    Kotak biru paling pekat adalah perempuan yang selamat: dugaannya 152, kenyataannya 344. Arahkan kursor ke kotak untuk melihat kedua angka itu.

### C. Melihat irisan kelompok

1. Hubungkan **Data Titanic** ke **Select Rows** dan ganti namanya menjadi `Perempuan`. Atur kondisinya menjadi `sex` **is** `female`.

    <figure markdown="span">
      [![Select Rows bernama Perempuan dengan kondisi sex is female; 470 baris cocok](../assets/images/bab-13/05-select-rows.png)](../assets/images/bab-13/05-select-rows.png)
      <figcaption>Gambar 13.5. Menyaring penumpang perempuan</figcaption>
    </figure>

2. Buat dua **Select Rows** lagi dari **Data Titanic**:

    | Nama | Kondisi |
    |---|---|
    | `Selamat` | `survived` **is** `yes` |
    | `Kelas Satu` | `status` **is** `first` |

3. Hubungkan `Perempuan`, `Selamat`, dan `Kelas Satu`, sesuai urutan itu, ke satu **Venn Diagram**. Buka jendelanya.

    Ketiga lingkaran bernama `titanic` karena berasal dari data yang sama. Klik dua kali setiap nama, ketik nama barunya, lalu **klik area kosong**. Jangan menekan ++enter++, karena itu hanya menambah baris baru.

    <figure markdown="span">
      [![Venn Diagram dengan tiga lingkaran: Perempuan 470, Selamat 711, Kelas Satu 325](../assets/images/bab-13/06-venn.png)](../assets/images/bab-13/06-venn.png)
      <figcaption>Gambar 13.6. Irisan tiga kelompok penumpang</figcaption>
    </figure>

    Angka di tengah, 141, adalah perempuan kelas satu yang selamat. Angka 4 di kiri bawah adalah perempuan kelas satu yang **tidak** selamat.

    !!! note "Peringatan di kanan bawah"
        Pesan **Some variables have been renamed to avoid duplicates.** boleh diabaikan di sini. Data hasil pilihan Anda tetap memiliki empat kolom yang sama.

4. Hubungkan **Venn Diagram** ke **Data Table**, lalu klik irisan yang berisi angka 4.

    <figure markdown="span">
      [![Venn Diagram dengan irisan berisi 4 terpilih, bergaris tepi merah](../assets/images/bab-13/07-venn-pilih.png)](../assets/images/bab-13/07-venn-pilih.png)
      <figcaption>Gambar 13.7. Memilih satu irisan</figcaption>
    </figure>

5. Buka **Data Table**.

    <figure markdown="span">
      [![Data Table berisi 4 baris: perempuan dewasa kelas satu yang tidak selamat](../assets/images/bab-13/08-data-table.png)](../assets/images/bab-13/08-data-table.png)
      <figcaption>Gambar 13.8. Isi irisan yang dipilih</figcaption>
    </figure>

    Keempat barisnya sesuai: `first`, `female`, dan `no`.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas: Data Titanic ke Mosaic Display, Sieve Diagram, dan tiga Select Rows yang masuk ke Venn Diagram, lalu Data Table](../assets/images/bab-13/09-kanvas-akhir.png)](../assets/images/bab-13/09-kanvas-akhir.png)
  <figcaption>Gambar 13.9. Workflow akhir</figcaption>
</figure>

## Membaca hasil

**Lihat proporsi, bukan jumlah.** Laki-laki yang selamat (367) lebih banyak daripada perempuan (344). Tetapi jumlah laki-laki juga jauh lebih besar, jadi yang perlu dibandingkan adalah persentasenya:

| Status | Perempuan selamat | Laki-laki selamat |
|---|---:|---:|
| `first` | 97% dari 145 | 34% dari 180 |
| `second` | 88% dari 106 | 14% dari 179 |
| `third` | 46% dari 196 | 17% dari 510 |
| `crew` | 87% dari 23 | 22% dari 862 |

**Perhatikan kelompok kecil.** Awak kapal perempuan hanya 23 orang. Beberapa orang saja sudah mengubah persentasenya cukup besar.

**Arti χ² dan p.** Di kiri bawah **Sieve Diagram**, **χ²** (*chi-square*) mengukur selisih total antara jumlah nyata dan dugaan. Nilai **p** yang sangat kecil berarti selisih itu sulit dijelaskan oleh kebetulan. Tulisan `p=0.000` adalah hasil pembulatan, bukan tepat nol.

**Hubungan bukan sebab-akibat.** Diagram ini menunjukkan siapa yang lebih sering selamat, bukan alasannya.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Label di **Mosaic Display** terpotong, misalnya `sec...` | Kotaknya terlalu sempit | Pindahkan kolom itu ke daftar kedua supaya labelnya di samping |
| Mosaik penuh kotak kecil | Terlalu banyak kolom | Pakai dua atau tiga kolom saja |
| Warna **Mosaic Display** biru dan merah tanpa `yes` atau `no` | **Interior Coloring** berisi **(Pearson residuals)** | Pilih `survived` |
| Semua lingkaran **Venn Diagram** bernama sama | Datanya berasal dari berkas yang sama | Ganti namanya (langkah C.3) |
| **Venn diagram accepts at most five datasets.** | Lebih dari lima data terhubung | Sisakan paling banyak lima |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Apakah laki-laki kelas satu lebih sering selamat daripada perempuan kelas tiga?

    ??? success "Lihat jawaban"
        Tidak. Laki-laki kelas satu 34%, perempuan kelas tiga 46%.

2. Di **Sieve Diagram**, ganti `sex` menjadi `age`. Apakah anak-anak lebih sering selamat dari dugaan?

    ??? success "Lihat jawaban"
        Ya. Dugaannya sekitar 35 anak, kenyataannya 57. Tetapi χ² hanya 20,96, jauh lebih kecil daripada `sex` (456,87). Jadi hubungan `sex` dengan keselamatan lebih kuat.

3. Di Gambar 13.6, apa arti angka 62?

    ??? success "Lihat jawaban"
        Orang yang selamat dan berada di kelas satu, tetapi bukan perempuan. Artinya, 62 laki-laki kelas satu selamat.

4. Dari Gambar 13.6, berapa jumlah semua perempuan yang selamat?

    ??? success "Lihat jawaban"
        203 + 141 = 344 orang.

## Ringkasan

- **Mosaic Display** membandingkan proporsi; lebar kotak menunjukkan besar kelompoknya.
- **Sieve Diagram** membandingkan jumlah nyata dengan jumlah dugaan.
- **Venn Diagram** menunjukkan irisan kelompok, dan irisannya bisa dipilih untuk dilihat isinya.
- Bandingkan persentase, bukan jumlah, dan hati-hati dengan kelompok kecil.

Unduh berkas ini, lalu buka di Orange lewat **File > Open** untuk mencocokkan hasil Anda. Nama lingkaran **Venn Diagram** tidak ikut tersimpan, jadi ketiganya kembali bernama `titanic`.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-13-hubungan-kategorikal.ows){ .md-button .md-button--primary download="bab-13-hubungan-kategorikal.ows" }

**Bab berikutnya:** [Bab 14: Data Multidimensi](bab-14-data-multidimensi.md).
