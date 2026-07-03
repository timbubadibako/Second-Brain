# 3.6 Perancangan Pengujian

Perancangan pengujian pada penelitian ini dibagi menjadi dua bagian utama, yaitu **pengujian fungsional** dan **pengujian logika spasial**. Pengujian fungsional diarahkan untuk memastikan bahwa fitur utama aplikasi berjalan sesuai rancangan. Sementara itu, pengujian logika spasial difokuskan untuk memastikan bahwa pemrosesan data GPS dan area wilayah menghasilkan keluaran yang sesuai dengan aturan sistem.

## 3.6.1 Pengujian Fungsional

Pengujian fungsional dilakukan untuk memeriksa apakah setiap fitur utama aplikasi dapat berjalan sesuai kebutuhan. Pengujian ini mencakup login, perekaman aktivitas lari, penyimpanan data aktivitas, pembentukan klaim wilayah, dan penampilan hasil klaim pada peta.

| No | Fitur yang Diuji         | Skenario Pengujian                  | Hasil yang Diharapkan                     |
| -- | ------------------------ | ----------------------------------- | ----------------------------------------- |
| 1  | Login pengguna           | Pengguna memasukkan akun yang valid | Sistem berhasil masuk ke dashboard        |
| 2  | Perekaman aktivitas lari | Pengguna memulai aktivitas lari     | Sistem mulai merekam waktu dan GPS        |
| 3  | Penyimpanan aktivitas    | Pengguna menyelesaikan aktivitas    | Sistem menyimpan data aktivitas lari      |
| 4  | Pemrosesan klaim wilayah | Sistem menerima data GPS aktivitas  | Sistem membentuk area klaim               |
| 5  | Penampilan peta wilayah  | Pengguna membuka halaman peta       | Sistem menampilkan wilayah klaim pengguna |
| 6  | Riwayat lari             | Pengguna membuka halaman riwayat    | Sistem menampilkan aktivitas sebelumnya   |
| 7  | Profil pengguna          | Pengguna membuka halaman profil     | Sistem menampilkan data dan progres       |

## 3.6.2 Pengujian Logika Spasial

Pengujian logika spasial dilakukan untuk memastikan bahwa proses pengolahan data lokasi berjalan sesuai aturan. Pengujian ini mencakup skenario data GPS valid, pembentukan area klaim, area baru tanpa overlap, area baru dengan overlap, konflik wilayah, dan perhitungan luas wilayah.

| No | Skenario Pengujian             | Proses yang Diuji                            | Hasil yang Diharapkan                           |
| -- | ------------------------------ | -------------------------------------------- | ----------------------------------------------- |
| 1  | Data GPS valid diterima sistem | Validasi titik GPS dan pembentukan lintasan  | Sistem menghasilkan lintasan yang dapat diproses |
| 2  | Rute membentuk area klaim      | Pembentukan geometri area                    | Sistem menghasilkan area klaim                  |
| 3  | Area baru tidak overlap        | Deteksi irisan dengan wilayah existing       | Sistem menyimpan area sebagai wilayah baru      |
| 4  | Area baru overlap              | Deteksi tumpang tindih                       | Sistem mendeteksi konflik wilayah               |
| 5  | Konflik wilayah diproses       | Resolusi konflik menggunakan operasi spasial | Sistem menghasilkan wilayah yang diperbarui     |
| 6  | Luas wilayah dihitung          | Perhitungan area menggunakan fungsi spasial  | Sistem menghasilkan luas wilayah yang konsisten |
| 7  | Hasil ditampilkan pada peta    | Visualisasi area klaim                       | Sistem menampilkan wilayah sesuai hasil olahan  |

## 3.6.3 Kriteria Keberhasilan Pengujian

Kriteria keberhasilan pengujian dalam penelitian ini meliputi:

1. Fitur inti aplikasi berjalan sesuai alur yang dirancang.
2. Data aktivitas lari dapat disimpan dan diproses tanpa kesalahan utama.
3. Area klaim wilayah dapat dibentuk dari data GPS yang valid.
4. Overlap wilayah dapat terdeteksi dan diproses sesuai aturan sistem.
5. Perhitungan luas wilayah menghasilkan nilai yang konsisten.
6. Hasil pemrosesan spasial dapat ditampilkan kembali pada antarmuka aplikasi.

Dengan pengujian tersebut, penelitian tidak hanya memastikan bahwa aplikasi dapat berjalan secara fungsional, tetapi juga membuktikan bahwa logika spasial berbasis PostGIS mampu mendukung mekanik perebutan wilayah. Hasil pengujian menjadi dasar untuk menilai kelayakan sistem sebagai aplikasi gamifikasi aktivitas lari berbasis mobile dengan mekanik *territory conquest* (Papasani & Papasani, 2025; Nishi et al., 2024).
