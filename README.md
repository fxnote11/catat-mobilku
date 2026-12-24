# Catat Mobilku

Aplikasi pencatat pengeluaran, BBM, servis, pengingat perawatan, dan kontak darurat mobil berbasis web **offline-first** yang dapat dikemas menjadi file **APK Android** secara otomatis menggunakan **GitHub Actions**.

## Struktur File

- `catat_mobilku.html` — Aplikasi utama (HTML/CSS/JS tunggal, tanpa CDN eksternal, menyimpan data di `localStorage`).
- `.github/workflows/build-apk.yml` — Workflow GitHub Actions yang merakit wrapper Android WebView (`id.catatmobilku.app`) dan menghasilkan `CatatMobilku.apk`.

## Fitur Utama

- **Beranda**: ringkasan biaya bulanan & total, estimasi konsumsi BBM (km/L), biaya per km, pembaruan odometer cepat, pengingat jatuh tempo, dan transaksi terbaru.
- **Catatan**: tambah/edit/hapus transaksi (`BBM`, `Servis`, `Ganti Oli`, `Pajak/STNK`, `Parkir & Tol`, `Asuransi`, `Lainnya`), unggah/foto nota (kompresi otomatis + lightbox), filter & pencarian.
- **Pengingat**: jadwal servis, ganti oli, pajak STNK, asuransi, dan ekspor jadwal ke kalender (`.ics`).
- **Laporan & Backup**: grafik kategori & bulanan, cetak/simpan PDF, ekspor CSV, serta backup & restore data JSON.
- **Garasi & Pengaturan**: dukungan multi-mobil, Mode Gelap/Terang (sinkron dengan status bar Android), dan daftar telepon darurat (`tel:` / WhatsApp).

## Cara Membangun APK lewat GitHub Actions

1. Push repository ini ke branch `main` di GitHub (atau jalankan manual dari tab **Actions → Build APK Catat Mobilku → Run workflow**).
2. Tunggu workflow **Rakit & Compile APK Android** selesai.
3. Buka hasil run workflow, lalu unduh artifact **`CatatMobilku-APK`**.
4. Ekstrak file ZIP dan instal `CatatMobilku.apk` di perangkat Android Anda (izinkan instalasi dari sumber tidak dikenal jika diminta).
