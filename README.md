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
    Analisis kewilayahan multi-tahun (2023–2025) untuk mengidentifikasi disparitas dan dinamika akses air minum layak serta sanitasi layak pada 514 kabupaten/kota dan 38 provinsi di Indonesia menggunakan integrasi data statistik BPS, kodifikasi wilayah Kemendagri, dan batas spasial BIG.
  </p>
</div>

## Tech Stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)

## Profil Proyek

Proyek ini disusun sebagai Proyek Akhir Mata Kuliah Data Wrangling (Semester Gasal 2026/2027).

Disusun oleh **Kelompok 2**:

| Nama Anggota | NIM | Kelas |
|---|---|---|
| Rava Dwi Andika | 25031554039 | 25INT |
| Welfee Putri Sukardi | 25031554205 | 25INT |

## Latar Belakang dan Tujuan

Akses terhadap sumber air minum layak dan fasilitas sanitasi layak merupakan kebutuhan dasar rumah tangga yang berkaitan langsung dengan kesehatan masyarakat, penurunan risiko penyakit berbasis air (*waterborne diseases*), dan kualitas sumber daya manusia (SDGs Tujuan 6). Meskipun rata-rata akses nasional terus meningkat, disparitas antarwilayah masih cukup tajam. Analisis satu tahun saja tidak cukup untuk melihat apakah ketimpangan membaik atau melebar, sehingga diperlukan integrasi data panel multi-tahun (**2023–2025**) hingga tingkat kabupaten/kota.

Tujuan utama proyek ini adalah:
1. Mengintegrasikan, membersihkan, dan memvalidasi data akses air minum layak dan sanitasi layak tingkat kabupaten/kota (514 wilayah) dan provinsi (38 provinsi) tahun **2023–2025** dengan referensi wilayah resmi Kemendagri dan batas spasial BIG.
2. Menghitung tingkat ketertinggalan (*deprivation*) masing-masing sektor, menyusun **Combined Deprivation Index (CDI)**, menentukan **isu dominan**, serta menghitung **perubahan CDI 2023–2025**.
3. Menganalisis hubungan antarindikator menggunakan **korelasi Spearman** serta mengelompokkan karakteristik ketimpangan wilayah lintas tahun menggunakan **Pooled K-Means Clustering** untuk melacak **perpindahan klaster** dan **pergeseran isu dominan** (2023 → 2025).
4. Menyajikan visualisasi statistik dan **3 peta interaktif nasional multi-tahun** (CDI, isu dominan, dan perubahan CDI).

## Metodologi dan Formulasi

Tingkat ketertinggalan akses (*deprivation*) dihitung sebagai komplemen dari persentase akses yang dilaporkan oleh BPS:

$$
\text{Deprivation Air} = 100 - \text{Akses Air}
$$

$$
\text{Deprivation Sanitasi} = 100 - \text{Akses Sanitasi}
$$

**Combined Deprivation Index (CDI)** merupakan rerata tidak berbobot (50 : 50) dari kedua dimensi ketertinggalan tersebut:

$$
\text{CDI} = \frac{\text{Deprivation Air} + \text{Deprivation Sanitasi}}{2}
$$

Dinamika ketimpangan periode 2023–2025 dihitung sebagai:

$$
\text{Perubahan CDI}_{2023\text{--}2025} = \text{CDI}_{2025} - \text{CDI}_{2023}
$$

Ketentuan penghitungan dan pemodelan:
- **Nilai Hilang (*Missing Values*):** Tanda minus (`-`) pada sumber BPS dikonversi menjadi `pd.NA` (tidak diisi nol dan tidak diimputasi). CDI, korelasi, dan *clustering* menerapkan *pairwise deletion* (dihitung hanya bila kedua indikator lengkap).
- **Klasifikasi Isu Dominan ($\delta = \pm 2{,}0$ poin persentase):**
  - **Air minum:** jika `deprivation_air - deprivation_sanitasi > 2,0`.
  - **Sanitasi:** jika `deprivation_air - deprivation_sanitasi < -2,0`.
  - **Seimbang:** jika selisih absolut berada pada rentang `<= 2,0`.
  - **Data tidak lengkap:** jika salah satu atau kedua indikator kosong.
- **Status Perubahan CDI ($\tau = \pm 2{,}0$ poin persentase):** `Membaik` (`< -2,0`), `Memburuk` (`> +2,0`), `Relatif stabil` (`|delta| <= 2,0`), atau `Data tidak lengkap`.
- **Deteksi Outlier & Korelasi:** Outlier dideteksi per tahun menggunakan metode **Interquartile Range (IQR)** dan hanya ditandai (`is_outlier_iqr`) tanpa dihapus karena mencerminkan ketimpangan nyata. Hubungan antarindikator diuji dengan **korelasi Spearman** karena distribusi miring (*skewed*) dan mengandung outlier.
- **Pooled K-Means Clustering (2023–2025):** Menggunakan 2 fitur (`deprivation_air` dan `deprivation_sanitasi`) yang digabung lintas tahun ($n = 1.533$ observasi lengkap) dan distandardisasi dengan satu **`StandardScaler` (*Z-score*)** agar batas klaster konsisten antar-tahun. Jumlah klaster utama **`k = 2`** dipilih berdasarkan **Silhouette Score tertinggi (`0,530`)** dengan label terurut berdasarkan rata-rata CDI menaik (`Klaster 0` = ketimpangan rendah, `Klaster 1` = ketimpangan tinggi), dilengkapi hasil **`k = 4`** (`0,490`) sebagai pembanding.

## Sumber Data

Proyek ini mengintegrasikan **14 file** dari **3 instansi resmi** dalam **3 format berbeda** di direktori `data/raw/`:

| Instansi | Deskripsi Data | Format | Tahun | Lokasi File |
|---|---|---|---|---|
| Badan Pusat Statistik (BPS) | Akses sumber air minum layak & sanitasi layak menurut kabupaten/kota (6 file) | CSV | 2023–2025 | `data/raw/Persentase Rumah Tangga yang Memiliki Akses terhadap Sumber Air Minum Layak menurut Kabupaten_Kota, {2023..2025}.csv` & `data/raw/6.2.1_ Persentase rumah tangga yang memiliki akses terhadap sanitasi layak menurut kabupaten_kota, {2023..2025}.csv` |
| Badan Pusat Statistik (BPS) | Akses sumber air minum layak & sanitasi layak menurut provinsi (6 file) | CSV | 2023–2025 | `data/raw/Persentase Rumah Tangga yang Memiliki Akses terhadap Sumber Air Minum Layak Menurut Provinsi, {2023..2025}.csv` & `data/raw/Persentase Rumah Tangga menurut Provinsi dan Memiliki Akses terhadap Sanitasi Layak, {2023..2025}.csv` |
| Kementerian Dalam Negeri | Master kode dan nama resmi 514 kabupaten/kota & 38 provinsi (Kepmendagri No. 300.2.2-2138 Tahun 2025) | XLSX | 2025 | `data/raw/KODE-WILAYAH-KEPMENDAGRI-2025.xlsx` |
| Badan Informasi Geospasial (BIG) | Batas administrasi kabupaten/kota skala 1:50K | GeoJSON (Git LFS) | 2025 | `data/raw/batas_kabupaten_kota.geojson` (dapat diunduh ulang via `notebooks/scrap-geojson.ipynb` dari REST Service Satu Peta BIG) |

Catatan: File `batas_kabupaten_kota.geojson` berukuran sekitar 612 MB dan dikelola menggunakan Git Large File Storage (Git LFS).

## Tahapan Analisis (Data Wrangling Pipeline)

Alur kerja pada `notebooks/notebook-air-sanitasi.ipynb` terbagi menjadi 6 tahapan teknis utama:

1. **Inisiasi & Validasi Sumber Data:** Memuat pustaka, menetapkan konstanta ambang batas (`±2,0` pp), mendeteksi direktori proyek secara portabel, dan memverifikasi ketersediaan seluruh 14 file sumber.
2. **Pembersihan, Rekonsiliasi Wilayah & Profiling (*Raw Cleaning*):** Membuang 2 baris metadata CSV BPS, mengonversi tanda `"-"` ke `pd.NA`, menormalisasi nama wilayah (memisahkan awalan `kabupaten` vs `kota` serta 21 pemetaan `alias_nama`), validasi penggabungan `one_to_one` untuk 514 kab/kota × 3 tahun (`1.542` baris), validasi rentang `0–100%`, serta penandaan outlier IQR.
3. **Feature Engineering, Tren & Korelasi Spearman:** Menghitung `deprivation_air`, `deprivation_sanitasi`, `CDI`, `isu_dominan`, dan `perubahan_CDI_2023_2025` untuk kabupaten/kota serta provinsi (termasuk tren 32 provinsi konsisten di luar kode Papua `91–96` dan fokus provinsi CDI tertinggi Papua Pegunungan), lalu mengevaluasi korelasi Spearman 2023–2025.
4. **Pooled K-Means Clustering & Analisis Dinamika Transisi:** Melakukan *feature selection* 2 fitur deprivasi, *pooled* `StandardScaler` ($n = 1.533$), evaluasi `k = 2..6` (Elbow & Silhouette), pemodelan utama `k = 2` (plus pembanding `k = 4`), serta penyusunan matriks transisi klaster dan pergeseran isu dominan 2023 → 2025.
5. **Pengolahan Geospasial & Pemetaan Interaktif Nasional:** Audit CRS (`EPSG:4326`), penyaringan kode resmi (`520` fitur), perbaikan geometri invalid (`make_valid`, 4 fitur), `dissolve` menjadi 514 poligon unik, simplifikasi 800 m pada proyeksi metrik `EPSG:6933` sebelum dikembalikan ke `EPSG:4326`, serta pembuatan 3 peta HTML interaktif Folium.
6. **Ekspor Artefak & Verifikasi Output:** Menyimpan 5 file CSV bersih/ringkasan (`encoding="utf-8-sig"`), 7 grafik PNG, dan 3 peta HTML interaktif ke folder `outputs/` disertai audit otomatis kelengkapan file.

## Struktur Direktori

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

## Panduan Instalasi dan Menjalankan Proyek

### 1. Kloning Repositori dan Menarik Objek LFS

Pastikan Git dan Git LFS telah terinstal pada sistem Anda:

```bash
git clone https://github.com/rava-andika/project-data-wrangling.git
cd project-data-wrangling
git lfs install
git lfs pull
```

### 2. Membuat Virtual Environment dan Menginstal Dependensi

Disarankan menggunakan Python versi 3.10 atau yang lebih baru:

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate

pip install -r requirements.txt
```

### 3. Menjalankan Notebook

- **Analisis & Pemetaan Utama:** Jalankan `notebooks/notebook-air-sanitasi.ipynb` untuk mereproduksi seluruh pipeline data wrangling 2023–2025, analisis korelasi Spearman, K-Means clustering, matriks transisi, grafik, serta 3 peta interaktif nasional.
- **Pengunduhan Data Spasial (Opsional):** Jalankan `notebooks/scrap-geojson.ipynb` jika ingin mengunduh ulang batas poligon GeoJSON langsung dari REST Service ArcGIS BIG secara bertahap (*batch*).

Eksekusi notebook dapat dilakukan melalui Jupyter:

```bash
jupyter notebook
```

Atau buka file notebook langsung melalui Visual Studio Code.

## Temuan Utama Analisis

1. **Tren Nasional Membaik:** Rata-rata CDI kabupaten/kota turun dari **16,64** (2023) menjadi **15,38** (2024) dan **14,23** (2025). Dengan ambang perubahan `±2,0` poin persentase, sebanyak **273 kabupaten/kota** membaik, **210** relatif stabil, **26** memburuk, dan **5** data tidak lengkap.
2. **Provinsi Prioritas & Catatan Wilayah Papua:** Pada 2024–2025, **Papua Pegunungan** mencatat CDI provinsi tertinggi nasional (**78,38** dan **75,38**), dengan **Kabupaten Nduga** tertinggi di antara wilayah berdata lengkap (**89,09** dan **90,54**; Kabupaten Lanny Jaya tercatat CDI **98,21** pada 2023 namun data air minum 2024–2025 kosong). Pada 32 provinsi konsisten di luar wilayah Papua (non-kode `91–96`), rata-rata CDI provinsi turun dari **13,46** (2023) menjadi **11,14** (2025).
3. **Korelasi Positif Konsisten (Spearman):** Akses air minum layak dan sanitasi layak berkorelasi positif sedang secara konsisten di seluruh tahun pengamatan: **0,519** (2023), **0,523** (2024), dan **0,491** (2025).
4. **Dinamika Klaster K-Means (2023–2025):** Pada model utama **`k = 2`** (*Silhouette* = `0,530`), anggota **Klaster 0** (ketimpangan rendah, rata-rata CDI `9,65`) meningkat dari **365 → 387 → 405** kabupaten/kota, sedangkan **Klaster 1** (ketimpangan tinggi, rata-rata CDI `33,16`) menurun dari **146 → 123 → 107**. Sebanyak **42 kabupaten/kota** turun ke Klaster 0 (membaik), **465** tetap, dan **2 kabupaten** (Pulau Morotai dan Buol) naik ke Klaster 1. Pola perbaikan serupa tampak pada pembanding **`k = 4`** (*Silhouette* = `0,490`).
5. **Pergeseran Isu Dominan (2023–2025):** Sebanyak **391 kabupaten/kota** memiliki isu dominan tetap dan **118 kabupaten/kota** bergeser, dengan transisi terbanyak dari dominan **Sanitasi → Seimbang** (**45 kabupaten/kota**).

## Daftar Berkas Keluaran (Outputs)

Seluruh artefak hasil eksekusi `notebooks/notebook-air-sanitasi.ipynb` disimpan di direktori `outputs/` tanpa menimpa data mentah:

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

## Keterbatasan Metodologis

1. **Pembobotan Setara:** CDI memberikan bobot yang sama (`50 : 50`) pada dimensi air minum dan sanitasi, serta bukan merupakan indikator resmi kemiskinan multidimensi.
2. **Cakupan Pemekaran Wilayah:** Tren antarwaktu bergantung pada konsistensi definisi indikator dan cakupan wilayah BPS (tabel agregat provinsi BPS 2023 belum menyajikan data terpisah untuk 4 provinsi pemekaran Papua yang dibentuk melalui UU tahun 2022).
3. **Perlakuan Nilai Hilang:** Nilai `"-"` atau kosong tidak diimputasi; wilayah dengan data parsial dikeluarkan secara *pairwise* saat menghitung CDI, korelasi, dan *clustering*.
4. **Rata-rata Tidak Tertimbang:** Rata-rata CDI kabupaten/kota pada grafik bersifat sederhana (tidak tertimbang jumlah penduduk atau rumah tangga).
5. **Karakteristik Clustering Eksploratif:** *Pooled K-Means* memakai satu ruang skala (*StandardScaler*) demi konsistensi batas klaster lintas tahun dan bersifat deskriptif-eksploratif, bukan hubungan kausalitas.
6. **Simplifikasi Geometri Web:** Poligon GeoJSON disederhanakan (`800` meter pada `EPSG:6933`) khusus untuk performa visualisasi web tanpa mengubah nilai indikator, dan peta HTML tetap memerlukan koneksi internet untuk memuat pustaka JavaScript Leaflet.
