# Template Research Gap per Paper

## Identitas Paper
- Paper: [[Paper Notes/PostGIS Spatial Algorithm]]
- Judul: PostGIS-powered proximity queries: implementation and Google Maps visualization
- Penulis: Pavan Kumar Papasani dan Ravi Teja Papasani
- Tahun: 2025
- Jurnal/Proceeding: PeerJ Computer Science
- DOI: 10.7717/peerj-cs.3220

## Fokus Penelitian Paper
Mengimplementasikan proximity query berbasis PostGIS dengan `ST_DWithin`, `ST_Buffer`, dan spatial indexing untuk layanan berbasis lokasi.

## Masalah yang Diselesaikan Paper
Paper ini menyelesaikan kebutuhan query spasial yang akurat dan efisien pada layanan berbasis lokasi, khususnya pencarian objek dalam radius tertentu.

## Metode atau Pendekatan
Eksperimen implementasi basis data, benchmarking performa, dan visualisasi hasil menggunakan Google Maps.

## Temuan Utama
`ST_DWithin` dan spatial indexing memberi peningkatan performa signifikan, sedangkan `ST_Buffer` berguna untuk representasi area pencarian.

## Keterbatasan Paper
Paper ini fokus pada proximity query dan belum membahas pembentukan polygon klaim, overlap wilayah, atau resolusi konflik area.

## Celah Penelitian yang Terlihat
Belum ada penerapan fungsi spasial yang lebih kompleks untuk mengolah rute GPS menjadi area klaim dan memproses konflik wilayah antarpengguna.

## Peluang untuk Skripsi Saya
Skripsi dapat mengembangkan dasar query spasial ini menjadi mekanik klaim wilayah pada aplikasi lari berbasis mobile dengan PostGIS.

## Hubungan ke Judul Saya
- Aspek gamifikasi: tidak ada
- Aspek aktivitas lari: tidak ada
- Aspek territory conquest: tidak ada
- Aspek algoritma spasial atau PostGIS: ada

## Bisa Masuk ke BAB
- BAB 1:
- BAB 2: [[BAB 2/2.2 Penelitian Sebelumnya]]
- BAB 3: [[BAB 3/3.3 Metode Penyelesaian Masalah]]

## Tautan Lanjutan
- [[02 Research Gap]]
- [[04 Judul dan Arah Penelitian]]
- [[Konsep Sistem/...]]
