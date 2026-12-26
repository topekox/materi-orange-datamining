# Lampiran E: Dataset, Sumber, dan Lisensi

Lampiran ini memuat semua dataset yang dipakai di materi ini: isinya, asalnya, dan lisensinya. Sumber dan lisensi diperiksa pada 26 Desember 2026.

Ada tiga cara mendapatkan datanya:

- **Bawaan Orange:** sudah ada di aplikasi. Buka widget **File**, lalu pilih namanya.
- **Katalog Datasets:** diunduh lewat widget **Datasets**, perlu internet.
- **Unduhan situs ini:** klik nama berkasnya di tabel.

Kolom **Dipakai di** juga menghitung bab yang memakainya di latihan.

## Arti lisensi

| Lisensi | Boleh | Syarat |
|---|---|---|
| [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.id) | Memakai, mengubah, dan membagikan, termasuk untuk usaha | Menyebut pembuat dan lisensinya, serta menandai perubahan |
| [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.id) | Sama seperti CC BY 4.0 | Ditambah: hasil ubahan dibagikan dengan lisensi yang sama |
| [MIT](https://opensource.org/license/mit) | Memakai, mengubah, dan membagikan, termasuk untuk usaha | Menyertakan teks lisensi dan hak ciptanya |
| [GPL-3.0](https://opensource.org/license/gpl-3-0) | Memakai, mengubah, dan membagikan, termasuk untuk usaha | Hasil ubahan yang dibagikan memakai lisensi yang sama |
| Tidak tercantum | Belum jelas | Pakai untuk belajar; tanyakan kepada pembuatnya sebelum menyebarkan |

Tabel ini hanya ringkasan. Bacalah teks lisensi aslinya sebelum memakai data untuk keperluan lain.

## Data simulasi

Data ini dibuat khusus untuk materi ini dan tidak menggambarkan orang atau usaha sungguhan. Lisensinya MIT, sama dengan situs ini.

| Berkas | Isi | Dipakai di |
|---|---|---|
| [penjualan-toko.csv](../assets/datasets/penjualan-toko.csv){ download="penjualan-toko.csv" } | 12 transaksi, dengan beberapa kesalahan yang disengaja | [Bab 5](../02-data/bab-05-memuat-data.md), [Bab 6](../02-data/bab-06-tipe-dan-peran-variabel.md) |
| [penjualan-kedai.csv](../assets/datasets/penjualan-kedai.csv){ download="penjualan-kedai.csv" } | Penjualan 12 menu selama 12 bulan | [Bab 11](../03-visualisasi/bab-11-perbandingan-dan-tren.md), [Bab 19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md) |
| [menu-baru.csv](../assets/datasets/menu-baru.csv){ download="menu-baru.csv" } | 4 menu tambahan | [Bab 19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md) |
| [harga-menu.csv](../assets/datasets/harga-menu.csv){ download="harga-menu.csv" } | Harga 15 menu | [Bab 19](../04-persiapan-data/bab-19-menggabungkan-dan-meringkas.md) |
| [pasien-baru.csv](../assets/datasets/pasien-baru.csv){ download="pasien-baru.csv" } | 8 pasien | [Bab 25](../05-supervised-learning/bab-25-prediksi-data-baru.md) |
| [titik-lokasi.csv](../assets/datasets/titik-lokasi.csv){ download="titik-lokasi.csv" } | 246 titik | [Bab 28](../06-unsupervised-learning/bab-28-clustering-lain.md) |

## Data dari pihak lain di situs ini

Berkas ini sudah diubah dari aslinya, kecuali jika disebutkan lain. Lisensinya mengikuti sumbernya, bukan lisensi situs ini.

| Berkas | Isi | Lisensi | Dipakai di |
|---|---|---|---|
| [airpassengers.csv](../assets/datasets/airpassengers.csv){ download="airpassengers.csv" } | Penumpang pesawat per bulan, 144 bulan | GPL-3.0 atau yang lebih baru, mengikuti add-on Time Series | [Bab 36](../08-add-on/bab-36-time-series.md) |
| [pelanggan-grosir.csv](../assets/datasets/pelanggan-grosir.csv){ download="pelanggan-grosir.csv" } | Belanja 440 pelanggan grosir | CC BY 4.0 | [Bab 42](../09-proyek/bab-42-proyek-segmentasi-pelanggan.md) |
| [pelanggan-berhenti.csv](../assets/datasets/pelanggan-berhenti.csv){ download="pelanggan-berhenti.csv" } | 3.150 pelanggan telekomunikasi | CC BY 4.0 | [Bab 43](../09-proyek/bab-43-proyek-pelanggan-berhenti.md) |
| [ulasan-belanja.csv](../assets/datasets/ulasan-belanja.csv){ download="ulasan-belanja.csv" } | 2.000 ulasan produk | CC BY 4.0 | [Bab 44](../09-proyek/bab-44-proyek-analisis-sentimen.md) |
| [transaksi-toko.csv](../assets/datasets/transaksi-toko.csv){ download="transaksi-toko.csv" } | 8.557 baris transaksi toko daring | CC BY 4.0 | [Bab 45](../09-proyek/bab-45-proyek-keranjang-belanja.md) |
| [foto-sampah.zip](../assets/datasets/foto-sampah.zip){ download="foto-sampah.zip" } | 400 foto sampah | MIT | [Bab 46](../09-proyek/bab-46-proyek-klasifikasi-gambar.md) |

**Sumber dan perubahannya:**

- **airpassengers.csv:** disalin tanpa perubahan dari add-on [Orange3-Timeseries](https://github.com/biolab/orange3-timeseries). Add-on itu tidak mencantumkan lisensi terpisah untuk datanya.
- **pelanggan-grosir.csv:** Cardoso, M. (2013). *Wholesale customers*. UCI Machine Learning Repository. [doi.org/10.24432/C5030X](https://doi.org/10.24432/C5030X). Nama kolom diterjemahkan, dan kode angka diganti dengan namanya.
- **pelanggan-berhenti.csv:** *Iranian Churn* (2020). UCI Machine Learning Repository. [doi.org/10.24432/C5JW3Z](https://doi.org/10.24432/C5JW3Z). Nama kolom diterjemahkan, dan kode angka diganti dengan namanya.
- **ulasan-belanja.csv:** Sutoyo, R., Chowanda, A., Achmad, S., dkk. (2022). *PRDECT-ID Dataset*. Mendeley Data, V1. [doi.org/10.17632/574v66hf2v.1](https://doi.org/10.17632/574v66hf2v.1). Diambil 2.000 dari 5.400 ulasan dan tiga kolom, lalu kategori dan labelnya diterjemahkan.
- **transaksi-toko.csv:** Chen, D. (2015). *Online Retail*. UCI Machine Learning Repository. [doi.org/10.24432/C5BW33](https://doi.org/10.24432/C5BW33). Hanya transaksi dari Prancis dan empat kolom, tanpa nomor pelanggan. Nama kolom diterjemahkan.
- **foto-sampah.zip:** Thung, G., dan Yang, M. *TrashNet*. [github.com/garythung/trashnet](https://github.com/garythung/trashnet). Diambil 400 dari 2.527 foto, diperkecil, lalu nama kategorinya diterjemahkan.

Rincian lengkap perubahannya ada di bagian **Dataset** di setiap bab.

## Data bawaan Orange

| Nama | Isi | Lisensi di sumbernya | Dipakai di |
|---|---|---|---|
| **iris** | 150 bunga dari 3 spesies | CC BY 4.0 | Bab [1](../01-pengenalan/bab-01-pengenalan-data-mining.md), [2](../01-pengenalan/bab-02-instalasi-dan-antarmuka.md), [3](../01-pengenalan/bab-03-workflow-pertama.md), [4](../01-pengenalan/bab-04-mengelola-workflow.md), [5](../02-data/bab-05-memuat-data.md), [11](../03-visualisasi/bab-11-perbandingan-dan-tren.md), [12](../03-visualisasi/bab-12-hubungan-numerik.md), [14](../03-visualisasi/bab-14-data-multidimensi.md), [21](../05-supervised-learning/bab-21-klasifikasi-dasar.md), [27](../06-unsupervised-learning/bab-27-k-means.md), [28](../06-unsupervised-learning/bab-28-clustering-lain.md) |
| **heart_disease** | 303 pasien, 13 hasil pemeriksaan | CC BY 4.0 | Bab [1](../01-pengenalan/bab-01-pengenalan-data-mining.md), [7](../02-data/bab-07-memeriksa-data.md), [8](../02-data/bab-08-memilih-data.md), [9](../02-data/bab-09-menyimpan-hasil.md), [10](../03-visualisasi/bab-10-distribusi.md), [11](../03-visualisasi/bab-11-perbandingan-dan-tren.md), [15](../03-visualisasi/bab-15-eksplorasi-interaktif.md), [16](../04-persiapan-data/bab-16-pembersihan.md), [17](../04-persiapan-data/bab-17-transformasi.md), [18](../04-persiapan-data/bab-18-rekayasa-fitur.md), [20](../05-supervised-learning/bab-20-konsep-pemodelan.md), [21](../05-supervised-learning/bab-21-klasifikasi-dasar.md), [22](../05-supervised-learning/bab-22-klasifikasi-lanjutan.md), [24](../05-supervised-learning/bab-24-evaluasi-model.md), [25](../05-supervised-learning/bab-25-prediksi-data-baru.md), [30](../07-teknik-lanjutan/bab-30-ensemble-neural-network.md), [31](../07-teknik-lanjutan/bab-31-penyetelan-dan-kalibrasi.md), [32](../07-teknik-lanjutan/bab-32-python-script.md), [33](../08-add-on/bab-33-addon-dan-explain.md), [41](../09-proyek/bab-41-proyek-penyakit-jantung.md), [47](../09-proyek/bab-47-proyek-akhir-mandiri.md) |
| **zoo** | 101 hewan, 16 ciri | CC BY 4.0 | Bab [4](../01-pengenalan/bab-04-mengelola-workflow.md), [6](../02-data/bab-06-tipe-dan-peran-variabel.md), [7](../02-data/bab-07-memeriksa-data.md), [8](../02-data/bab-08-memilih-data.md), [9](../02-data/bab-09-menyimpan-hasil.md), [14](../03-visualisasi/bab-14-data-multidimensi.md), [26](../06-unsupervised-learning/bab-26-hierarchical-clustering.md) |
| **housing** | 506 wilayah di Boston | Tidak tercantum | Bab [12](../03-visualisasi/bab-12-hubungan-numerik.md), [23](../05-supervised-learning/bab-23-regresi.md), [24](../05-supervised-learning/bab-24-evaluasi-model.md), [30](../07-teknik-lanjutan/bab-30-ensemble-neural-network.md), [31](../07-teknik-lanjutan/bab-31-penyetelan-dan-kalibrasi.md), [40](../09-proyek/bab-40-proyek-harga-rumah.md) |
| **titanic** | 2.201 orang di kapal Titanic | Tidak tercantum | Bab [7](../02-data/bab-07-memeriksa-data.md), [8](../02-data/bab-08-memilih-data.md), [13](../03-visualisasi/bab-13-hubungan-kategorikal.md), [15](../03-visualisasi/bab-15-eksplorasi-interaktif.md), [22](../05-supervised-learning/bab-22-klasifikasi-lanjutan.md), [29](../06-unsupervised-learning/bab-29-reduksi-dimensi.md), [31](../07-teknik-lanjutan/bab-31-penyetelan-dan-kalibrasi.md), [37](../08-add-on/bab-37-associate.md), [39](../09-proyek/bab-39-proyek-titanic.md), [47](../09-proyek/bab-47-proyek-akhir-mandiri.md) |
| **brown-selected** | 186 gen ragi, 79 kolom | Tidak tercantum | Bab [18](../04-persiapan-data/bab-18-rekayasa-fitur.md), [29](../06-unsupervised-learning/bab-29-reduksi-dimensi.md) |

**Sumber:**

- **iris:** Fisher, R. A. (1936). *Iris*. UCI Machine Learning Repository. [doi.org/10.24432/C56C76](https://doi.org/10.24432/C56C76).
- **heart_disease:** Janosi, A., Steinbrunn, W., Pfisterer, M., dan Detrano, R. (1989). *Heart Disease*. UCI Machine Learning Repository. [doi.org/10.24432/C52P4X](https://doi.org/10.24432/C52P4X).
- **zoo:** Forsyth, R. (1990). *Zoo*. UCI Machine Learning Repository. [doi.org/10.24432/C5R59V](https://doi.org/10.24432/C5R59V).
- **housing:** Harrison, D., dan Rubinfeld, D. L. (1978). Hedonic prices and the demand for clean air. *Journal of Environmental Economics and Management*, 5, 81-102.
- **titanic:** Dawson, R. J. M. (1995). The "Unusual Episode" Data Revisited. *Journal of Statistics Education*, 3(3).
- **brown-selected:** Brown, M. P., dkk. (2000). Knowledge-based analysis of microarray gene expression data by using support vector machines. *Proceedings of the National Academy of Sciences*, 97(1), 262-267.

!!! warning "Kolom B di data housing"
    Kolom `B` dihitung dari proporsi penduduk kulit hitam di suatu wilayah. Pakai data ini untuk belajar saja, bukan untuk menilai harga rumah sungguhan. Penjelasannya ada di [Bab 40](../09-proyek/bab-40-proyek-harga-rumah.md).

## Data dari katalog Datasets

| Nama di **Datasets** | Isi | Sumber | Lisensi | Dipakai di |
|---|---|---|---|---|
| **Advertising** | 200 baris biaya iklan dan penjualan | Tidak tercantum | Tidak tercantum | [Bab 5](../02-data/bab-05-memuat-data.md) |
| **Luxembourg autumn leaves** | 79 foto daun | Dipetik dan difoto di Luksemburg, 2024 | Tidak tercantum | [Bab 35](../08-add-on/bab-35-image-analytics.md) |
| **Traffic signs** | 70 gambar rambu | Tidak tercantum | Tidak tercantum | [Bab 35](../08-add-on/bab-35-image-analytics.md) (latihan) |
| **Market Basket** | 5 transaksi buatan | Contoh buatan | Tidak tercantum | [Bab 37](../08-add-on/bab-37-associate.md) |
| **Online Retail** | 914 transaksi toko daring | [UCI](https://doi.org/10.24432/C5BW33) | CC BY 4.0 | [Bab 37](../08-add-on/bab-37-associate.md) |
| **Temperature and Precipitation in Asia** | Suhu dan hujan di 36 kota | Tidak tercantum | Tidak tercantum | [Bab 38](../08-add-on/bab-38-geo-dan-network.md) |
| **HDI** | Pembangunan manusia di 188 negara | [UNDP di Kaggle](https://www.kaggle.com/datasets/undp/human-development) | CC BY-SA 4.0 | [Bab 38](../08-add-on/bab-38-geo-dan-network.md) |

Data ini tidak disalin ke situs ini. Orange mengunduhnya langsung dari katalog.

## Data bawaan add-on

| Nama | Isi | Asal | Dipakai di |
|---|---|---|---|
| `grimm-tales-selected` | 44 dongeng Grimm berbahasa Inggris | Add-on Text | [Bab 34](../08-add-on/bab-34-text.md) |
| `davis.net` | 18 perempuan dan 14 acara sosial | Add-on Network | [Bab 38](../08-add-on/bab-38-geo-dan-network.md) |

Kedua add-on tidak mencantumkan lisensi terpisah untuk data ini.

## Mencantumkan sumber di proyek Anda

Tulis lima hal ini di laporan: **pembuat, tahun, nama data, alamat, dan lisensi**. Tambahkan perubahan yang Anda lakukan. Contohnya:

!!! example "Contoh pencantuman"
    Cardoso, M. (2013). *Wholesale customers*. UCI Machine Learning Repository. https://doi.org/10.24432/C5030X. Lisensi CC BY 4.0. Perubahan: nama kolom diterjemahkan.

Sebelum memakai data baru, periksa juga apakah data itu memuat informasi pribadi. Lisensi yang longgar tidak otomatis berarti datanya aman untuk disebarkan.

Dengan lampiran ini, seluruh materi sudah lengkap. Kembali ke [beranda](../index.md) untuk memilih bab, atau mulai [proyek akhir](../09-proyek/bab-47-proyek-akhir-mandiri.md) Anda sendiri.
