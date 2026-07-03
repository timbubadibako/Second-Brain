# BAB I

# PENDAHULUAN

## 1.1 Latar Belakang Masalah

Aktivitas fisik, khususnya lari, semakin terhubung dengan teknologi digital melalui penggunaan aplikasi mobile yang mampu merekam, memantau, dan menampilkan performa pengguna secara real-time. Dalam konteks ini, aktivitas lari tidak lagi hanya dipahami sebagai kegiatan olahraga konvensional, tetapi juga sebagai aktivitas berbasis data yang dapat dipantau melalui jarak tempuh, durasi, kecepatan, rute, dan riwayat latihan. Perkembangan aplikasi mobile dan teknologi pelacakan GPS membuat aktivitas lari memiliki dimensi digital yang semakin kuat, terutama karena perangkat mobile kini menjadi medium utama untuk intervensi perilaku dan keterlibatan pengguna secara berkelanjutan (Nishi et al., 2024).

Aplikasi seperti Strava menunjukkan bahwa pengguna tidak hanya membutuhkan alat pencatat aktivitas, tetapi juga ruang untuk berbagi capaian, memantau perkembangan, dan memperoleh dorongan sosial dari pengguna lain. Penelitian pada komunitas lari di Kota Metro menunjukkan bahwa penggunaan Strava dipersepsikan memberi dampak tinggi hingga sangat tinggi terhadap kesehatan dan motivasi pengguna, sehingga aplikasi lari digital dapat diposisikan sebagai alat pencatat aktivitas sekaligus sarana pembentuk motivasi (Aryatama et al., 2024).

Di sisi lain, motivasi aktivitas fisik tidak bersifat statis. Kondisi sosial dan psikologis dapat memengaruhi alasan seseorang untuk tetap aktif, sehingga perancang sistem perlu memahami bahwa keterlibatan pengguna olahraga dapat berubah sesuai konteks yang dihadapi pengguna. Oleh karena itu, sistem digital yang mendampingi aktivitas olahraga perlu dirancang bukan hanya untuk mencatat performa, tetapi juga untuk menjaga keterlibatan pengguna dalam jangka panjang. Dengan kata lain, aplikasi olahraga modern tidak cukup hanya menampilkan statistik lari, tetapi perlu menghadirkan pengalaman yang mampu mempertahankan minat, partisipasi, dan konsistensi pengguna (Huang et al., 2024).

Salah satu pendekatan yang dapat digunakan untuk menjaga keterlibatan tersebut adalah gamifikasi. Gamifikasi merupakan penerapan elemen permainan ke dalam konteks non-permainan untuk meningkatkan motivasi, partisipasi, dan keterlibatan pengguna. Dalam aplikasi kebugaran, gamifikasi dapat diwujudkan melalui elemen permainan yang dirancang untuk meningkatkan keterlibatan, motivasi, dan keberlanjutan penggunaan aplikasi (Huang et al., 2024). Namun, pendekatan gamifikasi konvensional masih banyak didominasi oleh elemen dasar dan belum sepenuhnya menghadirkan interaksi yang lebih kaya. Selain itu, keberhasilan gamifikasi tidak hanya dilihat dari kemampuannya menarik pengguna di awal, tetapi juga dari kemampuannya menjaga penggunaan secara berkelanjutan (Huang et al., 2024).

Perkembangan berikutnya memperlihatkan bahwa gamifikasi dapat diperluas ke bentuk yang lebih sosial dan kompetitif melalui multiplayer gamification. Dalam pendekatan ini, pengalaman pengguna tidak lagi hanya berfokus pada penghargaan individual, tetapi juga melibatkan interaksi kolaboratif dan kompetitif antarpengguna (Heryanto et al., 2024). Hal ini relevan dengan aktivitas lari karena data yang dihasilkan tidak hanya berupa angka, tetapi juga memiliki karakter spasial berupa titik koordinat, rute, jarak, lokasi, dan potensi area yang dapat dipetakan dan diolah lebih lanjut dalam sistem digital (Mahfud et al., 2026).

Karakter spasial aktivitas lari membuka peluang untuk mengembangkan mekanik gamifikasi berbasis wilayah atau mekanik perebutan wilayah (territory conquest). Mekanik ini berfokus pada klaim, penguasaan, atau perebutan wilayah berdasarkan aktivitas pengguna. Pada konteks aplikasi lari, rute GPS yang ditempuh pengguna dapat diproses menjadi area klaim yang kemudian digunakan sebagai dasar interaksi permainan. Penelitian pada location-based game menunjukkan bahwa territorial control dapat menjadi pendorong keterlibatan yang lebih kuat dibanding eksplorasi semata, sedangkan penerapan territory conquest pada konteks non-game juga menunjukkan potensi mekanik wilayah untuk meningkatkan engagement pengguna (Laato et al., 2022; Whitford et al., 2026). Dengan demikian, aktivitas lari tidak hanya menghasilkan catatan performa, tetapi juga menghasilkan progres wilayah yang dapat diklaim, dipertahankan, atau diperebutkan.

Meskipun demikian, kajian yang ada masih belum banyak menggabungkan aplikasi lari, motivasi pengguna, gamifikasi berbasis wilayah, dan pemrosesan spasial dalam satu sistem yang utuh. Untuk menerjemahkan aktivitas lari menjadi klaim wilayah, sistem memerlukan pengolahan spasial seperti pembentukan area, perhitungan luas, deteksi tumpang tindih, dan resolusi konflik wilayah. Karena itu, PostGIS menjadi relevan sebagai dasar teknis untuk mendukung implementasi mekanik perebutan wilayah (territory conquest) pada aplikasi gamifikasi aktivitas lari berbasis mobile, terutama karena operasi spasial dan spatial indexing dapat mendukung pengolahan data lokasi secara efisien (Papasani & Papasani, 2025).

Berdasarkan uraian tersebut, penelitian ini diarahkan pada rancang bangun aplikasi gamifikasi aktivitas lari berbasis mobile dengan implementasi algoritma spasial berbasis PostGIS pada mekanik perebutan wilayah (territory conquest). Penelitian ini diharapkan dapat menghasilkan rancangan sistem yang tidak hanya mencatat aktivitas lari, tetapi juga mengubah data GPS menjadi pengalaman gamifikasi berbasis wilayah yang lebih kompetitif, kontekstual, dan sesuai dengan karakter aktivitas lari.

## 1.2 Identifikasi Masalah

Berdasarkan latar belakang yang telah diuraikan, maka identifikasi masalah dalam penelitian ini adalah sebagai berikut:

1. Aktivitas lari semakin terhubung dengan teknologi digital, tetapi sebagian besar aplikasi lari masih berfokus pada pencatatan performa seperti jarak, durasi, kecepatan, dan rute.

2. Aplikasi kebugaran digital dapat membantu meningkatkan motivasi pengguna, tetapi fitur yang tersedia umumnya masih berfokus pada pencatatan statistik dan interaksi sosial dasar.

3. Gamifikasi pada aplikasi olahraga masih banyak menggunakan elemen umum seperti poin, badge, tantangan, reward, dan leaderboard, sehingga belum sepenuhnya memanfaatkan potensi data spasial dari aktivitas lari.

4. Data GPS aktivitas lari memiliki karakter spasial berupa titik koordinat, rute, lokasi, jarak, dan potensi area, tetapi belum banyak dimanfaatkan sebagai dasar mekanik permainan berbasis wilayah.

5. Mekanik `territory conquest` membutuhkan pemrosesan spasial untuk membentuk area klaim, menghitung luas wilayah, mendeteksi tumpang tindih, dan menyelesaikan konflik wilayah.

6. Diperlukan rancangan aplikasi mobile yang mampu menggabungkan aktivitas lari, gamifikasi berbasis wilayah, dan algoritma spasial berbasis PostGIS dalam satu sistem yang utuh.

## 1.3 Rumusan Masalah

Berdasarkan identifikasi masalah tersebut, maka rumusan masalah dalam penelitian ini adalah sebagai berikut:

1. Bagaimana merancang dan membangun aplikasi gamifikasi aktivitas lari berbasis mobile dengan mekanik `territory conquest`?

2. Bagaimana menerapkan algoritma spasial berbasis PostGIS untuk mengolah data GPS aktivitas lari menjadi area klaim wilayah?

3. Bagaimana merancang alur klaim wilayah, pembaruan area, perhitungan luas wilayah, dan penanganan konflik wilayah antar pengguna?

4. Bagaimana menyusun rancangan pengujian fungsional dan logika spasial untuk memastikan sistem berjalan sesuai kebutuhan?

## 1.4 Batasan Masalah

Agar penelitian lebih terarah dan tidak melebar dari fokus utama, maka batasan masalah dalam penelitian ini adalah sebagai berikut:

1. Penelitian ini dibatasi pada perancangan dan pembangunan aplikasi gamifikasi aktivitas lari berbasis mobile.

2. Aktivitas yang diproses dalam sistem dibatasi pada aktivitas lari, sehingga penelitian tidak membahas aktivitas fisik lain seperti bersepeda, berjalan, atau latihan umum yang tidak menghasilkan pola gerak serupa.

3. Mekanik permainan yang menjadi fokus utama adalah `territory conquest`, yaitu mekanik klaim dan perebutan wilayah berdasarkan data aktivitas lari pengguna.

4. Penelitian tidak membahas seluruh kemungkinan fitur gamifikasi dan tidak menargetkan implementasi lengkap jejaring sosial digital seperti feed komunitas, sistem komentar penuh, atau komunikasi real-time antarpengguna.

5. Pemrosesan spasial dibatasi pada pengolahan data lokasi dan area menggunakan PostgreSQL dan PostGIS. Operasi utama yang dibahas meliputi pembentukan area klaim, perhitungan luas wilayah, deteksi tumpang tindih, dan penanganan konflik klaim.

6. Penelitian tidak membahas integrasi wearable device, sensor tambahan, atau optimasi sistem dalam skala produksi yang kompleks.

7. Pengujian difokuskan pada kelayakan rancangan sistem, alur fungsional, dan logika spasial, bukan pada pengujian adopsi pasar, evaluasi komersial, atau analisis perilaku pengguna dalam skala besar.

## 1.5 Tujuan Penelitian

Tujuan umum penelitian ini adalah merancang dan membangun aplikasi gamifikasi aktivitas lari berbasis mobile yang memanfaatkan mekanik perebutan wilayah (territory conquest) sebagai inti interaksi pengguna. Aplikasi ini diharapkan dapat menunjukkan bagaimana data aktivitas lari tidak hanya dimanfaatkan sebagai catatan performa, tetapi juga sebagai dasar pengalaman gamifikasi yang lebih kompetitif dan kontekstual.

Secara khusus, tujuan penelitian ini adalah sebagai berikut:

1. Merancang dan membangun aplikasi gamifikasi aktivitas lari berbasis mobile dengan mekanik perebutan wilayah (territory conquest).

2. Menerapkan algoritma spasial berbasis PostGIS untuk mengolah data GPS menjadi area klaim wilayah.

3. Merancang alur klaim wilayah, pembaruan area, perhitungan luas wilayah, dan penanganan konflik wilayah antar pengguna.

4. Menyusun skenario pengujian fungsional dan logika spasial untuk memastikan sistem berjalan sesuai kebutuhan.

Dengan tujuan tersebut, hasil penelitian ini tidak berhenti pada gagasan konseptual, tetapi diarahkan untuk menghasilkan rancangan sistem yang jelas dan dapat dipertanggungjawabkan secara akademik.

## 1.6 Manfaat Penelitian

Manfaat penelitian ini dibagi menjadi manfaat teoretis dan manfaat praktis.

### 1.6.1 Manfaat Teoretis

Secara teoretis, penelitian ini diharapkan dapat menambah referensi mengenai hubungan antara gamifikasi, motivasi pengguna, aplikasi lari digital, territoriality, dan pemrosesan spasial. Penelitian ini juga memberi kontribusi pada pengembangan kajian location-based gamification dengan menempatkan aktivitas lari sebagai sumber data spasial yang dapat diproses menjadi interaksi permainan.

Selain itu, penelitian ini dapat menjadi contoh penerapan konsep gamifikasi spasial pada konteks aktivitas fisik dan menjadi acuan konseptual bagi penelitian lanjutan yang membahas location-based gamification, `territory conquest`, dan aplikasi olahraga berbasis GPS.

### 1.6.2 Manfaat Praktis

Secara praktis, penelitian ini dapat menjadi dasar perancangan aplikasi lari yang lebih inovatif dibanding aplikasi pelacakan standar. Hasil penelitian ini dapat menjadi acuan bagi pengembang sistem yang ingin menggabungkan pelacakan GPS, mekanik wilayah, dan basis data spasial dalam satu arsitektur aplikasi.

Bagi pengguna, konsep aplikasi yang dirancang dapat memberikan alternatif pengalaman lari yang lebih kompetitif dan kontekstual melalui mekanik perebutan wilayah. Bagi pengembang, penelitian ini dapat memberi arah teknis dalam mengolah data GPS menjadi interaksi berbasis wilayah, khususnya melalui pemanfaatan PostgreSQL dan PostGIS.
