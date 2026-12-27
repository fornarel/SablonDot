# SablonDot

Plugin halftone gratis untuk CorelDRAW (Windows), dibuat oleh Fornarel.

![Contoh halftone bentuk bintang](docs/contoh.png)

SablonDot mengubah objek gradasi, transparency, atau bitmap jadi pola halftone. Hasilnya bisa **vector** (curve) atau **raster** (bitmap 1-bit).

## [Download versi terbaru](../../releases/latest)

Teruji di CorelDRAW 2021, 2023, dan 2024. Versi lain yang terdeteksi tetap bisa dicoba, tapi ditandai "(belum dites)" di installer. CorelDRAW harus punya fitur Scripts/Macros (VBA).

## Fitur

- 10 bentuk: Dot, Square, Diamond, Triangle, Hexagon, Star, X, Plus, Heart, Line
- Jarak titik dalam mm, lengkap dengan nilai LPI
- Sudut screen, rotasi bentuk, warna, dan titik minimum
- Balik terang/gelap
- Pengaturan terakhir tersimpan otomatis

## Cara pasang

1. Download `SablonDot-Setup.zip` dari halaman [Releases](../../releases/latest), lalu ekstrak.
2. Simpan kerjaan dan tutup CorelDRAW.
3. Jalankan `SablonDot-Setup.exe`.
4. Centang versi CorelDRAW, lalu klik **Install**.
5. Buka CorelDRAW lagi.

Installer belum punya tanda tangan digital, jadi Windows bisa menampilkan "Windows protected your PC". Kalau file-nya memang dari halaman Releases ini, klik **More info > Run anyway**.

## Cara pakai

1. Pilih objeknya, misalnya kotak hitam dengan transparency gradasi.
2. Buka **Tools > Scripts > Scripts** (Alt+Shift+F11).
3. Buka **SablonDot > modSablonDot**, lalu double-click **BuatHalftone**.
4. Atur opsinya, lalu klik **Buat Halftone**.

## Cara hapus

Tutup CorelDRAW, jalankan installer lagi, centang versinya, lalu klik **Uninstall**.

## Dukung SablonDot

[saweria.co/fornarel](https://saweria.co/fornarel)

---

© 2026 Fornarel. CorelDRAW adalah merek dagang pemiliknya. SablonDot tidak berafiliasi dengan Corel.
