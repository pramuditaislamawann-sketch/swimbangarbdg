# Swim Bangar - Vercel GitHub Deploy Ready

Paket ini sudah disiapkan agar bisa langsung di-push ke GitHub dan di-import ke Vercel tanpa edit code manual.

## Cara deploy cepat

1. Extract ZIP ini.
2. Upload semua isi folder ke repository GitHub.
3. Buka Vercel, pilih **Add New Project**.
4. Import repository GitHub tersebut.
5. Klik **Deploy**.

Konfigurasi install/build sudah ada di `vercel.json`, jadi tidak perlu edit command manual.

## Mode deploy

Aplikasi akan jalan dalam 2 mode:

### 1. Mode demo sementara tanpa database

Jika `DATABASE_URL` belum diisi, aplikasi otomatis memakai storage JSON sementara di `/tmp/swimbangar-db.json`.

Mode ini berguna agar deploy pertama berhasil, tapi data tidak permanen karena storage `/tmp` Vercel bisa hilang kapan saja.

### 2. Mode production dengan PostgreSQL

Untuk data permanen, isi Environment Variables di Vercel:

```env
NODE_ENV=production
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE
DB_PROVIDER=postgres
PGSSL=require
SESSION_SECRET=ganti_dengan_random_secret_panjang_minimal_32_karakter
```

Database yang bisa dipakai: Supabase, Neon, Vercel Postgres, atau PostgreSQL lain.

## File penting

- `api/index.js` - entry point Vercel serverless
- `vercel.json` - konfigurasi deploy otomatis Vercel
- `package.json` - dependencies dan script Node.js
- `package-lock.json` - lockfile agar install stabil dengan `npm ci`
- `.npmrc` - konfigurasi npm agar install lebih ringan
- `.gitignore` - mencegah file runtime ikut ke GitHub

## Cek setelah deploy

Buka:

```text
https://domain-kamu.vercel.app/api/health
```

Kalau muncul JSON health, backend sudah hidup.
