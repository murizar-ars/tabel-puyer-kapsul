# Tabel Puyer & Kapsul — PWA

## Isi folder
- `index.html`: aplikasi asli dengan tambahan metadata PWA dan pendaftaran service worker.
- `manifest.json`: identitas dan pengaturan instalasi aplikasi.
- `service-worker.js`: cache app shell untuk akses offline.
- `icons/`: ikon aplikasi ukuran 192px dan 512px.

## Publikasi dengan GitHub Pages
1. Buat repository GitHub baru.
2. Upload seluruh isi folder ini ke root repository (jangan hanya upload file ZIP).
3. Buka Settings → Pages.
4. Pada Build and deployment, pilih Deploy from a branch.
5. Pilih branch `main` dan folder `/ (root)`, lalu Save.
6. Tunggu proses deployment. URL biasanya berbentuk `https://USERNAME.github.io/NAMA-REPOSITORY/`.
7. Buka URL tersebut melalui Chrome. Pilih Install app / Pasang.

## Catatan
- PWA memerlukan HTTPS; GitHub Pages menyediakannya.
- Buka aplikasi sekali saat online agar app shell tersimpan untuk penggunaan offline.
- Jika aplikasi diperbarui, naikkan versi `CACHE_NAME` di `service-worker.js` (misalnya v2).
- File ini mempertahankan isi dan logika kalkulasi asli. Perhitungan klinis tetap perlu diverifikasi sebelum digunakan untuk keputusan/peresepan.
