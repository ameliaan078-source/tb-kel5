# ADR 0001: Memprioritaskan PaaS sebagai Model Solusi E-Learning SMK

**Status:** Diusulkan  
**Tanggal:** 13 Desember 2026

## 1. Konteks

Sistem E-Learning SMK dirancang untuk melayani sekitar 850 pengguna, terdiri dari 800 siswa dan 50 guru. Sistem memiliki potensi lonjakan pengguna ketika ujian online berlangsung sehingga membutuhkan infrastruktur yang mampu menangani peningkatan beban.

Pengelolaan sistem dilakukan oleh satu guru TKJ dengan bantuan siswa. Oleh karena itu, model solusi perlu mempertimbangkan skalabilitas, kemudahan pengelolaan, biaya operasional, keamanan, ketersediaan, serta backup dan pemulihan data.

Berdasarkan matriks keputusan dalam dokumen `keputusan.md`, terdapat empat alternatif yang dibandingkan, yaitu Virtual Machine (IaaS), Platform as a Service (PaaS), Managed Kubernetes (CaaS), dan Serverless (FaaS).

## 2. Keputusan

PaaS diprioritaskan sebagai model solusi yang akan dikaji lebih lanjut untuk sistem E-Learning SMK.

Keputusan ini didasarkan pada hasil matriks penilaian yang menunjukkan bahwa PaaS memperoleh nilai tertinggi sebesar **4,20** dari skala 5.

PaaS dinilai sesuai karena menawarkan kemudahan pengelolaan infrastruktur sekaligus mendukung kebutuhan pengembangan dan peningkatan kapasitas aplikasi.

Namun, keputusan ini masih berstatus usulan. Kompatibilitas aplikasi PHP 8.4, Apache, Docker, dan PostgreSQL 17 perlu diuji sebelum implementasi.

## 3. Alternatif yang Ditolak

Berdasarkan matriks keputusan, alternatif lainnya memperoleh nilai sebagai berikut:

| Alternatif | Nilai | Alasan |
|---|---:|---|
| Virtual Machine (IaaS) | 2,80 | Pengelolaan server dan konfigurasi lebih banyak dilakukan sendiri. |
| Managed Kubernetes (CaaS) | 3,50 | Pengelolaan cluster relatif lebih kompleks untuk tim pengelola yang terbatas. |
| Serverless (FaaS) | 4,10 | Memiliki potensi skalabilitas yang baik, tetapi biaya dan kompatibilitas perlu diperiksa lebih lanjut. |

Serverless tetap menjadi alternatif penting karena memperoleh nilai tinggi pada aspek skalabilitas. Berdasarkan uji kepekaan, Serverless memperoleh nilai 4,23 ketika bobot skalabilitas dinaikkan menjadi 40%, sedangkan PaaS memperoleh 4,17.

## 4. Konsekuensi

### Keuntungan

1. Pengelolaan infrastruktur aplikasi menjadi lebih sederhana.
2. Beban pengelolaan server dapat dikurangi.
3. PaaS memperoleh nilai tertinggi pada matriks keputusan awal.
4. Model ini sesuai untuk dikaji oleh tim pengelola yang memiliki sumber daya terbatas.

### Risiko dan Kekurangan

1. Kompatibilitas PHP 8.4, Apache, Docker, dan PostgreSQL 17 harus diuji.
2. Biaya layanan dapat berubah berdasarkan pemakaian dan konfigurasi.
3. Fitur serta batasan platform bergantung pada provider yang dipilih.
4. Serverless dapat menjadi pilihan lebih baik apabila prioritas skalabilitas meningkat.

### Tindak Lanjut

1. Melakukan pengujian kompatibilitas aplikasi dengan layanan PaaS.
2. Membandingkan layanan PaaS dari AWS dan Google Cloud.
3. Memeriksa estimasi biaya berdasarkan kebutuhan sistem.
4. Menetapkan provider dan region melalui ADR berikutnya.
