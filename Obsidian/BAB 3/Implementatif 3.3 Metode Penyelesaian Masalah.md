# 3.3 Metode Penyelesaian Masalah

Metode penyelesaian masalah pada penelitian ini dimulai dari identifikasi masalah berdasarkan literatur dan aplikasi sejenis. Masalah utama yang diangkat adalah belum banyaknya aplikasi lari yang memanfaatkan data GPS sebagai dasar mekanik permainan berbasis wilayah. Aplikasi lari pada umumnya telah mampu mencatat jarak, durasi, kecepatan, dan rute, tetapi belum banyak yang mengolah rute GPS menjadi area klaim yang dapat diperebutkan dalam mekanik gamifikasi.

Setelah masalah diidentifikasi, hasil identifikasi tersebut diterjemahkan menjadi kebutuhan sistem. Kebutuhan tersebut meliputi kebutuhan untuk merekam data GPS aktivitas lari, membentuk area klaim dari data aktivitas, menghitung luas area, mendeteksi tumpang tindih dengan wilayah lain, serta menyusun aturan konflik wilayah antar pengguna. Kebutuhan tersebut kemudian menjadi dasar untuk merancang mekanik perebutan wilayah yang sesuai dengan karakter aktivitas lari dan perilaku pengguna aplikasi mobile.

Metode penyelesaian masalah yang digunakan dalam penelitian ini adalah **algoritma spasial berbasis PostGIS**. PostGIS digunakan karena sistem membutuhkan operasi geometri, bukan sekadar penyimpanan data lokasi. Data GPS pengguna tidak hanya disimpan sebagai titik koordinat, tetapi diolah menjadi bentuk geometri yang dapat digunakan sebagai dasar klaim wilayah. Dengan demikian, PostGIS diposisikan sebagai inti penyelesaian masalah spasial pada sistem (Papasani & Papasani, 2025).

Secara umum, alur penyelesaian masalah dalam penelitian ini adalah sebagai berikut:

1. Pengguna melakukan aktivitas lari melalui aplikasi mobile.
2. Aplikasi merekam data GPS berupa titik koordinat selama aktivitas berlangsung.
3. Sistem mengirimkan data aktivitas ke backend service.
4. Backend menyimpan data aktivitas ke database.
5. Data GPS diproses menjadi geometri lintasan.
6. Sistem membentuk area klaim berdasarkan aturan mekanik yang ditentukan.
7. Area klaim dihitung luasnya menggunakan fungsi spasial.
8. Sistem memeriksa apakah area klaim baru bertumpang tindih dengan wilayah yang sudah ada.
9. Jika tidak terjadi overlap, area klaim ditambahkan sebagai wilayah pengguna.
10. Jika terjadi overlap, sistem menjalankan logika konflik wilayah.
11. Hasil akhir berupa wilayah baru, pembaruan wilayah lama, atau status konflik ditampilkan pada aplikasi.

Fungsi-fungsi PostGIS yang relevan dalam metode penyelesaian masalah ini antara lain `ST_Intersects`, `ST_Difference`, `ST_UnaryUnion`, `ST_Area`, `ST_Node`, `ST_Polygonize`, dan `ST_Buffer`. Fungsi `ST_Intersects` digunakan untuk mendeteksi apakah area klaim baru beririsan dengan area yang sudah ada. Fungsi `ST_Difference` dapat digunakan untuk memotong bagian area yang bertumpang tindih. Fungsi `ST_UnaryUnion` dapat digunakan untuk menggabungkan geometri agar hasilnya lebih konsisten. Fungsi `ST_Area` digunakan untuk menghitung luas wilayah, sedangkan `ST_Node` dan `ST_Polygonize` dapat digunakan dalam proses pembentukan area dari lintasan. Fungsi `ST_Buffer` dapat digunakan apabila aturan sistem membutuhkan pembentukan area berdasarkan radius tertentu dari lintasan pengguna.

Setelah rancangan logika sistem selesai, tahap berikutnya adalah menyusun mekanisme pengujian untuk memeriksa kesesuaian fungsi sistem dan validitas hasil pengolahan spasial. Pengujian diarahkan untuk memastikan bahwa data GPS valid dapat menghasilkan area klaim yang sesuai, overlap wilayah dapat terdeteksi, konflik wilayah dapat diproses menurut aturan sistem, dan keluaran akhir yang ditampilkan pada aplikasi tetap konsisten dengan tujuan penelitian.
