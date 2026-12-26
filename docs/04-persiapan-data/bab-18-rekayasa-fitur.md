# Bab 18: Rekayasa Fitur

**Tingkat:** Menengah · **Prasyarat:** [Bab 17](bab-17-transformasi.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Sering kali informasi yang paling berguna tidak ada di satu kolom, tetapi muncul setelah beberapa kolom digabung. Di bab ini Anda membuat dan memilih fitur dengan **Formula**, **Create Class**, **Aggregate Columns**, dan **Rank**.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- menghitung fitur baru dari kolom yang ada
- membuat kolom target baru dari teks atau kategori
- meringkas banyak kolom menjadi satu
- memilih fitur yang paling berkaitan dengan target

## Konsep singkat

**Rekayasa fitur** (*feature engineering*) adalah membuat atau memilih kolom supaya pola dalam data lebih mudah ditemukan.

| Kebutuhan | Contoh | Widget |
|---|---|---|
| Menghitung kolom baru | Persentase detak jantung maksimum | **Formula** |
| Membuat target dari pola teks | `ada nyeri` atau `tanpa nyeri` | **Create Class** |
| Meringkas banyak kolom sekaligus | Rata-rata 18 pengukuran gen | **Aggregate Columns** |
| Memilih kolom terpenting | 5 fitur teratas | **Rank** |

## Dataset

- **Heart Disease:** 303 pasien, target `diameter narrowing` (1 = ada penyempitan pembuluh, 0 = tidak).
- **Brown-selected:** 186 gen ragi. Ada 79 kolom berisi tingkat ekspresi gen (seberapa aktif gen) pada berbagai kondisi percobaan, misalnya 18 kolom berawalan `alpha`. Targetnya `function`, yaitu kelompok fungsi gen: `Proteas`, `Resp`, dan `Ribo`.

## Langkah praktik

### A. Membuat fitur dengan Formula

Detak jantung maksimum wajar menurun seiring umur. Perkiraan kasarnya adalah `220 - umur`. Jadi lebih adil membandingkan berapa persen dari perkiraan itu yang dicapai pasien.

1. Tambahkan widget **File** bernama `Data Jantung` dan pilih `heart_disease.tab`. Hubungkan ke **Formula**.

2. Klik **New**, pilih **Numeric**. Di **Name** ketik `persen detak maks`, dan di **Expression** ketik `max_HR / (220 - age) * 100`. Klik **Send**.

    <figure markdown="span">
      [![Formula: variabel persen detak maks dengan ekspresi max_HR / (220 - age) * 100](../assets/images/bab-18/01-formula.png)](../assets/images/bab-18/01-formula.png)
      <figcaption>Gambar 18.1. Membuat fitur baru dari dua kolom</figcaption>
    </figure>

    Di dalam ekspresi, spasi pada nama kolom ditulis sebagai garis bawah: `max HR` menjadi `max_HR`. Anda juga bisa memilih nama kolom dari **Select Feature**.

3. Hubungkan **Formula** ke **Distributions** bernama `Persen Detak`. Pilih `persen detak maks` dan atur **Bin width** ke 20.

    <figure markdown="span">
      [![Distributions persen detak maks dibagi menurut diameter narrowing; pasien kelas 1 lebih banyak di nilai rendah](../assets/images/bab-18/02-persen-detak.png)](../assets/images/bab-18/02-persen-detak.png)
      <figcaption>Gambar 18.2. Sebaran fitur baru menurut penyempitan pembuluh</figcaption>
    </figure>

    Pasien dengan penyempitan cenderung mencapai persentase yang lebih rendah. Rata-ratanya 85,4%, sedangkan yang tanpa penyempitan 94,6%. Nilai di atas 100% berarti pasien melampaui perkiraan kasar tadi.

### B. Membuat target baru dengan Create Class

1. Hubungkan **Data Jantung** ke **Create Class**. Di **New Class Name** ketik `gejala`, lalu pilih `chest pain` di **Source column and patterns**.

2. Isi baris pertama: **Name** `tanpa nyeri`, **Substring** `asymptomatic`. Di baris kedua isi **Name** `ada nyeri` dan biarkan **Substring** kosong. Klik **Apply**.

    <figure markdown="span">
      [![Create Class dari chest pain: tanpa nyeri berisi 144 orang dan ada nyeri 159 orang](../assets/images/bab-18/03-create-class.png)](../assets/images/bab-18/03-create-class.png)
      <figcaption>Gambar 18.3. Membuat target baru dari kolom kategorikal</figcaption>
    </figure>

    Baris pertama menampung pasien yang nilainya memuat `asymptomatic` (144 orang). Baris tanpa **Substring** menampung sisanya (159 orang).

3. Hubungkan **Create Class** ke **Data Table** bernama `Kelas Baru`.

    <figure markdown="span">
      [![Data Table: gejala menjadi target dan diameter narrowing menjadi meta](../assets/images/bab-18/04-kelas-baru.png)](../assets/images/bab-18/04-kelas-baru.png)
      <figcaption>Gambar 18.4. Kolom target yang baru</figcaption>
    </figure>

    `gejala` kini menjadi target. Target lama, `diameter narrowing`, dipindahkan menjadi **meta**, yaitu kolom keterangan.

### C. Memilih fitur dengan Rank

1. Hubungkan **Data Jantung** ke **Rank** dan buka jendelanya.

    <figure markdown="span">
      [![Rank mengurutkan fitur menurut Gain ratio dan Gini; lima teratas terpilih](../assets/images/bab-18/05-rank.png)](../assets/images/bab-18/05-rank.png)
      <figcaption>Gambar 18.5. Peringkat fitur</figcaption>
    </figure>

    **Gain ratio** dan **Gini** memberi skor seberapa baik tiap fitur memisahkan kedua kelas. Makin besar, makin berkaitan. Secara bawaan lima teratas menurut kolom yang diurutkan dikirim ke keluaran (**Best ranked**: 5).

2. Hubungkan **Rank** ke **Data Table** bernama `Lima Fitur`.

    <figure markdown="span">
      [![Data Table berisi lima fitur terbaik dan target](../assets/images/bab-18/06-lima-fitur.png)](../assets/images/bab-18/06-lima-fitur.png)
      <figcaption>Gambar 18.6. Data dengan lima fitur saja</figcaption>
    </figure>

    Tersisa `thal`, `exerc ind ang`, `chest pain`, `major vessels colored`, `slope peak exc ST`, beserta targetnya.

### D. Meringkas kolom dengan Aggregate Columns

1. Tambahkan **File** bernama `Data Gen` dan pilih `brown-selected.tab`. Hubungkan ke **Aggregate Columns**.

2. Pada **Selected variables**, klik `alpha 0`, lalu tahan **Shift** dan klik kolom `alpha` yang terakhir. Pilih **Mean value** di **Operation**, lalu ketik `rata alpha` di **Output variable name**.

    <figure markdown="span">
      [![Aggregate Columns: kolom alpha terpilih, operasi Mean value, nama rata alpha](../assets/images/bab-18/07-aggregate.png)](../assets/images/bab-18/07-aggregate.png)
      <figcaption>Gambar 18.7. Merata-ratakan 18 kolom</figcaption>
    </figure>

3. Hubungkan **Aggregate Columns** ke **Box Plot**. Pilih `rata alpha` di **Variable** dan `function` di **Subgroups**.

    <figure markdown="span">
      [![Box Plot rata alpha menurut function; Resp paling rendah dan Ribo paling tinggi](../assets/images/bab-18/08-box-plot.png)](../assets/images/bab-18/08-box-plot.png)
      <figcaption>Gambar 18.8. Rata-rata ekspresi alpha menurut fungsi gen</figcaption>
    </figure>

    Gen `Resp` rata-rata paling rendah (-0,57), disusul `Proteas` (-0,29), sedangkan `Ribo` mendekati 0 (-0,02). Delapan belas angka per gen sudah cukup terwakili oleh satu angka untuk melihat perbedaan ini.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir: Data Jantung ke Formula, Create Class, dan Rank; Data Gen ke Aggregate Columns lalu Box Plot](../assets/images/bab-18/09-kanvas-akhir.png)](../assets/images/bab-18/09-kanvas-akhir.png)
  <figcaption>Gambar 18.9. Workflow akhir</figcaption>
</figure>

## Membaca hasil

**Fitur baru harus punya alasan.** `persen detak maks` berasal dari pengetahuan tentang detak jantung. Menjumlahkan kolom yang satuannya berbeda, misalnya umur dan kolesterol, tidak menghasilkan sesuatu yang bermakna.

**Skor tinggi bukan jaminan.** **Rank** menilai satu fitur pada satu waktu. Dua fitur yang skornya tinggi bisa membawa informasi yang mirip, dan fitur yang lemah sendirian bisa berguna jika digabung dengan yang lain.

**Hati-hati kebocoran data.** Jika fitur dipilih memakai seluruh data lalu modelnya diuji pada data yang sama, hasil uji tampak lebih bagus daripada kenyataannya. Cara menghindarinya dibahas di Bab 20.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| **Formula** menampilkan galat | Nama kolom ditulis dengan spasi | Ganti spasi dengan garis bawah, atau pilih dari **Select Feature** |
| Data keluaran belum berubah | **Send** atau **Apply** belum diklik | Klik tombolnya |
| Jumlah anggota kelas tidak sesuai | **Substring** juga cocok dengan kategori lain | Perpanjang teksnya atau centang **Match only at the beginning** |
| **Rank** memberi peringatan nilai kosong | Ada data kosong | Peringatan ini hanya pemberitahuan, atau isi dulu dengan **Impute** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Berapa nilai `persen detak maks` untuk pasien berumur 63 tahun dengan `max HR` 150?

    ??? success "Lihat jawaban"
        150 / (220 - 63) × 100 = sekitar 95,5%.

2. Di **Create Class**, ganti **Substring** `asymptomatic` menjadi `typical ang`, lalu klik **Apply**. Berapa orang di baris pertama? Mengapa bukan 23? Perbaiki dengan satu centang.

    ??? success "Lihat jawaban"
        73 orang, karena `typical ang` juga terdapat di dalam `atypical ang`. Centang **Match only at the beginning**, maka hasilnya 23 orang.

3. Di **Aggregate Columns**, ganti pilihan kolom menjadi semua kolom `diau`. Kelompok gen mana yang rata-ratanya paling tinggi di **Box Plot**?

    ??? success "Lihat jawaban"
        `Resp`, sekitar 0,82. `Ribo` paling rendah, sekitar -0,46. Nama kolomnya tetap `rata alpha`, jadi ganti juga namanya agar tidak membingungkan.

4. Di **Rank**, klik judul kolom **Gini** untuk mengurutkan. Fitur apa tiga teratasnya?

    ??? success "Lihat jawaban"
        `thal`, `chest pain`, dan `major vessels colored`. Urutannya berbeda dari **Gain ratio**, karena tiap ukuran menilai dengan cara yang berbeda.

## Ringkasan

- **Formula** menghitung fitur baru dari kolom yang ada.
- **Create Class** membuat target dari pola teks.
- **Aggregate Columns** meringkas banyak kolom sejenis.
- **Rank** membantu memilih fitur, tetapi keputusan tetap perlu pertimbangan.

Unduh berkas ini, lalu buka di Orange lewat **File > Open** untuk mencocokkan hasil Anda.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-18-rekayasa-fitur.ows){ .md-button .md-button--primary download="bab-18-rekayasa-fitur.ows" }

**Bab berikutnya:** [Bab 19: Menggabungkan dan Meringkas](bab-19-menggabungkan-dan-meringkas.md).
