# ADR 0002: Menggunakan PostgreSQL 17 sebagai Database Sistem E-Learning SMK

**Status:** Diusulkan  
**Tanggal:** 14 Desember 2026

## 1. Konteks

Sistem E-Learning SMK dirancang untuk melayani sekitar 850 pengguna, terdiri dari 800 siswa dan 50 guru. Sistem mengelola data pengguna, siswa, guru, mata pelajaran, materi, tugas, ujian, jawaban, dan nilai.

Data tersebut membutuhkan sistem database yang mampu menyimpan data terstruktur, menjaga konsistensi data, serta mendukung pencadangan dan pemulihan.

Berdasarkan dokumen arsitektur, teknologi database yang digunakan dalam rancangan sistem adalah PostgreSQL 17.

## 2. Keputusan

PostgreSQL 17 dipilih sebagai sistem manajemen basis data untuk E-Learning SMK.

Pemilihan ini mengikuti rancangan teknologi dasar kelompok dan kebutuhan penyimpanan data terstruktur, seperti data pengguna, materi pembelajaran, tugas, ujian, jawaban, dan nilai.

Untuk layanan database terkelola, terdapat dua alternatif yang akan dikaji lebih lanjut:

1. Amazon RDS for PostgreSQL.
2. Google Cloud SQL for PostgreSQL.

Keduanya menyediakan dukungan PostgreSQL, backup otomatis, peningkatan kapasitas, dan pilihan ketersediaan tinggi.

Provider layanan database final belum ditetapkan dan akan disesuaikan dengan keputusan pemilihan provider cloud.

## 3. Alternatif yang Dipertimbangkan

| Alternatif | Keterangan | Hasil |
|---|---|---|
| Amazon RDS for PostgreSQL | Database PostgreSQL terkelola pada AWS. | Dipertimbangkan |
| Google Cloud SQL for PostgreSQL | Database PostgreSQL terkelola pada Google Cloud. | Dipertimbangkan |

Kedua alternatif belum diberi skor perbandingan khusus pada dokumen keputusan kelompok sehingga belum ada dasar untuk menolak salah satunya.

## 4. Konsekuensi

### Keuntungan

1. Menggunakan PostgreSQL 17 sesuai rancangan arsitektur kelompok.
2. Data terstruktur dapat dikelola dalam satu sistem database.
3. Mendukung penyimpanan data pengguna, tugas, ujian, jawaban, dan nilai.
4. Layanan database terkelola menyediakan fitur backup dan ketersediaan tinggi.

### Risiko dan Kekurangan

1. Kapasitas database awal sebesar 50 GB masih berupa asumsi perencanaan.
2. Performa database perlu diuji ketika terjadi lonjakan akses saat ujian online.
3. Biaya layanan dapat berbeda antara AWS dan Google Cloud.
4. Konfigurasi backup, keamanan, dan pemulihan perlu diuji sebelum produksi.

### Tindak Lanjut

1. Menguji PostgreSQL 17 dengan kebutuhan aplikasi E-Learning SMK.
2. Membandingkan Amazon RDS dan Google Cloud SQL.
3. Memeriksa biaya database berdasarkan kebutuhan kapasitas.
4. Menentukan layanan database setelah provider cloud ditetapkan.
