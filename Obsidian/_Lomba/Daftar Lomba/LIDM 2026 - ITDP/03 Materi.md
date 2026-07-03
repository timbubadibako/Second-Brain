# Materi

## Identitas Karya

- Nama produk: QiraCheck
- Jenis karya: aplikasi mobile pendidikan berbasis AI
- Divisi lomba: Inovasi Teknologi Digital Pendidikan (ITDP)
- Fokus karya: asisten latihan dan koreksi awal bacaan Al-Qur'an secara mandiri
- Target pengguna: pemula, siswa, santri, mahasiswa, peserta kelas ngaji, dan masyarakat umum
- Satu kalimat produk:
  QiraCheck adalah aplikasi mobile berbasis AI yang membantu pengguna berlatih membaca Al-Qur'an secara mandiri melalui perekaman bacaan, pencocokan terhadap ayat referensi, dan pemberian umpan balik dasar.

## Alternatif Judul Karya

1. QiraCheck: Aplikasi Asisten Koreksi Bacaan Al-Qur'an Berbasis Arabic Speech Recognition untuk Pembelajaran Mandiri
2. QiraCheck: Aplikasi Evaluasi Kecocokan Bacaan Al-Qur'an Berbasis AI dan Arabic Speech Recognition
3. QiraCheck: Inovasi Teknologi Digital Pendidikan Berbasis AI untuk Evaluasi Bacaan Al-Qur'an secara Mandiri dan Terukur
4. QiraCheck: Aplikasi Mobile Berbasis AI sebagai Alat Bantu Latihan Bacaan Al-Qur'an Mandiri

## Judul Rekomendasi

QiraCheck: Aplikasi Asisten Koreksi Bacaan Al-Qur'an Berbasis Arabic Speech Recognition untuk Pembelajaran Mandiri

## Istilah Utama

- Istilah formal utama: Arabic Automatic Speech Recognition (ASR)
- Istilah pendamping: AI-based evaluation
- Penggunaan penulisan umum di note ini:
  - `AI` dipakai untuk menyebut pendekatan kecerdasan buatan secara umum
  - `Arabic Automatic Speech Recognition (ASR)` dipakai saat menjelaskan komponen inti pengenalan suara

## Deskripsi Singkat Karya

QiraCheck merupakan aplikasi mobile pendidikan berbasis AI yang membantu pengguna berlatih membaca Al-Qur'an secara mandiri melalui mekanisme pemilihan ayat, perekaman bacaan, dan evaluasi kecocokan terhadap ayat referensi. Aplikasi ini menampilkan hasil evaluasi berupa skor kecocokan, indikator bagian bacaan yang kurang sesuai, serta umpan balik dasar agar pengguna dapat memperbaiki bacaannya secara lebih terarah.

Pada tahap awal, QiraCheck difokuskan pada koreksi kecocokan lafaz dan kelancaran bacaan, bukan koreksi tajwid lanjutan secara menyeluruh. Pembatasan ini dilakukan agar produk lebih realistis dikembangkan sebagai prototype, tetap terukur dalam proses validasi, dan tidak membuat klaim teknis yang terlalu luas.

## Masalah Utama

- Banyak pengguna ingin berlatih membaca Al-Qur'an secara mandiri, tetapi tidak selalu memiliki akses ke guru, ustaz, atau pendamping.
- Aplikasi belajar Al-Qur'an yang tersedia umumnya masih berfokus pada teks, audio murottal, hafalan, atau materi statis.
- Pengguna sering tidak mengetahui letak kesalahan bacaannya ketika latihan sendiri.
- Kesalahan bacaan dapat berulang karena tidak ada umpan balik cepat setelah latihan.
- Sistem koreksi bacaan yang langsung mengenali bacaan bebas tanpa ayat referensi cenderung lebih berat secara teknis dan kurang realistis untuk MVP.

## Gagasan Solusi

QiraCheck menawarkan pendekatan latihan bacaan yang terarah. Pengguna terlebih dahulu memilih surah, ayat, atau potongan ayat yang tersedia di dalam sistem. Setelah itu, pengguna merekam bacaannya. Sistem kemudian memproses audio menggunakan pendekatan AI dengan komponen Arabic Automatic Speech Recognition (ASR) untuk mencocokkan bacaan pengguna dengan referensi ayat yang dipilih.

Hasil evaluasi ditampilkan dalam bentuk skor kecocokan, penandaan bagian bacaan yang kurang sesuai, serta umpan balik dasar. Dengan pendekatan ini, proses koreksi tidak dilakukan secara bebas tanpa konteks, tetapi berdasarkan ayat referensi yang jelas.

## Fitur MVP

### Fitur Inti Wajib Demo

1. Pemilihan surah atau ayat pendek
2. Tampilan teks ayat referensi
3. Perekaman suara pengguna
4. Pemrosesan audio bacaan
5. Pencocokan hasil bacaan terhadap ayat referensi
6. Skor kecocokan bacaan
7. Penandaan bagian bacaan yang terdeteksi kurang sesuai

### Fitur MVP Tambahan

1. Umpan balik dasar
2. Riwayat hasil latihan sederhana

### Fitur Lanjutan

1. Koreksi tajwid lebih detail
2. Deteksi makhraj huruf tertentu
3. Pengenalan ayat otomatis tanpa dipilih terlebih dahulu
4. Dashboard guru atau pembimbing
5. Gamification latihan
6. Rekomendasi latihan personal berdasarkan kesalahan berulang

### Fitur yang Tidak Dijadikan Inti Awal

- Monitoring wali murid
- Administrasi lembaga
- Sistem kelas online penuh
- Hafalan bebas semua surah
- Koreksi tajwid menyeluruh
- Deteksi irama atau murattal
- Sertifikasi kemampuan baca Al-Qur'an

## Alur Penggunaan MVP

1. Pengguna membuka aplikasi.
2. Pengguna memilih surah dan ayat latihan.
3. Sistem menampilkan teks ayat sebagai referensi.
4. Pengguna menekan tombol rekam.
5. Pengguna membaca ayat yang ditampilkan.
6. Sistem memproses audio bacaan.
7. Sistem mencocokkan bacaan dengan ayat referensi.
8. Sistem menampilkan skor dan bagian yang perlu diperbaiki.
9. Pengguna dapat mengulang latihan berdasarkan umpan balik.

## Kebutuhan Dataset dan Referensi

### Dataset Utama

- Teks ayat Al-Qur'an sebagai referensi sistem
- Audio bacaan ayat untuk kebutuhan pengujian dan atau fine-tuning
- Data rekaman pengguna untuk uji coba terbatas
- Label kesesuaian bacaan dari evaluator atau guru ngaji untuk validasi awal

### Sumber Data yang Perlu Dipastikan

- Teks Al-Qur'an yang valid dan dapat digunakan secara legal
- Audio bacaan dengan lisensi yang jelas
- Dataset speech Arab atau Qur'anic recitation jika tersedia secara legal
- Data rekaman internal dari responden uji coba dengan persetujuan

### Catatan Etik Dataset

- Rekaman pengguna harus meminta izin terlebih dahulu.
- Data suara tidak boleh digunakan di luar kebutuhan pengembangan dan pengujian tanpa persetujuan.
- Jika menggunakan model atau dataset pihak ketiga, sumber dan lisensinya harus dicantumkan.
- Jika menggunakan AI tools, kontribusinya harus dijelaskan secara transparan.

## Komponen Sistem

1. Mobile App
   - Flutter
   - halaman pilih ayat
   - halaman latihan
   - halaman rekam
   - halaman hasil evaluasi

2. Database Referensi
   - data surah
   - data ayat
   - teks Arab
   - referensi audio jika diperlukan

3. Audio Processing
   - input rekaman pengguna
   - preprocessing audio
   - normalisasi format audio

4. AI/ASR Module
   - transkripsi atau representasi audio
   - pencocokan terhadap ayat referensi
   - analisis kemiripan bacaan

5. Evaluation Engine
   - skor kecocokan
   - deteksi bagian yang kurang sesuai
   - feedback dasar

## Narasi Kebaruan untuk Juri

Kebaruan utama QiraCheck bukan hanya pada penggunaan Arabic Automatic Speech Recognition (ASR), tetapi pada penerapannya sebagai evaluasi bacaan yang terarah berbasis ayat referensi sehingga lebih realistis, terukur, dan relevan untuk pembelajaran mandiri.

QiraCheck tidak diposisikan sebagai aplikasi penyedia teks, audio, atau materi belajar pasif, melainkan sebagai alat bantu evaluasi bacaan yang memberikan umpan balik aktif kepada pengguna. Pendekatan berbasis ayat referensi menjadi keunggulan penting karena membuat proses evaluasi lebih fokus dan defensible untuk tahap prototype.

Dari sisi pendidikan, QiraCheck mendukung latihan mandiri di luar sesi tatap muka bersama guru atau pendamping. Dari sisi teknologi, aplikasi ini menggabungkan mobile learning, pemrosesan audio, dan AI-based evaluation untuk menciptakan pengalaman belajar yang lebih interaktif.

## Nilai Jual ke Juri

- Masalahnya nyata dan mudah dipahami.
- Target penggunanya jelas.
- Produk punya dampak pendidikan.
- Scope MVP realistis untuk dibangun.
- Teknologi AI dan Arabic Automatic Speech Recognition (ASR) relevan dengan divisi ITDP.
- Validasi pengguna bisa dilakukan secara sederhana dan terukur.
- Karya tidak menggantikan guru, tetapi membantu latihan mandiri.
- Produk dapat dikembangkan bertahap setelah prototype awal berhasil.

## Kalimat Pitch

QiraCheck adalah aplikasi mobile berbasis AI yang membantu pengguna berlatih membaca Al-Qur'an secara mandiri dengan memilih ayat, merekam bacaan, lalu menerima evaluasi berupa skor kecocokan, indikator bagian yang kurang sesuai, dan umpan balik dasar.

## Batasan Klaim

### Jangan Diklaim

- Mengoreksi seluruh tajwid secara sempurna.
- Menggantikan guru ngaji.
- Mendeteksi semua ayat secara otomatis.
- Menjamin bacaan benar secara mutlak.
- Menganalisis seluruh makhraj dan sifat huruf secara lengkap.

### Klaim yang Aman

- Membantu evaluasi awal bacaan.
- Membantu pengguna mengetahui bagian yang perlu diperbaiki.
- Mendukung latihan mandiri di luar pendampingan langsung.
- Mencocokkan bacaan pengguna terhadap ayat referensi.
- Memberikan skor dan umpan balik dasar sebagai alat bantu belajar.

## Rencana Validasi

### Responden

- 10-20 pengguna awal dari kelompok pemula, siswa, santri, atau mahasiswa
- 2-3 guru ngaji atau ustaz sebagai evaluator awal

### Aspek yang Diuji

- Kemudahan penggunaan aplikasi
- Kejelasan alur latihan
- Kejelasan hasil evaluasi
- Kesesuaian feedback dengan kebutuhan pengguna
- Potensi aplikasi dalam membantu latihan mandiri

### Bukti yang Bisa Dikumpulkan

- Kuesioner pengguna
- Wawancara singkat
- Dokumentasi uji coba
- Perbandingan hasil latihan sebelum dan sesudah
- Masukan dari guru ngaji atau ustaz
- Screenshot hasil evaluasi aplikasi
- Video demo penggunaan

## Risiko dan Mitigasi

### Risiko 1

Akurasi ASR belum stabil untuk semua variasi bacaan.

Mitigasi:
MVP dibatasi pada ayat pendek dan pengguna memilih ayat referensi terlebih dahulu.

### Risiko 2

Klaim koreksi tajwid terlalu luas.

Mitigasi:
Fokus awal pada kecocokan lafaz, kelancaran, dan feedback dasar.

### Risiko 3

Dataset bacaan Qur'an sulit diperoleh.

Mitigasi:
Gunakan sumber legal, data uji terbatas, dan validasi manual dari evaluator.

### Risiko 4

Juri mempertanyakan apakah aplikasi menggantikan guru.

Mitigasi:
Narasi produk ditekankan sebagai alat bantu latihan mandiri, bukan pengganti guru atau metode talaqqi.

### Risiko 5

Pengguna menganggap skor aplikasi sebagai kebenaran mutlak.

Mitigasi:
Hasil aplikasi diposisikan sebagai evaluasi awal dan tetap perlu pendampingan guru untuk pembelajaran lanjutan.

## Kebutuhan Visual

- Logo QiraCheck
- Mockup halaman pilih ayat
- Mockup halaman rekam bacaan
- Mockup halaman hasil evaluasi
- Diagram alur sistem
- Diagram arsitektur sederhana
- Screenshot prototype
- Flow penggunaan aplikasi

## Struktur Demo Proposal 3 Menit

1. Pembukaan masalah
   Sulit latihan bacaan Al-Qur'an mandiri tanpa feedback.

2. Solusi
   QiraCheck sebagai aplikasi asisten koreksi bacaan berbasis AI dan Arabic Automatic Speech Recognition (ASR).

3. Alur penggunaan
   Pilih ayat, rekam bacaan, proses audio, lihat hasil evaluasi.

4. Demo prototype
   Tampilkan UI dan simulasi hasil evaluasi.

5. Dampak
   Membantu latihan mandiri, memberi umpan balik cepat, mendukung pembelajaran digital.

6. Penutup
   Produk realistis dikembangkan dan punya potensi validasi pengguna.
