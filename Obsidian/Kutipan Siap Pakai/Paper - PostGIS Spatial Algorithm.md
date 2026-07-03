# Paper - PostGIS Spatial Algorithm

## Sumber Paper
- [[Paper Notes/PostGIS Spatial Algorithm]]

## Label Pemakaian Utama
- BAB 1: Tidak utama.
- BAB 2: Ya, untuk teori PostGIS dan algoritma spasial serta penelitian sebelumnya.
- BAB 3: Ya, untuk dasar perancangan sistem dan pengujian spasial.
- Status sumber: Prioritas utama.

## Kutipan atau Parafrase
- Kutipan atau parafrase: Layanan berbasis lokasi memerlukan metode yang efisien untuk menghitung titik atau objek yang berada di sekitar pengguna.
- Halaman: 1, abstract
- Topik: location-based services
- Dipakai untuk: [[BAB 2/2.1 Teori Terkait]] / [[BAB 3/3.4 Perancangan Sistem]]
- Catatan penggunaan: Cocok untuk menjelaskan urgensi backend spasial pada aplikasi berbasis lokasi.

- Kutipan atau parafrase: `ST_DWithin` diposisikan sebagai fungsi utama untuk menyaring objek yang berada dalam radius tertentu, sedangkan `ST_Buffer` dipakai untuk membentuk area pencarian melingkar.
- Halaman: 1-2
- Topik: fungsi spasial PostGIS
- Dipakai untuk: [[BAB 2/2.1 Teori Terkait]] / [[BAB 3/3.4 Perancangan Sistem]]
- Catatan penggunaan: Cocok sebagai dasar teknis awal sebelum menjelaskan fungsi spasial lain yang dipakai di skripsi.

- Kutipan atau parafrase: Spatial indexing menghasilkan peningkatan performa query sekitar 19-24 kali dibanding pendekatan tanpa indeks spasial.
- Halaman: 10-11
- Topik: performa query spasial
- Dipakai untuk: [[BAB 2/2.2 Penelitian Sebelumnya]] / [[BAB 3/3.6 Perancangan Pengujian]]
- Catatan penggunaan: Bagus untuk menguatkan alasan pemilihan PostGIS pada sistem yang memproses data lokasi secara intensif.

- Kutipan atau parafrase: `ST_DWithin` cenderung lebih cepat, sedangkan `ST_Buffer` memberi representasi geometris yang lebih berguna untuk visualisasi area.
- Halaman: 12-13
- Topik: trade-off fungsi spasial
- Dipakai untuk: [[BAB 2/2.1 Teori Terkait]] / [[BAB 3/3.4 Perancangan Sistem]]
- Catatan penggunaan: Cocok untuk menjelaskan pemilihan fungsi berdasarkan kebutuhan sistem, bukan sekadar berdasarkan ketersediaan fitur.

## Tautan Tema
- [[Kutipan Siap Pakai/PostGIS dan Algoritma Spasial]]
