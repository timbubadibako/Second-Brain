# 3.4 Perancangan Sistem

Perancangan sistem pada penelitian ini mencakup rancangan arsitektur aplikasi, aktor dan use case, rancangan data, serta rancangan algoritma spasial. Sistem dirancang agar dapat menerima data aktivitas lari dari aplikasi mobile, memproses data tersebut pada backend service, menyimpan dan mengolah data spasial menggunakan PostgreSQL + PostGIS, lalu menampilkan hasil klaim wilayah kepada pengguna.

## 3.4.1 Arsitektur Sistem

Arsitektur sistem terdiri dari tiga komponen utama, yaitu **aplikasi mobile**, **backend service**, dan **database PostgreSQL + PostGIS**. Aplikasi mobile berperan sebagai antarmuka pengguna untuk merekam aktivitas lari, melihat progres, memantau wilayah, serta menerima hasil klaim. Backend service bertugas menerima data aktivitas dari aplikasi, menjalankan logika bisnis, mengatur aturan mekanik perebutan wilayah, serta meneruskan operasi spasial ke database. Database PostgreSQL + PostGIS berperan sebagai tempat penyimpanan data pengguna, aktivitas lari, geometri wilayah, dan hasil pemrosesan spasial. Integrasi data atribut dan data spasial dalam satu sistem terpusat penting agar hasil pengolahan wilayah dapat ditampilkan kembali melalui peta digital secara konsisten (Mahfud et al., 2026).

Alur sistem dimulai ketika pengguna menjalankan aktivitas lari melalui aplikasi mobile. Selama aktivitas berlangsung, aplikasi merekam titik GPS pengguna. Setelah aktivitas selesai, data GPS dikirim ke backend service. Backend kemudian membersihkan dan memvalidasi data, menyusun lintasan, membentuk area klaim, menghitung luas wilayah, serta memeriksa kemungkinan overlap dengan wilayah lain. Hasil pemrosesan kemudian dikirim kembali ke aplikasi untuk ditampilkan dalam bentuk peta, status klaim, dan progres wilayah.

```text
Pengguna
   ↓
Aplikasi Mobile
   ↓
Backend Service
   ↓
PostgreSQL + PostGIS
   ↓
Hasil Klaim Wilayah
   ↓
Aplikasi Mobile
```

## 3.4.2 Aktor dan Use Case

Aktor utama dalam sistem ini adalah **pengguna**. Pengguna merupakan pihak yang melakukan aktivitas lari, merekam data GPS, melihat hasil klaim wilayah, serta memantau progres permainan. Selain pengguna, sistem juga memiliki proses otomatis yang bertugas mengolah data GPS menjadi area klaim dan melakukan pemeriksaan konflik wilayah.

Use case utama dalam sistem ini meliputi:

1. Pengguna mendaftar atau masuk ke aplikasi.
2. Pengguna memulai aktivitas lari.
3. Aplikasi merekam data GPS selama aktivitas berlangsung.
4. Pengguna menyelesaikan aktivitas lari.
5. Sistem menerima dan menyimpan data aktivitas.
6. Sistem membentuk area klaim dari data GPS.
7. Sistem menghitung luas area klaim.
8. Sistem membandingkan area baru dengan wilayah yang sudah ada.
9. Sistem menentukan status klaim wilayah.
10. Pengguna melihat hasil klaim pada peta.
11. Pengguna melihat riwayat aktivitas dan progres wilayah.

## 3.4.3 Rancangan Data

Rancangan data minimal dalam sistem ini meliputi entitas **pengguna**, **aktivitas lari**, **wilayah**, dan **riwayat klaim atau konflik**. Entitas tersebut dibutuhkan untuk mendukung proses pencatatan aktivitas, pemrosesan spasial, dan visualisasi hasil klaim wilayah.

| Entitas         | Deskripsi                                         | Atribut Utama                                                                  |
| --------------- | ------------------------------------------------- | ------------------------------------------------------------------------------ |
| Pengguna        | Menyimpan data pengguna aplikasi                  | id_pengguna, nama, email, password, total_area, skor                           |
| Aktivitas Lari  | Menyimpan data aktivitas lari pengguna            | id_aktivitas, id_pengguna, waktu_mulai, waktu_selesai, jarak, durasi, rute_gps |
| Wilayah         | Menyimpan area klaim pengguna                     | id_wilayah, id_pengguna, geometri_area, luas_area, status                      |
| Riwayat Klaim   | Menyimpan riwayat klaim dan konflik wilayah       | id_klaim, id_pengguna, id_aktivitas, area_klaim, status_klaim, waktu_klaim     |
| Konflik Wilayah | Menyimpan data overlap atau konflik antar wilayah | id_konflik, id_klaim, id_wilayah_lawan, luas_overlap, status_konflik           |

Dalam konteks PostGIS, atribut seperti `rute_gps`, `geometri_area`, dan `area_klaim` dapat disimpan menggunakan tipe data geometri. Dengan demikian, data tersebut dapat diproses menggunakan fungsi spasial untuk pembentukan area, perhitungan luas, deteksi overlap, dan resolusi konflik.

## 3.4.4 Rancangan Algoritma Spasial

Rancangan algoritma spasial merupakan bagian utama dalam sistem ini. Algoritma ini bertujuan untuk mengubah data GPS aktivitas lari menjadi area klaim wilayah. Input utama algoritma adalah titik atau lintasan GPS yang dihasilkan pengguna ketika melakukan aktivitas lari. Proses utama meliputi pembentukan geometri area, perhitungan luas, deteksi overlap, dan resolusi konflik klaim. Output dari proses ini adalah wilayah baru, pembaruan wilayah lama, atau status konflik.

```text
Input:
- Data GPS aktivitas lari pengguna

Proses:
1. Ambil data GPS dari aktivitas lari.
2. Validasi data GPS.
3. Bentuk lintasan dari kumpulan titik GPS.
4. Bentuk area klaim berdasarkan lintasan.
5. Hitung luas area klaim.
6. Cek apakah area klaim beririsan dengan wilayah yang sudah ada.
7. Jika tidak beririsan:
   - Simpan area klaim sebagai wilayah baru pengguna.
8. Jika beririsan:
   - Hitung area overlap.
   - Jalankan aturan konflik wilayah.
   - Perbarui geometri wilayah sesuai hasil konflik.
9. Simpan riwayat klaim.

Output:
- Status klaim
- Luas wilayah
- Wilayah baru atau wilayah yang diperbarui
```

Dalam implementasi PostGIS, proses tersebut dapat memanfaatkan beberapa fungsi spasial. Fungsi `ST_Buffer` dapat digunakan untuk membentuk area berdasarkan lintasan. Fungsi `ST_Intersects` digunakan untuk memeriksa apakah area klaim baru bertumpang tindih dengan wilayah lain. Fungsi `ST_Difference` digunakan untuk memotong area klaim atau wilayah yang beririsan. Fungsi `ST_UnaryUnion` digunakan untuk menyatukan beberapa geometri. Fungsi `ST_Area` digunakan untuk menghitung luas area klaim atau luas wilayah setelah diperbarui. Fungsi-fungsi tersebut dipilih karena layanan berbasis lokasi memerlukan metode pengolahan geometri yang efisien dan konsisten (Papasani & Papasani, 2025).

```text
Jika area_klaim tidak beririsan dengan wilayah_existing:
    simpan area_klaim sebagai wilayah baru
Jika area_klaim beririsan dengan wilayah_existing:
    hitung luas overlap
    jalankan aturan konflik
    perbarui wilayah pengguna dan wilayah lawan
    simpan hasil konflik
```
