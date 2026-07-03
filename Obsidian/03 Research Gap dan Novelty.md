# Research Gap dan Novelty

## Research Gap
Penelitian sebelumnya telah membahas motivasi aktivitas fisik, penggunaan aplikasi kebugaran digital, gamifikasi pada aplikasi olahraga, retensi penggunaan fitness app, interaksi sosial dalam multiplayer gamification, dan territorial control pada location-based game. Namun, kajian-kajian tersebut umumnya masih berdiri sendiri dan belum terintegrasi pada konteks aktivitas lari berbasis mobile.

Secara lebih spesifik, belum banyak penelitian yang menggabungkan aktivitas lari berbasis GPS dengan mekanik `territory conquest` dalam satu aplikasi gamifikasi. Penelitian tentang aplikasi lari seperti Strava umumnya berfokus pada dampaknya terhadap kesehatan dan motivasi, bukan pada pembentukan mekanik permainan baru yang memanfaatkan karakter spasial dari data lari. Di sisi lain, penelitian location-based game memang membahas territorial control, tetapi tidak diarahkan pada aktivitas lari nyata dan tidak mengolah rute lari menjadi area klaim wilayah.

Selain itu, belum banyak penelitian yang secara eksplisit menerapkan algoritma spasial berbasis PostGIS untuk membentuk area klaim, menghitung luas wilayah, mendeteksi tumpang tindih, dan menyelesaikan konflik wilayah pada konteks gamifikasi aktivitas lari. Kebutuhan ini penting karena mekanik `territory conquest` tidak dapat berjalan hanya dengan penyimpanan koordinat biasa, tetapi memerlukan pemrosesan geometri dan logika spasial yang konsisten.

## Novelty
Novelty penelitian ini bersifat aplikatif dan realistis. Aplikasi yang dirancang tidak berhenti pada fungsi pencatatan aktivitas lari, tetapi mengubah data GPS aktivitas pengguna menjadi mekanik perebutan wilayah yang dapat dipahami sebagai progres permainan. Dengan pendekatan ini, aktivitas lari tidak hanya menghasilkan statistik performa, tetapi juga menghasilkan perubahan pada wilayah yang dapat diklaim atau dipertahankan.

Novelty berikutnya terletak pada penggunaan PostGIS sebagai dasar pemrosesan spasial wilayah. PostGIS tidak diposisikan hanya sebagai tools database, tetapi sebagai inti penyelesaian masalah untuk pembentukan area klaim, perhitungan luas, deteksi overlap, dan resolusi konflik wilayah. Dengan demikian, kontribusi penelitian ini berada pada penggabungan aktivitas lari berbasis mobile, gamifikasi berbasis wilayah, dan algoritma spasial berbasis PostGIS dalam satu rancangan sistem yang utuh.

## Bentuk Ringkas Siap Pakai
- Gap:
  Belum banyak penelitian yang menggabungkan aktivitas lari berbasis GPS dengan mekanik `territory conquest` dan pemrosesan spasial PostGIS dalam satu aplikasi mobile.
- Novelty:
  Penelitian ini merancang aplikasi gamifikasi aktivitas lari berbasis mobile yang mengubah rute GPS menjadi area klaim wilayah dan memproses konflik wilayah menggunakan algoritma spasial berbasis PostGIS.
