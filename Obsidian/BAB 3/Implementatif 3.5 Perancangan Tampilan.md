# 3.5 Perancangan Tampilan

Perancangan tampilan pada aplikasi ini diarahkan untuk mendukung dua tujuan utama, yaitu **kemudahan penggunaan** dan **penguatan pengalaman gamifikasi**. Antarmuka aplikasi tidak cukup hanya menampilkan statistik aktivitas, tetapi juga harus mampu memvisualisasikan progres wilayah, hasil klaim, dan posisi pengguna dalam sistem permainan.

Halaman utama yang dirancang dalam aplikasi ini meliputi:

1. Halaman login atau registrasi.
2. Halaman dashboard aktivitas.
3. Halaman peta wilayah.
4. Halaman perekaman aktivitas lari.
5. Halaman riwayat lari dan statistik.
6. Halaman hasil klaim atau konflik wilayah.
7. Halaman profil dan progres pengguna.

## 3.5.1 Halaman Login atau Registrasi

Halaman login atau registrasi digunakan sebagai pintu masuk pengguna ke dalam aplikasi. Pada halaman ini, pengguna dapat membuat akun atau masuk menggunakan akun yang sudah tersedia. Data akun diperlukan agar setiap aktivitas lari, wilayah klaim, dan progres permainan dapat dikaitkan dengan pengguna tertentu.

## 3.5.2 Halaman Dashboard Aktivitas

Halaman dashboard berfungsi sebagai halaman utama setelah pengguna masuk ke aplikasi. Halaman ini menampilkan ringkasan aktivitas pengguna, seperti total jarak lari, jumlah wilayah yang diklaim, skor, dan progres terbaru. Dashboard juga menjadi titik awal bagi pengguna untuk memulai aktivitas lari atau melihat peta wilayah.

## 3.5.3 Halaman Peta Wilayah

Halaman peta wilayah merupakan elemen visual terpenting dalam aplikasi karena halaman ini menampilkan hasil mekanik perebutan wilayah. Pada halaman ini, pengguna dapat melihat wilayah yang telah diklaim, wilayah milik pengguna lain, serta area yang berpotensi menjadi target klaim. Visualisasi peta membantu pengguna memahami progres permainan secara spasial, bukan hanya melalui angka atau skor.

## 3.5.4 Halaman Perekaman Aktivitas Lari

Halaman perekaman aktivitas digunakan ketika pengguna melakukan lari. Halaman ini menampilkan informasi seperti waktu, jarak, kecepatan, dan rute yang sedang ditempuh. Selama aktivitas berlangsung, aplikasi merekam titik GPS pengguna untuk kemudian diproses menjadi data lintasan.

## 3.5.5 Halaman Riwayat Lari dan Statistik

Halaman riwayat lari dan statistik digunakan untuk menampilkan daftar aktivitas yang pernah dilakukan pengguna. Informasi yang ditampilkan dapat berupa tanggal aktivitas, jarak, durasi, rute, luas area yang diperoleh, serta status klaim wilayah. Halaman ini membantu pengguna mengevaluasi progres olahraga dan progres permainan.

## 3.5.6 Halaman Hasil Klaim atau Konflik Wilayah

Halaman hasil klaim menampilkan status setelah data aktivitas lari diproses oleh sistem. Jika klaim berhasil, aplikasi menampilkan wilayah baru yang diperoleh pengguna. Jika terjadi overlap atau konflik wilayah, aplikasi menampilkan informasi konflik dan hasil penyelesaian berdasarkan aturan sistem. Halaman ini penting untuk memberikan umpan balik langsung kepada pengguna.

## 3.5.7 Halaman Profil dan Progres Pengguna

Halaman profil menampilkan data pengguna, statistik keseluruhan, total wilayah yang dimiliki, pencapaian, dan posisi pengguna dalam sistem. Halaman ini dapat mendukung unsur gamifikasi karena pengguna dapat melihat perkembangan dan capaian yang sudah diperoleh.

Alur navigasi antarhalaman perlu dibuat sederhana, konsisten, dan mudah dipahami. Halaman dashboard menjadi pusat navigasi menuju perekaman aktivitas, peta wilayah, riwayat lari, dan profil. Dengan rancangan ini, pengguna dapat dengan mudah memahami hubungan antara aktivitas lari, pemrosesan wilayah, dan hasil gamifikasi.
