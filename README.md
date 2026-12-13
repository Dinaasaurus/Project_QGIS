# Peta Apotek Banjarmasin

Sistem Informasi Pemetaan Layanan Kesehatan: **Apotek Siap Sedia 24 Jam Terdekat di Banjarmasin**.

Project mata kuliah **Geoinformatika**, Program Studi Teknologi Informasi, Fakultas Teknik, Universitas Lambung Mangkurat (2026).

- **Dosen pengampu:** Erika Maulidiya, S.Kom., M.Kom
- **Disusun oleh:** Naila Atresia Rahma dan Radina Yasmin
- **Demo (GitHub Pages):** https://dinaasaurus.github.io/Project_QGIS/apotek.html

## Deskripsi

WebGIS ini memetakan **193 apotek** di lima kecamatan Kota Banjarmasin (Utara, Tengah, Timur, Selatan, Barat). Tujuannya membantu masyarakat menemukan apotek terdekat, terutama apotek yang buka 24 jam saat kondisi mendesak di malam hari. Data diolah di QGIS (termasuk analisis *buffer* jangkauan layanan 1 km), lalu dipublikasikan sebagai peta web interaktif.

## Fitur

- Peta interaktif dengan basemap OpenStreetMap atau citra satelit.
- Titik apotek dibedakan antara **reguler** dan **buka 24 jam**, dengan klaster titik saat peta di-zoom out.
- Popup informasi: foto, alamat, jam buka, rating, nomor telepon, daftar obat, dan tautan ke Google Maps.
- Pencarian berdasarkan nama atau alamat.
- Filter jam buka, kecamatan, rating, dan radius dari posisi pengguna.
- Fitur **Lokasiku** untuk mengurutkan apotek dari yang terdekat (memakai izin lokasi dari browser).
- Lapisan yang bisa dinyalakan atau dimatikan: titik apotek, area cakupan 1 km, dan batas kecamatan.
- Halaman Beranda, Peta, dan Daftar apotek.

## Struktur Repository

```
Project_QGIS/
├── apotek.html                      # Halaman utama WebGIS "Peta Apotek Banjarmasin" (Leaflet)
├── index.html                       # Peta hasil ekspor plugin qgis2web (OpenLayers)
├── apotek.csv                       # Dataset apotek
├── layers/                          # Data layer hasil ekspor qgis2web (titik apotek, buffer, batas kecamatan)
├── resources/                       # Library OpenLayers dan plugin untuk index.html (hasil ekspor qgis2web)
├── styles/                          # Definisi gaya layer (file .js) dan legenda
├── webfonts/                        # Font ikon (Font Awesome)
├── foto/                            # Foto apotek yang ditampilkan di popup
└── ril project geo (no revisi)/     # Project QGIS dan data sumbernya
    ├── Project Apotek Banjarmasin.qgz
    ├── apotek_ril.gpkg              # Titik 193 apotek (EPSG:4326)
    ├── area jangkauan 1Km.gpkg      # Buffer jangkauan 1 km (EPSG:32750 / UTM 50S)
    ├── ril_kecamatan.gpkg           # Batas kecamatan yang dipakai di project (EPSG:4326)
    ├── kecamatan_apotek.gpkg        # Batas kecamatan (data awal)
    ├── apotek_banjarmasin_bersih.csv # Data apotek hasil pembersihan (193 baris)
    └── Peta Cakupan Apotek di Banjarmasin.png  # Hasil layout peta dari QGIS
```

## Data

| Kecamatan | Jumlah apotek |
|---|---|
| Banjarmasin Utara | 55 |
| Banjarmasin Tengah | 43 |
| Banjarmasin Timur | 40 |
| Banjarmasin Barat | 33 |
| Banjarmasin Selatan | 22 |
| **Total** | **193** |

**Sumber data:** survei lapangan, penelusuran Google Maps (koordinat, alamat, jam operasional, rating, telepon), OpenStreetMap (basemap dan batas administrasi), dan data batas administrasi kecamatan.

**Catatan:** data bersifat statis. Jam buka, rating, dan nomor telepon bisa berubah sewaktu-waktu, jadi sebaiknya hubungi apotek terlebih dahulu sebelum berkunjung.

## File Project QGIS

Project QGIS ada di folder `ril project geo (no revisi)/` dengan file utama `Project Apotek Banjarmasin.qgz`.

- Path layer disimpan **relatif**, sehingga project dapat dibuka selama file `.qgz` dan semua file `.gpkg` tetap berada dalam satu folder yang sama.
- Layer pada project: **Apotek** (`apotek_ril.gpkg`), **Area jangkauan 1 Km** (`area jangkauan 1Km.gpkg`), **Batas Kecamatan** (`ril_kecamatan.gpkg`), dan basemap **OpenStreetMap** (XYZ Tiles, butuh koneksi internet).
- Cara membuka: jalankan QGIS 3, pilih **Project → Open**, lalu pilih file `.qgz` tersebut.

## Pengolahan Data

Project ini tidak memakai script program untuk pengolahan data. Seluruh pengolahan dilakukan secara manual dengan alur berikut:

1. **Pengumpulan data:** 193 titik apotek beserta alamat, kecamatan, koordinat, dan jam operasional.
2. **Pembersihan data (Microsoft Excel):** menyeragamkan penulisan nama, alamat, dan kecamatan, menghapus duplikat, memisahkan koordinat menjadi kolom `latitude` dan `longitude`, mengklasifikasikan apotek **24 jam** dan **reguler**, lalu mengekspor ke CSV.
3. **Pengolahan spasial (QGIS):** mengimpor CSV sebagai layer titik (WGS 84 / EPSG:4326), menggabungkannya dengan layer batas kecamatan, memproyeksikan ke UTM agar jarak terukur dalam meter, lalu menjalankan analisis *buffer* 1 km (jangkauan layanan). Hasil disimpan dalam format GeoPackage.
4. **Simbologi:** mengatur warna titik berdasarkan status jam operasional, transparansi buffer, dan batas kecamatan.
5. **Publikasi:** mengekspor peta dengan plugin **qgis2web**, menyusun halaman web `apotek.html`, lalu mengunggahnya ke repository ini dan mengaktifkan **GitHub Pages**.

## Dependencies

Project ini berupa situs statis (HTML, CSS, JavaScript) tanpa database, sehingga **tidak ada file `requirements.txt` atau `package.json`**.

- `apotek.html` memakai **Leaflet** untuk menampilkan peta.
- `index.html` memakai **OpenLayers** beserta plugin pendukungnya (layer switcher, pencarian layer, Photon geocoder, Font Awesome), semuanya sudah disertakan di folder `resources/` dan `webfonts/`.
- Layanan eksternal yang diakses lewat internet: tile peta [OpenStreetMap](https://www.openstreetmap.org/), citra satelit, dan Google Fonts.

## Konfigurasi dan Credential

Tidak ada API key, password, atau token yang disimpan di repository ini, sehingga tidak ada file `.env` maupun `.env.example`.

Halaman `apotek.html` memiliki panel **Admin** yang meminta *GitHub Personal Access Token*. Token tersebut diisi manual oleh admin pada browser masing-masing dan **tidak ditulis di dalam kode maupun repository**. Pengguna biasa tidak memerlukannya. Pengaturan tampilan peta berada langsung di `apotek.html`.

## Cara Menjalankan

**Cara 1: lewat browser (paling mudah)**

Buka https://dinaasaurus.github.io/Project_QGIS/apotek.html

**Cara 2: di komputer sendiri**

1. Clone atau unduh repository ini:
   ```bash
   git clone https://github.com/Dinaasaurus/Project_QGIS.git
   cd Project_QGIS
   ```
2. Buka file `apotek.html` dengan browser (klik dua kali).
3. Jika peta atau data tidak muncul karena pembatasan browser, jalankan server lokal:
   ```bash
   python -m http.server 8000
   ```
   lalu buka `http://localhost:8000/apotek.html`.

Dibutuhkan koneksi internet agar basemap dan font dapat dimuat. Fitur **Lokasiku** membutuhkan izin lokasi dari browser.

## Teknologi

Microsoft Excel, Google Maps, QGIS, plugin qgis2web, Leaflet, OpenLayers, OpenStreetMap, GitHub dan GitHub Pages.
