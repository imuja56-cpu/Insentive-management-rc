# Employee Incentive Management

## Membuat APK
Android Studio (laptop): Open folder InsentifKaryawan, tunggu Gradle sync selesai (perlu internet; pakai Gradle 8.7 bila diminta), lalu menu Build > Build APK(s).
Hasil: app/build/outputs/apk/debug/app-debug.apk

GitHub: unggah ISI folder ini (termasuk .github) ke repositori, buka tab Actions > Buat APK > Run workflow, lalu unduh artifact "apk".

## Instalasi
Salin app-debug.apk ke HP, buka, izinkan "Instal aplikasi tidak dikenal", lalu Instal.

## Penggunaan
1. Data: isi store, periode, total, kategori.
2. Karyawan: tambah per jabatan, ubah nama; pilih Rotasi untuk isi tanggal tiap jabatan.
3. Hasil: periksa rumus dan validasi, lalu Simpan, Cetak/PDF, Export CSV, atau Bagikan.
4. Riwayat: buka, edit, atau hapus perhitungan.

## Contoh uji (Rp10.000.000, 1-31 Desember 2026, pilihan A)
Tombol "Contoh pengujian" di tab Data. Andi: Senior Crew 14 hari, lalu 17 hari Junior Crew (Kat. 1) atau Crew Incharge (Kat. 2 dan 3).
- Kat. 1: Budi 2000000, Citra 1750000, Dedi 1250000, Eka 1774809, Fajar 1183206, Andi 2041985
- Kat. 2: Budi 2200000, Citra 1800000, Eka 2000000, Fajar 1333333, Andi 2666667
- Kat. 3: Budi 2800000, Eka 2262162, Fajar 1508108, Andi 3429730

Instal versi debug dari komputer/build lain bisa meminta hapus aplikasi lama; data ikut terhapus, jadi ekspor dulu.
