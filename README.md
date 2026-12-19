# SPK Prioritas Mitigasi Tanah Longsor Kabupaten Flores Timur

Sistem Pendukung Keputusan (SPK) berbasis web interaktif untuk memvisualisasikan **Indeks Bahaya Tanah Longsor (BNPB 2021)** dan **Kelas Elevasi (DEMNAS)** guna menentukan prioritas tindak lanjut mitigasi di Kabupaten Flores Timur.

## Daftar File Raster di Folder `data/`

1. `data/flores_timur_raw.tif` — Raster elevasi DEMNAS (Int16, EPSG:4326, 2488 × 2098 piksel, NoData `32767`).
2. `data/flores_timur_rendered.png` — Gambar RGBA hasil render elevasi untuk overlay peta.
3. `data/longsor_indeks_4326.tif` — Raster indeks bahaya tanah longsor BNPB 2021 (Float32, EPSG:4326, 2488 × 2098 piksel, NoData `-3.4028230607370965e+38`) yang sudah diselaraskan ke grid elevasi.

## Cara Menjalankan Secara Lokal

Karena browser memblokir `fetch()` pada protokol `file://`, jalankan melalui server lokal di folder project:

- **Menggunakan VS Code Live Server:** Klik kanan `index.html` → **Open with Live Server**.
- **Menggunakan Node.js:** Jalankan `npx serve -l 8000` lalu buka `http://localhost:8000`.

## Cara Kerja & Fitur Utama

- **Peta Analisis (2D & 3D):** Menampilkan basemap OpenStreetMap dengan dua layer raster yang dapat diaktifkan/dinonaktifkan, diatur transparansinya (0–100%), serta diubah urutannya (**Naikkan / Turunkan**). Mode **3D** tetap dipertahankan dengan terrain DEM, hillshade, sky, dan slider exaggeration.
- **Klik Lokasi:** Membaca nilai elevasi dan indeks bahaya langsung dari GeoTIFF asli, lalu menampilkan kategori bahaya, prioritas tindak lanjut, dan rekomendasi pada panel **Informasi Lokasi** serta ringkasan popup. Lokasi tanpa data indeks bahaya ditampilkan sebagai *"Data indeks bahaya tidak tersedia"* (bukan aman).
- **Dashboard Statistik:** Menghitung luas (hektar) dengan koreksi lintang per baris serta persentase tiap kelas bahaya, kelas elevasi, dan perbandingan silang keduanya menggunakan Chart.js.
