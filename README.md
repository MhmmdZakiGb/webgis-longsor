SPK Prioritas Mitigasi Tanah Longsor Kabupaten Flores Timur

Sistem pendukung keputusan berbasis peta interaktif untuk melihat sebaran indeks bahaya tanah longsor di Kabupaten Flores Timur, memahami karakteristik ketinggian (elevasi) wilayahnya, dan mengetahui prioritas tindak lanjut di setiap lokasi.

Demo: https://mitigasi-longsor-flotim.netlify.app/

Sistem ini adalah gambaran awal untuk menentukan prioritas peninjauan. Sistem ini bukan peta risiko dan bukan pengganti survei lapangan.

Fungsi
Menampilkan sebaran indeks bahaya tanah longsor dalam lima kelas.
Menampilkan kelas elevasi sebagai informasi karakteristik wilayah.
Memberi informasi per lokasi: klik titik di peta untuk melihat koordinat, indeks bahaya, elevasi, prioritas, dan rekomendasi tindak lanjut.
Merangkum hasil analisis dalam panel ringkasan dan grafik: luas serta persentase tiap kelas, dan perbandingan bahaya terhadap elevasi.
Fitur
Peta interaktif (zoom, geser, tombol Reset ke posisi awal Flores Timur) dengan koordinat kursor.
Sidebar kontrol di sisi kanan berisi Daftar Layer, Peta Dasar, Legenda Bahaya, dan Legenda Elevasi. Sidebar bisa diciutkan.
Dua layer raster (Indeks Bahaya Longsor dan Kelas Elevasi), masing-masing dapat diaktifkan atau dimatikan dan diatur transparansinya.
Pilihan peta dasar: Jalan (OpenStreetMap) dan Satelit (Esri World Imagery).
Popup informasi lokasi pada titik yang diklik. Area tanpa data menampilkan pesan "tidak ada data", bukan nilai.
Panel kiri dengan tiga kartu ringkasan dan tiga tab: Analisis (distribusi kelas bahaya, distribusi kelas elevasi, grafik perbandingan bahaya x elevasi), Prioritas (lima kategori tindak lanjut), dan Metode & Data.
Panduan Cara Baca.
Tampilan responsif: di layar kecil, sidebar kontrol dibuka lewat tombol Kontrol Peta dan tampil sebagai panel penuh layar.
Data
Data	Sumber	Keterangan
Indeks bahaya tanah longsor	BNPB (2021)	Nilai 0 sampai 1, resolusi asli 100 m, EPSG:3395, sudah dipotong sesuai wilayah
Elevasi	DEMNAS (Ina-Geoportal, BIG)	Int16, EPSG:4326, resolusi sekitar 30 m, 2488 x 2098 piksel
Peta dasar	OpenStreetMap, Esri World Imagery	Ditampilkan lewat tile web

Extent data (EPSG:4326): barat 122.64803, timur 123.33916, selatan -8.64617, utara -8.06338.

File di folder data/
File	Fungsi
flores_timur_raw.tif	Raster elevasi asli (mdpl). Dibaca di browser untuk nilai elevasi saat klik dan untuk statistik
flores_timur_rendered.png	Gambar kelas elevasi berwarna, dipakai sebagai tampilan layer elevasi (extent sama dengan raster)
longsor_indeks_4326.tif	Raster indeks bahaya yang sudah diselaraskan ke grid elevasi (Float32, NoData sangat kecil). Dibaca untuk nilai, kelas, dan statistik
Pengolahan data

Dua raster memiliki CRS dan resolusi berbeda, sehingga indeks bahaya diselaraskan ke grid elevasi:

Raster indeks bahaya direproyeksi dari EPSG:3395 ke EPSG:4326.
Hasilnya diselaraskan ke grid elevasi (2488 x 2098 piksel, extent sama) dengan resampling nearest neighbor, sehingga nilai asli indeks tidak berubah.
Hasilnya disimpan sebagai data/longsor_indeks_4326.tif (Float32, NoData -3.4028230607370965e+38).

Contoh perintah setara dengan GDAL:

gdalwarp -t_srs EPSG:4326 \
  -te 122.64803388462475 -8.646170985328775 123.33915863800279 -8.063381703742317 \
  -ts 2488 2098 -r near \
  -srcnodata -3.4028230607370965e+38 -dstnodata -3.4028230607370965e+38 \
  Longsor_Raw_Data.tif data/longsor_indeks_4326.tif
Klasifikasi
Indeks bahaya (5 kelas, interval sama)
Nilai indeks	Kategori	Prioritas
0,0 - 0,2	Sangat Rendah	Pantau rutin
> 0,2 - 0,4	Rendah	Pantau berkala
> 0,4 - 0,6	Sedang	Perlu perhatian
> 0,6 - 0,8	Tinggi	Prioritas tinggi
> 0,8 - 1,0	Sangat Tinggi	Prioritas utama

Klasifikasi lima kelas ini dibuat dengan interval sama dan bukan klasifikasi resmi BNPB. Batas atas tiap kelas bersifat inklusif.

Elevasi
Rentang (mdpl)	Kelas
0 - 50	Pesisir
51 - 200	Dataran rendah
201 - 500	Dataran sedang
501 - 1000	Dataran tinggi
> 1000	Pegunungan

Elevasi dipakai sebagai informasi konteks, bukan penentu tingkat bahaya.

Cara kerja analisis
Nilai indeks bahaya pada suatu lokasi dibaca dari raster, lalu dimasukkan ke salah satu dari lima kelas.
Kelas bahaya menentukan kategori prioritas dan rekomendasi tindak lanjut.
Nilai elevasi pada lokasi yang sama dibaca dan ditampilkan sebagai konteks.
Statistik dihitung dari piksel valid, dengan luas piksel dikoreksi menurut lintang (data dalam derajat).
Lokasi yang tidak memiliki nilai indeks bahaya ditampilkan sebagai "Tidak ada data", bukan sebagai aman.
Hasil ringkas
Luas wilayah yang memiliki data elevasi: sekitar 175.953 ha. Elevasi tertinggi 1.701 mdpl.
Luas wilayah yang memiliki data indeks bahaya: sekitar 122.336 ha.
Dari area yang memiliki data indeks bahaya: Sangat Rendah 5,3%, Rendah 38,5%, Sedang 1,0%, Tinggi 31,4%, dan Sangat Tinggi 23,7%. Kelas Tinggi dan Sangat Tinggi bersama-sama sekitar 55,1%.
Kelas Sedang kecil karena nilai indeks pada data asli mengelompok pada beberapa nilai tertentu, sehingga sedikit piksel berada pada rentang tersebut.
Struktur folder
.
├── index.html
├── style.css
├── script.js
├── README.md
└── data/
    ├── flores_timur_raw.tif
    ├── flores_timur_rendered.png
    └── longsor_indeks_4326.tif
Teknologi

HTML, CSS, dan JavaScript tanpa framework build dan tanpa backend. Library dimuat lewat CDN:

MapLibre GL JS 4.7.1 (peta)
geotiff.js 2.1.3 (membaca GeoTIFF di browser)
Chart.js 4.4.1 (grafik)
Font: Plus Jakarta Sans dan JetBrains Mono (Google Fonts)
Menjalankan secara lokal

Aplikasi membaca file raster lewat fetch, sehingga harus dijalankan lewat server lokal (tidak bisa dibuka langsung lewat file://).

# Pilihan 1: Python
python -m http.server 5500

# Pilihan 2: Node.js
npx serve .

Lalu buka http://127.0.0.1:5500 (atau alamat yang ditampilkan). Dengan ekstensi Live Server di VS Code, klik kanan index.html lalu pilih Open with Live Server.

Deploy ke Netlify
Pastikan seluruh isi proyek, termasuk folder data/ dan ketiga file di dalamnya, ikut ter-upload.
Lewat GitHub: di Netlify pilih Add new site, Import an existing project, lalu pilih repositori. Kosongkan build command dan isi publish directory dengan . (root).
Lewat upload manual: seret folder proyek ke halaman Deploys di Netlify.
Setiap perubahan baru perlu di-push (atau di-upload ulang) agar situs diperbarui.
Cara menggunakan
Buka sidebar kontrol di sisi kanan (di HP, ketuk tombol Kontrol Peta).
Aktifkan atau matikan layer, lalu geser transparansinya.
Pilih peta dasar Jalan atau Satelit.
Klik lokasi pada peta untuk melihat popup informasi lokasi.
Gunakan panel kiri untuk melihat ringkasan, grafik, prioritas, serta metode dan data.
Klik Cara Baca untuk panduan singkat.
Keterbatasan
Sistem hanya memakai indeks bahaya dan elevasi. Data paparan, kerentanan, dan kapasitas tidak digunakan, sehingga hasilnya bukan peta risiko.
Resolusi indeks bahaya (100 m) lebih kasar daripada elevasi (sekitar 30 m).
Sebagian daratan memiliki data elevasi tetapi tidak memiliki data indeks bahaya. Area itu ditampilkan sebagai "Tidak ada data" dan bukan berarti aman.
Hasil belum divalidasi dengan data kejadian longsor di lapangan.
Rekomendasi bersifat gambaran awal berbasis data, bukan kepastian bahwa longsor akan terjadi.
Dasar peraturan
Undang-Undang Nomor 24 Tahun 2007 tentang Penanggulangan Bencana
Undang-Undang Nomor 26 Tahun 2007 tentang Penataan Ruang (beserta perubahannya)
Peraturan Menteri Pekerjaan Umum Nomor 22/PRT/M/2007 tentang Pedoman Penataan Ruang Kawasan Rawan Bencana Longsor

Periksa versi dan status terbaru peraturan di JDIH sebelum dikutip.

Atribusi dan lisensi data
Indeks bahaya tanah longsor: Badan Nasional Penanggulangan Bencana (BNPB), 2021.
Elevasi: DEMNAS, Badan Informasi Geospasial (BIG).
Peta dasar: © OpenStreetMap contributors; Esri World Imagery (Esri, Maxar, Earthstar Geographics, dan kontributor lain).
Periksa ketentuan lisensi dan penggunaan tiap sumber data sebelum penggunaan di luar keperluan akademik.
Tim
Kelompok: [ISI]
Anggota: [ISI]
Mata kuliah: [ISI]
Dosen pengampu: [ISI]
Tahun: [ISI]