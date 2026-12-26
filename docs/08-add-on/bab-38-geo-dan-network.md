# Bab 38: Geo dan Network

**Tingkat:** Mahir · **Prasyarat:** [Bab 28](../06-unsupervised-learning/bab-28-clustering-lain.md) dan [Bab 33](bab-33-addon-dan-explain.md) · **Add-on:** Geo 0.6 dan Network 1.11 · **Versi yang dipakai:** Orange 3.41.0 di macOS

Sebagian data lebih mudah dipahami lewat **letaknya**, dan sebagian lagi lewat **hubungannya**. Di bab ini, Anda menampilkan data di atas peta, lalu menggambar siapa berhubungan dengan siapa.

## Tujuan belajar

Setelah menyelesaikan bab ini, Anda dapat:

- menampilkan data sebagai titik di peta
- mewarnai negara menurut suatu nilai
- menggambar jaringan dan mencari simpul yang paling terhubung
- menemukan kelompok di dalam jaringan

## Konsep singkat

**Peta** membutuhkan koordinat:

- **Latitude** (garis lintang): letak utara-selatan
- **Longitude** (garis bujur): letak barat-timur

Ada dua jenis peta di bab ini. **Geo Map** menggambar satu titik untuk setiap baris. **Choropleth Map** mewarnai seluruh wilayah, misalnya satu negara.

**Jaringan** (*network*) terdiri dari:

- **Simpul** (*node*): benda atau orangnya
- **Garis** (*edge*): hubungan di antara dua simpul
- **Derajat** (*degree*): banyaknya garis yang menempel pada satu simpul

## Dataset

| Data | Isi | Asal |
|---|---|---|
| *Temperature and Precipitation in Asia* | Suhu dan curah hujan bulanan di 36 kota | Katalog **Datasets** |
| *HDI* | Indeks Pembangunan Manusia 188 negara tahun 2015, dari 0 sampai 1 | Katalog **Datasets** |
| `davis.net` | 18 perempuan dan 14 acara sosial yang mereka hadiri | Contoh bawaan add-on Network |

## Langkah praktik

### A. Titik di peta

1. Pasang add-on **Geo** dan **Network** lewat **Options > Add-ons...**, lalu buka ulang Orange. Caranya sama dengan [Bab 33](bab-33-addon-dan-explain.md#a-memasang-add-on).

2. Tambahkan widget **Datasets** dan beri nama `Iklim Asia`. Cari `Temperature and Precipitation in Asia`, lalu klik dua kali barisnya.

    <figure markdown="span">
      [![Widget Datasets dengan data iklim Asia terpilih](../assets/images/bab-38/01-iklim-asia.png)](../assets/images/bab-38/01-iklim-asia.png)
      <figcaption>Gambar 38.1. Memilih data kota</figcaption>
    </figure>

3. Hubungkan `Iklim Asia` ke **Geo Map**. Pilih `T-Jan` di **Color**.

    <figure markdown="span">
      [![Geo Map: suhu Januari di 36 kota, biru dingin dan kuning panas](../assets/images/bab-38/02-geo-map.png)](../assets/images/bab-38/02-geo-map.png)
      <figcaption>Gambar 38.2. Suhu bulan Januari di kota-kota Asia</figcaption>
    </figure>

    Kolom `Latitude` dan `Longitude` dikenali otomatis. Kota di utara dingin (biru) dan kota di dekat khatulistiwa panas (kuning).

    Gulir mouse untuk memperbesar. Jika legenda menutupi titik, geser dengan mouse. Gambar petanya diunduh dari internet.

### B. Mewarnai negara

1. Tambahkan **Datasets** kedua dan beri nama `Negara`. Cari `HDI`, lalu klik dua kali baris **HDI**.

    <figure markdown="span">
      [![Widget Datasets dengan HDI terpilih](../assets/images/bab-38/03-hdi.png)](../assets/images/bab-38/03-hdi.png)
      <figcaption>Gambar 38.3. Memilih data negara</figcaption>
    </figure>

    Data ini berisi nama negara, tetapi tidak punya koordinat.

2. Hubungkan `Negara` ke **Geo Coordinates**. Pilih `Country` di **Region identifier** dan **Country name** di **Region type**.

    <figure markdown="span">
      [![Geo Coordinates mengenali kolom Country sebagai nama negara](../assets/images/bab-38/04-geo-coordinates.png)](../assets/images/bab-38/04-geo-coordinates.png)
      <figcaption>Gambar 38.4. Mencari koordinat dari nama negara</figcaption>
    </figure>

    Widget ini menambahkan kolom `latitude` dan `longitude`. Jika ada nama yang tidak dikenali, isi penggantinya di kolom **Replacement**.

3. Hubungkan **Geo Coordinates** ke **Choropleth Map**. Pilih `HDI` di **Values** dan **Mean** di **Show**.

    <figure markdown="span">
      [![Choropleth Map yang diwarnai menurut HDI](../assets/images/bab-38/05-choropleth.png)](../assets/images/bab-38/05-choropleth.png)
      <figcaption>Gambar 38.5. HDI per negara</figcaption>
    </figure>

    Makin kuning, makin tinggi HDI-nya. Indonesia bernilai 0,689.

### C. Menggambar jaringan

1. Tambahkan **Network File**. Di daftar **Load network from file**, pilih **Browse documentation networks...**, lalu buka `davis.net`.

    <figure markdown="span">
      [![Network File memuat davis.net: 32 simpul dan 93 garis](../assets/images/bab-38/06-network-file.png)](../assets/images/bab-38/06-network-file.png)
      <figcaption>Gambar 38.6. Memuat jaringan contoh</figcaption>
    </figure>

    Angka `32` dan `93` di bagian bawah adalah jumlah simpul dan garis.

2. Hubungkan **Network File** ke **Network Explorer**. Pilih `role` di **Color** dan `name` di **Label**.

    <figure markdown="span">
      [![Network Explorer: orang berwarna merah dan acara berwarna biru](../assets/images/bab-38/07-network-explorer.png)](../assets/images/bab-38/07-network-explorer.png)
      <figcaption>Gambar 38.7. Siapa menghadiri acara apa</figcaption>
    </figure>

    Satu garis berarti orang itu (merah) menghadiri acara itu (biru). Letak simpul dimulai dari posisi acak, jadi bentuk di layar Anda bisa berbeda. Klik **Re-layout** untuk mencoba susunan lain.

### D. Mencari simpul penting dan kelompok

1. Hubungkan **Network File** ke **Network Analysis**. Di tab **Graph-level indices**, centang **Density**.

    <figure markdown="span">
      [![Network Analysis tab Graph-level indices](../assets/images/bab-38/08-network-analysis.png)](../assets/images/bab-38/08-network-analysis.png)
      <figcaption>Gambar 38.8. Ukuran seluruh jaringan</figcaption>
    </figure>

    **Average degree** 5,812 berarti setiap simpul rata-rata punya hampir 6 garis. **Density** 0,1875 berarti sekitar 19% dari semua garis yang mungkin memang ada.

2. Buka tab **Node-level indices**, lalu centang **Degree**.

    <figure markdown="span">
      [![Network Analysis tab Node-level indices dengan Degree tercentang](../assets/images/bab-38/09-node-level.png)](../assets/images/bab-38/09-node-level.png)
      <figcaption>Gambar 38.9. Ukuran setiap simpul</figcaption>
    </figure>

    Ukuran di tab ini dihitung untuk setiap simpul dan ditambahkan sebagai kolom baru.

3. Hubungkan **Network Analysis** ke **Data Table** dan beri nama `Derajat`. Klik judul kolom **Degree** sampai urutannya dari besar ke kecil.

    <figure markdown="span">
      [![Data Table terurut menurut Degree: E8 tertinggi dengan 14](../assets/images/bab-38/10-derajat.png)](../assets/images/bab-38/10-derajat.png)
      <figcaption>Gambar 38.10. Simpul dengan hubungan terbanyak</figcaption>
    </figure>

    Acara `E8` paling ramai, dengan 14 peserta. Evelyn, Theresa, dan Nora paling rajin, masing-masing menghadiri 8 acara.

4. Hubungkan **Network Analysis** ke **Network Clustering**. Centang **Replicable clustering** supaya hasilnya selalu sama.

    <figure markdown="span">
      [![Network Clustering dengan Replicable clustering tercentang](../assets/images/bab-38/11-network-clustering.png)](../assets/images/bab-38/11-network-clustering.png)
      <figcaption>Gambar 38.11. Mencari kelompok</figcaption>
    </figure>

5. Hubungkan **Network Clustering** ke **Network Explorer** baru dan beri nama `Kelompok`. Pilih `Cluster` di **Color**, `name` di **Label**, dan `Degree` di **Size**.

    <figure markdown="span">
      [![Network Explorer berwarna menurut klaster dan berukuran menurut Degree](../assets/images/bab-38/12-kelompok.png)](../assets/images/bab-38/12-kelompok.png)
      <figcaption>Gambar 38.12. Dua kelompok pertemanan</figcaption>
    </figure>

Workflow Anda sekarang seperti ini:

<figure markdown="span">
  [![Kanvas akhir bab ini](../assets/images/bab-38/13-kanvas-akhir.png)](../assets/images/bab-38/13-kanvas-akhir.png)
  <figcaption>Gambar 38.13. Workflow akhir</figcaption>
</figure>

## Membaca hasil

- **Ada dua kelompok pertemanan.** Kelompok merah berisi 10 perempuan, di antaranya Evelyn, Laura, dan Theresa. Kelompok biru berisi 8 perempuan, di antaranya Nora, Sylvia, dan Helen.
- **`E8` menjadi penghubung.** Acara ini dihadiri anggota kedua kelompok. Tanpa acara seperti ini, kedua kelompok hampir tidak bertemu.
- **Posisi simpul bukan ukuran.** Yang berarti adalah garisnya. Simpul yang berdekatan di gambar belum tentu berhubungan.
- **Luas wilayah bisa menipu.** Di **Choropleth Map**, negara besar seperti Rusia menarik perhatian, padahal bobot datanya sama dengan negara kecil seperti Singapura.
- **Satu warna mewakili seluruh negara.** Perbedaan antardaerah di dalam negara tidak terlihat.

!!! warning "Lokasi dan hubungan adalah data pribadi"
    Alamat rumah, riwayat perjalanan, dan daftar pertemanan bisa mengungkap identitas seseorang. Minta izin dan samarkan datanya sebelum dibagikan.

## Kesalahan umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| Pesan *Data has no latitude and longitude variables* | Data tidak punya koordinat | Tambahkan **Geo Coordinates** sebelum widget peta |
| Titik muncul di tempat yang salah | **Latitude** dan **Longitude** tertukar | Tukar pilihannya di widget peta |
| Peta kosong atau abu-abu | Tidak ada koneksi internet | Periksa koneksi, atau pilih peta lain di **Map** |
| Negara tidak berwarna | Datanya kosong atau namanya tidak dikenali | Periksa **Replacement** di **Geo Coordinates** |
| Jaringan terlalu ruwet | Simpul dan garisnya terlalu banyak | Centang **Label only selection and subset**, atau tampilkan sebagian saja |
| Kelompok berubah setiap kali dijalankan | Pencarian kelompok memakai urutan acak | Centang **Replicable clustering** |

## Latihan

Kerjakan dulu, lalu klik **Lihat jawaban** untuk mencocokkan. Kembalikan pengaturannya setelah setiap soal.

1. Hubungkan `Iklim Asia` ke **Data Table** dan urutkan menurut `T-Jan`. Kota mana yang paling dingin?

    ??? success "Lihat jawaban"
        Ulaanbaatar di Mongolia, −22,8 derajat. Berikutnya Novosibirsk di Rusia, −16,7 derajat.

2. Ganti **Color** di **Geo Map** menjadi `P-Jul` (curah hujan Juli). Kota mana yang paling basah? Lalu lihat Seoul: apakah angkanya masuk akal?

    ??? success "Lihat jawaban"
        Mumbai, 594,4 mm, karena musim monsun. Seoul tercatat 0, padahal Juli adalah musim hujan di sana. Kemungkinan datanya salah. Peta membantu menemukan kejanggalan seperti ini.

3. Ganti **Values** di **Choropleth Map** menjadi `Life expectancy`. Benua mana yang angka harapan hidupnya paling rendah?

    ??? success "Lihat jawaban"
        Afrika. Yang terendah Swaziland, 48,9 tahun. Yang tertinggi Hong Kong, 84,2 tahun. Indonesia 69,1 tahun.

4. Di **Network Analysis**, centang **Diameter** dan **Average shortest path length**. Apa artinya?

    ??? success "Lihat jawaban"
        **Diameter** 4: dua simpul yang paling jauh terpisah 4 langkah. **Average shortest path length** 2,29: rata-rata dua simpul terpisah sekitar 2 langkah.

5. Hubungkan **Network File** ke **Single Mode**. Pilih `person` di **Connect** dan `event` di **by**. Berapa simpul dan garisnya sekarang?

    ??? success "Lihat jawaban"
        18 simpul dan 139 garis. Acaranya hilang, dan dua perempuan dihubungkan jika pernah menghadiri acara yang sama.

## Ringkasan

- **Geo Map** menampilkan titik, dan **Choropleth Map** mewarnai wilayah.
- **Geo Coordinates** mengubah nama tempat menjadi koordinat.
- **Network Explorer** menggambar hubungan, **Network Analysis** mengukurnya, dan **Network Clustering** mencari kelompoknya.
- Derajat menunjukkan simpul yang paling terhubung.

Untuk mencocokkan hasil, pasang add-on **Geo** dan **Network** terlebih dahulu, lalu buka berkas workflow berikut di Orange lewat **File > Open**. Setelah terbuka, pilih lagi `davis.net` di **Network File** seperti pada langkah C, karena letak berkasnya berbeda di setiap komputer.

[:material-download: Unduh contoh workflow (.ows)](../assets/workflows/bab-38-geo-dan-network.ows){ .md-button .md-button--primary download="bab-38-geo-dan-network.ows" }

**Bab berikutnya:** [Bab 39: Proyek 1, Titanic](../09-proyek/bab-39-proyek-titanic.md).
