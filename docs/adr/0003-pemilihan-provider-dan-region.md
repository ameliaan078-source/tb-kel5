# ADR 0003: Pemilihan Provider dan Region Cloud untuk E-Learning SMK

**Status:** Diusulkan

**Tanggal:** 14 Desember 2026

## 1. Konteks

Sistem E-Learning SMK dirancang untuk melayani sekitar 850 pengguna, terdiri dari 800 siswa dan 50 guru. Sistem membutuhkan layanan cloud yang mampu mendukung skalabilitas, keamanan, ketersediaan, serta penyimpanan data yang andal.

Berdasarkan dokumen `keputusan.md`, terdapat dua alternatif provider cloud yang dibandingkan, yaitu Amazon Web Services (AWS) dan Google Cloud Platform (GCP).

Pemilihan provider perlu mempertimbangkan biaya operasional, lokasi region, ketersediaan layanan, keamanan, serta kebutuhan penyimpanan dan pengelolaan database.

## 2. Keputusan

AWS dan Google Cloud dipertimbangkan sebagai alternatif provider cloud untuk sistem E-Learning SMK.

Region yang menjadi pertimbangan adalah:

1. AWS Asia Pacific (Jakarta) dengan kode region `ap-southeast-3`.
2. Google Cloud Jakarta dengan kode region `asia-southeast2`.

Provider dan region final belum ditetapkan karena masih diperlukan evaluasi biaya, ketersediaan layanan, dan kesesuaian kebutuhan sistem.

## 3. Alternatif yang Dipertimbangkan

| Alternatif | Region | Keterangan |
|---|---|---|
| AWS | ap-southeast-3 | Layanan cloud AWS di Jakarta. |
| Google Cloud | asia-southeast2 | Layanan cloud Google di Jakarta. |

Kedua alternatif belum dapat ditolak karena dokumen keputusan kelompok belum menetapkan pemenang akhir untuk pemilihan provider.

## 4. Konsekuensi

### Keuntungan

1. Kedua provider menyediakan pilihan region di Jakarta.
2. Lokasi region dapat mendukung kebutuhan penempatan data di Indonesia.
3. Tersedia alternatif layanan database, komputasi, dan penyimpanan.
4. Tim dapat membandingkan biaya dan kemampuan layanan sebelum menentukan provider.

### Risiko dan Kekurangan

1. Biaya layanan dapat berubah berdasarkan konfigurasi dan pemakaian.
2. Ketersediaan layanan pada setiap region perlu diverifikasi.
3. Perbedaan layanan antarprovider dapat memengaruhi implementasi aplikasi.
4. Pemilihan provider belum final sehingga implementasi cloud belum dapat ditetapkan.

### Tindak Lanjut

1. Membandingkan estimasi biaya AWS dan Google Cloud.
2. Memverifikasi ketersediaan layanan komputasi, database, dan object storage di region Jakarta.
3. Memeriksa kebutuhan keamanan, backup, dan regulasi penyimpanan data.
4. Menetapkan provider dan region berdasarkan hasil evaluasi kelompok.

**Referensi:** `keputusan.md` dan `arsitektur.md`.
