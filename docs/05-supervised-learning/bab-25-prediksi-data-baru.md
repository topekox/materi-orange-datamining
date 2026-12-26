# Bab 25: Prediksi Data Baru

**Tingkat:** Menengah · **Prasyarat:** [Bab 24](bab-24-evaluasi-model.md) · **Add-on:** tidak ada · **Versi yang dipakai:** Orange 3.41.0 di macOS

Model dibuat untuk dipakai pada data yang jawabannya **belum diketahui**. Bab ini menunjukkan cara memprediksi data baru, menyimpan model, dan memakainya lagi tanpa melatih ulang.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- membaca prediksi dan peluang di **Predictions**
- menyimpan model dengan **Save Model** dan memuatnya dengan **Load Model**
- memprediksi data baru yang tidak punya target
- menerapkan transformasi yang sama ke data baru dengan **Apply Domain**

## Konsep singkat

| Widget | Kegunaan |
|---|---|
| **Predictions** | Menampilkan tebakan model untuk setiap baris |
| **Save Model** | Menyimpan model terlatih ke berkas `.pkcls` |
| **Load Model** | Memuat kembali berkas itu |
| **Apply Domain** | Menerapkan transformasi dari satu data ke data lain |

**Test and Score** menerima *learner* dan melatihnya sendiri. **Predictions** menerima *model* yang sudah dilatih, jadi widget ini tidak melatih apa pun.

Data baru harus punya **nama kolom yang sama persis** dengan data latih. Orange mencocokkan kolom berdasarkan nama, bukan urutan.

!!! warning "Hanya buka model dari sumber tepercaya"
    Berkas `.pkcls` dapat menjalankan kode saat dimuat. Jangan membuka berkas model dari orang yang tidak Anda kenal.

## Dataset

| Dataset | Isi | Target |
|---|---|---|
| `heart_disease` (bawaan Orange) | 303 pasien, 13 fitur | `diameter narrowing` (`1` = sakit) |
| `pasien-baru.csv` | 8 pasien, 13 fitur yang sama, dan kolom `pasien` | Tidak ada |

`pasien-baru.csv` adalah **data simulasi** yang dibuat untuk materi ini, bukan data pasien sungguhan.

[:material-download: Unduh pasien-baru.csv](../assets/datasets/pasien-baru.csv){ .md-button download="pasien-baru.csv" }

## Langkah praktik

### A. Melatih dan memeriksa model

1. Tambahkan **File** bernama `Jantung` dan pilih `heart_disease`. Hubungkan ke **Data Sampler** dengan **Fixed proportion of data** `70 %`.

    <figure markdown="span">
      [![Data Sampler dengan proporsi 70 %, keluaran 213 dan 90 baris](../assets/images/bab-25/01-data-sampler.png)](../assets/images/bab-25/01-data-sampler.png)
      <figcaption>Gambar 25.1. Membagi data latih dan data uji</figcaption>
    </figure>

    213 pasien menjadi data latih, dan 90 sisanya menjadi data uji.

2. Hubungkan **Data Sampler** ke **Logistic Regression**. Lalu hubungkan **Data Sampler** ke **Predictions** bernama `Uji Model`. Klik dua kali garis ke `Uji Model`, klik **Clear All**, lalu tarik garis dari **Remaining Data** ke **Data**.

    <figure markdown="span">
      [![Edit Links: Remaining Data terhubung ke Data](../assets/images/bab-25/02-edit-links.png)](../assets/images/bab-25/02-edit-links.png)
      <figcaption>Gambar 25.2. Mengirim sisa data ke Predictions</figcaption>
    </figure>

3. Hubungkan **Logistic Regression** ke `Uji Model`, lalu buka `Uji Model`.

    <figure markdown="span">
      [![Predictions pada 90 pasien uji: AUC 0,913 dan CA 0,867](../assets/images/bab-25/03-uji-model.png)](../assets/images/bab-25/03-uji-model.png)
      <figcaption>Gambar 25.3. Prediksi dan nilai pada data uji</figcaption>
    </figure>

    Cara membaca baris 2, `0.88 : 0.12 → 0`: peluang sehat 0,88, peluang sakit 0,12, jadi tebakannya `0`. Kolom **error** adalah 1 dikurangi peluang untuk jawaban yang benar, sehingga angka besar berarti model sangat keliru.

    Baris 9 menarik: model memberi peluang sehat 0,94, padahal pasien itu sakit (**error** 0,940). Model bisa salah meskipun tampak yakin.

### B. Menyimpan model

1. Hubungkan **Logistic Regression** ke **Save Model**. Klik **Save as ...**, beri nama `model-jantung.pkcls`, lalu simpan di folder yang sama dengan `pasien-baru.csv`.

    <figure markdown="span">
      [![Save Model dengan tombol Save as model-jantung.pkcls](../assets/images/bab-25/04-save-model.png)](../assets/images/bab-25/04-save-model.png)
      <figcaption>Gambar 25.4. Model sudah disimpan</figcaption>
    </figure>

### C. Memprediksi pasien baru

1. Tambahkan **File** bernama `Pasien Baru`, lalu buka `pasien-baru.csv`.

    <figure markdown="span">
      [![File pasien-baru.csv: 8 baris, 13 fitur, tanpa target](../assets/images/bab-25/05-pasien-baru.png)](../assets/images/bab-25/05-pasien-baru.png)
      <figcaption>Gambar 25.5. Data pasien baru tanpa target</figcaption>
    </figure>

    Bagian **Info** menyebut *Data has no target variable*. Itu wajar, karena jawabannya memang belum diketahui.

2. Tambahkan **Load Model**. Klik tombol **...** dan pilih `model-jantung.pkcls`.

    <figure markdown="span">
      [![Load Model dengan berkas model-jantung.pkcls](../assets/images/bab-25/06-load-model.png)](../assets/images/bab-25/06-load-model.png)
      <figcaption>Gambar 25.6. Memuat model yang disimpan</figcaption>
    </figure>

3. Hubungkan `Pasien Baru` dan **Load Model** ke **Predictions** baru bernama `Prediksi Pasien`. Di **Show probabilities for**, pilih **Classes known to the model**.

    <figure markdown="span">
      [![Predictions untuk 8 pasien baru: P02, P04, dan P05 ditebak sakit](../assets/images/bab-25/07-prediksi-pasien.png)](../assets/images/bab-25/07-prediksi-pasien.png)
      <figcaption>Gambar 25.7. Prediksi untuk pasien baru</figcaption>
    </figure>

    Tiga pasien ditebak sakit: P02, P04, dan P05. Tidak ada tabel nilai di bagian bawah karena tidak ada jawaban untuk dibandingkan.

    Bagian ini tidak membutuhkan data latih. Anda bisa memakai `Pasien Baru`, **Load Model**, dan `Prediksi Pasien` di workflow lain.

### D. Menerapkan transformasi yang sama

Kadang data latih diubah dulu, misalnya umur dijadikan kelompok. Data baru harus diubah dengan **batas yang sama**, bukan batas yang dihitung ulang dari data baru.

1. Hubungkan **Data Sampler** ke **Discretize**. Pilih `age`, lalu pilih **Equal frequency, intervals** dengan nilai `2`.

    <figure markdown="span">
      [![Discretize: age dibagi dua kelompok pada batas 55,5](../assets/images/bab-25/08-discretize.png)](../assets/images/bab-25/08-discretize.png)
      <figcaption>Gambar 25.8. Batas kelompok umur dari data latih</figcaption>
    </figure>

    Batasnya 55,5 tahun, dihitung dari 213 pasien latih.

2. Tambahkan **Apply Domain**. Hubungkan `Pasien Baru` lebih dulu, lalu **Discretize**. Klik dua kali garis dari **Discretize** dan pastikan terhubung ke **Template Data**.

    <figure markdown="span">
      [![Edit Links: Data dari Discretize terhubung ke Template Data](../assets/images/bab-25/09-edit-links-template.png)](../assets/images/bab-25/09-edit-links-template.png)
      <figcaption>Gambar 25.9. Discretize menjadi contoh transformasi</figcaption>
    </figure>

3. Hubungkan **Apply Domain** ke **Data Table** bernama `Hasil Apply Domain`.

    <figure markdown="span">
      [![Data Table: umur pasien baru menjadi kelompok di bawah 55,5 dan mulai 55,5](../assets/images/bab-25/10-apply-domain.png)](../assets/images/bab-25/10-apply-domain.png)
      <figcaption>Gambar 25.10. Pasien baru dengan transformasi yang sama</figcaption>
    </figure>

    Umur pasien baru kini berupa kelompok `< 55.5` dan `≥ 55.5`, dengan batas dari data latih. Target berisi `?` karena belum diketahui. Kolom `pasien` hilang karena tidak ada di data latih, tetapi urutan barisnya tetap.

!!! tip "Kapan Apply Domain diperlukan?"
    **Predictions** sudah menerapkan transformasi yang dipelajari model secara otomatis. Pakai **Apply Domain** jika Anda ingin melihat atau mengolah data baru yang sudah diubah.

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-25/11-kanvas-akhir.png)](../assets/images/bab-25/11-kanvas-akhir.png)
  <figcaption>Gambar 25.11. Workflow akhir</figcaption>
</figure>

## Membaca hasil

| Pasien | Peluang sakit | Tebakan |
|---|---|---|
| P02 | 1,00 | Sakit |
| P05 | 0,99 | Sakit |
| P04 | 0,83 | Sakit |
| P08 | 0,28 | Sehat |
| P07 | 0,21 | Sehat |
| P03 | 0,03 | Sehat |
| P06 | 0,02 | Sehat |
| P01 | 0,01 | Sehat |

- **Lihat peluangnya, bukan hanya tebakannya.** P08 dan P01 sama-sama ditebak sehat, tetapi P08 lebih layak diperiksa ulang.
- Peluang 1,00 adalah hasil pembulatan, bukan kepastian.
- Data baru tidak punya jawaban, jadi mutu tebakan ini hanya bisa diperkirakan dari hasil uji di bagian A (**CA** 0,867).
- Ini contoh belajar, bukan alat diagnosis.

Untuk menyimpan tabel prediksi, hubungkan **Predictions** ke **Save Data** ([Bab 9](../02-data/bab-09-menyimpan-hasil.md)).

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Nilai di **Predictions** terlalu bagus | Model diuji dengan data latihnya | Hubungkan **Remaining Data**, bukan **Data Sample** |
| Prediksi aneh tanpa pesan kesalahan | Nama kolom data baru berbeda | Samakan nama kolom persis dengan data latih |
| **Load Model** menampilkan kesalahan | Berkas dipindahkan atau belum dibuat | Pilih ulang berkasnya lewat tombol **...** |
| Model lama gagal dimuat | Disimpan dengan versi Orange yang berbeda | Latih dan simpan ulang modelnya |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Di `Uji Model`, ubah **Target class** menjadi `1`. Berapa **Recall**, dan apa artinya?

    ??? success "Lihat jawaban"
        0,767. Dari semua pasien yang benar-benar sakit di data uji, sekitar 77% tertangkap.

2. Jika pasien dengan peluang sakit di atas 0,25 harus diperiksa ulang, siapa saja yang dipanggil?

    ??? success "Lihat jawaban"
        P02, P04, P05, dan P08.

3. Di **File** `Pasien Baru`, ubah nama kolom `cholesterol` menjadi `kolesterol`, lalu klik **Apply**. Apa yang terjadi di `Prediksi Pasien`?

    ??? success "Lihat jawaban"
        Peluangnya berubah tanpa peringatan. P08 naik dari 0,28 menjadi 0,32 dan P07 turun dari 0,21 menjadi 0,17. Orange tidak menemukan `cholesterol`, sehingga nilainya dianggap kosong.

4. Mengapa batas umur 55,5 tidak dihitung ulang dari delapan pasien baru?

    ??? success "Lihat jawaban"
        Karena artinya akan berubah. Kelompok "tua" di data baru bisa berbeda dari kelompok "tua" yang dipelajari model.

## Ringkasan

- **Predictions** menampilkan tebakan dan peluang dari model yang sudah dilatih.
- **Save Model** dan **Load Model** membuat model bisa dipakai lagi tanpa data latih.
- Nama kolom data baru harus sama persis dengan data latih.
- **Apply Domain** menerapkan transformasi data latih ke data baru.

Untuk mencocokkan hasil, simpan berkas workflow berikut di folder yang sama dengan `pasien-baru.csv`, lalu buka di Orange lewat **File > Open**. **Load Model** akan menampilkan kesalahan sampai Anda menyimpan `model-jantung.pkcls` sendiri lewat **Save Model** (bagian B) dan memilihnya.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-25-prediksi-data-baru.ows){ .md-button .md-button--primary download="bab-25-prediksi-data-baru.ows" }

**Bab berikutnya:** [Bab 26: Jarak dan Hierarchical Clustering](../06-unsupervised-learning/bab-26-hierarchical-clustering.md).
