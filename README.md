# Nihongo Kuy — Survival Japanese

Aplikasi web (PWA) frasa survival bahasa Jepang sehari-hari yang ringan, hemat kuota (lazy-loading JSON per kategori), dilengkapi TTS suara Jepang, autentikasi akun berbasis Cloud Firestore, dan panel Admin real-time.

## Struktur File
- `index.html` — SPA utama (HTML + Tailwind CSS CDN + Vanilla JS + Firebase SDK v10 modular)
- `manifest.json` — Konfigurasi PWA
- `firestore.rules` — Aturan keamanan Cloud Firestore untuk koleksi `accounts`
- `firebase.json` — Konfigurasi Firebase Hosting & Firestore
- `data/gratis.json` — 10 kalimat gratis (Konbini & Restoran dasar)
- `data/konbini.json`, `data/restoran.json`, `data/sampah.json`, `data/kerja.json`, `data/klinik.json`, `data/apartemen.json`, `data/kansai_ben.json`, `data/gaul.json` — Data kategori Premium
