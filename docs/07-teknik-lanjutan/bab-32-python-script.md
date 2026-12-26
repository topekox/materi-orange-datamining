# Bab 32: Python Script

**Tingkat:** Mahir · **Prasyarat:** [Bab 31](bab-31-penyetelan-dan-kalibrasi.md) dan dasar Python (variabel, `for`, `if`) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Widget Orange mencakup banyak kebutuhan, tetapi tidak semuanya. Di Bab 31, **Parameter Fitter** hanya bisa menyetel dua jenis model. Dengan **Python Script**, Anda menulis sendiri langkah yang belum ada widgetnya, lalu menyambungkannya ke widget lain.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- membaca data dari workflow di dalam skrip
- memilih baris dan membuat kolom baru dengan Python
- mencari pengaturan model terbaik dengan perulangan
- mengirim data atau model dari skrip ke widget lain

## Konsep singkat

Skrip berkomunikasi dengan workflow lewat nama variabel khusus:

| Masuk | Keluar | Isi |
|---|---|---|
| `in_data` | `out_data` | Tabel data |
| `in_learner` | `out_learner` | Model yang **belum** dilatih |
| `in_classifier` | `out_classifier` | Model yang **sudah** dilatih |
| `in_object` | `out_object` | Objek Python lainnya |

Polanya selalu sama: baca `in_data`, olah, lalu simpan hasilnya di `out_data`. Widget berikutnya menerima isi `out_data`.

## Dataset

Bab ini memakai `heart_disease`, dataset bawaan Orange: 303 pasien dengan 13 fitur. Targetnya `diameter narrowing` (`1` berarti ada penyempitan pembuluh). Kolom yang dipakai: `age` (usia) dan `max HR` (detak jantung tertinggi saat tes).

## Langkah praktik

### A. Mengenal widget

1. Tambahkan **File** bernama `Jantung` dan pilih `heart_disease`. Tambahkan **Python Script** bernama `Lihat Data`, lalu buka.

    <figure markdown="span">
      [![Widget Python Script dengan Library, Editor, dan Console](../assets/images/bab-32/01-python-script.png)](../assets/images/bab-32/01-python-script.png)
      <figcaption>Gambar 32.1. Bagian-bagian widget Python Script</figcaption>
    </figure>

    - **Editor:** tempat menulis skrip. Skrip contoh sudah terisi.
    - **Console:** tempat hasil `print` dan pesan kesalahan muncul.
    - **Library:** daftar skrip yang disimpan.
    - **Run:** menjalankan skrip.

2. Hubungkan `Jantung` ke `Lihat Data`. Klik **+** di **Library** untuk membuat skrip baru, lalu ganti isi **Editor** dengan kode ini. Klik **Update** untuk menyimpannya, kemudian **Run**.

    ```python
    print("Baris:", len(in_data))
    print("Target:", in_data.domain.class_var)

    for kolom in in_data.domain.attributes[:4]:
        print("-", kolom.name)
    ```

    <figure markdown="span">
      [![Skrip Lihat Data menampilkan 303 baris dan empat nama kolom](../assets/images/bab-32/02-lihat-data.png)](../assets/images/bab-32/02-lihat-data.png)
      <figcaption>Gambar 32.2. Mengenal data lewat skrip</figcaption>
    </figure>

    `in_data.domain` berisi keterangan kolom: `attributes` untuk fitur dan `class_var` untuk target. Klik dua kali nama skrip di **Library** jika ingin menggantinya.

!!! warning "Skrip berjalan otomatis"
    Skrip juga berjalan sendiri setiap kali data masuk berubah, termasuk saat berkas workflow dibuka. Skrip Python bisa melakukan apa saja di komputer Anda, jadi **buka workflow berisi Python Script hanya dari sumber yang Anda percaya**.

### B. Memilih baris

1. Tambahkan **Python Script** bernama `Pilih Baris` dan hubungkan `Jantung` ke sana. Isi dengan kode ini, lalu klik **Run**.

    ```python
    umur = in_data.get_column("age")
    out_data = in_data[umur >= 60]

    print("Semua:", len(in_data))
    print("60 ke atas:", len(out_data))
    ```

    <figure markdown="span">
      [![Skrip Pilih Baris: 91 dari 303 pasien berusia 60 ke atas](../assets/images/bab-32/03-pilih-baris.png)](../assets/images/bab-32/03-pilih-baris.png)
      <figcaption>Gambar 32.3. Memilih baris dengan syarat</figcaption>
    </figure>

    `get_column("age")` mengambil satu kolom sebagai deretan angka. `in_data[umur >= 60]` menyimpan baris yang memenuhi syarat saja.

2. Hubungkan `Pilih Baris` ke **Data Table**.

    <figure markdown="span">
      [![Data Table berisi 91 pasien](../assets/images/bab-32/04-data-table.png)](../assets/images/bab-32/04-data-table.png)
      <figcaption>Gambar 32.4. Hasil skrip di Data Table</figcaption>
    </figure>

    Isinya 91 pasien, sama dengan angka di **Console**.

### C. Membuat kolom baru

Detak jantung maksimum menurun seiring usia. Rumus perkiraan yang umum dipakai adalah 220 dikurangi usia. Kita hitung berapa persen dari perkiraan itu yang dicapai setiap pasien.

1. Tambahkan **Python Script** bernama `Tambah Kolom` dan hubungkan `Jantung` ke sana. Isi dengan kode ini, lalu klik **Run**.

    ```python
    from Orange.data import ContinuousVariable

    umur = in_data.get_column("age")
    detak = in_data.get_column("max HR")
    persen = detak / (220 - umur) * 100

    kolom = ContinuousVariable("persen HR", number_of_decimals=1)
    out_data = in_data.add_column(kolom, persen)
    print("Rata-rata:", round(persen.mean(), 1))
    ```

    <figure markdown="span">
      [![Skrip Tambah Kolom dengan rata-rata 90,3](../assets/images/bab-32/05-tambah-kolom.png)](../assets/images/bab-32/05-tambah-kolom.png)
      <figcaption>Gambar 32.5. Membuat kolom baru</figcaption>
    </figure>

    `ContinuousVariable` membuat kolom numerik baru, dan `add_column` menambahkannya ke tabel.

2. Hubungkan `Tambah Kolom` ke **Box Plot**. Pilih `persen HR` di **Variable** dan `diameter narrowing` di **Subgroups**.

    <figure markdown="span">
      [![Box Plot persen HR: rata-rata 85,4 untuk kelas 1 dan 94,6 untuk kelas 0](../assets/images/bab-32/06-box-plot.png)](../assets/images/bab-32/06-box-plot.png)
      <figcaption>Gambar 32.6. Kolom baru menurut diagnosis</figcaption>
    </figure>

    Pasien dengan penyempitan (`1`) rata-rata mencapai 85,4%, sedangkan yang tanpa penyempitan (`0`) 94,6%. Kolom buatan Anda membawa informasi yang berguna.

### D. Mencari pengaturan terbaik

1. Tambahkan **Python Script** bernama `Cari k` dan hubungkan `Jantung` ke sana. Isi dengan kode ini, lalu klik **Run**.

    ```python
    from Orange.classification import KNNLearner
    from Orange.evaluation import CrossValidation, AUC

    terbaik = 0
    for k in [1, 5, 11, 21, 31, 51]:
        model = KNNLearner(n_neighbors=k)
        hasil = CrossValidation(k=5)(in_data, [model])
        skor = AUC(hasil)[0]
        print("k =", k, " AUC =", round(skor, 3))
        if skor > terbaik:
            terbaik = skor
            out_learner = model
    ```

    <figure markdown="span">
      [![Skrip Cari k dengan AUC tertinggi 0,703 pada k = 21](../assets/images/bab-32/07-cari-k.png)](../assets/images/bab-32/07-cari-k.png)
      <figcaption>Gambar 32.7. Mencoba beberapa nilai k</figcaption>
    </figure>

    Skrip mencoba enam nilai k untuk **kNN** dan menilai masing-masing dengan 5-fold cross-validation. Yang terbaik k = 21 dengan AUC 0,703. Model itu disimpan di `out_learner`.

2. Hubungkan `Jantung` dan `Cari k` ke **Test and Score**. Garis dari `Cari k` awalnya menghubungkan **Data** ke **Test Data**, jadi perlu diganti. Klik dua kali garis itu, klik **Clear All**, tarik garis dari **Learner** ke **Learner**, lalu klik **OK**.

    <figure markdown="span">
      [![Edit Links: Learner terhubung ke Learner](../assets/images/bab-32/08-edit-links.png)](../assets/images/bab-32/08-edit-links.png)
      <figcaption>Gambar 32.8. Menghubungkan Learner ke Learner</figcaption>
    </figure>

3. Buka **Test and Score**.

    <figure markdown="span">
      [![Test and Score menilai knn dengan AUC 0,703](../assets/images/bab-32/09-test-and-score.png)](../assets/images/bab-32/09-test-and-score.png)
      <figcaption>Gambar 32.9. Model dari skrip dinilai di Orange</figcaption>
    </figure>

    AUC-nya 0,703, sama dengan hitungan skrip. Model buatan skrip bisa dipakai seperti model dari widget biasa.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-32/10-kanvas-akhir.png)](../assets/images/bab-32/10-kanvas-akhir.png)
  <figcaption>Gambar 32.10. Workflow akhir</figcaption>
</figure>

## Membaca hasil

- **k = 21, 31, dan 51 hampir sama** (0,703; 0,694; 0,702). Jangan terlalu percaya pada selisih sekecil itu.
- **Skor terbaik sedikit terlalu optimistis**, karena data yang sama dipakai untuk memilih k dan menilainya. Untuk penilaian akhir, sisihkan data uji terpisah.
- **kNN bukan pilihan terbaik di data ini.** Di Bab 30, **Logistic Regression** mencapai 0,910. Menyetel model yang kurang cocok tidak selalu cukup.

**Kapan memakai Python Script?** Jika widget biasa bisa melakukannya, pakai widget itu. Memilih baris lebih mudah dengan **Select Rows**, dan kolom baru dengan **Formula**. Pakai skrip untuk perulangan, rumus rumit, atau hal yang belum ada widgetnya.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| `NameError: name 'in_dat' is not defined` | Salah ketik nama variabel | Baca baris terakhir pesan. Python sering memberi saran nama yang benar |
| `ValueError: 'umur' is not in domain` | Nama kolom tidak ada | Pakai nama persis seperti di data, misalnya `"age"` |
| `'data' has to be an instance of 'Table'` | `out_data` bukan tabel, misalnya hanya satu kolom | Isi `out_data` dengan tabel, misalnya `in_data[...]` |
| Widget berikutnya masih menerima hasil lama | Baris `out_data` dihapus, tetapi nilainya masih tersimpan | Tulis `out_data = None`, lalu klik **Run** |
| **Test and Score** kosong | Garisnya **Data** ke **Test Data** | Ubah menjadi **Learner** ke **Learner** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Ubah skrip `Pilih Baris` supaya memilih pasien dengan `cholesterol` di atas 300. Berapa jumlahnya?

    ??? success "Lihat jawaban"
        44 pasien.

        ```python
        kolesterol = in_data.get_column("cholesterol")
        out_data = in_data[kolesterol > 300]
        print(len(out_data))
        ```

2. Tambahkan syarat: usianya juga 60 ke atas. Berapa yang tersisa?

    ??? success "Lihat jawaban"
        19 pasien. Gabungkan syarat dengan `&`, dan beri tanda kurung pada setiap syarat.

        ```python
        umur = in_data.get_column("age")
        kolesterol = in_data.get_column("cholesterol")
        out_data = in_data[(umur >= 60) & (kolesterol > 300)]
        print(len(out_data))
        ```

3. Ubah skrip `Cari k` untuk mencari kedalaman terbaik **Tree**. Coba 1, 2, 3, 5, dan 10.

    ??? success "Lihat jawaban"
        Kedalaman 2 paling baik dengan AUC 0,827. Setelah itu skornya turun: 0,816 (3), 0,779 (5), dan 0,727 (10). Pohon yang terlalu dalam mengalami overfitting.

        ```python
        from Orange.classification import TreeLearner
        from Orange.evaluation import CrossValidation, AUC

        for d in [1, 2, 3, 5, 10]:
            model = TreeLearner(max_depth=d)
            hasil = CrossValidation(k=5)(in_data, [model])
            print(d, round(AUC(hasil)[0], 3))
        ```

## Ringkasan

- Skrip membaca `in_data` dan mengirim hasil lewat `out_data` atau `out_learner`.
- `get_column` mengambil kolom, `in_data[syarat]` memilih baris, dan `add_column` menambah kolom.
- Perulangan `for` bisa menyetel model apa pun.
- Periksa **Console** jika hasilnya tidak sesuai harapan.
- Buka workflow berisi skrip hanya dari sumber tepercaya.

Untuk mencocokkan hasil, buka berkas workflow berikut di Orange lewat **File > Open**. Keempat skrip di atas akan langsung berjalan.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-32-python-script.ows){ .md-button .md-button--primary download="bab-32-python-script.ows" }

**Bab berikutnya:** [Bab 33: Memasang Add-on dan Explain](../08-add-on/bab-33-addon-dan-explain.md).
