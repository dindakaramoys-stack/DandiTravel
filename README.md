# DANDI TRAVEL — Landing Page

Landing page untuk DANDI TRAVEL, dibangun dengan HTML, CSS, dan JavaScript murni (tanpa framework/build step) — bisa langsung di-deploy ke GitHub Pages, Netlify, atau Vercel.

## Struktur Folder

```
dandi-travel/
├── index.html          # Halaman utama
├── images/              # Semua foto destinasi (12 file)
└── README.md
```

## Menjalankan Secara Lokal

Cukup buka `index.html` langsung di browser, atau jalankan local server:

```bash
python3 -m http.server 8000
```

lalu buka `http://localhost:8000`.

## Deploy ke GitHub Pages

1. Push folder ini ke repository GitHub.
2. Buka **Settings → Pages**.
3. Pilih branch `main` dan folder `/ (root)`.
4. Simpan — situs akan aktif di `https://<username>.github.io/<repo>/`.

## Catatan

- Nomor WhatsApp masih placeholder (`6281234567890`) — ganti di `index.html` (ada 2 tempat: tombol CTA & floating button).
- Harga paket masih placeholder `[HARGA]` — isi sesuai harga aktual.
