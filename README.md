<div align="center">
  <h1>project-data-wrangling</h1>
  <p><strong>Pemetaan dan Klasterisasi Kabupaten/Kota di Indonesia Berdasarkan Indeks Deprivasi Akses Air Layak dan Sanitasi Layak Tahun 2023–2025 Menggunakan K-Means Clustering</strong></p>

  <p align="center">
    <img src="https://img.shields.io/badge/Course-Data_Wrangling-blue?style=flat-square" alt="Course">
    <img src="https://img.shields.io/badge/Period-2023--2025-orange?style=flat-square" alt="Period">
    <img src="https://img.shields.io/badge/Status-Completed-success?style=flat-square" alt="Status">
    <img src="https://img.shields.io/badge/License-Academic-lightgrey?style=flat-square" alt="License">
  </p>

  <p align="center">
    Analisis data panel 2023–2025 untuk memetakan ketimpangan dan perubahan akses air minum layak serta sanitasi layak di 514 kabupaten/kota dan 38 provinsi Indonesia, menggabungkan data BPS, kode wilayah Kemendagri, dan batas wilayah BIG.
  </p>
</div>

## Tech Stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)

## Profil proyek

Proyek akhir mata kuliah Data Wrangling (Semester Gasal 2026/2027), Kelompok 2:

| Nama Anggota | NIM | Kelas |
|---|---|---|
| Rava Dwi Andika | 25031554039 | 25INT |
| Welfee Putri Sukardi | 25031554205 | 25INT |

## Latar belakang dan tujuan

Akses air minum layak dan sanitasi layak adalah kebutuhan dasar rumah tangga yang berkaitan dengan kesehatan masyarakat, risiko penyakit berbasis air (*waterborne diseases*), dan kualitas sumber daya manusia (SDGs Tujuan 6). Rata-rata akses nasional membaik dalam beberapa tahun terakhir, tetapi ketimpangan antarwilayah masih lebar. Data satu tahun tidak cukup untuk melihat apakah kesenjangan menyempit atau melebar, sehingga proyek ini memakai data panel 2023–2025 hingga tingkat kabupaten/kota.

Tujuan proyek ini:
1. Menggabungkan, membersihkan, dan memvalidasi data akses air minum layak dan sanitasi layak tingkat kabupaten/kota (514 wilayah) dan provinsi (38 provinsi) tahun 2023–2025 bersama kode wilayah Kemendagri dan batas administrasi BIG.
2. Menghitung tingkat ketertinggalan (*deprivation*) tiap sektor, menyusun Combined Deprivation Index (CDI), menentukan isu dominan, dan menghitung perubahan CDI 2023–2025.
3. Menguji hubungan kedua indikator dengan korelasi Spearman dan mengelompokkan wilayah lintas tahun menggunakan Pooled K-Means Clustering untuk melacak perpindahan klaster serta pergeseran isu dominan (2023 → 2025).
4. Menyusun grafik statistik dan 3 peta interaktif nasional multi-tahun (CDI, isu dominan, dan perubahan CDI).

## Metodologi dan formulasi

Tingkat ketertinggalan akses (*deprivation*) dihitung sebagai komplemen persentase akses yang dilaporkan BPS:

$$
\text{Deprivation Air} = 100 - \text{Akses Air}
$$

$$
\text{Deprivation Sanitasi} = 100 - \text{Akses Sanitasi}
$$

Combined Deprivation Index (CDI) adalah rata-rata berbobot sama (50 : 50) dari kedua nilai *deprivation* tersebut:

$$
\text{CDI} = \frac{\text{Deprivation Air} + \text{Deprivation Sanitasi}}{2}
$$

Perubahan CDI selama 2023–2025 dihitung sebagai:

$$
\text{Perubahan CDI}_{2023\text{--}2025} = \text{CDI}_{2025} - \text{CDI}_{2023}
$$

Aturan penghitungan dan pemodelan:
- Nilai hilang (*missing values*): tanda minus (`-`) pada tabel BPS diubah menjadi `pd.NA`, bukan nol dan tidak diimputasi. CDI, korelasi, dan *clustering* memakai *pairwise deletion* (dihitung hanya bila kedua indikator tersedia).
- Klasifikasi isu dominan ($\delta = \pm 2{,}0$ poin persentase):
  - Air minum: jika `deprivation_air - deprivation_sanitasi > 2,0`.
  - Sanitasi: jika `deprivation_air - deprivation_sanitasi < -2,0`.
  - Seimbang: jika selisih absolut berada pada rentang `<= 2,0`.
  - Data tidak lengkap: jika salah satu atau kedua indikator kosong.
- Status perubahan CDI ($\tau = \pm 2{,}0$ poin persentase): `Membaik` (`< -2,0`), `Memburuk` (`> +2,0`), `Relatif stabil` (`|delta| <= 2,0`), atau `Data tidak lengkap`.
- Outlier dan korelasi: outlier dideteksi per tahun dengan metode Interquartile Range (IQR) dan hanya ditandai (`is_outlier_iqr`) tanpa dihapus karena mencerminkan ketimpangan nyata. Hubungan antarindikator diuji dengan korelasi Spearman karena distribusinya miring (*skewed*) dan memuat outlier.
- Pooled K-Means Clustering (2023–2025): memakai 2 fitur (`deprivation_air` dan `deprivation_sanitasi`) yang digabung lintas tahun ($n = 1.533$ observasi lengkap) lalu distandardisasi dengan satu `StandardScaler` (*Z-score*) agar batas klaster sama di tiap tahun. Model utama memakai `k = 2` berdasarkan Silhouette Score tertinggi (`0,530`), dengan label terurut dari rata-rata CDI terendah (`Klaster 0` = ketimpangan rendah, `Klaster 1` = ketimpangan tinggi), disertai pembanding `k = 4` (`0,490`).

## Sumber data

Direktori `data/raw/` berisi 14 file sumber dari 3 instansi (BPS, Kemendagri, dan BIG) dalam 3 format (CSV, XLSX, dan GeoJSON):

| Instansi | Deskripsi Data | Format | Tahun | Lokasi File |
|---|---|---|---|---|
| Badan Pusat Statistik (BPS) | Akses sumber air minum layak & sanitasi layak menurut kabupaten/kota (6 file) | CSV | 2023–2025 | `data/raw/Persentase Rumah Tangga yang Memiliki Akses terhadap Sumber Air Minum Layak menurut Kabupaten_Kota, {2023..2025}.csv` & `data/raw/6.2.1_ Persentase rumah tangga yang memiliki akses terhadap sanitasi layak menurut kabupaten_kota, {2023..2025}.csv` |
| Badan Pusat Statistik (BPS) | Akses sumber air minum layak & sanitasi layak menurut provinsi (6 file) | CSV | 2023–2025 | `data/raw/Persentase Rumah Tangga yang Memiliki Akses terhadap Sumber Air Minum Layak Menurut Provinsi, {2023..2025}.csv` & `data/raw/Persentase Rumah Tangga menurut Provinsi dan Memiliki Akses terhadap Sanitasi Layak, {2023..2025}.csv` |
| Kementerian Dalam Negeri | Master kode dan nama resmi 514 kabupaten/kota & 38 provinsi (Kepmendagri No. 300.2.2-2138 Tahun 2025) | XLSX | 2025 | `data/raw/KODE-WILAYAH-KEPMENDAGRI-2025.xlsx` |
| Badan Informasi Geospasial (BIG) | Batas administrasi kabupaten/kota skala 1:50K | GeoJSON (Git LFS) | 2025 | `data/raw/batas_kabupaten_kota.geojson` (dapat diunduh ulang via `notebooks/scrap-geojson.ipynb` dari REST Service Satu Peta BIG) |

Catatan: File `batas_kabupaten_kota.geojson` berukuran sekitar 612 MB dan dikelola lewat Git Large File Storage (Git LFS).

## Tahapan analisis

Alur di `notebooks/notebook-air-sanitasi.ipynb` terbagi menjadi 6 tahap:

1. Inisiasi dan validasi sumber data: memuat pustaka, menetapkan ambang batas (`±2,0` pp), mendeteksi folder proyek, dan memeriksa ketersediaan ke-14 file sumber.
2. Pembersihan dan rekonsiliasi wilayah: membuang 2 baris header tambahan pada CSV BPS, mengubah `"-"` menjadi `pd.NA`, menormalisasi nama wilayah (memisahkan awalan `kabupaten` dan `kota` serta menerapkan 21 pemetaan `alias_nama`), memvalidasi penggabungan `one_to_one` untuk 514 kab/kota × 3 tahun (`1.542` baris), memeriksa rentang `0–100%`, dan menandai outlier IQR.
3. Penghitungan fitur, tren, dan korelasi Spearman: menghitung `deprivation_air`, `deprivation_sanitasi`, `CDI`, `isu_dominan`, dan `perubahan_CDI_2023_2025` untuk kabupaten/kota serta provinsi (termasuk tren 32 provinsi konsisten di luar kode Papua `91–96` dan rincian Papua Pegunungan), lalu menghitung korelasi Spearman 2023–2025.
4. Pooled K-Means Clustering dan analisis transisi: memilih 2 fitur deprivasi, menjalankan `StandardScaler` gabungan ($n = 1.533$), mengevaluasi `k = 2..6` lewat Elbow dan Silhouette, melatih model utama `k = 2` (plus pembanding `k = 4`), lalu menyusun matriks perpindahan klaster dan pergeseran isu dominan 2023 → 2025.
5. Pengolahan geospasial dan peta interaktif: memeriksa CRS (`EPSG:4326`), menyaring kode resmi (`520` fitur), memperbaiki 4 geometri invalid dengan `make_valid`, melakukan `dissolve` menjadi 514 poligon unik, menyederhanakan geometri 800 m pada proyeksi `EPSG:6933` sebelum kembali ke `EPSG:4326`, dan membuat 3 peta HTML Folium.
6. Ekspor dan pemeriksaan keluaran: menyimpan 5 file CSV (`encoding="utf-8-sig"`), 7 grafik PNG, dan 3 peta HTML ke folder `outputs/`, lalu mengecek kelengkapan seluruh file tersebut.

## Struktur direktori

```text
project-data-wrangling/
├── .gitattributes
├── .gitignore
├── README.md
├── requirements.txt
├── data/
│   └── raw/
│       ├── 6.2.1_ Persentase rumah tangga yang memiliki akses terhadap sanitasi layak menurut kabupaten_kota, 2023.csv
│       ├── 6.2.1_ Persentase rumah tangga yang memiliki akses terhadap sanitasi layak menurut kabupaten_kota, 2024.csv
│       ├── 6.2.1_ Persentase rumah tangga yang memiliki akses terhadap sanitasi layak menurut kabupaten_kota, 2025.csv
│       ├── Persentase Rumah Tangga yang Memiliki Akses terhadap Sumber Air Minum Layak menurut Kabupaten_Kota, 2023.csv
│       ├── Persentase Rumah Tangga yang Memiliki Akses terhadap Sumber Air Minum Layak menurut Kabupaten_Kota, 2024.csv
│       ├── Persentase Rumah Tangga yang Memiliki Akses terhadap Sumber Air Minum Layak menurut Kabupaten_Kota, 2025.csv
│       ├── Persentase Rumah Tangga menurut Provinsi dan Memiliki Akses terhadap Sanitasi Layak, 2023.csv
│       ├── Persentase Rumah Tangga menurut Provinsi dan Memiliki Akses terhadap Sanitasi Layak, 2024.csv
│       ├── Persentase Rumah Tangga menurut Provinsi dan Memiliki Akses terhadap Sanitasi Layak, 2025.csv
│       ├── Persentase Rumah Tangga yang Memiliki Akses terhadap Sumber Air Minum Layak Menurut Provinsi, 2023.csv
│       ├── Persentase Rumah Tangga yang Memiliki Akses terhadap Sumber Air Minum Layak Menurut Provinsi, 2024.csv
│       ├── Persentase Rumah Tangga yang Memiliki Akses terhadap Sumber Air Minum Layak Menurut Provinsi, 2025.csv
│       ├── KODE-WILAYAH-KEPMENDAGRI-2025.xlsx
│       └── batas_kabupaten_kota.geojson
├── notebooks/
│   ├── notebook-air-sanitasi.ipynb
│   └── scrap-geojson.ipynb
└── outputs/
    ├── clean_data_kabupaten_kota_2023_2025_dinamika.csv
    ├── analisis_provinsi_2023_2025_dinamika.csv
    ├── dinamika_cluster_isu_2023_2025.csv
    ├── evaluasi_kmeans_2023_2025.csv
    ├── ringkasan_cluster_2023_2025.csv
    ├── peta_CDI_nasional_2023_2025_dinamika.html
    ├── peta_isu_dominan_nasional_2023_2025_dinamika.html
    ├── peta_perubahan_CDI_2023_2025_dinamika.html
    ├── tren_CDI_nasional_2023_2025.png
    ├── tren_CDI_provinsi_2023_2025.png
    ├── tren_CDI_provinsi_terpilih_2023_2025.png
    ├── korelasi_air_sanitasi_2023_2025.png
    ├── clustering_kmeans_elbow_2023_2025.png
    ├── sebaran_cluster_2023_2025.png
    └── transisi_cluster_dan_isu_2023_2025.png
```

## Instalasi dan cara menjalankan

### 1. Kloning repositori dan tarik file LFS

Pastikan Git dan Git LFS sudah terpasang:

```bash
git clone https://github.com/rava-andika/project-data-wrangling.git
cd project-data-wrangling
git lfs install
git lfs pull
```

### 2. Buat virtual environment dan pasang dependensi

Gunakan Python 3.10 atau lebih baru:

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate

pip install -r requirements.txt
```

### 3. Jalankan notebook

- `notebooks/notebook-air-sanitasi.ipynb`: menjalankan seluruh proses data wrangling 2023–2025, korelasi Spearman, K-Means clustering, matriks transisi, grafik, dan 3 peta interaktif nasional.
- `notebooks/scrap-geojson.ipynb` (opsional): mengunduh ulang batas poligon GeoJSON secara bertahap (*batch*) dari REST Service ArcGIS BIG.

Jalankan lewat Jupyter:

```bash
jupyter notebook
```

Atau buka file `.ipynb` langsung di Visual Studio Code.

## Temuan utama

1. Rata-rata CDI kabupaten/kota turun dari 16,64 (2023) menjadi 15,38 (2024) dan 14,23 (2025). Dengan ambang `±2,0` poin persentase, 273 kabupaten/kota membaik, 210 relatif stabil, 26 memburuk, dan 5 tidak lengkap datanya.
2. Pada 2024–2025, Papua Pegunungan mencatat CDI provinsi tertinggi nasional (78,38 dan 75,38), dengan Kabupaten Nduga tertinggi di antara wilayah berdata lengkap (89,09 dan 90,54). Kabupaten Lanny Jaya tercatat 98,21 pada 2023, tetapi data air minumnya kosong pada 2024–2025. Pada 32 provinsi konsisten di luar wilayah Papua (non-kode `91–96`), rata-rata CDI provinsi turun dari 13,46 (2023) menjadi 11,14 (2025).
3. Korelasi Spearman antara akses air minum layak dan sanitasi layak bernilai positif sedang di tiap tahun: 0,519 (2023), 0,523 (2024), dan 0,491 (2025).
4. Pada model K-Means `k = 2` (*Silhouette* = `0,530`), anggota Klaster 0 (ketimpangan rendah, rata-rata CDI `9,65`) naik dari 365 → 387 → 405 kabupaten/kota, sedangkan Klaster 1 (ketimpangan tinggi, rata-rata CDI `33,16`) turun dari 146 → 123 → 107. Sebanyak 42 kabupaten/kota turun ke Klaster 0, 465 tetap, dan 2 kabupaten (Pulau Morotai dan Buol) naik ke Klaster 1. Pola perbaikan serupa muncul pada pembanding `k = 4` (*Silhouette* = `0,490`).
5. Pada periode 2023–2025, isu dominan tetap sama di 391 kabupaten/kota dan bergeser di 118 kabupaten/kota, paling banyak dari dominan Sanitasi ke Seimbang (45 kabupaten/kota).

## Daftar berkas keluaran

Hasil dari `notebooks/notebook-air-sanitasi.ipynb` disimpan di folder `outputs/` tanpa mengubah isi `data/raw/`:

| Nama Berkas | Format | Deskripsi |
|---|---|---|
| `clean_data_kabupaten_kota_2023_2025_dinamika.csv` | CSV | Dataset panel bersih 514 kabupaten/kota (2023–2025) beserta deprivation, CDI, isu dominan, Z-score, dan label klaster |
| `analisis_provinsi_2023_2025_dinamika.csv` | CSV | Dataset panel 38 provinsi (2023–2025) beserta deprivation, CDI, isu dominan, dan peringkat CDI |
| `dinamika_cluster_isu_2023_2025.csv` | CSV | Tabel perubahan CDI 2023–2025 serta status transisi klaster dan pergeseran isu dominan per kabupaten/kota |
| `evaluasi_kmeans_2023_2025.csv` | CSV | Hasil evaluasi metrik Inertia (WCSS) dan Silhouette Score K-Means untuk `k = 2..6` |
| `ringkasan_cluster_2023_2025.csv` | CSV | Profil statistik jumlah observasi dan rata-rata deprivation serta CDI tiap klaster (`k = 2`) |
| `peta_CDI_nasional_2023_2025_dinamika.html` | HTML | Peta choropleth interaktif CDI nasional dengan pemilih layer tahun 2023, 2024, dan 2025 |
| `peta_isu_dominan_nasional_2023_2025_dinamika.html` | HTML | Peta interaktif kategori isu dominan nasional multi-tahun (2023–2025) beserta label klaster |
| `peta_perubahan_CDI_2023_2025_dinamika.html` | HTML | Peta interaktif perubahan CDI (2025 dikurangi 2023) beserta status transisi klaster dan isu dominan |
| `tren_CDI_nasional_2023_2025.png` | PNG | Grafik garis tren rata-rata CDI kabupaten/kota nasional 2023–2025 |
| `tren_CDI_provinsi_2023_2025.png` | PNG | Grafik garis tren rata-rata CDI 32 provinsi konsisten (di luar kode Papua `91–96`) 2023–2025 |
| `tren_CDI_provinsi_terpilih_2023_2025.png` | PNG | Grafik tren CDI seluruh kabupaten di Provinsi Papua Pegunungan (2023–2025) |
| `korelasi_air_sanitasi_2023_2025.png` | PNG | Heatmap matriks korelasi Spearman antara akses air minum dan sanitasi per tahun (2023–2025) |
| `clustering_kmeans_elbow_2023_2025.png` | PNG | Kurva Elbow Method (Inertia) dan Silhouette Score untuk pemilihan jumlah klaster |
| `sebaran_cluster_2023_2025.png` | PNG | Scatter plot sebaran klaster K-Means kabupaten/kota per tahun (2023, 2024, 2025) beserta centroid global |
| `transisi_cluster_dan_isu_2023_2025.png` | PNG | Heatmap matriks transisi perpindahan klaster dan pergeseran isu dominan (2023 → 2025) |

> **Catatan pembacaan CSV:** Saat memuat ulang file CSV hasil ekspor di pandas, gunakan `dtype={"kode_kabupaten": "string", "kode_provinsi": "string"}` agar kode seperti `11.10` tidak terbaca sebagai angka desimal `11.1`.

## Keterbatasan metodologis

1. CDI memberi bobot sama (`50 : 50`) untuk air minum dan sanitasi, dan bukan indikator resmi kemiskinan multidimensi.
2. Tren antarwaktu bergantung pada konsistensi definisi indikator dan cakupan wilayah BPS; tabel agregat provinsi BPS 2023 belum memisahkan 4 provinsi pemekaran Papua yang dibentuk melalui UU tahun 2022.
3. Nilai `"-"` atau kosong tidak diimputasi; wilayah dengan data parsial dikecualikan secara *pairwise* saat menghitung CDI, korelasi, dan *clustering*.
4. Rata-rata CDI kabupaten/kota pada grafik tidak tertimbang jumlah penduduk atau rumah tangga.
5. *Pooled K-Means* memakai satu ruang skala (`StandardScaler`) agar batas klaster seragam lintas tahun, dan hasilnya bersifat eksploratif, bukan hubungan kausal.
6. Poligon GeoJSON disederhanakan `800` meter pada `EPSG:6933` untuk meringankan tampilan web tanpa mengubah nilai indikator, dan peta HTML tetap memerlukan koneksi internet untuk memuat pustaka JavaScript Leaflet.
