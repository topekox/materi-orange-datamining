# Bab 47: Proyek Akhir Mandiri

**Tingkat:** Mahir · **Prasyarat:** minimal dua proyek dari [Bagian 9](index.md) · **Add-on:** tergantung proyek Anda · **Versi yang dipakai:** Orange 3.41.0 di macOS

Sekarang giliran Anda. Di delapan proyek sebelumnya, pertanyaan dan datanya sudah disiapkan. Di proyek ini Anda memilih sendiri keduanya, lalu menulis laporannya.

Bab ini menyediakan tiga alat bantu: kerangka workflow, templat laporan, dan rubrik penilaian.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- merumuskan pertanyaan yang bisa dijawab dengan data
- memilih data yang layak dipakai
- mengerjakan proyek dari awal sampai laporan
- menilai hasil kerja sendiri dengan rubrik

## Konsep singkat

Proyek yang baik dimulai dari **keputusan yang ingin dibantu**, bukan dari model yang ingin dicoba. Alurnya tetap enam tahap [CRISP-DM](../01-pengenalan/bab-01-pengenalan-data-mining.md#alur-kerja-crisp-dm), dan setiap tahap menghasilkan sesuatu yang masuk ke laporan:

| Tahap | Yang Anda hasilkan |
|---|---|
| 1. Pemahaman bisnis | Pertanyaan, pemakai hasil, dan ukuran berhasil |
| 2. Pemahaman data | Daftar temuan tentang isi data |
| 3. Persiapan data | Data bersih dan data uji yang disisihkan |
| 4. Pemodelan | Tabel perbandingan cara |
| 5. Evaluasi | Hasil akhir dan contoh kesalahan |
| 6. Penerapan | Usulan tindakan dan keterbatasan |

## Dataset

Anda boleh memakai data sendiri atau salah satu data dari widget **Datasets**. Berikut beberapa yang cocok untuk berlatih:

| Nama di **Datasets** | Baris | Contoh pertanyaan | Jenis |
|---|---|---|---|
| **Bank Marketing** | 4119 | Nasabah mana yang akan menerima tawaran deposito? | Klasifikasi |
| **German Credit Data** | 1000 | Pinjaman mana yang berisiko? | Klasifikasi |
| **Auto MPG** | 398 | Seberapa hemat bahan bakar sebuah mobil? | Regresi |
| **Wine quality - red** | 1599 | Bisakah mutu anggur diperkirakan dari hasil lab? | Regresi |
| **Wine** | 178 | Apakah anggur ini membentuk kelompok alami? | Clustering |

**Syarat data yang layak:**

- Setidaknya beberapa ratus baris jika ingin melatih model.
- Anda paham arti setiap kolom, atau ada penjelasannya.
- Untuk prediksi, nilai kolomnya sudah diketahui **sebelum** jawabannya terjadi.
- Lisensinya mengizinkan pemakaian Anda. Katalog **Datasets** tidak selalu mencantumkan lisensi, jadi periksa halaman sumbernya sebelum menyebarkan datanya.
- Tidak memuat data pribadi orang lain tanpa izin.

## Langkah praktik

### A. Merumuskan masalah

1. Tulis satu pertanyaan dengan pola ini:

    > Saya ingin membantu **(siapa)** memutuskan **(apa)** dengan memperkirakan atau menemukan **(apa)** dari **(data apa)**.

    Contoh: "Saya ingin membantu **bank** memutuskan **siapa yang ditelepon lebih dulu** dengan memperkirakan **siapa yang akan menerima tawaran** dari **data nasabah dan telepon sebelumnya**."

2. Tentukan jenis masalahnya, lalu pilih proyek yang paling mirip sebagai contoh:

    | Yang dicari | Jenis | Contoh proyek |
    |---|---|---|
    | Kategori | Klasifikasi | [Bab 39](bab-39-proyek-titanic.md), [Bab 41](bab-41-proyek-penyakit-jantung.md) |
    | Angka | Regresi | [Bab 40](bab-40-proyek-harga-rumah.md) |
    | Urutan prioritas | Klasifikasi dengan peluang | [Bab 43](bab-43-proyek-pelanggan-berhenti.md) |
    | Kelompok yang belum bernama | Clustering | [Bab 42](bab-42-proyek-segmentasi-pelanggan.md) |
    | Barang yang muncul bersama | Aturan asosiasi | [Bab 45](bab-45-proyek-keranjang-belanja.md) |
    | Isi teks atau gambar | Klasifikasi teks atau gambar | [Bab 44](bab-44-proyek-analisis-sentimen.md), [Bab 46](bab-46-proyek-klasifikasi-gambar.md) |

3. Tetapkan ukuran berhasil **sebelum** melihat hasil. Contoh: "Dari 100 orang teratas, setidaknya 40 menerima tawaran."

### B. Memakai kerangka workflow

Kerangka ini cocok untuk klasifikasi. Isinya langkah yang selalu muncul di proyek sebelumnya.

[:material-download: Unduh kerangka workflow (.ows)](../assets/workflows/bab-47-kerangka-proyek.ows){ .md-button download="bab-47-kerangka-proyek.ows" }

1. Unduh kerangka di atas, lalu buka di Orange lewat **File > Open**. Kerangka ini memakai data `heart_disease` sebagai contoh, jadi semua widget langsung terisi.

    <figure markdown="span">
      [![Kanvas kerangka proyek dalam empat tahap, dari Data sampai Baca Kesalahan](../assets/images/bab-47/01-kerangka.png)](../assets/images/bab-47/01-kerangka.png)
      <figcaption>Gambar 47.1. Kerangka workflow proyek akhir</figcaption>
    </figure>

    Nama saluran di garis disembunyikan supaya gambarnya tidak penuh. Di layar Anda, namanya tetap terlihat.

    | Widget | Jenis | Tugas |
    |---|---|---|
    | `Data` | **File** | Memuat data |
    | `Lihat Data`, `Lihat Sebaran` | **Data Table**, **Distributions** | Mencari nilai kosong, aneh, atau timpang |
    | `Pilih Kolom` | **Select Columns** | Menentukan target dan membuang kolom |
    | `Bagi Data` | **Data Sampler** | Memisahkan 70% data latih dan 30% data uji |
    | `Tebakan Dasar` | **Constant** | Pembanding tanpa belajar apa pun |
    | `Bandingkan` | **Test and Score** | Membandingkan model dengan data latih |
    | `Uji Akhir` | **Predictions** | Menguji satu model terpilih dengan data uji |
    | `Baca Kesalahan` | **Confusion Matrix** | Melihat jenis kesalahannya |

2. Simpan dengan nama baru lewat **File > Save As**, supaya kerangka aslinya tetap ada.

3. Buka `Data`, lalu pilih berkas Anda. Jika memakai data dari **Datasets**, ganti widget `Data` dengan **Datasets**.

4. Buka `Pilih Kolom` dan pastikan targetnya benar. Pindahkan nomor urut, nama, dan kolom yang membocorkan jawaban ke **Ignored**.

5. Sesuaikan modelnya. Jika targetnya **angka**, ganti **Logistic Regression** dengan **Linear Regression**, dan ganti `Baca Kesalahan` dengan **Scatter Plot** seperti di [Bab 40](bab-40-proyek-harga-rumah.md).

!!! note "Tidak memakai target?"
    Untuk clustering dan aturan asosiasi, pakai workflow [Bab 42](bab-42-proyek-segmentasi-pelanggan.md) atau [Bab 45](bab-45-proyek-keranjang-belanja.md) sebagai titik awal. Tahap 1 dan 2 di kerangka ini tetap berlaku.

### C. Mengerjakan proyek

Pastikan setiap butir sudah terpenuhi sebelum pindah ke tahap berikutnya.

**Pahami data**

- [ ] Jumlah baris dan kolom sudah dicatat
- [ ] Nilai kosong, baris kembar, dan nilai tidak wajar sudah dicari
- [ ] Perbandingan jumlah tiap kelas atau sebaran target sudah dilihat

**Siapkan data**

- [ ] Kolom yang membocorkan jawaban sudah dibuang
- [ ] Data uji sudah disisihkan
- [ ] Setiap perubahan dicatat bersama alasannya

**Bandingkan model**

- [ ] Ada tebakan dasar sebagai pembanding
- [ ] Minimal dua model dibandingkan
- [ ] Model dipilih dengan ukuran yang ditetapkan di tahap A

**Uji dan baca kesalahan**

- [ ] Data uji dipakai sekali, setelah model dipilih
- [ ] Beberapa contoh yang salah sudah dilihat satu per satu
- [ ] Hasil dibandingkan dengan ukuran berhasil di tahap A

### D. Menulis laporan

1. Unduh templat berikut. Berkasnya bisa dibuka dengan Word, Google Docs, atau Pages.

    [:material-download: Unduh templat laporan (.docx)](../assets/dokumen/templat-laporan-proyek.docx){ .md-button download="templat-laporan-proyek.docx" }

2. Isi bagian 1 sampai 7. Teks miring adalah petunjuk, jadi hapus setelah diisi.

3. Tulis **Ringkasan** paling akhir. Banyak pembaca hanya membaca bagian ini, jadi sebutkan hasil dan usulannya.

Contoh ringkasan, memakai angka dari kerangka:

!!! example "Contoh ringkasan"
    Kami ingin membantu klinik memilih siapa yang perlu diperiksa lebih lanjut. Model **Logistic Regression** menebak benar 74 dari 90 orang (82%) yang belum pernah dilihatnya. Menebak "sehat" untuk semua orang hanya benar 49 kali (54%). Namun, 10 dari 41 orang sakit terlewat. Kami menyarankan ambangnya diturunkan dan hasilnya diperiksa dokter sebelum dipakai.

## Membaca hasil

Gunakan rubrik ini untuk menilai laporan Anda. Beri nilai 1 sampai 4 di setiap baris.

| Aspek | Bobot | 1: Perlu diulang | 2: Cukup | 3: Baik | 4: Sangat baik |
|---|---|---|---|---|---|
| Rumusan masalah | 15 | Tidak ada pertanyaan | Ada pertanyaan, tetapi pemakainya tidak jelas | Pertanyaan dan pemakai jelas | Ditambah ukuran berhasil dan biaya kesalahan |
| Data | 20 | Sumber tidak disebut | Sumber disebut, data tidak diperiksa | Data diperiksa dan dibersihkan | Ditambah alasan setiap perubahan |
| Cara kerja | 20 | Tidak bisa diulang | Bisa diulang, tanpa data uji | Data uji disisihkan | Ditambah pembanding dan minimal dua model |
| Hasil | 20 | Hanya satu angka | Angka tanpa pembanding | Angka dan pembanding | Ditambah pembahasan contoh kesalahan |
| Usulan dan keterbatasan | 15 | Tidak ada | Usulan terlalu umum | Usulan bisa dikerjakan | Ditambah keterbatasan dan dampaknya |
| Penyajian | 10 | Sulit diikuti | Bisa diikuti, istilah tidak dijelaskan | Jelas dan runtut | Bisa dipahami orang di luar bidang ini |

**Menghitung nilai akhir:** kalikan nilai dengan bobot di setiap baris, jumlahkan, lalu bagi 4. Nilai tertingginya 100.

| Nilai akhir | Arti |
|---|---|
| 85 sampai 100 | Siap dibagikan |
| 70 sampai 84 | Baik, perbaiki aspek dengan nilai terendah |
| Di bawah 70 | Ulangi tahap yang nilainya 1 atau 2 |

Rubrik ini tidak menilai tinggi rendahnya skor model. Model dengan skor biasa yang diuji dengan jujur lebih berguna daripada skor tinggi yang tidak bisa dipercaya.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Muncul pesan "Categorical class variable expected." | Targetnya angka, tetapi modelnya **Logistic Regression** | Ganti dengan **Linear Regression** |
| Muncul pesan "Can't run stratified 5-fold cross validation" | Ada kelas dengan kurang dari 5 baris | Gabungkan kelas yang sangat kecil, atau tambah datanya |
| Skor hampir sempurna | Ada kolom yang membocorkan jawaban | Periksa kolom satu per satu, lalu buang di `Pilih Kolom` |
| Skor hampir sama dengan `Tebakan Dasar` | Kolomnya tidak memuat informasi tentang target | Cari kolom lain, atau laporkan apa adanya |
| Proyek tidak kunjung selesai | Pertanyaannya terlalu luas | Persempit menjadi satu keputusan untuk satu pemakai |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan.

1. Perbaiki pertanyaan ini: "Saya ingin menganalisis data penjualan dengan **Neural Network**."

    ??? success "Lihat jawaban"
        Pertanyaannya dimulai dari model dan tidak menyebut keputusan. Contoh perbaikan: "Saya ingin membantu **pemilik toko** memutuskan **berapa roti yang dibuat besok** dengan memperkirakan **jumlah roti terjual** dari **penjualan harian dan hari libur**."

2. Buka kerangka, lalu ganti isi `Data` dengan `titanic.tab`. Berapa **CA** di `Uji Akhir`? Berapa orang selamat yang terlewat?

    ??? success "Lihat jawaban"
        **CA** 0,788 dari 660 orang, dan 104 dari 213 orang selamat terlewat. Hasilnya sama dengan [Bab 39](bab-39-proyek-titanic.md), karena langkah dan pembagian datanya sama.

3. Seseorang memperkirakan apakah pasien akan dirawat inap. Salah satu kolomnya `lama_menginap`. Apa masalahnya?

    ??? success "Lihat jawaban"
        Kolom itu baru terisi setelah pasien dirawat, jadi membocorkan jawabannya. Skornya akan sangat tinggi, tetapi modelnya tidak berguna untuk pasien yang baru datang.

4. Sebuah laporan hanya menulis: "Akurasi model kami 95%." Padahal 95% datanya memang satu kelas. Berapa nilainya di aspek **Hasil**, dan apa yang perlu ditambahkan?

    ??? success "Lihat jawaban"
        Nilainya 1, karena hanya ada satu angka. Tambahkan tebakan dasar, yang di sini juga 95%. Artinya, model itu belum terbukti berguna. Tambahkan juga **Recall** kelas kecil dan contoh kesalahannya.

5. Sebuah proyek mendapat nilai 4, 3, 3, 2, 3, dan 4, sesuai urutan baris di rubrik. Berapa nilai akhirnya? Apa yang diperbaiki lebih dulu?

    ??? success "Lihat jawaban"
        (4 × 15 + 3 × 20 + 3 × 20 + 2 × 20 + 3 × 15 + 4 × 10) ÷ 4 = 305 ÷ 4 = 76,25. Perbaiki dulu aspek **Hasil** dengan menambahkan pembanding dan contoh kesalahan.

## Ringkasan

- Mulai dari keputusan yang ingin dibantu, lalu pilih data dan caranya.
- Tetapkan ukuran berhasil sebelum melihat hasil.
- Selalu sertakan pembanding, data uji, dan contoh kesalahan.
- Laporkan keterbatasan dengan jujur, termasuk jika modelnya tidak lebih baik dari tebakan dasar.

Selamat, Anda sudah menyelesaikan semua bab. Langkah terbaik berikutnya adalah mengerjakan satu proyek kecil dengan data dari pekerjaan atau minat Anda sendiri.

**Berikutnya:** [Lampiran A: Referensi Widget](../10-lampiran/lampiran-a-referensi-widget.md).
