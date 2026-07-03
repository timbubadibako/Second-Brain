# PostGIS Spatial Algorithm

## Identitas Paper
- File PDF: [[Referensi/PostGis.pdf]]
- Judul: PostGIS-powered proximity queries: implementation and Google Maps visualization
- Penulis: Pavan Kumar Papasani dan Ravi Teja Papasani
- Tahun: 2025
- Jurnal/Proceeding: PeerJ Computer Science
- DOI: 10.7717/peerj-cs.3220
- Topik: PostGIS, proximity query, spatial indexing, ST_DWithin, ST_Buffer, location-based services

## Label Pemakaian Utama
- BAB 1: Tidak utama.
- BAB 2: Ya, untuk teori PostGIS, algoritma spasial, dan penelitian sebelumnya.
- BAB 3: Ya, untuk dasar perancangan sistem dan pengujian spasial.
- Status sumber: Prioritas utama.

## Inti Paper
Paper ini menjelaskan implementasi proximity query berbasis PostgreSQL dan PostGIS untuk layanan berbasis lokasi. Fokus utamanya adalah penggunaan `ST_DWithin`, `ST_Buffer`, dan spatial indexing untuk menghitung titik-titik yang berada dalam radius tertentu dengan performa yang efisien. Penulis juga menunjukkan alur lengkap dari penyiapan basis data, pembuatan indeks spasial, pengujian performa, sampai visualisasi hasil melalui Google Maps. Walaupun paper ini tidak membahas mekanik `territory conquest` secara langsung, isinya relevan sebagai dasar teknis pengolahan spasial berbasis PostGIS pada sistem skripsi.

## Masalah yang Dibahas
Paper ini membahas kebutuhan implementasi query spasial yang akurat dan efisien pada layanan berbasis lokasi, terutama ketika jumlah data bertambah dan performa perlu dijaga.

## Temuan Penting
- `ST_DWithin` digunakan untuk memfilter objek yang berada dalam jarak tertentu secara efisien.
- `ST_Buffer` dapat dipakai untuk membentuk area pencarian melingkar yang presisi dan berguna untuk visualisasi geometri.
- Spatial indexing memberi peningkatan performa sekitar 19-24 kali dibanding kueri tanpa indeks spasial.
- Hasil uji menunjukkan pendekatan ini masih skalabel hingga dataset besar, sehingga cocok sebagai fondasi backend lokasi.

## Kutipan atau Parafrase Siap Pakai
- Layanan berbasis lokasi membutuhkan metode yang efisien untuk menghitung objek atau titik yang berada di sekitar pengguna.
- Kombinasi `ST_DWithin` dan spatial indexing dapat meningkatkan performa query spasial secara signifikan.
- `ST_Buffer` bermanfaat ketika sistem membutuhkan representasi area pencarian atau radius secara geometris.

## Relevansi ke Skripsi Saya
Paper ini relevan untuk memperkuat bagian BAB 2 dan BAB 3 yang membahas PostgreSQL, PostGIS, dan algoritma spasial. Meskipun fokusnya proximity query, konsep fungsi spasial, indexing, dan pembentukan area dapat dijadikan dasar argumentasi teknis untuk pengolahan data GPS, pembentukan wilayah, dan evaluasi performa backend spasial pada aplikasi gamifikasi lari.

## Masuk ke BAB
- BAB 1:
- BAB 2: [[BAB 2/2.1 Teori Terkait]], [[BAB 2/2.2 Penelitian Sebelumnya]]
- BAB 3: [[BAB 3/3.4 Perancangan Sistem]]

## Koneksi Konsep
- [[Konsep Sistem/Arsitektur Aplikasi]]
- [[BAB 2/2.1 Teori Terkait]]
- [[BAB 3/3.4 Perancangan Sistem]]

## Celah yang Bisa Diambil
Paper ini belum membahas pembentukan polygon klaim, overlap antarwilayah, atau resolusi konflik area seperti yang dibutuhkan pada mekanik `territory conquest`. Artinya, skripsi Anda masih memiliki ruang kontribusi pada penerapan fungsi spasial yang lebih kompleks daripada proximity query biasa.
