# GROUU

Aplikasi workspace dashboard pribadi untuk mengelola pencatatan keuangan, jadwal aktivitas, dan catatan blueprint dalam satu antarmuka responsif, terhubung ke Google Sheets melalui Google Apps Script dan proxy serverless Vercel.

Live demo: https://grouu.vercel.app

## Tujuan

Menyediakan workspace harian yang ringan tanpa biaya database terkelola, dengan memanfaatkan Google Sheets pribadi sebagai penyimpanan data utama melalui endpoint proxy yang tervalidasi.

## Fitur Utama

- Quick Entry Workspace: form input cepat untuk desktop dan mobile.
- Expense Ledger: pencatatan pengeluaran dengan kategori, metode pembayaran, dan format Rupiah.
- Activity & Agenda Tracker: pengelolaan jadwal kegiatan, rentang waktu, lokasi, catatan, dan sinkronisasi kalender.
- Blueprint Notes & Archive: penyimpanan ide, catatan proyek, dan arsip data.
- Google Sheets Proxy (`api/gas.js`): validasi host `script.google.com/macros/s/.../exec`, batas ukuran payload (4 MB), pemeriksaan header Origin/Referer, dan autentikasi `GROUU_TOKEN`.

## Tech Stack

- Frontend: React, TypeScript, Vite, Tailwind CSS, Lucide React
- Backend Proxy: Vercel Serverless Function (`api/gas.js`)
- Storage: Google Sheets + Google Apps Script

## Struktur Folder

```text
GROUU/
├── api/
│   └── gas.js                # Serverless proxy & validasi ke Google Apps Script
├── src/
│   ├── components/           # BottomNav, Sidebar, Toast
│   ├── pages/                # Dashboard, QuickEntry, Tasks, Archive
│   ├── services/             # Klien API ke proxy GAS
│   ├── utils/                # Validator URL Google Apps Script
│   ├── config.ts             # Penyimpanan konfigurasi workspace (localStorage)
│   ├── types.ts              # Definisi tipe data
│   └── App.tsx               # Root aplikasi
├── .env.example              # Template variabel lingkungan
├── index.html
├── package.json
└── vite.config.ts
```

## Cara Menjalankan Lokal

Prasyarat: Node.js (v18+) dan npm.

```bash
git clone https://github.com/boasvanjosep/GROUU.git
cd GROUU
npm install
npm run dev
```

Vite berjalan pada port `3000` (`http://localhost:3000`).

Perintah lainnya:

```bash
npm run build      # Build produksi
npm run preview    # Pratinjau hasil build
npm run lint       # Pengecekan tipe TypeScript
```

## Konfigurasi Google Sheets

Untuk menghubungkan ke Google Sheets milik sendiri, siapkan:
1. URL Web App Google Apps Script (`https://script.google.com/macros/s/.../exec`)
2. Spreadsheet ID, Drive Folder ID, Calendar ID (opsional)
3. Token autentikasi `GROUU_TOKEN`

Masukkan konfigurasi tersebut melalui menu pengaturan di aplikasi. Jangan pernah meng-commit `.env` atau token asli ke repository.

## Peran Saya

Solo Developer: perancangan antarmuka, integrasi Google Apps Script, pembuatan proxy keamanan Vercel (`api/gas.js`), serta deployment produksi.

## Lisensi

Dirilis di bawah [Apache License 2.0](LICENSE).
