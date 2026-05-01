# Panduan Deploy GitHub ke Vercel

Paket ini dibuat supaya kamu tidak perlu edit code manual.

## 1. Upload ke GitHub

Extract ZIP, lalu upload ke repository GitHub.

Via terminal:

```bash
git init
git add .
git commit -m "Deploy Swim Bangar to Vercel"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPO.git
git push -u origin main
```

## 2. Import ke Vercel

- Buka Vercel
- Add New Project
- Import repo GitHub
- Framework Preset: boleh biarkan otomatis/Other
- Klik Deploy

Tidak perlu isi manual Install Command atau Build Command, karena sudah ada di `vercel.json`:

```json
{
  "installCommand": "npm ci --omit=dev --no-audit --no-fund",
  "buildCommand": "npm run build"
}
```

## 3. Database

Deploy pertama bisa jalan tanpa database karena ada mode demo sementara.

Untuk production sungguhan, isi Environment Variables di Vercel:

```env
NODE_ENV=production
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE
DB_PROVIDER=postgres
PGSSL=require
SESSION_SECRET=ganti_dengan_random_secret_panjang_minimal_32_karakter
```

Tanpa `DATABASE_URL`, aplikasi memakai `/tmp/swimbangar-db.json`. Ini tidak permanen.

## 4. Test URL

Setelah deploy, buka:

```text
https://domain-kamu.vercel.app/api/health
```

## 5. Kalau masih error install

Pastikan `package-lock.json` ikut ke GitHub. File ini sengaja tidak di-ignore agar Vercel bisa menjalankan `npm ci` dengan stabil.
