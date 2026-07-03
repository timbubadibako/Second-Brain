# PostGIS dan Algoritma Spasial

## Tujuan Note
- Mengumpulkan kutipan atau parafrase teknis tentang pengolahan area, overlap, konflik wilayah, dan operasi spasial.

## Kandidat Sumber
- [[Paper Notes/PostGIS Spatial Algorithm]]

## Entri Kutipan
- Sumber: [[Paper Notes/PostGIS Spatial Algorithm]]
- Kutipan atau parafrase: Layanan berbasis lokasi membutuhkan metode query spasial yang efisien untuk menghitung objek di sekitar pengguna.
- Dipakai untuk: [[BAB 2/2.1 Teori Terkait]] / [[BAB 3/3.4 Perancangan Sistem]] / [[BAB 3/3.6 Perancangan Pengujian]]
- Catatan penggunaan: Cocok untuk pembuka subbagian PostGIS dan kebutuhan algoritma spasial berbasis lokasi.

- Sumber: [[Paper Notes/PostGIS Spatial Algorithm]]
- Kutipan atau parafrase: `ST_DWithin` efektif untuk filter jarak, sedangkan `ST_Buffer` berguna untuk membentuk area pencarian atau radius dalam bentuk geometri.
- Dipakai untuk: [[BAB 2/2.1 Teori Terkait]] / [[BAB 3/3.4 Perancangan Sistem]]
- Catatan penggunaan: Bisa dijadikan jembatan dari teori PostGIS ke desain logika klaim wilayah.

- Sumber: [[Paper Notes/PostGIS Spatial Algorithm]]
- Kutipan atau parafrase: Spatial indexing terbukti meningkatkan performa query spasial secara signifikan, sehingga penting pada sistem yang memproses data lokasi dalam jumlah besar.
- Dipakai untuk: [[BAB 2/2.1 Teori Terkait]] / [[BAB 2/2.2 Penelitian Sebelumnya]] / [[BAB 3/3.6 Perancangan Pengujian]]
- Catatan penggunaan: Pakai untuk justifikasi teknis mengapa backend spasial tidak cukup hanya menyimpan koordinat biasa.

## Tautan Balik
- [[Kutipan Siap Pakai/Index Kutipan]]
