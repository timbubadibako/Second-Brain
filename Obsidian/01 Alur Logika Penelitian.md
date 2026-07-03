# Alur Logika Penelitian

## Alur Utama
Sebagai konteks pembuka, perubahan sosial pada masa COVID-19 memperlihatkan bahwa motivasi aktivitas fisik dapat bersifat dinamis. Dari titik itu, aktivitas lari menjadi salah satu bentuk aktivitas fisik yang dekat dengan gaya hidup sehat sekaligus mudah terhubung dengan teknologi digital.

Perkembangan aplikasi kebugaran digital, terutama aplikasi pelacak aktivitas seperti Strava, menunjukkan bahwa aktivitas lari tidak lagi hanya dicatat sebagai statistik pribadi. Pengguna juga memanfaatkan aplikasi untuk memantau progres, berbagi capaian, dan memperoleh dorongan sosial. Namun, pencatatan data dan fitur sosial dasar belum selalu cukup untuk menjaga keterlibatan pengguna dalam jangka panjang.

Untuk menjawab kebutuhan tersebut, gamifikasi digunakan agar aktivitas olahraga terasa lebih menarik dan menantang. Akan tetapi, implementasi gamifikasi dasar seperti poin, badge, challenge, dan leaderboard masih relatif umum dan belum selalu menghasilkan pengalaman yang benar-benar berbeda. Dari sini, multiplayer gamification menjadi penting karena membuka ruang interaksi yang lebih sosial, kompetitif, dan kolaboratif.

Tahap berikutnya adalah menghubungkan gamifikasi dengan location-based game. Pada sistem berbasis lokasi, ruang fisik pengguna tidak hanya menjadi latar, tetapi menjadi bagian aktif dari mekanik sistem. Studi tentang territorial control menunjukkan bahwa penguasaan wilayah dapat menjadi pendorong keterlibatan yang kuat. Karena itu, mekanik `territory conquest` dipilih sebagai inti rancangan agar aktivitas lari tidak hanya menghasilkan catatan performa, tetapi juga menghasilkan progres wilayah yang dapat diklaim atau diperebutkan.

Supaya mekanik tersebut dapat diwujudkan, data GPS dari aktivitas lari harus diolah menjadi area klaim yang dapat dianalisis secara spasial. Di sinilah algoritma spasial berbasis PostGIS berperan. PostGIS dipakai untuk mendukung pembentukan area, perhitungan luas, deteksi tumpang tindih, dan resolusi konflik wilayah. Alur ini bermuara pada rancangan aplikasi gamifikasi aktivitas lari berbasis mobile yang memanfaatkan data GPS sebagai dasar mekanik `territory conquest`.

## Versi Ringkas Berantai
COVID-19 → motivasi aktivitas fisik → aktivitas lari → aplikasi kebugaran digital → gamifikasi → keterbatasan gamifikasi dasar → multiplayer gamification → location-based game → territorial control → territory conquest → data GPS → algoritma spasial PostGIS → aplikasi gamifikasi aktivitas lari berbasis mobile

## Fungsi File Ini
- Menjadi pengantar logika penelitian untuk BAB 1.
- Menjadi sumber penjelasan cepat saat menyusun presentasi atau outline SUP.
- Menjaga agar seluruh pembahasan tetap konsisten dengan judul skripsi.
