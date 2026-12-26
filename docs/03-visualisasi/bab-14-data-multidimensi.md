# Bab 14: Data Multidimensi

**Tingkat:** Pemula-Menengah · **Prasyarat:** [Bab 13](bab-13-hubungan-kategorikal.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

**Scatter Plot** hanya punya dua sumbu. Bagaimana jika Anda ingin melihat 4 atau bahkan 16 kolom sekaligus? Di bab ini Anda memakai **Linear Projection**, **Radviz**, dan **FreeViz** untuk meringkas banyak kolom menjadi satu gambar.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- menjelaskan arti proyeksi dan cara membaca arah panahnya
- melihat banyak kolom sekaligus dengan **Linear Projection** dan **Radviz**
- mencari gambar yang paling memisahkan kelompok dengan **FreeViz**
- menemukan data yang tidak biasa dari posisinya

## Konsep singkat

Data dengan banyak kolom disebut **data multidimensi**: setiap kolom adalah satu dimensi. **Proyeksi** memindahkannya ke gambar dua dimensi, seperti bayangan benda di dinding. Bentuk utamanya terlihat, tetapi sebagian informasi hilang.

| Widget | Cara kerja |
|---|---|
| **Linear Projection** | Setiap kolom menjadi panah. Nilai yang besar mendorong titik ke arah panah itu |
| **Radviz** | Kolom ditaruh di tepi lingkaran dan menarik titik seperti pegas |
| **FreeViz** | Arah dan panjang panah diatur otomatis supaya kelompok target terpisah |

Cara membacanya sama:

- **Titik yang berdekatan** cenderung mirip.
- **Titik yang searah panah** cenderung bernilai besar di kolom itu.
- Angka pada sumbu tidak ditampilkan, karena posisinya adalah campuran semua kolom.

## Dataset

- **Iris:** 150 bunga, 4 ukuran, dan 3 spesies. Sudah Anda pakai sejak Bab 3.
- **Zoo:** 101 hewan dengan 16 ciri, misalnya `hair` (berambut), `feathers` (berbulu seperti burung), `eggs` (bertelur), dan `milk` (menyusui). Nilai 1 berarti ya dan 0 berarti tidak, kecuali `legs` yang berisi jumlah kaki. Targetnya `type`, yaitu 7 jenis hewan.

## Langkah praktik

### A. Memproyeksikan empat ukuran bunga

1. Tambahkan widget **File** bernama `Data Iris` dan pilih `iris.tab`. Hubungkan ke **Linear Projection**, lalu buka jendelanya.

2. Di daftar **Features**, kolom yang dipakai tercetak **tebal**. Klik `petal width` jika belum tebal, supaya keempat ukuran dipakai.

    <figure markdown="span">
      [![Linear Projection Iris dengan Circular Placement: setosa terpisah di kanan atas, versicolor dan virginica berdekatan di kiri bawah](../assets/images/bab-14/01-linear-circular.png)](../assets/images/bab-14/01-linear-circular.png)
      <figcaption>Gambar 14.1. Empat ukuran bunga dalam satu gambar</figcaption>
    </figure>

    Setosa (biru) berada di sisi `sepal width` dan `sepal length`, berlawanan dengan panah `petal length` dan `petal width`. Artinya, kelopak (*petal*) setosa kecil. Versicolor dan virginica berdekatan karena ukurannya mirip.

3. Pilih **Linear Discriminant Analysis**.

    <figure markdown="span">
      [![Linear Projection dengan Linear Discriminant Analysis: tiga spesies berjajar, virginica dan versicolor masih sedikit bersentuhan](../assets/images/bab-14/02-linear-lda.png)](../assets/images/bab-14/02-linear-lda.png)
      <figcaption>Gambar 14.2. Penempatan yang mencari pemisahan antarspesies</figcaption>
    </figure>

    Cara ini memakai informasi spesies untuk mencari arah yang memisahkan kelompok. Virginica dan versicolor kini lebih terpisah, walaupun masih sedikit bersentuhan.

    !!! tip "Label atau titik tertutup?"
        Putar roda mouse di atas grafik untuk memperkecil tampilan, atau seret kotak legenda ke tempat kosong.

### B. Memakai Radviz

1. Hubungkan **Data Iris** ke **Radviz** dan buka jendelanya. Pastikan keempat ukuran tercetak tebal di **Features**.

    <figure markdown="span">
      [![Radviz Iris: empat fitur di tepi lingkaran, setosa tertarik ke sepal width](../assets/images/bab-14/03-radviz.png)](../assets/images/bab-14/03-radviz.png)
      <figcaption>Gambar 14.3. Setiap fitur menarik titik ke arahnya</figcaption>
    </figure>

    Setosa tertarik ke `sepal width`. Versicolor dan virginica menumpuk di dekat tengah, sehingga sulit dibedakan. Titik berada di tengah jika tarikan dari semua arah seimbang.

### C. Mencari pemisahan terbaik dengan FreeViz

1. Tambahkan widget **File** bernama `Data Hewan` dan pilih `zoo.tab`.

    <figure markdown="span">
      [![Widget File memuat zoo.tab: 101 instances, 16 features, dan target dengan 7 nilai](../assets/images/bab-14/04-widget-file.png)](../assets/images/bab-14/04-widget-file.png)
      <figcaption>Gambar 14.4. Dataset Zoo di widget File</figcaption>
    </figure>

2. Hubungkan **Data Hewan** ke **FreeViz** dan buka jendelanya.

    <figure markdown="span">
      [![FreeViz sebelum dioptimalkan: panah tersebar merata dan jenis hewan bercampur](../assets/images/bab-14/05-freeviz-awal.png)](../assets/images/bab-14/05-freeviz-awal.png)
      <figcaption>Gambar 14.5. Sebelum dioptimalkan, jenis hewan masih bercampur</figcaption>
    </figure>

    Panahnya tersebar merata, dan jenis hewan masih bercampur. Kolom `legs` tidak ikut karena nilainya lebih dari dua. Itulah arti peringatan di kanan bawah.

3. Centang **Gravity**, lalu klik **Start**. Setelah selesai, gulir panel kiri dan geser **Hide radius** ke sekitar tengah untuk menyembunyikan panah yang pendek. Kecilkan **Symbol size** jika titiknya terlalu besar.

    <figure markdown="span">
      [![FreeViz setelah dioptimalkan: burung di arah feathers, mamalia di arah milk, ikan di bawah](../assets/images/bab-14/06-freeviz-hasil.png)](../assets/images/bab-14/06-freeviz-hasil.png)
      <figcaption>Gambar 14.6. Setelah dioptimalkan, jenis hewan mengelompok</figcaption>
    </figure>

    Kini terlihat ciri setiap kelompok: burung searah `feathers`, dan mamalia searah `milk`. Panah yang panjang adalah ciri yang paling membedakan.

4. Perhatikan satu titik mamalia yang terpisah di kiri kelompoknya. Hubungkan **FreeViz** ke **Data Table**, klik titik itu, lalu buka **Data Table**.

    <figure markdown="span">
      [![Data Table berisi platypus: jenis mammal, hair 1, eggs 1, milk 1](../assets/images/bab-14/07-data-table.png)](../assets/images/bab-14/07-data-table.png)
      <figcaption>Gambar 14.7. Hewan yang terpisah ternyata platypus</figcaption>
    </figure>

    Hewan itu platypus: mamalia yang menyusui (`milk` = 1) tetapi juga bertelur (`eggs` = 1). Karena itu, posisinya tertarik ke dua arah.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas: Data Iris ke Linear Projection dan Radviz, Data Hewan ke FreeViz lalu Data Table](../assets/images/bab-14/08-kanvas-akhir.png)](../assets/images/bab-14/08-kanvas-akhir.png)
  <figcaption>Gambar 14.8. Workflow akhir</figcaption>
</figure>

## Membaca hasil

**Setiap proyeksi adalah satu sudut pandang.** Versicolor dan virginica menumpuk di Gambar 14.3, tetapi lebih terpisah di Gambar 14.2. Kelompok yang menumpuk di satu gambar belum tentu sama di data aslinya. Bandingkan beberapa cara.

**Pemisahan yang rapi belum tentu bukti.** **FreeViz** dan **Linear Discriminant Analysis** memang mencari pemisahan dengan melihat target. Pada data yang sedikit barisnya dan banyak kolomnya, pemisahan bisa muncul karena kebetulan. Cara mengujinya dibahas di Bab 24.

**Titik terpencil patut diperiksa.** Titik seperti platypus bisa berupa kasus unik atau kesalahan data. Buka barisnya sebelum menyimpulkan.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| **Plotting requires numeric features** | **Linear Projection** tidak menemukan kolom numerik, misalnya pada Titanic | Pakai widget dari [Bab 13](bab-13-hubungan-kategorikal.md) |
| **Categorical features with more than two values are not shown.** | Ada kolom kategorikal dengan lebih dari dua nilai | Biarkan jika kolom itu tidak penting; cara mengubahnya dibahas di Bab 17 |
| **Data must have a target variable.** | **FreeViz** memerlukan target | Atur target di **File** atau **Select Columns** |
| Nama kolom bertumpuk di tengah | Banyak panah pendek | Naikkan **Hide radius** |
| Sebagian kolom tidak muncul sebagai panah | Kolomnya belum dipilih | Klik namanya di **Features** sampai tercetak tebal |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Di Gambar 14.1, apa yang bisa Anda simpulkan tentang bunga yang titiknya jauh di kiri bawah?

    ??? success "Lihat jawaban"
        `petal length` dan `petal width`-nya cenderung besar. Kebanyakan adalah virginica.

2. Di **Linear Projection**, pilih **Principal Component Analysis**. Spesies apa yang masih terpisah jelas, dan apa bedanya dengan **Linear Discriminant Analysis**?

    ??? success "Lihat jawaban"
        Setosa. **Principal Component Analysis** tidak melihat spesies; cara ini hanya mencari arah dengan keragaman terbesar. Karena itu versicolor dan virginica masih bercampur. PCA dibahas di Bab 29.

3. Di **FreeViz**, klik titik reptil (biru muda terang) yang paling dekat dengan kelompok ikan. Hewan apa itu, dan mengapa dekat dengan ikan?

    ??? success "Lihat jawaban"
        `seasnake` (ular laut). Di data ini nilainya mirip ikan: hidup di air (`aquatic` = 1), bergigi (`toothed` = 1), dan `breathes` = 0.

4. Mengapa panah `feathers` panjang, sedangkan panah `domestic` pendek?

    ??? success "Lihat jawaban"
        Semua burung di data ini bernilai 1 dan hewan lain bernilai 0, jadi `feathers` sangat membedakan. Hewan peliharaan (`domestic`) ada di beberapa jenis, jadi kurang membantu.

## Ringkasan

- Proyeksi meringkas banyak kolom menjadi satu gambar, tetapi sebagian informasi hilang.
- Titik yang berdekatan cenderung mirip, dan arah panah menunjukkan kolom yang nilainya besar.
- **FreeViz** mencari panah yang paling memisahkan kelompok target.
- Bandingkan beberapa proyeksi, dan periksa titik yang terpencil.

Unduh berkas ini, lalu buka di Orange lewat **File > Open** untuk mencocokkan hasil Anda. Hasil optimasi **FreeViz** tidak ikut tersimpan, jadi klik **Start** lagi.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-14-data-multidimensi.ows){ .md-button .md-button--primary download="bab-14-data-multidimensi.ows" }

**Bab berikutnya:** [Bab 15: Eksplorasi Interaktif](bab-15-eksplorasi-interaktif.md).
