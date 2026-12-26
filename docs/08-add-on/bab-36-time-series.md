# Bab 36: Time Series

**Tingkat:** Mahir · **Prasyarat:** [Bab 11](../03-visualisasi/bab-11-perbandingan-dan-tren.md), [Bab 24](../05-supervised-learning/bab-24-evaluasi-model.md), dan [Bab 33](bab-33-addon-dan-explain.md) · **Add-on:** Time Series 0.6.3 · **Versi yang dipakai:** Orange 3.41.0 di macOS

Berapa penumpang yang akan datang bulan depan? Untuk menjawabnya, kita perlu melihat urutan kejadian dari waktu ke waktu. Di bab ini, Anda mencari pola pada data bulanan, lalu meramalkan satu tahun ke depan.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- mengubah tabel biasa menjadi deret waktu
- mengenali tren dan pola musiman
- membuat ramalan dengan ARIMA
- mengukur seberapa jauh ramalan meleset

## Konsep singkat

**Deret waktu** (*time series*) adalah data yang dicatat berurutan menurut waktu, misalnya penjualan harian atau suhu per jam. Urutan barisnya penting, jadi tidak boleh diacak.

Ada tiga hal yang dicari di dalamnya:

| Bagian | Arti | Contoh |
|---|---|---|
| **Tren** | Arah jangka panjang | Penumpang bertambah dari tahun ke tahun |
| **Musiman** | Pola yang berulang dengan jarak tetap | Ramai setiap musim liburan |
| **Sisa** | Naik turun yang tidak berpola | Cuaca buruk pada satu bulan |

**ARIMA** meramalkan nilai berikutnya dari nilai-nilai sebelumnya. Ada tiga angka yang diatur:

- **p**: berapa nilai sebelumnya yang dilihat
- **d**: berapa kali data diubah menjadi selisih antarwaktu, untuk menghilangkan tren
- **q**: berapa kesalahan ramalan sebelumnya yang ikut diperhitungkan

## Dataset

Bab ini memakai *Air passengers*, data klasik jumlah penumpang pesawat internasional per bulan dari Januari 1949 sampai Desember 1960. Isinya 144 baris. Berkasnya berasal dari add-on Time Series, yang berlisensi GPL-3.0 atau yang lebih baru.

| Kolom | Arti | Peran |
|---|---|---|
| `Month` | Bulan pencatatan | feature (waktu) |
| `Air passengers` | Jumlah penumpang, dalam ribuan | target |

[:material-download: Unduh airpassengers.csv](../assets/datasets/airpassengers.csv){ .md-button download="airpassengers.csv" }

## Langkah praktik

### A. Menyiapkan deret waktu

1. Pasang add-on **Time Series** lewat **Options > Add-ons...**, lalu buka ulang Orange. Caranya sama dengan [Bab 33](bab-33-addon-dan-explain.md#a-memasang-add-on).

2. Tambahkan widget **File**, beri nama `Penumpang`, lalu muat `airpassengers.csv`.

    <figure markdown="span">
      [![Widget File memuat airpassengers.csv: 144 baris, Month dan Air passengers](../assets/images/bab-36/01-file.png)](../assets/images/bab-36/01-file.png)
      <figcaption>Gambar 36.1. Memuat data penumpang</figcaption>
    </figure>

3. Hubungkan `Penumpang` ke **Form Timeseries**. Pilih **Select the column with date**, lalu pilih `Month` di **Variable**.

    <figure markdown="span">
      [![Form Timeseries dengan kolom Month sebagai waktu](../assets/images/bab-36/02-form-timeseries.png)](../assets/images/bab-36/02-form-timeseries.png)
      <figcaption>Gambar 36.2. Menentukan kolom waktu</figcaption>
    </figure>

    Orange sekarang tahu kolom mana yang menunjukkan urutan waktu.

4. Hubungkan **Form Timeseries** ke **Line Chart**.

    <figure markdown="span">
      [![Line Chart jumlah penumpang 1949 sampai 1960](../assets/images/bab-36/03-line-chart.png)](../assets/images/bab-36/03-line-chart.png)
      <figcaption>Gambar 36.3. Jumlah penumpang per bulan</figcaption>
    </figure>

    Ada dua pola yang langsung terlihat: garisnya terus naik, dan bentuk gelombangnya berulang setiap tahun. Jika legenda menutupi garis, geser legendanya dengan mouse.

### B. Mencari pola

1. Hubungkan **Form Timeseries** ke **Correlogram**.

    <figure markdown="span">
      [![Correlogram dengan batang tertinggi di jarak 12 bulan](../assets/images/bab-36/04-correlogram.png)](../assets/images/bab-36/04-correlogram.png)
      <figcaption>Gambar 36.4. Pola yang berulang tiap 12 bulan</figcaption>
    </figure>

    **Correlogram** membandingkan data dengan dirinya sendiri yang digeser beberapa bulan. Batang tertinggi, sekitar 0,76, ada di jarak 12 bulan. Artinya, Januari mirip dengan Januari tahun lalu. Batang yang melewati garis putus-putus terlalu tinggi untuk dianggap kebetulan.

2. Hubungkan **Form Timeseries** ke **Moving Transform**. Isi **Window width** dengan `12`, klik `Air passengers`, lalu centang **Mean value**.

    <figure markdown="span">
      [![Moving Transform dengan Window width 12 dan Mean value](../assets/images/bab-36/05-moving-transform.png)](../assets/images/bab-36/05-moving-transform.png)
      <figcaption>Gambar 36.5. Menghitung rata-rata 12 bulan</figcaption>
    </figure>

    Setiap nilai diganti dengan rata-rata 12 bulan terakhir. Hasilnya 133 baris, karena 11 bulan pertama belum punya 12 bulan untuk dirata-ratakan.

3. Hubungkan **Moving Transform** ke **Line Chart** baru dan beri nama `Tren`. Pilih kedua variabel sambil menahan ++cmd++ (++ctrl++ di Windows).

    <figure markdown="span">
      [![Line Chart data asli dan rata-rata bergerak 12 bulan](../assets/images/bab-36/06-tren.png)](../assets/images/bab-36/06-tren.png)
      <figcaption>Gambar 36.6. Data asli (merah) dan trennya (biru)</figcaption>
    </figure>

    Gelombang musimannya hilang, dan yang tersisa adalah trennya.

4. Hubungkan **Form Timeseries** ke **Spiralogram**. Pilih **Month of year** di **Time Period**, `Month` di **Radial**, dan `Air passengers` di **Color**. Geser **Bin width** sampai tertulis **1 year**.

    <figure markdown="span">
      [![Spiralogram: satu cincin per tahun, bulan Juli dan Agustus paling terang](../assets/images/bab-36/07-spiralogram.png)](../assets/images/bab-36/07-spiralogram.png)
      <figcaption>Gambar 36.7. Satu cincin untuk satu tahun</figcaption>
    </figure>

    Satu cincin mewakili satu tahun, dari 1949 di tengah sampai 1960 di tepi. Warna makin terang ke arah luar (tren), dan paling terang di Juli dan Agustus (musiman).

### C. Membuat ramalan

1. Hubungkan **Form Timeseries** ke **ARIMA Model** dan beri nama `Sederhana`, baik di kanvas maupun di kotak **Name**. Isi **p** `1`, **d** `1`, **q** `0`, dan **Forecast steps ahead** `12`.

2. Tambahkan **ARIMA Model** kedua bernama `Musiman`. Pengaturannya sama, tetapi isi **p** dengan `12`.

    <figure markdown="span">
      [![ARIMA Model bernama Musiman dengan p 12, d 1, q 0](../assets/images/bab-36/08-arima.png)](../assets/images/bab-36/08-arima.png)
      <figcaption>Gambar 36.8. Pengaturan model Musiman</figcaption>
    </figure>

    Dengan **p** `12`, model melihat 12 bulan ke belakang, sehingga bisa menangkap pola tahunan.

3. Tambahkan **Line Chart** baru bernama `Ramalan`. Hubungkan **Form Timeseries** dan `Musiman` ke widget ini. Perbesar bagian kanan grafik dengan menggulir mouse.

    <figure markdown="span">
      [![Line Chart dengan ramalan 12 bulan dan rentang 95%](../assets/images/bab-36/09-ramalan.png)](../assets/images/bab-36/09-ramalan.png)
      <figcaption>Gambar 36.9. Ramalan tahun 1961</figcaption>
    </figure>

    Garis putus-putus di tengah adalah ramalan tahun 1961. Puncaknya di bulan Juli, sekitar 636 ribu penumpang. Daerah biru muda adalah rentang 95%: untuk Juli, antara 583 dan 689 ribu.

### D. Menguji ramalan

1. Tambahkan **Model Evaluation**. Hubungkan **Form Timeseries**, `Sederhana`, dan `Musiman` ke widget ini.

2. Isi **Number of folds** dengan `5` dan **Forecast steps** dengan `12`, lalu centang kotak di sebelah **Apply**.

    <figure markdown="span">
      [![Model Evaluation: RMSE Sederhana 81,9 dan Musiman 28,8](../assets/images/bab-36/10-model-evaluation.png)](../assets/images/bab-36/10-model-evaluation.png)
      <figcaption>Gambar 36.10. Membandingkan dua model</figcaption>
    </figure>

    Model dilatih dengan data awal, lalu diminta meramalkan 12 bulan berikutnya yang belum pernah dilihatnya. Ini diulang 5 kali di bagian waktu yang berbeda.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-36/11-kanvas-akhir.png)](../assets/images/bab-36/11-kanvas-akhir.png)
  <figcaption>Gambar 36.11. Workflow akhir</figcaption>
</figure>

## Membaca hasil

| Kolom | Arti | Sederhana | Musiman |
|---|---|---|---|
| **RMSE** | Besar kesalahan, dalam ribu penumpang | 81,9 | 28,8 |
| **MAPE** | Rata-rata kesalahan dibanding nilai sebenarnya | 14,9% | 5,7% |
| **POCID** | Seberapa sering arah naik atau turunnya benar | 55,9% | 91,5% |

- **Model `Musiman` jauh lebih baik.** Kesalahannya sekitar sepertiga dari model `Sederhana`, yang tidak bisa melihat pola tahunan.
- **Jangan menilai dari baris *in-sample*.** Baris itu diuji dengan data yang dipakai untuk melatih. RMSE `Sederhana` tampak hanya 33,3, padahal pada data baru 81,9.
- **Bandingkan AIC dan BIC hanya antarbaris sejenis.** Nilainya bergantung pada jumlah data yang dipakai.
- **Rentang ramalan melebar.** Makin jauh ke depan, makin tidak pasti.
- **Ramalan menganggap pola lama berlanjut.** Model tidak tahu soal pandemi, perubahan harga, atau pesaing baru.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Urutan waktu salah | **Form Timeseries** memakai urutan baris | Pilih **Select the column with date** |
| **Moving Transform** tidak menambah kolom | Belum ada hitungan yang dicentang | Klik variabelnya, lalu centang **Mean value** |
| Tren masih bergelombang | **Window width** tidak sama dengan panjang musim | Data bulanan: `12`. Data harian dengan pola mingguan: `7` |
| Ramalan mendatar | **p** terlalu kecil | Naikkan **p** sampai sepanjang satu musim |
| Skor bagus, tetapi ramalannya meleset | Yang dibaca baris *in-sample* | Baca baris tanpa tulisan *in-sample* |
| **Seasonal Adjustment** menampilkan *variable Month is not in domain* | Muncul saat kami mencobanya dengan data ini di versi 0.6.3 | Pakai **Moving Transform** untuk melihat tren |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Lihat **Line Chart** pertama. Bulan apa yang selalu menjadi puncak setiap tahun?

    ??? success "Lihat jawaban"
        Juli atau Agustus. Puncak tertingginya Juli 1960, yaitu 622 ribu penumpang.

2. Ubah **Window width** di **Moving Transform** menjadi `3`. Apa yang terjadi pada `Tren`?

    ??? success "Lihat jawaban"
        Garisnya kembali bergelombang mengikuti data asli. Rata-rata 3 bulan terlalu pendek untuk menghapus pola 12 bulan.

3. Centang **Logarithmic axis** di **Line Chart** pertama. Apa yang berubah pada tinggi gelombangnya?

    ??? success "Lihat jawaban"
        Tinggi gelombangnya menjadi hampir sama dari tahun ke tahun. Artinya, naik turunnya sebanding dengan jumlah penumpang: makin ramai, makin besar selisih antara bulan ramai dan sepi.

4. Ubah **p** di `Musiman` menjadi `13`. Apakah hasil **Model Evaluation** membaik?

    ??? success "Lihat jawaban"
        Sedikit. **RMSE** turun dari 28,8 ke 27,5 dan **MAPE** dari 0,057 ke 0,053.

5. Geser **Confidence intervals** di `Musiman` menjadi `80`. Bagaimana rentang ramalan Juli 1961?

    ??? success "Lihat jawaban"
        Menyempit menjadi 601 sampai 670 ribu. Ramalannya tetap 636. Rentangnya lebih sempit karena tingkat keyakinannya diturunkan.

## Ringkasan

- **Form Timeseries** menentukan kolom waktu, dan **Line Chart** menunjukkan bentuk datanya.
- **Correlogram** menemukan jarak pengulangan, **Moving Transform** memperlihatkan tren, dan **Spiralogram** memperlihatkan musim.
- **ARIMA Model** membuat ramalan beserta rentangnya. Untuk data musiman, **p** perlu cukup panjang.
- **Model Evaluation** menguji ramalan pada waktu yang belum dilihat model.

Untuk mencocokkan hasil, pasang add-on **Time Series**, simpan berkas workflow berikut di folder yang sama dengan `airpassengers.csv`, lalu buka di Orange lewat **File > Open**.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-36-time-series.ows){ .md-button .md-button--primary download="bab-36-time-series.ows" }

**Bab berikutnya:** [Bab 37: Associate](bab-37-associate.md).
