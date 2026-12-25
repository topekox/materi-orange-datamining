# Bab 4: Mengelola Workflow

**Tingkat:** Pemula · **Prasyarat:** [Bab 3](bab-03-workflow-pertama.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Workflow yang jalan belum tentu mudah dipahami, terutama saat dibuka lagi sebulan kemudian atau dibagikan ke orang lain. Di bab ini Anda merapikan workflow, memberinya catatan, mengatur aliran datanya, dan mengumpulkan hasilnya dalam sebuah laporan.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- merapikan letak widget dengan **Clean Up**
- menambahkan catatan teks, panah, judul, dan deskripsi
- menonaktifkan koneksi dan menahan aliran data dengan **Freeze**
- menyusun dan menyimpan laporan dengan **Report**
- membuka contoh workflow bawaan dan mencari bantuan

## Konsep singkat

| Istilah | Arti |
|---|---|
| **Anotasi** | Catatan teks atau panah di kanvas. Anotasi hanya untuk dibaca dan tidak memengaruhi data |
| **Workflow Info** | Judul dan deskripsi yang tersimpan di dalam berkas `.ows` |
| **Freeze** | Menahan semua pengiriman data baru di workflow |
| **Report** | Jendela yang mengumpulkan grafik dan tabel dari berbagai widget, lengkap dengan komentar |

Workflow dan laporan punya kegunaan berbeda. **Workflow** (`.ows`) menyimpan langkah kerja sehingga analisis bisa dijalankan lagi. **Laporan** menyimpan hasil pada satu saat, sehingga bisa dibaca orang yang tidak memakai Orange.

## Dataset

Bab ini memakai dua dataset bawaan Orange:

- **Iris** (`iris.tab`): 150 bunga, empat ukuran dalam sentimeter, dan target **iris** berisi tiga spesies. Ini data utama, sama seperti di Bab 3.
- **Zoo** (`zoo.tab`): 101 hewan. Hanya dipakai sebentar di bagian D, untuk melihat apa yang terjadi saat data diganti.

## Langkah praktik

### A. Menyiapkan dan merapikan workflow

1. Buat workflow baru lewat **File > New**. Tambahkan **File**, **Scatter Plot**, **Distributions**, dan **Data Table**. Letaknya tidak perlu rapi.

    **Distributions** ada di kategori **Visualize**. Widget ini menampilkan sebaran nilai satu kolom.

2. Hubungkan **File** ke **Scatter Plot**, **File** ke **Distributions**, lalu **Scatter Plot** ke **Data Table**. Pastikan widget **File** memuat `iris.tab`.

    <figure markdown="span">
      [![Kanvas dengan empat widget yang letaknya belum sejajar](../assets/images/bab-04/01-kanvas-berantakan.png)](../assets/images/bab-04/01-kanvas-berantakan.png)
      <figcaption>Gambar 4.1. Workflow sebelum dirapikan</figcaption>
    </figure>

    Garis ke **Data Table** putus-putus karena belum ada titik yang dipilih di **Scatter Plot**.

3. Klik **Clean Up** (ikon pagar) di toolbar bawah, atau tekan ++shift+a++. Widget berpindah ke posisi yang sejajar.

    <figure markdown="span">
      [![Kanvas yang sama dengan widget yang sudah sejajar](../assets/images/bab-04/02-setelah-clean-up.png)](../assets/images/bab-04/02-setelah-clean-up.png)
      <figcaption>Gambar 4.2. Workflow setelah Clean Up</figcaption>
    </figure>

    !!! tip "Hasilnya kurang cocok?"
        Pilih **Edit > Undo** untuk mengembalikan letak semula. Anda juga tetap bisa menggeser widget satu per satu.

### B. Memberi catatan di kanvas

1. Klik **Text** (ikon huruf T) di toolbar bawah. Seret di area kosong di atas **File** untuk membuat kotak, lalu ketik `Data 150 bunga iris`.

    <figure markdown="span">
      [![Kotak teks berisi Data 150 bunga iris yang sedang disunting di atas widget File](../assets/images/bab-04/03-menulis-catatan.png)](../assets/images/bab-04/03-menulis-catatan.png)
      <figcaption>Gambar 4.3. Menulis catatan teks di kanvas</figcaption>
    </figure>

2. Klik area kosong di kanvas untuk selesai mengetik.

3. Klik **Arrow** (ikon panah) di toolbar bawah. Seret dari bawah catatan ke arah widget **File**. Kepala panah muncul di titik tempat Anda melepas tombol mouse.

    <figure markdown="span">
      [![Catatan Data 150 bunga iris dengan panah merah menuju widget File](../assets/images/bab-04/04-catatan-dan-panah.png)](../assets/images/bab-04/04-catatan-dan-panah.png)
      <figcaption>Gambar 4.4. Catatan dengan panah ke widget File</figcaption>
    </figure>

!!! warning "Rapikan dulu, baru beri catatan"
    **Clean Up** hanya memindahkan widget. Catatan dan panah tetap di tempatnya, sehingga bisa tidak lagi menunjuk ke widget yang benar.

### C. Mengisi judul dan deskripsi

1. Klik **Workflow Info** (ikon paling kiri) di toolbar bawah, atau pilih **File > Workflow Info**.

2. Isi **Title** dengan `Eksplorasi Bunga Iris`. Di **Description**, tulis tujuan dan sumber datanya, lalu klik **OK**.

    <figure markdown="span">
      [![Dialog Workflow Info dengan judul Eksplorasi Bunga Iris dan deskripsinya](../assets/images/bab-04/05-workflow-info.png)](../assets/images/bab-04/05-workflow-info.png)
      <figcaption>Gambar 4.5. Mengisi judul dan deskripsi workflow</figcaption>
    </figure>

    Judul ini berbeda dari nama berkas. Judul bilah jendela tetap **Untitled** sampai workflow disimpan.

3. Simpan dengan **File > Save** dan beri nama, misalnya `bab-04-mengelola-workflow.ows`. Catatan, panah, judul, dan deskripsi ikut tersimpan.

### D. Mengatur aliran data

Secara bawaan, setiap perubahan langsung diteruskan ke widget berikutnya. Ada dua cara menahannya: pada **satu koneksi**, atau pada **seluruh workflow**.

**Menonaktifkan satu koneksi**

1. Klik kanan garis dari **File** ke **Distributions**. Menu koneksi muncul, dan **Enabled** tercentang.

    <figure markdown="span">
      [![Menu koneksi berisi Enabled yang tercentang, Insert Widget, Remove, dan Reset Signals](../assets/images/bab-04/06-menu-koneksi.png)](../assets/images/bab-04/06-menu-koneksi.png)
      <figcaption>Gambar 4.6. Menu yang muncul saat garis koneksi diklik kanan</figcaption>
    </figure>

2. Pilih **Enabled** untuk menghilangkan centangnya. Garisnya kini terputus di tengah.

    <figure markdown="span">
      [![Garis dari File ke Distributions terputus di tengah](../assets/images/bab-04/07-koneksi-nonaktif.png)](../assets/images/bab-04/07-koneksi-nonaktif.png)
      <figcaption>Gambar 4.7. Koneksi ke Distributions dinonaktifkan</figcaption>
    </figure>

    **Distributions** tidak menjadi kosong. Widget ini tetap memakai data terakhir yang diterimanya, tetapi tidak menerima data baru.

3. Klik kanan garis yang sama dan pilih **Enabled** lagi. Koneksi tersambung kembali dan data terbaru langsung dikirim.

    Jangan tertukar dengan **Remove** di menu yang sama. **Remove** menghapus garisnya.

**Menahan seluruh workflow**

1. Klik **Freeze** (ikon jeda) di toolbar bawah, atau tekan ++shift+f++. Tombolnya berubah oranye.

2. Buka widget **File** dan ganti datanya menjadi `zoo.tab`. Lihat kanvasnya: titik merah muncul di ujung koneksi, tanda ada data yang menunggu dikirim.

    <figure markdown="span">
      [![Tombol Freeze berwarna oranye dan titik merah di ujung koneksi dari File](../assets/images/bab-04/08-freeze.png)](../assets/images/bab-04/08-freeze.png)
      <figcaption>Gambar 4.8. Freeze aktif, data baru masih tertahan</figcaption>
    </figure>

    **Distributions** masih memakai 150 baris Iris, padahal **File** sudah memuat Zoo.

3. Klik **Freeze** sekali lagi. Data yang tertahan terkirim, dan **Distributions** kini menerima 101 baris Zoo.

4. Kembalikan widget **File** ke `iris.tab` sebelum melanjutkan.

!!! info "Kapan Freeze berguna?"
    Saat datanya besar atau modelnya lama dihitung. Aktifkan **Freeze**, ubah semua pengaturan yang perlu, lalu matikan supaya Orange menghitung setelah semuanya siap. Untuk membuka berkas dalam keadaan tertahan, pakai **File > Open and Freeze**.

### E. Menyusun laporan

1. Klik dua kali **Scatter Plot**. Pilih **petal length** untuk **Axis x** dan **petal width** untuk **Axis y**.

2. Klik tombol laporan di baris bawah jendela. Keterangannya saat ditunjuk adalah **Create and display a report**.

    <figure markdown="span">
      [![Jendela Scatter Plot dengan kotak merah pada tombol laporan di baris bawah](../assets/images/bab-04/09-tombol-laporan.png)](../assets/images/bab-04/09-tombol-laporan.png)
      <figcaption>Gambar 4.9. Tombol laporan di jendela Scatter Plot</figcaption>
    </figure>

    Jendela **Report** terbuka dan berisi grafik tersebut.

3. Klik dua kali **Distributions**, pilih **petal length** di daftar **Variable**, lalu klik tombol laporannya. Laporan kini berisi dua item.

    <figure markdown="span">
      [![Jendela Report berisi dua item dengan grafik Distributions](../assets/images/bab-04/10-jendela-report.png)](../assets/images/bab-04/10-jendela-report.png)
      <figcaption>Gambar 4.10. Laporan berisi dua item</figcaption>
    </figure>

    Daftar di kiri menunjukkan isi laporan. Klik salah satu item untuk melompat ke hasilnya. Untuk menghapusnya, arahkan mouse ke item itu dan klik ikon **Remove**.

4. Gulir ke bawah grafik **Distributions**. Klik kotak **Write a comment...** dan ketik kesimpulan singkat.

    <figure markdown="span">
      [![Kotak komentar di bawah grafik berisi Setosa: petal length di bawah 2 cm.](../assets/images/bab-04/11-komentar-laporan.png)](../assets/images/bab-04/11-komentar-laporan.png)
      <figcaption>Gambar 4.11. Menulis komentar di bawah grafik</figcaption>
    </figure>

5. Klik **Save** di jendela **Report** dan pilih formatnya:

    | Format | Kegunaan |
    |---|---|
    | **HTML** (`.html`) | Dibaca di browser |
    | **PDF** (`.pdf`) | Dicetak atau dikirim |
    | **Report** (`.report`) | Dibuka lagi di Orange lewat **File > Open Report...** |

Jendela **Report** yang tertutup bisa ditampilkan lagi lewat **View > Show report** (++shift+r++).

!!! note "Tombol Back to Last Scheme"
    Setiap item laporan menyimpan workflow saat item itu dibuat. Klik ikon **Open Scheme** pada item untuk memuat workflow tersebut ke kanvas. **Back to Last Scheme** mengembalikan workflow yang Anda ubah sebelum itu. Simpan dulu workflow Anda, karena riwayat **Undo** ikut terhapus.

### F. Belajar dari contoh workflow

1. Pilih **Help > Example Workflows**, lalu klik salah satu gambar kecil di bagian bawah. Deskripsi dan pratinjaunya tampil di atas.

    <figure markdown="span">
      [![Dialog Example Workflows dengan contoh Interactive Visualizations terpilih](../assets/images/bab-04/12-example-workflows.png)](../assets/images/bab-04/12-example-workflows.png)
      <figcaption>Gambar 4.12. Memilih contoh workflow</figcaption>
    </figure>

2. Klik **Open**. Jika kanvas Anda sudah berisi workflow, contoh terbuka di jendela baru dan pekerjaan Anda tidak tertimpa.

Tersedia sembilan contoh. Untuk tahap ini, mulailah dari **File and Data Table** dan **Interactive Visualizations**.

### G. Mencari bantuan

1. Klik **Show Help** (ikon tanda tanya) di toolbar bawah sampai berwarna oranye, lalu klik widget **Scatter Plot** di kanvas. Penjelasan singkatnya muncul di kiri bawah.

    <figure markdown="span">
      [![Panel bantuan di kiri bawah menjelaskan widget Scatter Plot](../assets/images/bab-04/13-panel-bantuan.png)](../assets/images/bab-04/13-panel-bantuan.png)
      <figcaption>Gambar 4.13. Penjelasan singkat Scatter Plot di panel bantuan</figcaption>
    </figure>

2. Untuk penjelasan lengkap, pilih widgetnya lalu tekan ++f1++, atau klik ikon tanda tanya di baris bawah jendela widget. Halaman dokumentasinya terbuka di browser. Langkah ini membutuhkan internet, dan isinya berbahasa Inggris.

## Membaca hasil

Laporan yang Anda susun menjawab satu pertanyaan: apakah ukuran mahkota bisa membedakan spesies iris?

- **Scatter Plot:** titik *Iris-setosa* berkumpul sendiri di kiri bawah. Dua spesies lain berdekatan.
- **Distributions:** setiap kelompok batang mewakili rentang 2 cm, sesuai **Bin width** 2.

| Petal length | *Iris-setosa* | *Iris-versicolor* | *Iris-virginica* |
|---|---:|---:|---:|
| 0 sampai kurang dari 2 cm | 50 | 0 | 0 |
| 2 sampai kurang dari 4 cm | 0 | 11 | 0 |
| 4 sampai kurang dari 6 cm | 0 | 39 | 39 |
| 6 sampai kurang dari 8 cm | 0 | 0 | 11 |

Semua *Iris-setosa* berada di bawah 2 cm, dan tidak ada spesies lain di rentang itu. Inilah dasar komentar pada Gambar 4.11. Pada rentang 4 sampai 6 cm, dua spesies lain sama banyak, sehingga **petal length** dengan rentang selebar ini belum cukup untuk membedakannya.

Komentar laporan yang baik menyebut temuan dan angkanya, bukan hanya nama grafiknya.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Panah menunjuk ke tempat yang salah | **Clean Up** dijalankan setelah catatan dibuat | Geser catatannya, atau pilih **Edit > Undo** |
| Hasil tidak berubah walau data diganti | **Freeze** aktif, atau koneksinya nonaktif | Periksa tombol **Freeze** dan garis yang terputus |
| Grafik di laporan masih yang lama | Item laporan tidak ikut diperbarui | Klik tombol laporan lagi, lalu hapus item lama |
| Workflow berubah setelah membuka laporan | Ikon **Open Scheme** terklik | Klik **Back to Last Scheme** |
| Muncul pesan **No help found** | Indeks dokumentasi belum selesai diunduh, atau tidak ada internet | Periksa internet, tunggu sebentar, lalu coba lagi |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Nonaktifkan koneksi dari **File** ke **Distributions**, lalu ganti data di **File** menjadi `zoo.tab`. Berapa baris yang dipakai **Distributions** dan **Scatter Plot**?

    ??? success "Lihat jawaban"
        **Distributions** tetap memakai 150 baris Iris karena koneksinya nonaktif. **Scatter Plot** menerima 101 baris Zoo karena koneksinya masih aktif. Setelah koneksi diaktifkan lagi, **Distributions** juga menerima 101 baris.

2. Apa beda menonaktifkan koneksi dan memakai **Freeze**?

    ??? success "Lihat jawaban"
        Menonaktifkan koneksi hanya menahan data pada satu garis. **Freeze** menahan pengiriman data di seluruh workflow.

3. Rekan Anda tidak memasang Orange, tetapi ingin membaca hasil analisis Anda. Berkas apa yang Anda kirim?

    ??? success "Lihat jawaban"
        Laporan berformat **HTML** atau **PDF**. Berkas `.ows` dan `.report` memerlukan Orange untuk dibuka.

4. Kembalikan data ke `iris.tab`. Dari grafik **Distributions** untuk **petal length** dengan **Bin width** 2, berapa bunga yang panjang mahkotanya 6 cm atau lebih, dan apa spesiesnya?

    ??? success "Lihat jawaban"
        Ada 11 bunga, semuanya *Iris-virginica*.

## Ringkasan

- **Clean Up** merapikan widget. Jalankan sebelum menambahkan catatan.
- Catatan, panah, dan **Workflow Info** menjelaskan maksud workflow tanpa mengubah data.
- Koneksi nonaktif menahan satu jalur, sedangkan **Freeze** menahan seluruh workflow.
- **Report** mengumpulkan hasil dan komentar, lalu menyimpannya sebagai HTML, PDF, atau `.report`.
- **Example Workflows** dan ++f1++ adalah tempat pertama untuk belajar mandiri.

Buka berkas ini di Orange lewat **File > Open** untuk mencocokkan hasil Anda.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-04-mengelola-workflow.ows){ .md-button .md-button--primary download="bab-04-mengelola-workflow.ows" }

**Bab berikutnya:** [Bab 5: Memuat Data](../02-data/bab-05-memuat-data.md).
