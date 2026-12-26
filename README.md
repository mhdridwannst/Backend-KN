# Backend-KN

Layanan backend API untuk aplikasi Point of Sale (POS) dan manajemen inventaris **Kasir Nasution**. Dibangun dengan arsitektur *multi-tenant* menggunakan TypeScript dan Prisma ORM.

## Fitur Utama

- **Multi-Tenant Architecture**: Mendukung pengelolaan data terpisah untuk beberapa toko atau cabang dalam satu sistem.
- **Manajemen Inventaris**: Pencatatan stok, kategori, dan produk secara terpusat.
- **Transaksi POS**: Pemrosesan pesanan dan riwayat transaksi penjualan.
- **RESTful API**: Endpoint terstruktur untuk integrasi dengan aplikasi frontend web atau mobile.

## Teknologi

- **Bahasa**: TypeScript
- **ORM**: Prisma
- **Runtime**: Node.js
- **Package Manager**: npm

## Struktur Proyek

```text
Backend-KN/
├── prisma/             # Skema database dan file migrasi
├── src/                # Kode sumber utama aplikasi (controllers, routes, services)
├── .gitignore          # Daftar file/folder yang diabaikan Git
├── package.json        # Daftar dependensi dan skrip proyek
├── package-lock.json   # Pengunci versi dependensi
├── test.txt            # Catatan/pengujian setup produksi
└── tsconfig.json       # Konfigurasi TypeScript
```

## Instalasi & Penggunaan Lokal

### Prasyarat

- Node.js (disarankan versi LTS terbaru)
- Database yang kompatibel dengan Prisma (PostgreSQL / MySQL / SQLite sesuai konfigurasi `prisma/schema.prisma`)

### Langkah-langkah

```bash
git clone https://github.com/mhdridwannst/Backend-KN.git
cd Backend-KN
npm install
```

Buat file `.env` di direktori root dan sesuaikan variabel koneksi database serta port server:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/nama_database"
PORT=3000
```

Jalankan migrasi database, generate Prisma Client, lalu nyalakan server:

```bash
npx prisma generate
npx prisma migrate dev

# Mode pengembangan
npm run dev

# Build dan jalankan untuk produksi
npm run build
npm start
```

## Dokumentasi API

Tambahkan daftar endpoint utama atau tautan ke dokumentasi Postman/Swagger di bagian ini.

| Method | Endpoint | Deskripsi |
| :--- | :--- | :--- |
| `GET` | `/api/...` | Contoh deskripsi endpoint |

## Kontributor

- [@mhdridwannst](https://github.com/mhdridwannst)
- [@wannn-sion95](https://github.com/wannn-sion95)

## Lisensi

Proyek ini dibuat untuk keperluan pengembangan sistem POS Kasir Nasution.
