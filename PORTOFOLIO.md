# Portofolio Individu Proyek Akhir Sistem Operasi

## 1. Identitas Mahasiswa
- Nama: Tiffana Ryadinka Zylastia
- NIM: 2510512107
- Kelas / Kelompok: Kelas PBI — Kelompok 1
- Topik Proyek: 5A — Sistem Otomasi Backup dan Pemulihan Data Linux
- Peran: Anggota 4 — Pengembang Alur Pemulihan Data (`scripts/restore.sh`) & Validasi Integritas Checksum (`verify_checksum`)
- Tautan Repository Utama: https://github.com/DaTRP-06/os-5a-automated-backup
- Tautan Repository Fork Pribadi: https://github.com/Tiffana-Ryadin/os-5a-automated-backup
- Commit Kontribusi Utama: 6e5f1f9

## 2. Ringkasan Kontribusi Teknis
1. **Alur Pemulihan Data (`scripts/restore.sh`):** Mengimplementasikan skrip pemulihan berkas arsip `.tar.gz` ke direktori tujuan (`$TARGET_DIR`), diawali validasi argumen masukan dan pemeriksaan ketersediaan berkas arsip sebelum proses pembongkaran dijalankan.
2. **Validasi Integritas Checksum (`verify_checksum`):** Mengintegrasikan pengecekan integritas berbasis *hash* SHA-256 terhadap berkas `.sha256` pasangannya sebelum ekstraksi, sehingga arsip yang hilang, rusak, atau tidak cocok langsung ditolak (`ERROR [RESTORE]`) dengan kode keluar `$EXIT_ERR_RESTORE` (`5`).
3. **Ekstraksi Arsip & Pencatatan Status:** Menyiapkan direktori tujuan (`mkdir -p`) dan menjalankan `tar -xzf` untuk memulihkan isi arsip ke sistem berkas, disertai pencatatan log (`SUCCESS [RESTORE]` atau `ERROR [RESTORE]`) dan kode keluar (`$EXIT_OK` / `$EXIT_ERR_RESTORE`).
4. **Pengujian Skenario Positif & Negatif:** Menguji alur pemulihan pada kondisi arsip valid maupun kondisi kegagalan (berkas arsip tidak ada, verifikasi *checksum* gagal, dan kegagalan saat ekstraksi `tar`).

## 3. Bukti Skenario Uji Positif (+) & Negatif (-)
- **Skenario Positif (+):** Menjalankan `./scripts/restore.sh` pada arsip `.tar.gz` yang lolos `verify_checksum` mengekstrak isi arsip ke direktori tujuan, mencatat `SUCCESS [RESTORE]`, dan keluar dengan kode `$EXIT_OK` (`0`).
- **Skenario Negatif (-):**
  - **Kegagalan validasi integritas / berkas:** Arsip yang tidak ditemukan atau gagal pada `verify_checksum` dihentikan sebelum ekstraksi, mencatat `ERROR [RESTORE]: Cek integritas gagal... Restore ditolak!`, dan keluar dengan kode `$EXIT_ERR_RESTORE` (`5`).
  - **Kegagalan saat ekstraksi:** Jika `tar -xzf` gagal mengekstrak arsip ke direktori tujuan, skrip mencatat `ERROR [RESTORE]: Gagal mengekstrak...` dan keluar dengan kode galat (`$EXIT_ERR_RESTORE`).

## 4. Analisis Konsep Sistem Operasi
- **Integritas Data Sebelum Pemulihan:** Verifikasi *hash* SHA-256 bertindak sebagai gerbang validasi sebelum data dibongkar ke direktori tujuan agar arsip korup atau termodifikasi tidak merusak hasil pemulihan.
- **Manajemen Berkas & Proses Ekstraksi:** `restore.sh` bekerja sama dengan utilitas sistem (`test`, `mkdir`, `tar`) untuk memeriksa eksistensi berkas, membuat direktori tujuan, dan mengurai arsip `.tar.gz` ke *filesystem*.
- **Exit Code & Observabilitas Log:** Pemisahan pesan log untuk tiap cabang kegagalan (`Usage`, berkas tidak ada, *checksum* gagal, dan `tar` gagal) membantu melacak titik kegagalan proses di terminal maupun *log*.

## 5. Refleksi Pribadi
Melalui pengerjaan alur pemulihan dan validasi integritas ini, saya memahami pentingnya memisahkan verifikasi integritas data sebelum proses ekstraksi serta menata penanganan *error* dan kode keluar agar proses pemulihan di Linux lebih terukur dan mudah ditelusuri.

