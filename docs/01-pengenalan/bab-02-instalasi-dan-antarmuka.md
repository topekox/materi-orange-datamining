# Bab 2: Instalasi dan Antarmuka

**Tingkat:** Pemula · **Prasyarat:** [Bab 1](bab-01-pengenalan-data-mining.md) disarankan · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Di bab ini Anda memasang Orange, lalu mengenal setiap bagian layarnya: toolbox, kanvas, toolbar, jendela widget, menu, dan pengaturan.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- memilih pemasang Orange yang sesuai dan memeriksa versinya
- menyebutkan bagian-bagian jendela utama
- mencari widget dengan tiga cara
- membaca jendela widget dan tanda kesalahan
- menemukan pengaturan dan daftar add-on

## Konsep singkat

Layar Orange bekerja seperti meja kerja. **Toolbox** adalah laci peralatan, **widget** adalah alatnya, dan **kanvas** adalah meja tempat alat itu disusun. Susunan alat yang saling terhubung disebut **workflow** dan disimpan sebagai berkas `.ows`.

## Dataset

Kita memakai **Iris**, yaitu data 150 bunga yang sudah tersedia di Orange, hanya untuk mencoba antarmuka. Isinya dijelaskan lengkap di [Bab 3](bab-03-workflow-pertama.md#dataset).

## Langkah praktik

### A. Memasang Orange

1. Buka halaman unduhan resmi: [orangedatamining.com/download](https://orangedatamining.com/download/). Hindari situs lain agar berkasnya terjamin asli.

2. Ikuti petunjuk sesuai sistem operasi Anda.

    === "Windows"

        1. Unduh **Standalone installer**, misalnya `Orange3-3.41.0-x86_64.exe`.
        2. Klik dua kali berkas itu dan ikuti petunjuknya. Menurut situs resminya, pemasang ini bisa dipakai tanpa hak administrator.
        3. Buka Orange dari menu Start.

        Tidak ingin memasang apa pun? Unduh **Portable Orange** (`.zip`), ekstrak, lalu buka pintasan di dalam foldernya.

    === "macOS"

        1. Klik logo Apple di kiri atas, pilih **About This Mac**, lalu lihat **Chip** atau **Processor**.
        2. Jika tertulis **Apple**, unduh **Orange for Apple silicon**. Jika tertulis **Intel**, unduh **Orange for Intel**.
        3. Buka berkas `.dmg`, lalu seret ikon Orange ke folder **Applications**.
        4. Buka Orange dari folder **Applications**.

    === "Lainnya"

        Orange juga bisa dipasang lewat Anaconda atau pip, termasuk di Linux. Perintahnya tersedia di halaman unduhan resmi pada bagian **Other platforms**. Cara ini cocok jika Anda sudah terbiasa dengan terminal.

    !!! warning "Orange tidak mau terbuka di Windows?"
        Menurut situs resminya, **Smart App Control** di Windows bisa memblokir Orange. Baca dulu penjelasan di halaman unduhan. Fitur itu melindungi komputer Anda, jadi pertimbangkan baik-baik sebelum mematikannya.

### B. Membuka Orange dan memeriksa versi

1. Buka Orange. Jendela **Welcome to Orange** akan muncul.

    <figure markdown="span">
      [![Jendela Welcome to Orange dengan tombol New, Open, Recent, Video Tutorials, Get Started, Examples, dan Documentation](../assets/images/bab-02/01-jendela-selamat-datang.png)](../assets/images/bab-02/01-jendela-selamat-datang.png)
      <figcaption>Gambar 2.1. Jendela selamat datang</figcaption>
    </figure>

    | Tombol | Kegunaan |
    |---|---|
    | **New** | Membuat workflow kosong |
    | **Open** | Membuka berkas `.ows` |
    | **Recent** | Membuka workflow yang terakhir dipakai |
    | **Video Tutorials**, **Get Started**, **Documentation** | Membuka bahan belajar resmi di internet |
    | **Examples** | Membuka contoh workflow bawaan |

    Hilangkan centang **Show at startup** jika Anda tidak ingin jendela ini muncul setiap kali.

2. Klik **New** untuk masuk ke jendela utama.

3. Periksa versinya. Di macOS, buka menu **Orange > About**. Di Windows, buka **Help > About**.

    <figure markdown="span">
      [![Jendela About Orange yang menampilkan Version 3.41.0](../assets/images/bab-02/02-versi-orange.png)](../assets/images/bab-02/02-versi-orange.png)
      <figcaption>Gambar 2.2. Memeriksa versi Orange</figcaption>
    </figure>

    Materi ini memakai versi 3.41.0. Pada versi lain, letak atau nama beberapa tombol bisa sedikit berbeda. Klik **Close** untuk menutup.

### C. Mengenal jendela utama

1. Perhatikan lima bagian yang diberi nomor.

    <figure markdown="span">
      [![Jendela utama Orange dengan nomor 1 kotak pencarian, 2 toolbox, 3 panel deskripsi, 4 toolbar, dan 5 kanvas](../assets/images/bab-02/03-jendela-utama.png)](../assets/images/bab-02/03-jendela-utama.png)
      <figcaption>Gambar 2.3. Lima bagian jendela utama</figcaption>
    </figure>

    | No. | Bagian | Kegunaan |
    |---|---|---|
    | 1 | **Filter** | Mencari widget berdasarkan nama |
    | 2 | **Toolbox** | Daftar widget dalam enam kategori |
    | 3 | **Panel deskripsi** | Penjelasan singkat widget yang ditunjuk |
    | 4 | **Toolbar** | Tombol cepat untuk kanvas |
    | 5 | **Kanvas** | Tempat menyusun workflow |

2. Perhatikan toolbar di kiri bawah.

    <figure markdown="span">
      [![Enam tombol toolbar: Workflow Info, Clean Up, Text, Arrow, Freeze, dan Show Help](../assets/images/bab-02/04-toolbar.png)](../assets/images/bab-02/04-toolbar.png)
      <figcaption>Gambar 2.4. Enam tombol di toolbar</figcaption>
    </figure>

    Dari kiri ke kanan:

    | Tombol | Kegunaan |
    |---|---|
    | **Workflow Info** | Memberi judul dan keterangan pada workflow |
    | **Clean Up** | Merapikan letak widget |
    | **Text** | Menambahkan catatan teks di kanvas |
    | **Arrow** | Menambahkan panah penunjuk |
    | **Freeze** | Menjeda pengiriman data antar-widget |
    | **Show Help** | Menampilkan atau menyembunyikan panel deskripsi |

    Tombol berwarna oranye berarti sedang aktif.

    !!! tip "Widget tidak bereaksi?"
        Periksa tombol **Freeze**. Selama aktif, data tidak dikirim ke widget berikutnya.

### D. Menemukan widget

1. **Lewat kategori.** Klik nama kategori untuk membuka atau menutupnya. Berikut kategori **Visualize**:

    <figure markdown="span">
      [![Kategori Visualize terbuka dengan widget seperti Box Plot, Scatter Plot, dan Heat Map](../assets/images/bab-02/05-kategori-visualize.png)](../assets/images/bab-02/05-kategori-visualize.png)
      <figcaption>Gambar 2.5. Isi kategori Visualize</figcaption>
    </figure>

    | Kategori | Isinya | Contoh |
    |---|---|---|
    | **Data** | Memuat, melihat, dan menyimpan data | **File**, **Data Table** |
    | **Transform** | Mengubah dan menggabungkan data | **Select Columns**, **Merge Data** |
    | **Visualize** | Membuat grafik | **Scatter Plot**, **Box Plot** |
    | **Model** | Membuat model prediksi | **Tree**, **Linear Regression** |
    | **Evaluate** | Menguji model | **Test and Score**, **Confusion Matrix** |
    | **Unsupervised** | Mencari pola tanpa target | **k-Means**, **PCA** |

    Warna kategori sama dengan warna widget di kanvas, sehingga jenis widget mudah dikenali.

2. **Lewat pencarian.** Ketik `tree` di kotak **Filter**. Hanya widget yang cocok yang ditampilkan.

    <figure markdown="span">
      [![Hasil pencarian tree: Tree Viewer, Pythagorean Tree, Tree, dan Gradient Boosting](../assets/images/bab-02/06-pencarian-widget.png)](../assets/images/bab-02/06-pencarian-widget.png)
      <figcaption>Gambar 2.6. Mencari widget dengan kata tree</figcaption>
    </figure>

    Klik tanda silang di kotak pencarian untuk menampilkan semua widget lagi.

3. **Lewat menu cepat.** Klik dua kali area kosong di kanvas. Klik kanan atau tombol ++space++ juga bisa dipakai.

    <figure markdown="span">
      [![Menu cepat dengan kotak Search for a widget dan daftar widget](../assets/images/bab-02/07-menu-cepat.png)](../assets/images/bab-02/07-menu-cepat.png)
      <figcaption>Gambar 2.7. Menu cepat di kanvas</figcaption>
    </figure>

    Ketik nama widget, lalu tekan ++enter++. Ini cara tercepat setelah Anda hafal beberapa nama widget. Tekan ++esc++ untuk menutupnya.

### E. Menyusun widget dan membaca jendelanya

1. Tambahkan **File** dan **Distributions** ke kanvas. Hubungkan keduanya dengan menyeret dari sisi kanan **File** ke sisi kiri **Distributions**.

2. Tambahkan **Linear Regression**, lalu hubungkan **File** ke widget itu juga. Tanda merah akan muncul.

    <figure markdown="span">
      [![File terhubung ke Distributions dan Linear Regression, dengan tanda seru merah di atas Linear Regression](../assets/images/bab-02/08-tanda-kesalahan.png)](../assets/images/bab-02/08-tanda-kesalahan.png)
      <figcaption>Gambar 2.8. Tanda merah menunjukkan widget yang bermasalah</figcaption>
    </figure>

    | Tanda di kanvas | Artinya |
    |---|---|
    | Garis putus-putus di sisi widget | Masukan atau keluaran belum terhubung |
    | Garis utuh di sisi widget | Sudah terhubung |
    | Tanda seru merah | Ada kesalahan, widget tidak bisa bekerja |
    | Tanda kuning | Ada peringatan, hasilnya perlu diperiksa |

3. Klik dua kali **Linear Regression** dan lihat pesan di bagian bawah jendelanya.

    <figure markdown="span">
      [![Jendela Linear Regression dengan pesan kesalahan Numeric target variable di bagian bawah](../assets/images/bab-02/09-pesan-kesalahan.png)](../assets/images/bab-02/09-pesan-kesalahan.png)
      <figcaption>Gambar 2.9. Pesan kesalahan ada di bagian bawah jendela</figcaption>
    </figure>

    Pesan lengkapnya adalah **Numeric target variable expected.** Artinya, widget ini membutuhkan target berupa angka, sedangkan target Iris berupa kategori spesies. Seperti dibahas di Bab 1, target kategori adalah masalah klasifikasi, bukan regresi.

4. Tutup jendelanya. Klik **Linear Regression** di kanvas, lalu tekan ++backspace++ untuk menghapusnya. Salah hapus? Batalkan dengan **Edit > Undo**.

5. Klik dua kali **Distributions**. Pilih **petal length**, lalu geser **Bin width** sampai bernilai 1.

    <figure markdown="span">
      [![Jendela Distributions dengan pengaturan di kiri dan grafik batang panjang mahkota per spesies di kanan](../assets/images/bab-02/10-jendela-widget.png)](../assets/images/bab-02/10-jendela-widget.png)
      <figcaption>Gambar 2.10. Susunan umum jendela widget</figcaption>
    </figure>

    Kebanyakan jendela widget memiliki susunan yang sama:

    - **Kiri**: pengaturan. Tanda **>** di tengah dipakai untuk menyembunyikannya.
    - **Kanan**: hasil, berupa grafik atau tabel.
    - **Apply Automatically**: jika dicentang, perubahan langsung diterapkan.
    - **Baris bawah**: bantuan (**?**), simpan gambar, laporan, pengaturan tampilan, serta jumlah data yang masuk dan keluar.

    Angka **150** di sebelah ikon masuk berarti widget menerima 150 baris.

!!! note "Menutup jendela tidak menghapus widget"
    Jendela widget boleh ditutup kapan saja. Widget tetap ada di kanvas dan pengaturannya tersimpan. Untuk membukanya lagi, klik dua kali widgetnya.

### F. Mengenal menu

Di macOS, menu berada di bagian paling atas layar. Di Windows, menu berada di bagian atas jendela Orange.

| Menu | Isi yang sering dipakai | Pintasan |
|---|---|---|
| **File** | **New**, **Open**, **Save** | ++ctrl+n++, ++ctrl+o++, ++ctrl+s++ |
| **Edit** | **Undo**, **Duplicate**, **Select all** | ++ctrl+z++, ++ctrl+d++, ++ctrl+a++ |
| **View** | **Zoom in**, **Zoom out**, **Reset Zoom** | ++ctrl+plus++, ++ctrl+minus++, ++ctrl+0++ |
| **Widget** | **Rename**, **Remove**, **Help** | ++f2++, ++backspace++, ++f1++ |
| **Options** | **Add-ons...**, **Reset Widget Settings...** | - |
| **Help** | **Example Workflows**, **Documentation** | - |

Di macOS, pakai ++cmd++ sebagai pengganti ++ctrl++.

### G. Menyesuaikan pengaturan

1. Buka pengaturan. Di macOS, tekan ++cmd+comma++. Di Windows, pilih **Options > Settings**.

    <figure markdown="span">
      [![Jendela Preferences tab General berisi pilihan bahasa, menu cepat, layar pembuka, dan pembaruan](../assets/images/bab-02/11-pengaturan-umum.png)](../assets/images/bab-02/11-pengaturan-umum.png)
      <figcaption>Gambar 2.11. Pengaturan umum</figcaption>
    </figure>

    | Bagian | Saran untuk pemula |
    |---|---|
    | **Language** | Biarkan **English** agar sama dengan materi ini |
    | **Links** | Biarkan **Show channel names between widgets** dicentang supaya nama sinyal terlihat |
    | **Quick menu** | Biarkan bawaan |
    | **On startup** | Atur apakah layar pembuka ditampilkan |
    | **Updates** | Biarkan dicentang agar ada pemberitahuan versi baru |

2. Klik **Close** untuk menutup pengaturan.

### H. Melihat daftar add-on

1. Pilih **Options > Add-ons...**. Daftarnya diambil dari internet, jadi tunggu beberapa detik.

    <figure markdown="span">
      [![Jendela Installer berisi daftar add-on seperti Associate, Educational, Explain, dan Geo](../assets/images/bab-02/12-daftar-add-on.png)](../assets/images/bab-02/12-daftar-add-on.png)
      <figcaption>Gambar 2.12. Daftar add-on Orange</figcaption>
    </figure>

    **Add-on** adalah tambahan widget untuk kebutuhan khusus, misalnya teks, gambar, atau peta. Versi yang tampil di layar Anda bisa lebih baru.

2. Klik **Cancel**. Bab 1 sampai 32 tidak membutuhkan add-on. Pemasangannya dibahas di Bab 33.

## Membaca hasil

Dari percobaan tadi, dua hal penting sudah terlihat:

- **Grafik Distributions menunjukkan perbedaan spesies.** Semua 50 bunga setosa bermahkota pendek, antara 1 dan 2 cm. Mahkota virginica umumnya paling panjang.
- **Pesan kesalahan adalah petunjuk.** Tanda merah pada **Linear Regression** bukan kerusakan aplikasi, melainkan pemberitahuan bahwa datanya tidak cocok dengan metodenya.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Orange tidak terbuka di Mac | Salah memilih pemasang Apple silicon atau Intel | Periksa chip, lalu unduh yang sesuai |
| Toolbox hanya menampilkan sedikit widget | Kotak **Filter** masih berisi teks | Hapus teks pencarian |
| Toolbox mengecil menjadi deretan ikon | Panel sedang diciutkan | Pilih **View > Expand Tool Dock** |
| Panel deskripsi hilang | **Show Help** tidak aktif | Klik tombol **?** di toolbar |
| Data tidak mengalir | **Freeze** sedang aktif | Klik **Freeze** sekali lagi |
| Pengaturan widget kacau | Banyak pengaturan telah diubah | Pilih **Options > Reset Widget Settings...** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Ketik `cluster` di kotak **Filter**. Widget apa saja yang muncul?

    ??? success "Lihat jawaban"
        **Hierarchical Clustering**, **k-Means**, **Louvain Clustering**, dan **DBSCAN**. Semuanya berada di kategori **Unsupervised**. Pencarian juga memeriksa kata kunci, sehingga **k-Means** dan **DBSCAN** ikut muncul walaupun namanya tidak mengandung kata itu.

2. Di kategori mana Anda mencari widget untuk (a) membuat grafik, (b) menguji model, (c) menggabungkan dua tabel?

    ??? success "Lihat jawaban"
        (a) **Visualize**. (b) **Evaluate**. (c) **Transform**, dengan widget **Merge Data**.

3. Sebuah widget memiliki tanda seru merah. Apa langkah pertama Anda?

    ??? success "Lihat jawaban"
        Klik dua kali widget itu dan baca pesan di bagian bawah jendelanya. Pesan tersebut menjelaskan apa yang tidak sesuai.

4. Buka kembali **Distributions**, lalu pilih **sepal width**. Apakah spesies masih mudah dibedakan seperti pada **petal length**?

    ??? success "Lihat jawaban"
        Tidak. Batang ketiga spesies banyak berada pada rentang yang sama, sehingga lebar sepal saja kurang membantu membedakan spesies.

## Ringkasan

- Unduh Orange hanya dari situs resminya, dan pilih pemasang yang sesuai dengan komputer Anda.
- Jendela utama terdiri dari pencarian, toolbox, panel deskripsi, toolbar, dan kanvas.
- Widget dapat dicari lewat kategori, kotak **Filter**, atau menu cepat.
- Jendela widget umumnya berisi pengaturan di kiri, hasil di kanan, dan status di bawah.
- Tanda merah berarti ada kesalahan. Baca pesannya sebelum mencoba hal lain.

Buka berkas ini di Orange lewat **File > Open** untuk mencocokkan hasil Anda.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-02-mengenal-antarmuka.ows){ .md-button .md-button--primary download="bab-02-mengenal-antarmuka.ows" }

**Bab berikutnya:** [Bab 3: Workflow Pertama](bab-03-workflow-pertama.md).
