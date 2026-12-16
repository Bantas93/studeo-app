# STUDEO Frontend

Frontend STUDEO dibuat dengan React, TypeScript, dan Vite. Dokumentasi proyek lengkap, termasuk fitur, konfigurasi backend, dan screenshot, tersedia di [README utama](../README.md).

## Menjalankan frontend

Dari folder `client`, instal dependensi:

```bash
npm install
```

Buat file `.env` berdasarkan `.env-example`:

```env
VITE_API_URL=http://localhost:3000
VITE_LIVEKIT_URL=wss://your-livekit-server
```

Jalankan server pengembangan:

```bash
npm run dev
```

## Perintah

| Perintah | Keterangan |
|---|---|
| `npm run dev` | Menjalankan server pengembangan Vite |
| `npm run build` | Memeriksa TypeScript dan membangun frontend |
| `npm run preview` | Menyajikan hasil build secara lokal |
| `npm run lint` | Menjalankan ESLint |
