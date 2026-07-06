# SIPASDIK
## Sistem Pengelolaan Aset Pendidikan

SIPASDIK merupakan website yang digunakan untuk mengelola data aset pendidikan secara terpusat mulai dari pendataan, monitoring, pelaporan, hingga rekapitulasi aset sekolah.

## Fitur

- Login Multi User
- Dashboard Monitoring
- Manajemen Data Sekolah
- Manajemen Data Aset
- Kategori Aset
- Kondisi Aset
- Upload Foto Aset
- Riwayat Perubahan Data
- Dashboard Statistik
- Export PDF
- Export Excel
- Cetak Laporan
- Hak Akses Admin, Operator, dan Viewer

## Teknologi

Backend
- PHP Laravel

Frontend
- Bootstrap 5
- HTML5
- CSS3
- JavaScript

Database
- MySQL

Visualisasi
- Chart.js
- Looker Studio (Integrasi)

## Hak Akses

Admin
- Kelola seluruh data

Operator
- Input dan edit data aset

Viewer
- Melihat dashboard dan laporan

## Instalasi

1. Clone repository
2. Install dependency
3. Copy file .env
4. Generate key
5. Import database
6. Jalankan server

## Lisensi

MIT License

## Struktur Database

users
| Field    | Type    |
| -------- | ------- |
| id       | INT     |
| name     | VARCHAR |
| email    | VARCHAR |
| password | VARCHAR |
| role     | ENUM    |

schools
| Field          | Type    |
| -------------- | ------- |
| id             | INT     |
| nama_sekolah   | VARCHAR |
| npsn           | VARCHAR |
| alamat         | TEXT    |
| kepala_sekolah | VARCHAR |

categories
| Field         | Type    |
| ------------- | ------- |
| id            | INT     |
| nama_kategori | VARCHAR |

assets
| Field           | Type    |
| --------------- | ------- |
| id              | INT     |
| kode_aset       | VARCHAR |
| nama_aset       | VARCHAR |
| kategori_id     | INT     |
| sekolah_id      | INT     |
| tahun_pengadaan | YEAR    |
| jumlah          | INT     |
| kondisi         | ENUM    |
| lokasi          | VARCHAR |
| foto            | VARCHAR |

reports
| Field      | Type |
| ---------- | ---- |
| id         | INT  |
| asset_id   | INT  |
| tanggal    | DATE |
| keterangan | TEXT |

## Sitemap Website

Login

Dashboard
│
├── Dashboard
│
├── Data Master
│      ├── Sekolah
│      ├── Kategori
│      ├── Pengguna
│
├── Pengelolaan Aset
│      ├── Input Aset
│      ├── Edit Aset
│      ├── Hapus Aset
│      ├── Upload Foto
│
├── Monitoring
│      ├── Statistik
│      ├── Grafik
│      ├── Kondisi Aset
│      ├── Sebaran Sekolah
│
├── Laporan
│      ├── PDF
│      ├── Excel
│      ├── Print
│
└── Pengaturan
       ├── Profil
       ├── Password
       ├── Hak Akses

## API Endpoint

| Method | Endpoint         | Fungsi           |
| ------ | ---------------- | ---------------- |
| GET    | /api/assets      | Menampilkan aset |
| POST   | /api/assets      | Menambah aset    |
| PUT    | /api/assets/{id} | Mengubah aset    |
| DELETE | /api/assets/{id} | Menghapus aset   |
| GET    | /api/schools     | Data sekolah     |
| GET    | /api/dashboard   | Dashboard        |

## Hak Akses Pengguna

| Menu         | Admin | Operator | Viewer |
| ------------ | ----- | -------- | ------ |
| Dashboard    | ✔     | ✔        | ✔      |
| Data Sekolah | ✔     | ✔        | ✖      |
| Input Aset   | ✔     | ✔        | ✖      |
| Edit Aset    | ✔     | ✔        | ✖      |
| Hapus Aset   | ✔     | ✖        | ✖      |
| Laporan      | ✔     | ✔        | ✔      |
| Pengguna     | ✔     | ✖        | ✖      |
