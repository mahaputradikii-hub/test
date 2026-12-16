# Villa Bumi Harian — Website Resmi (Maribaya, Bandung)

Website sewa villa pribadi **Villa Bumi Harian** dengan tampilan 3D showcase interaktif, **Logo 3D 360°**, **Album Foto** bawaan, tombol langsung ke **Instagram** & **WhatsApp**, serta **Bill Pembelian Customer**.

## Struktur File
- `index.html` — Halaman utama, navigasi glassmorphism, Logo 3D 360° (`<model-viewer>`), tombol Instagram & WhatsApp, 3D phone showcase, modal & lightbox album foto.
- `style.css` — Styling responsif, animasi floating badges, modal glassmorphism, lightbox galeri, dan tampilan cetak invoice/bill.
- `script.js` — Data highlight, data album foto (`PHOTO_ALBUM`), carousel interaktif, generator **Bill Pembelian Customer (`INV-BH-...`)**, serta integrasi WhatsApp booking otomatis (`0819 1016 0707`).
- `assets/bumi-harian-3d.glb` — File model logo 3D Villa Bumi Harian yang dapat diputar 360 derajat.
- `images/` — Folder aset foto resmi Villa Bumi Harian:
  - `bumiharian-bonfire.jpg` (Api unggun & suasana malam)
  - `bumiharian-parking-cafe.jpg` (Area parkir luas & free access cafe)
  - `bumiharian-main-house.jpg` (Main House 4 Kamar Tidur & 3 Kamar Mandi)
  - `bumiharian-facilities.jpg` (Wi-Fi, Netflix, Karaoke, & Bonfire BBQ Grill)

## Catatan Menjalankan Model 3D (.glb)
Browser modern memblokir pemuatan file `.glb` jika dibuka langsung lewat `file://`. Gunakan salah satu cara berikut agar logo 3D tampil penuh:
1. Upload seluruh isi folder ke **GitHub Pages** / hosting web, atau
2. Jalankan server lokal di folder proyek (misal `npx serve .`, `python -m http.server 8000`, atau ekstensi **Live Server** di VS Code).
