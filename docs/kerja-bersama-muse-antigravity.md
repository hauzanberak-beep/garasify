# Kerja Bersama Muse + Antigravity

Repo ini adalah fork Garasify dari `AlamsyahSahlan/garasify` (lisensi MIT; pemberitahuan copyright asli tetap dipertahankan).

## Pembagian branch

- `main`: branch utama fork, hanya menerima hasil yang sudah ditinjau.
- `muse/kerja-bersama`: branch kerja Muse.
- `antigravity/kerja-bersama`: branch kerja Google Antigravity (buat dari `main` saat mulai).

## Aturan sinkron

1. Sebelum mulai, tarik perubahan terbaru dari `main` ke branch kerja masing-masing.
2. Satu tugas satu branch bila memungkinkan; jangan mengedit file yang sama di dua branch pada waktu yang sama.
3. Setelah selesai, buat pull request ke `main` fork ini, bukan ke repo asli, kecuali memang ingin mengusulkan perubahan ke pemilik asli.
4. Jalankan pemeriksaan sebelum pull request: `npm run typecheck`, `npm test`, dan `npm run lint`.
5. Jangan commit token, API key, kata sandi, file `.env.local`, database lokal, atau data pribadi pembeli.
6. Catat keputusan penting di pull request atau issue supaya agent lain bisa melanjutkan tanpa menebak.

## Menjalankan lokal

```bash
npm ci
npm run demo
```

Aplikasi berjalan di `http://localhost:3000`. Tanpa login Copilot dan tanpa token Telegram, agen memakai mode cadangan untuk demo.
