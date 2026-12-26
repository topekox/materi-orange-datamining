# Bab 15: Eksplorasi Interaktif

**Tingkat:** Pemula-Menengah · **Prasyarat:** [Bab 14](bab-14-data-multidimensi.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Grafik di Orange bukan gambar mati. Titik atau batang yang Anda pilih bisa langsung dikirim ke widget lain. Di bab ini Anda menghubungkan beberapa grafik, lalu memakainya untuk mengeksplorasi data Titanic.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- mengirim data terpilih dari satu grafik ke grafik lain
- menyorot sebagian data tanpa menghilangkan sisanya
- mengeksplorasi data dengan urutan pertanyaan yang jelas
- menulis temuan beserta angkanya

## Konsep singkat

**EDA** (*exploratory data analysis*) adalah menjelajahi data untuk mengenali pola sebelum membuat model. Caranya berulang: ajukan pertanyaan, lihat grafik, lalu ajukan pertanyaan yang lebih tajam.

Widget grafik punya dua keluaran utama:

| Keluaran | Isi | Pakai untuk |
|---|---|---|
| **Selected Data** | Hanya baris yang dipilih | Memeriksa satu kelompok |
| **Data** | Semua baris, ditambah kolom penanda pilihan | Membandingkan yang dipilih dengan sisanya |

Beberapa grafik, misalnya **Scatter Plot**, juga punya masukan **Data Subset**. Baris yang masuk ke sana disorot di antara semua data.

## Dataset

- **Heart Disease:** 303 pasien. Kolom yang dipakai: `age` (umur), `max HR` (detak jantung maksimum), `chest pain` (jenis nyeri dada), dan target `diameter narrowing` (1 = ada penyempitan pembuluh, 0 = tidak).
- **Titanic:** 2201 orang, dengan target `survived`. Kolomnya dijelaskan di [Bab 13](bab-13-hubungan-kategorikal.md).

## Langkah praktik

### A. Mengirim pilihan ke grafik lain

1. Tambahkan widget **File** bernama `Data Jantung` dan pilih `heart_disease.tab`. Hubungkan ke **Scatter Plot**. Pilih `age` di **Axis x** dan `max HR` di **Axis y**.

2. Seret kursor untuk membuat kotak di kiri atas grafik, sampai sekitar umur 50 dan `max HR` 165.

    <figure markdown="span">
      [![Scatter Plot age dan max HR; 45 titik di kiri atas terpilih dan dilingkari kuning](../assets/images/bab-15/01-scatter-pilih.png)](../assets/images/bab-15/01-scatter-pilih.png)
      <figcaption>Gambar 15.1. Memilih kelompok muda dengan detak jantung maksimum tinggi</figcaption>
    </figure>

    Titik terpilih dilingkari kuning. Angka di bawah jendela menunjukkan 45 dari 303 orang terpilih. Jumlah Anda bisa sedikit berbeda, tergantung ukuran kotaknya.

3. Hubungkan **Scatter Plot** ke **Distributions** dan beri nama `Kelompok Terpilih`. Pilih `diameter narrowing`.

    <figure markdown="span">
      [![Distributions untuk 45 orang terpilih: 40 orang bernilai 0 dan 5 orang bernilai 1](../assets/images/bab-15/02-kelompok-terpilih.png)](../assets/images/bab-15/02-kelompok-terpilih.png)
      <figcaption>Gambar 15.2. Isi kelompok yang dipilih</figcaption>
    </figure>

    Hanya 5 dari 45 orang (11%) yang mengalami penyempitan. Di seluruh data, angkanya 139 dari 303 (46%). Biarkan jendela ini terbuka, lalu pilih daerah lain di **Scatter Plot**: grafiknya langsung berubah.

### B. Menyorot tanpa menghilangkan sisanya

1. Hubungkan **Data Jantung** ke **Distributions** lain bernama `Nyeri Dada`. Pilih `chest pain`, lalu klik batang `asymptomatic`.

    <figure markdown="span">
      [![Distributions chest pain dengan batang asymptomatic terpilih: 39 orang bernilai 0 dan 105 orang bernilai 1](../assets/images/bab-15/03-nyeri-dada.png)](../assets/images/bab-15/03-nyeri-dada.png)
      <figcaption>Gambar 15.3. Memilih satu kategori di Distributions</figcaption>
    </figure>

    Kelompok ini berisi 144 orang tanpa keluhan nyeri dada, tetapi 105 di antaranya (73%) mengalami penyempitan.

2. Tambahkan **Scatter Plot** bernama `Sorotan`. Hubungkan **Data Jantung** ke `Sorotan`, lalu `Nyeri Dada` ke `Sorotan`. Urutan ini penting: karena **Data** sudah terisi, Orange otomatis memasang garis kedua sebagai **Selected Data → Data Subset**.

3. Buka `Sorotan`. Pilih `age` di **Axis x** dan `max HR` di **Axis y**.

    <figure markdown="span">
      [![Scatter Plot dengan titik penuh untuk 144 orang asymptomatic dan lingkaran kosong untuk sisanya](../assets/images/bab-15/04-sorotan.png)](../assets/images/bab-15/04-sorotan.png)
      <figcaption>Gambar 15.4. Kelompok terpilih disorot di antara semua data</figcaption>
    </figure>

    Titik penuh adalah kelompok yang dipilih, dan lingkaran kosong adalah sisanya. Kelompok `asymptomatic` tersebar di hampir semua umur, jadi umur saja tidak menjelaskan perbedaannya.

### C. Latihan EDA: Titanic

Di Bab 13 Anda menemukan bahwa perempuan lebih sering selamat. Sekarang pertanyaannya: **apakah anak-anak juga didahulukan, dan apakah sama di setiap kelas?**

1. Tambahkan **File** bernama `Data Titanic` dan pilih `titanic.tab`. Hubungkan ke **Distributions** bernama `Kelas`. Pilih `status`, lalu klik batang `third`. Jika kotak legenda menutupi batang, seret ke tempat kosong.

    <figure markdown="span">
      [![Distributions status dengan batang third terpilih: 528 tidak selamat dan 178 selamat](../assets/images/bab-15/05-kelas-tiga.png)](../assets/images/bab-15/05-kelas-tiga.png)
      <figcaption>Gambar 15.5. Memilih penumpang kelas tiga</figcaption>
    </figure>

    Ada 706 penumpang kelas tiga, dan 178 di antaranya (25%) selamat.

2. Hubungkan `Kelas` ke **Distributions** lain bernama `Umur per Kelas`. Pilih `age`, lalu centang **Show probabilities**.

    <figure markdown="span">
      [![Distributions umur untuk kelas tiga dengan Show probabilities: peluang selamat dewasa sekitar 0,24 dan anak 0,34](../assets/images/bab-15/06-umur-kelas-tiga.png)](../assets/images/bab-15/06-umur-kelas-tiga.png)
      <figcaption>Gambar 15.6. Peluang selamat di kelas tiga menurut umur</figcaption>
    </figure>

    Tinggi batang sekarang menunjukkan **proporsi**, bukan jumlah. Di kelas tiga, 34% anak selamat, sedikit lebih tinggi daripada orang dewasa (24%).

3. Biarkan `Umur per Kelas` terbuka. Di `Kelas`, klik batang `second`.

    <figure markdown="span">
      [![Distributions umur untuk kelas dua: peluang selamat dewasa 0,36 dan anak 1,0](../assets/images/bab-15/07-umur-kelas-dua.png)](../assets/images/bab-15/07-umur-kelas-dua.png)
      <figcaption>Gambar 15.7. Peluang selamat di kelas dua menurut umur</figcaption>
    </figure>

    Di kelas dua, **semua anak selamat**, sedangkan orang dewasa hanya 36%.

4. Tulis temuan Anda dalam satu atau dua kalimat yang memuat angka dan jumlah datanya. Contohnya:

    > Anak-anak lebih sering selamat daripada orang dewasa, tetapi keuntungannya bergantung pada kelas. Di kelas dua semua 24 anak selamat, sedangkan di kelas tiga hanya 27 dari 79 anak.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas: Data Jantung ke Scatter Plot, Nyeri Dada, dan Sorotan; Data Titanic ke Kelas lalu Umur per Kelas](../assets/images/bab-15/08-kanvas-akhir.png)](../assets/images/bab-15/08-kanvas-akhir.png)
  <figcaption>Gambar 15.8. Workflow akhir</figcaption>
</figure>

## Membaca hasil

Ini jumlah lengkap di balik grafik Titanic:

| Status | Anak selamat | Dewasa selamat |
|---|---:|---:|
| `first` | 6 dari 6 (100%) | 197 dari 319 (62%) |
| `second` | 24 dari 24 (100%) | 94 dari 261 (36%) |
| `third` | 27 dari 79 (34%) | 151 dari 627 (24%) |
| `crew` | tidak ada anak | 212 dari 885 (24%) |

**Selalu cari jumlah di balik persentase.** Di kelas satu 100% anak selamat, tetapi anaknya hanya 6 orang.

**Hati-hati memilih kelompok setelah melihat grafik.** Jika Anda mencoba banyak kotak pilihan, salah satunya bisa tampak menarik karena kebetulan. Anggap temuan EDA sebagai dugaan yang masih perlu diuji.

**Pola belum menjelaskan alasan.** Data ini tidak mencatat letak kabin atau urutan naik sekoci, jadi penyebab perbedaan antarkelas tidak bisa disimpulkan dari sini.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Grafik kedua kosong | Belum ada yang dipilih di grafik pertama | Pilih titik atau batang dulu |
| Grafik kedua tidak berubah | Yang terhubung **Data**, bukan **Selected Data** | Klik dua kali garisnya dan perbaiki di **Edit Links** |
| Tidak ada titik yang disorot | **Data Subset** belum terhubung | Klik dua kali garisnya, lalu hubungkan **Selected Data** ke **Data Subset** di **Edit Links** |
| Batang kecil sulit dibandingkan | Jumlah anggota kelompok sangat berbeda | Centang **Show probabilities** |
| Pilihan tidak bisa dibuat dengan menyeret | Tombol geser atau zoom sedang aktif | Klik ikon panah di **Zoom/Select** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Di `Nyeri Dada`, klik batang `non-anginal`. Berapa orang yang disorot, dan berapa persen yang mengalami penyempitan?

    ??? success "Lihat jawaban"
        86 orang. Yang mengalami penyempitan 18 orang, atau 21%.

2. Di **Scatter Plot** pertama, pilih daerah kanan bawah: umur di atas 55 dan `max HR` di bawah 130. Apa yang terlihat di `Kelompok Terpilih`?

    ??? success "Lihat jawaban"
        Kebalikannya: sebagian besar mengalami penyempitan, yaitu 27 dari 37 orang (73%). Angka Anda bisa sedikit berbeda, tergantung ukuran kotaknya.

3. Di `Kelas`, klik `crew`. Mengapa `Umur per Kelas` tidak menampilkan proporsi untuk anak?

    ??? success "Lihat jawaban"
        Tidak ada anak di antara awak kapal, jadi tidak ada proporsi yang bisa dihitung.

4. Buat satu pertanyaan EDA sendiri tentang Titanic, lalu jawab dengan dua widget yang saling terhubung.

    ??? success "Lihat jawaban"
        Jawabannya bebas. Contoh: "Di kelas tiga, apakah perempuan lebih sering selamat?" Klik `third` di `Kelas`, lalu pilih `sex` di `Umur per Kelas`. Hasilnya 46% perempuan dan 17% laki-laki selamat.

## Ringkasan

- **Selected Data** mengirim baris terpilih, dan **Data Subset** menyorotnya di antara semua data.
- EDA dimulai dari pertanyaan, bukan dari grafik.
- Persentase perlu dibaca bersama jumlahnya.
- Temuan EDA adalah dugaan yang perlu diuji, bukan kesimpulan akhir.

Bagian 3 selesai. Unduh berkas ini, lalu buka di Orange lewat **File > Open** untuk mencocokkan hasil Anda.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-15-eksplorasi-interaktif.ows){ .md-button .md-button--primary download="bab-15-eksplorasi-interaktif.ows" }

**Bab berikutnya:** [Bab 16: Pembersihan Data](../04-persiapan-data/bab-16-pembersihan.md).
