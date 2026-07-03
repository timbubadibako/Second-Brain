# DRAFT BAB 3

- Gunakan [[BAB 3/Draft BAB 3 Lengkap]] sebagai versi utama untuk SUP atau proposal.
- Gunakan [[BAB 3/Draft BAB 3 Implementatif]] sebagai versi rinci yang mempertahankan tabel, alur teknis, dan bahan pengembangan lanjutan.
- File ini dipertahankan sebagai pengarah agar struktur lama tidak hilang.

### 3.6.3 Kriteria Keberhasilan Pengujian

Kriteria keberhasilan pengujian digunakan untuk menentukan apakah sistem telah memenuhi kebutuhan penelitian. Sistem dinyatakan berhasil apabila fitur inti berjalan sesuai alur, data spasial terbentuk dan tersimpan dengan benar, konflik wilayah dapat diproses tanpa kesalahan logika, dan hasil rancangan mendukung tujuan penelitian. 

Kriteria keberhasilan dalam penelitian ini adalah sebagai berikut:

1. Pengguna dapat melakukan login dan mengakses dashboard aplikasi.
2. Sistem dapat merekam aktivitas lari dan menyimpan data GPS.
3. Sistem dapat membentuk area klaim dari data aktivitas lari.
4. Sistem dapat menghitung luas area klaim.
5. Sistem dapat mendeteksi overlap antara area baru dan wilayah yang sudah ada.
6. Sistem dapat menjalankan aturan konflik wilayah.
7. Sistem dapat menampilkan hasil klaim atau konflik pada peta.
8. Sistem dapat menyimpan riwayat aktivitas dan klaim wilayah.
9. Hasil pengolahan spasial konsisten dengan aturan sistem.
10. Rancangan aplikasi sesuai dengan tujuan penelitian.

Dengan pengujian tersebut, penelitian tidak hanya memastikan bahwa aplikasi dapat berjalan secara fungsional, tetapi juga membuktikan bahwa logika spasial berbasis PostGIS mampu mendukung mekanik perebutan wilayah. Hasil pengujian menjadi dasar untuk menilai kelayakan sistem sebagai aplikasi gamifikasi aktivitas lari berbasis mobile dengan mekanik *territory conquest*.
