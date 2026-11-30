# Glam & Glow Lulur

Platform web e-commerce dan sistem manajemen pesanan untuk produk perawatan tubuh **Glam & Glow Lulur**, dibangun dengan Next.js App Router, Prisma ORM, dan Tailwind CSS.

## Fitur Utama

- **Etalase & Landing Page Interaktif:** Tampilan produk dengan animasi halus menggunakan Framer Motion dan Lenis smooth scroll.
- **Manajemen Pesanan & Batch:** Pelacakan kode batch produk (`/batch/[code]`) dan pengelolaan pesanan pelanggan.
- **Panel Admin:** Halaman login admin (`/admin/login`), manajemen pesanan (`/admin/pesanan`), dan sinkronisasi database.

## Teknologi

- **Framework:** Next.js 14 (App Router), React 18, TypeScript
- **Styling & Animasi:** Tailwind CSS, Framer Motion, Lenis, Lucide Icons
- **Database & ORM:** Prisma ORM (`prisma/schema.prisma`)

## Cara Menjalankan di Lokal

1. Salin file konfigurasi environment:
   ```bash
   cp .env.example .env
   ```
2. Pasang dependensi:
   ```bash
   npm install
   ```
3. Sinkronkan skema database dan jalankan seed:
   ```bash
   npm run db:push
   npm run db:seed
   ```
4. Jalankan server pengembangan:
   ```bash
   npm run dev
   ```