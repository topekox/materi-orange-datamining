# Bab 10: Distribusi

**Tingkat:** Pemula-Menengah · **Prasyarat:** [Bab 7](../02-data/bab-07-memeriksa-data.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Rata-rata saja tidak cukup untuk mengenal sebuah kolom. Di bab ini Anda melihat bagaimana nilainya tersebar, lalu membandingkan sebarannya antara pasien sakit dan sehat.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- membuat histogram dengan **Distributions** dan memilih lebar kelompok yang wajar
- membaca median, kuartil, dan rentang di **Box Plot**
- melihat bentuk sebaran dengan **Violin Plot**
- menemukan kolom yang nilainya berbeda antarkelompok

## Konsep singkat

**Distribusi** adalah gambaran nilai apa saja yang muncul di sebuah kolom dan seberapa sering.

| Widget | Menunjukkan | Pakai untuk |
|---|---|---|
| **Distributions** | Jumlah baris per kelompok nilai (**histogram**) atau per kategori | Mengenal satu kolom |
| **Box Plot** | Ringkasan: median, kuartil, rata-rata, rentang | Membandingkan kelompok |
| **Violin Plot** | Bentuk sebaran yang dihaluskan | Melihat puncak dan ekor sebaran |

**Kuartil** membagi data terurut menjadi empat bagian sama banyak. Kuartil pertama (Q1) membatasi 25% nilai terkecil, kuartil kedua adalah **median**, dan kuartil ketiga (Q3) membatasi 25% nilai terbesar. Jarak Q1 ke Q3 disebut **IQR** dan berisi separuh data yang di tengah.

## Dataset

Bab ini memakai **Heart Disease**, dataset bawaan Orange berisi 303 pasien. Targetnya `diameter narrowing`: 164 pasien berkelas 0 (tidak ada penyempitan) dan 139 berkelas 1 (ada penyempitan).

| Kolom | Tipe | Isi |
|---|---|---|
| `age` | numerik | Umur pasien |
| `max HR` | numerik | Denyut jantung tertinggi saat tes |
| `ST by exercise` | numerik | Perubahan pada rekaman jantung akibat olahraga |
| `chest pain` | kategorikal | Jenis nyeri dada, 4 pilihan |
| `gender` | kategorikal | *female* atau *male* |

## Langkah praktik

### A. Histogram dengan Distributions

1. Tambahkan widget **File**, ganti namanya menjadi `Data Jantung`, lalu muat `heart_disease.tab`. Hubungkan ke **Distributions** dan buka jendelanya.

2. Pilih `age` di **Variable**, ubah **Split by** menjadi **(None)**, lalu geser **Bin width** ke 10.

    <figure markdown="span">
      [![Distributions untuk age dengan Bin width 10; batang tertinggi pada umur 50 sampai 60](../assets/images/bab-10/01-umur-10.png)](../assets/images/bab-10/01-umur-10.png)
      <figcaption>Gambar 10.1. Sebaran umur dengan lebar kelompok 10 tahun</figcaption>
    </figure>

    Setiap batang mewakili rentang 10 tahun. Yang terbanyak berumur 50 sampai di bawah 60 tahun, yaitu 125 pasien. Arahkan kursor ke sebuah batang untuk melihat jumlahnya.

3. Geser **Bin width** ke 2.

    <figure markdown="span">
      [![Distributions untuk age dengan Bin width 2; batang lebih banyak dan naik turun](../assets/images/bab-10/02-umur-2.png)](../assets/images/bab-10/02-umur-2.png)
      <figcaption>Gambar 10.2. Sebaran umur dengan lebar kelompok 2 tahun</figcaption>
    </figure>

    Datanya sama, tetapi grafiknya naik turun. Sebagian lekukan itu hanya kebetulan karena isi setiap batang sedikit.

    !!! tip "Memilih lebar kelompok"
        Terlalu lebar menyembunyikan pola, terlalu sempit menonjolkan kebetulan. Coba beberapa nilai, lalu percayai pola yang tetap terlihat.

### B. Membandingkan kelas

1. Pilih `max HR`, ubah **Split by** menjadi `diameter narrowing`, lalu atur **Bin width** ke 10.

    <figure markdown="span">
      [![Distributions untuk max HR dibagi menurut diameter narrowing; batang merah lebih ke kiri daripada batang biru](../assets/images/bab-10/03-maxhr-split.png)](../assets/images/bab-10/03-maxhr-split.png)
      <figcaption>Gambar 10.3. Denyut jantung maksimum menurut target</figcaption>
    </figure>

    Batang merah (kelas 1) cenderung lebih ke kiri. Pasien dengan penyempitan umumnya mencapai denyut maksimum yang lebih rendah.

2. Pilih `chest pain`, lalu centang **Show probabilities**.

    <figure markdown="span">
      [![Distributions untuk chest pain dengan Show probabilities; batang merah tertinggi pada asymptomatic](../assets/images/bab-10/04-nyeri-peluang.png)](../assets/images/bab-10/04-nyeri-peluang.png)
      <figcaption>Gambar 10.4. Peluang setiap kelas menurut jenis nyeri dada</figcaption>
    </figure>

    Sekarang tinggi batang menunjukkan bagian setiap kelas dalam satu jenis nyeri. Pada `asymptomatic` (tanpa gejala), 105 dari 144 pasien atau 73% berkelas 1. Pada `atypical ang`, hanya 9 dari 50 atau 18%.

    Pakai peluang jika jumlah baris setiap kategori berbeda jauh, supaya perbandingannya adil.

### C. Ringkasan dengan Box Plot

1. Hubungkan **Data Jantung** ke **Box Plot** dan buka jendelanya. Pilih `max HR` di **Variable** dan `diameter narrowing` di **Subgroups**. Di **Display**, pilih **No comparison**.

    <figure markdown="span">
      [![Box Plot max HR per kelas dengan No comparison; median kelas 0 adalah 161 dan kelas 1 adalah 142](../assets/images/bab-10/05-box-maxhr.png)](../assets/images/bab-10/05-box-maxhr.png)
      <figcaption>Gambar 10.5. Box plot denyut jantung maksimum</figcaption>
    </figure>

    Bagian-bagiannya:

    | Bagian | Arti |
    |---|---|
    | Kotak biru | Q1 sampai Q3, separuh data yang di tengah |
    | Garis kuning | Median |
    | Garis biru tegak | Rata-rata, dengan angka di atasnya |
    | Garis biru mendatar | Rata-rata ± simpangan baku |
    | Garis putus-putus | Nilai terkecil sampai terbesar |

    Median kelas 0 adalah 161, sedangkan kelas 1 adalah 142.

2. Hapus centang **Annotate** supaya angkanya tidak bertumpuk dengan garis pembanding, lalu pilih **Compare means**.

    <figure markdown="span">
      [![Box Plot max HR dengan Compare means; tertulis Student's t 7.885, p=0.000, N=303](../assets/images/bab-10/06-box-uji.png)](../assets/images/bab-10/06-box-uji.png)
      <figcaption>Gambar 10.6. Membandingkan rata-rata dua kelompok</figcaption>
    </figure>

    Di bawah grafik muncul hasil **uji t**, yang memeriksa apakah selisih rata-rata mungkin hanya kebetulan. **Nilai p** adalah peluang munculnya selisih sebesar ini atau lebih jika sebenarnya kedua kelompok tidak berbeda. Tulisan **p=0.000** berarti sangat kecil (di bawah 0,0005), bukan tepat nol.

3. Centang **Order by relevance to subgroups**.

    <figure markdown="span">
      [![Daftar Variable di Box Plot terurut: thal, chest pain, major vessels colored, ST by exercise, max HR](../assets/images/bab-10/07-relevansi.png)](../assets/images/bab-10/07-relevansi.png)
      <figcaption>Gambar 10.7. Kolom diurutkan menurut perbedaannya antarkelompok</figcaption>
    </figure>

    Kolom yang paling berbeda antarkelompok naik ke atas: `thal`, `chest pain`, `major vessels colored`, `ST by exercise`, lalu `max HR`. Ini cara cepat menemukan kolom yang layak diperiksa.

4. Pilih `gender`.

    <figure markdown="span">
      [![Box Plot gender per kelas berupa batang persentase female dan male](../assets/images/bab-10/08-box-gender.png)](../assets/images/bab-10/08-box-gender.png)
      <figcaption>Gambar 10.8. Perbandingan kolom kategorikal</figcaption>
    </figure>

    Untuk kolom kategorikal, **Box Plot** menampilkan batang persentase. Perempuan mengisi 44% kelas 0, tetapi hanya 18% kelas 1. Uji yang dipakai adalah **χ²** (*chi-square*), untuk membandingkan jumlah per kategori.

### D. Bentuk sebaran dengan Violin Plot

1. Hubungkan **Data Jantung** ke **Violin Plot** dan buka jendelanya. Pilih `max HR` di **Variable** dan `diameter narrowing` di **Subgroups**.

    <figure markdown="span">
      [![Violin Plot max HR untuk kelas 0 dan 1, masing-masing dengan box plot kecil di tengah](../assets/images/bab-10/09-violin-maxhr.png)](../assets/images/bab-10/09-violin-maxhr.png)
      <figcaption>Gambar 10.9. Violin plot denyut jantung maksimum</figcaption>
    </figure>

    Semakin lebar bentuknya, semakin banyak pasien di sekitar nilai itu. Titik putih adalah median, dan garis hitam tebal adalah Q1 sampai Q3.

2. Pilih `ST by exercise`.

    <figure markdown="span">
      [![Violin Plot ST by exercise; kelas 0 melebar di dekat nol, kelas 1 lebih merata](../assets/images/bab-10/10-violin-st.png)](../assets/images/bab-10/10-violin-st.png)
      <figcaption>Gambar 10.10. Bentuk sebaran yang berbeda</figcaption>
    </figure>

    Kelas 0 menumpuk di dekat nol, sedangkan kelas 1 lebih merata ke atas.

    Bentuknya turun sampai di bawah nol, padahal nilai terkecil di data adalah 0. Ini akibat penghalusan, bukan data sungguhan.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas: Data Jantung terhubung ke Distributions, Box Plot, dan Violin Plot](../assets/images/bab-10/11-kanvas-akhir.png)](../assets/images/bab-10/11-kanvas-akhir.png)
  <figcaption>Gambar 10.11. Workflow akhir</figcaption>
</figure>

## Membaca hasil

**Ketiga grafik saling melengkapi.** Untuk `max HR`, histogram menunjukkan batang merah bergeser ke kiri, **Box Plot** memberi angkanya (142 dan 161), dan **Violin Plot** memperlihatkan bentuknya.

**Ujung garisnya berbeda.** Di **Box Plot**, garis putus-putus sampai ke nilai terkecil dan terbesar. Di **Violin Plot**, garis tipis berhenti di nilai terjauh yang masih dalam 1,5 × IQR dari kotak. Untuk `max HR` kelas 1, ujung bawahnya 71 di **Box Plot**, tetapi 88 di **Violin Plot**. Nilai di luar garis itu bisa dianggap calon pencilan.

**Berbeda bukan berarti penyebab.** Denyut maksimum yang rendah berkaitan dengan penyempitan, tetapi grafik ini tidak membuktikan yang satu menyebabkan yang lain. Umur, misalnya, bisa memengaruhi keduanya.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Histogram hanya berisi dua atau tiga batang | **Bin width** terlalu besar | Geser ke nilai yang lebih kecil |
| **Bin width** tidak bisa diatur | Kolomnya kategorikal | Pilih kolom numerik |
| Kolom tidak muncul di **Violin Plot** | Widget ini hanya menampilkan kolom numerik di **Variable** | Pakai **Distributions** atau **Box Plot** |
| Hasil uji tidak muncul di **Box Plot** | **No comparison** atau **Compare medians** terpilih | Pilih **Compare means** |
| Violin menunjukkan nilai yang mustahil | Akibat penghalusan | Periksa nilai terkecil dan terbesar di **Box Plot** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Di **Box Plot**, bandingkan `age` menurut `diameter narrowing`. Berapa median setiap kelas?

    ??? success "Lihat jawaban"
        Median kelas 0 adalah 52 tahun dan kelas 1 adalah 58 tahun. Centang **Annotate** untuk melihat angkanya.

2. Masih di **Box Plot**, pilih `cholesterol` dan **Compare means**. Apakah rata-rata kedua kelas jelas berbeda?

    ??? success "Lihat jawaban"
        Tidak. Rata-ratanya 242,64 dan 251,47, dengan **p=0.135**. Batas yang umum dipakai adalah 0,05, jadi selisih ini masih mungkin hanya kebetulan. Itu tidak membuktikan keduanya sama.

3. Di **Distributions**, tampilkan `exerc ind ang` (nyeri dada saat olahraga; 1 = ya) dengan **Split by** `diameter narrowing` dan **Show probabilities**. Berapa peluang kelas 1 pada setiap kategori?

    ??? success "Lihat jawaban"
        Sekitar 0,31 pada pasien tanpa nyeri (63 dari 204) dan 0,77 pada pasien dengan nyeri (76 dari 99).

4. Bandingkan `cholesterol` di **Violin Plot** dan **Box Plot**. Mengapa garis kelas 0 berakhir di nilai yang berbeda?

    ??? success "Lihat jawaban"
        Di **Box Plot**, garisnya sampai nilai terbesar, yaitu 564. Di **Violin Plot**, garisnya berhenti di 354 karena nilai yang lebih tinggi berjarak lebih dari 1,5 × IQR dari kotak. Nilai 564 adalah pencilan yang Anda temukan di Bab 7.

## Ringkasan

- **Distributions** menampilkan sebaran satu kolom; **Bin width** memengaruhi kesan yang terlihat.
- **Show probabilities** membuat perbandingan antarkategori lebih adil.
- **Box Plot** meringkas dan menguji perbedaan antarkelompok.
- **Violin Plot** memperlihatkan bentuk, tetapi penghalusannya bisa melewati nilai asli.
- Perbedaan antarkelompok bukan bukti sebab akibat.

Buka berkas ini di Orange lewat **File > Open** untuk mencocokkan hasil Anda.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-10-distribusi.ows){ .md-button .md-button--primary download="bab-10-distribusi.ows" }

**Bab berikutnya:** [Bab 11: Perbandingan dan Tren](bab-11-perbandingan-dan-tren.md).
