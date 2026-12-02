# CRAFT & MCRAFT Android

Aplikasi prototipe untuk optimasi tata letak fasilitas, dibuat berdasarkan workbook `CRAFT MCRAFT .xlsm` dan modul VBA `modCRAFT.bas` yang diberikan pengguna.

## Fitur saat ini
- Input parameter grid (maksimum 30 x 30), ukuran sel, jumlah band, iterasi.
- Maksimum 15 departemen: kode, nama, luas MCRAFT, urutan, dan status tetap.
- Matriks Flow dan Cost yang dapat diedit.
- Editor Layout Awal untuk algoritma CRAFT.
- Algoritma CRAFT: pertukaran departemen dengan luas sama atau departemen berdekatan; departemen tetap dilewati; memilih pertukaran dengan biaya terendah pada setiap iterasi.
- Algoritma MCRAFT: penyusunan band serpentine menurut urutan, lalu pencarian pertukaran urutan dengan biaya lebih rendah.
- Centroid departemen dan biaya dihitung menggunakan jarak rectilinear, dengan rumus Flow x Cost x Distance.
- Ringkasan iterasi, log evaluasi, ekspor layout CSV, dan laporan TXT.
- Penyimpanan data lokal melalui localStorage pada versi web.

## Menjalankan sebagai web lokal
Butuh Node.js:

```bash
npm install
npm run build
npm run dev -- --host 0.0.0.0
```

## Build APK melalui GitHub Actions (bisa dari HP)
1. Upload seluruh isi folder project ini ke repository GitHub `CRAFT-MCRAFT` (termasuk folder `.github`).
2. Pastikan branch utama bernama `main` atau `master`.
3. Buka tab **Actions** pada repository.
4. Pilih workflow **Build Android APK**.
5. Tekan **Run workflow** bila belum otomatis berjalan.
6. Tunggu sampai job hijau (success).
7. Buka hasil workflow, cari bagian **Artifacts**, unduh `CRAFT-MCRAFT-debug-apk`.
8. Ekstrak ZIP artifact dan instal `app-debug.apk` di Android. Jika diminta, izinkan browser/file manager memasang aplikasi dari sumber tersebut.

APK debug cocok untuk uji coba dan dibagikan untuk pengujian. Untuk publikasi Play Store atau distribusi rilis, perlu dibuat signed release APK/AAB dengan kunci penandatanganan yang disimpan aman.

## Catatan validasi algoritma
Implementasi JavaScript ini merupakan port dari logika VBA yang tersedia, bukan hasil konversi otomatis VBA. Sebelum dipakai untuk keputusan desain fasilitas, uji beberapa dataset yang sama di workbook Excel dan aplikasi, lalu cocokkan biaya awal, biaya akhir, urutan pertukaran, centroid, serta layout akhir. Khusus MCRAFT, kode VBA mengurutkan urutan awal berdasarkan nilai kolom `Urutan MCRAFT` secara menaik dan membentuk band serpentine.

## Berkas referensi
- `referensi-modCRAFT.bas`: modul VBA asli yang diunggah.
- `referensi-CRAFT-MCRAFT.xlsm`: workbook Excel asli yang diunggah.
