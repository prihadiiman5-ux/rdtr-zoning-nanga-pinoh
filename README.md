# RDTR Spatial Intelligence – Nanga Pinoh

Paket website statis untuk preview Netlify.

## Isi paket
- `index.html`: aplikasi web Leaflet. Geometri GeoJSON yang dipakai aplikasi saat ini tertanam di HTML dan dipertahankan apa adanya.
- `daftar_kbli.csv`, `daftar_zona_excel.csv`, `crosswalk_shp_itbx.csv`: data tabel pendukung.
- `AR_KONSEP_PR_v3.*`: shapefile pola ruang sumber.
- `AR_KONSEP_PR_v3_Blok.*`: shapefile blok sumber.

## Tampilan
Pada layar tablet/ponsel, peta dan panel analisis ditampilkan berdampingan sesuai pilihan pengguna. Pada desktop, layout tetap peta kiri dan panel kanan.

## Deploy Netlify
Publish directory: `.` (root repository). Build command: kosong/tidak diperlukan.

Catatan: file SHP sumber disertakan untuk arsip dan pengolahan lanjutan; halaman HTML saat ini memakai geometri GeoJSON yang sudah tertanam. Tidak ada koreksi geometri atau perubahan nilai luas yang dilakukan dalam paket ini.
