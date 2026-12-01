# Katalog & Pemesanan Menu UMKM (PWA)

Satu **Cloudflare Worker** melayani frontend PWA (folder `public/`) sekaligus API (`/api/*`).
Database memakai **Neon PostgreSQL**. Satu proyek = satu UMKM (database dan deployment terpisah per UMKM).

```
public/            Frontend PWA (index.html, app.js, style.css, sw.js, manifest, ikon)
src/index.js       API Worker (rute publik, auth, staf, admin)
src/auth.js        Hash password (PBKDF2) dan token sesi (JWT HS256) via WebCrypto
schema.sql         Skema database
scripts/init-db.mjs  Membuat tabel, akun awal, contoh menu
wrangler.toml      Konfigurasi Cloudflare
```

## 1. Persiapan
- Node.js **20 atau lebih baru**
- Akun [Neon](https://neon.tech) dan akun [Cloudflare](https://dash.cloudflare.com)

```bash
npm install
cp .dev.vars.example .dev.vars     # Windows: copy .dev.vars.example .dev.vars
```

## 2. Database Neon
1. Buat project di Neon, lalu salin **connection string** (pakai yang *pooled*, berakhiran `?sslmode=require`).
2. Isi `.dev.vars`:
   - `DATABASE_URL` = connection string tadi
   - `JWT_SECRET` = string acak panjang, mis. hasil `node -e "console.log(crypto.randomUUID()+crypto.randomUUID())"`
   - `OWNER_*` (Pemilik), `ADMIN_*` (Admin Tim Developer), dan `STAFF_*` (Staff) = akun awal (password minimal 8 karakter; baris yang tidak diisi dilewati)
3. Buat tabel dan akun awal:
```bash
npm run db:sample    # tabel + akun + contoh menu (atau npm run db:init tanpa contoh menu)
```
4. Setelah akun terbuat, **hapus baris `OWNER_*`, `ADMIN_*`, dan `STAFF_*`** dari `.dev.vars`.

## 3. Jalankan lokal
```bash
npm run dev          # http://localhost:8787
```

## 4. Deploy ke Cloudflare
```bash
npx wrangler login
npx wrangler secret put DATABASE_URL     # tempel connection string Neon
npx wrangler secret put JWT_SECRET       # string acak (boleh sama dengan lokal)
npm run deploy
```
Hasilnya tersedia di `https://umkm-katalog.<subdomain-anda>.workers.dev`. Domain sendiri bisa dipasang dari
dashboard Cloudflare (Workers & Pages → proyek → Settings → Domains & Routes).
Setelah itu halaman bisa di-install ke layar utama HP (Add to Home Screen).

Info UMKM (nama, alamat, jam, kontak, zona waktu) diubah di blok `[vars]` pada `wrangler.toml`, lalu deploy ulang.

## 5. UMKM baru
Salin proyek, ganti `name` dan `[vars]` di `wrangler.toml`, buat project Neon baru, ulangi langkah 2 dan 4.

## Hak akses
| Fitur | Pelanggan | Pegawai | Staff | Pemilik dan Admin |
|---|---|---|---|---|
| Lihat katalog, kirim pesanan | ✔ | – | – | – |
| Lihat menu (tanpa mengubah) | ✔ | ✔ | ✔ | ✔ |
| Management: Pesanan, Pembayaran | – | ✔ | ✔ | ✔ |
| Riwayat (daftar transaksi, lihat saja) | – | ✔ | ✔ | ✔ |
| Detail akun dan ubah password sendiri (About) | – | ✔ | ✔ | ✔ |
| Tambah, ubah, hapus menu dan kategori | – | – | ✔ | ✔ |
| Buku Keuangan dan ekspor Excel | – | – | ✔ | ✔ |
| Sampah (pulihkan, hapus permanen) | – | – | ✔ | ✔ |
| Jumlah meja | – | – | ✔ | ✔ |
| Upload, ganti, hapus gambar QRIS | – | – | – | ✔ |

Role di database: `pegawai` = Pegawai, `penjaga` = Staff, `pemilik` = Pemilik, `admin` = Admin (Tim Developer).
Pemilik dan Admin adalah akun yang terpisah dengan hak akses yang sama; Admin (Tim Developer) membantu bila Pemilik kesulitan mengelola QRIS.
Setelah memperbarui kode ke versi ini, jalankan `npm run db:init` sekali (aman diulang) agar database menerima role `pemilik`.

## Keamanan yang sudah ada
- Password di-hash PBKDF2-SHA256; sesi memakai cookie `HttpOnly; Secure; SameSite=Strict`, masa berlaku 12 jam.
- Setelah ubah password, semua sesi lama otomatis tidak berlaku (`token_version`).
- Login terkunci 5 menit setelah 5 kali salah.
- Harga pesanan selalu diambil dari database; nomor meja, jumlah, dan item divalidasi di server.
- Permintaan tulis dari origin lain ditolak; kunci idempotensi mencegah pesanan ganda saat koneksi putus.
- Pembayaran memakai satu pernyataan SQL atomik (pesanan lunas + payments + financial_entries).

Disarankan menambah **Rate Limiting Rule** Cloudflare (Security → WAF) pada `POST /api/public/orders` dan `POST /api/auth/login`.

## Catatan desain
- Gambar menu disimpan di Neon (kolom `image_b64`, diperkecil ke maks. 360 px di browser). Cukup untuk puluhan sampai ratusan menu;
  bila gambar sangat banyak, pindahkan ke Cloudflare R2.
- Jumlah meja disimpan sebagai pengaturan (`settings.table_count`), bukan tabel `tables` terpisah.
- Offline: hanya shell aplikasi yang tersedia; API (pesanan, pembayaran) tidak pernah di-cache.
- Ekspor Excel memakai pustaka SheetJS dari cdnjs (butuh internet saat ekspor).

## Endpoint
Publik: `GET /api/public/info|menu`, `GET /api/public/menu/:id/image`, `POST /api/public/orders`, `GET /api/public/orders/:token` (status pesanan untuk pembeli)
Auth: `POST /api/auth/login|logout`, `GET /api/auth/me`, `PATCH /api/auth/password`
Staf: `GET /api/staff/counts|orders|payments|categories|menus`, `PATCH /api/staff/orders/:id`, `PATCH /api/staff/orders/:id/items/:itemId`,
`POST /api/staff/orders/:id/payments`, `POST|DELETE /api/staff/categories`, `POST|PUT|DELETE /api/staff/menus`
Admin: `GET /api/staff/finance|finance/export|trash`, `PUT /api/staff/qris`, `POST /api/staff/trash/:id/restore`, `DELETE /api/staff/trash/:id`, `PUT /api/staff/settings`

## Mengelola akun (tanpa UI)
Akun dikelola lewat terminal memakai `scripts/users.mjs` (database mengikuti `DATABASE_URL` di `.dev.vars`).
Empat jenis akun: **Pemilik** = role `pemilik`, **Admin (Tim Developer)** = role `admin` (hak sama dengan Pemilik), **Staff** = role `penjaga`, **Pegawai** = role `pegawai`.
```bash
npm run user -- list
npm run user -- add --name "Pak Budi" --email budi@contoh.id --role pemilik       # password acak dicetak sekali
npm run user -- add --name "Tim Developer" --email dev@contoh.id --role developer
npm run user -- add --name "Staff 1" --email staff1@contoh.id --role staff
npm run user -- add --name "Pegawai 1" --email pegawai1@contoh.id --role pegawai
npm run user -- update --email budi@contoh.id --name "Budi Santoso" --role pemilik
npm run user -- passwd --email budi@contoh.id           # reset password + cabut semua sesi
npm run user -- unlock --email budi@contoh.id           # buka kunci login (setelah 5x salah)
npm run user -- logout --email budi@contoh.id           # paksa keluar semua perangkat
npm run user -- delete --email staff1@contoh.id --yes
```
Skrip menolak menghapus atau menurunkan satu-satunya akun pemilik/admin.

## Deploy ulang setelah perubahan
- **Manual:** `npm run deploy` (aktif dalam hitungan detik; secret tetap tersimpan, tidak perlu diisi ulang).
- **Otomatis dari GitHub:** Cloudflare dashboard, Workers & Pages, pilih Worker, Settings, Builds, Connect ke repo; production branch `main`, deploy command `npx wrangler deploy`.
- **Rollback:** `npx wrangler rollback` atau dashboard, Deployments, pilih versi sebelumnya.
- Perubahan struktur database tidak ikut ter-deploy; jalankan SQL `ALTER TABLE ...` di Neon SQL Editor.

## Status pesanan untuk pembeli (versi 1: pesanan tetap terpisah)
Setelah menekan Kirim Pesanan, pembeli dialihkan ke halaman status (stopwatch, "Pesanan Sedang Diproses", peringatan jangan tutup tab).
Halaman memeriksa status tiap 5 detik selama tab terbuka dan berpindah otomatis: Diproses, Siap (bayar di kasir), Selesai, atau Dibatalkan.
Kunci pelacak berupa token acak 64 karakter yang disimpan di tab itu (sessionStorage), jadi menutup tab mengakhiri pemantauan.
Pesanan tambahan dari meja yang sama menjadi pesanan baru tersendiri.
**Penting saat memperbarui ke versi ini:** jalankan `npm run db:init` SEBELUM deploy, karena tabel `orders` mendapat kolom `track_token`.
