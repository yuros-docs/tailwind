---
date: 2026-12-24T09:00:00+07:00
title: "Optimizing for Production / PurgeCSS"
group: "Tailwind"
sorts: 6
terms: "framework"
owner: Mohandes Faiz Ezzati
description: "Dokumentasi optimasi ukuran berkas Tailwind CSS v2 untuk lingkungan produksi menggunakan opsi purge dan PurgeCSS."
---

## General
Optimasi untuk produksi (*Optimizing for Production*) pada Tailwind CSS v2 adalah proses memangkas seluruh kelas utilitas yang tidak digunakan pada proyek menggunakan pustaka **PurgeCSS** di balik layar. Secara bawaan, berkas pengembangan Tailwind berukuran besar (sekitar 3645,2 kB sebelum kompresi) karena menyediakan ribuan kombinasi kelas, sehingga opsi `purge` wajib diaktifkan agar ukuran berkas CSS akhir menyusut hingga di bawah 10 kB saat dipublikasikan.

## Attribute
Beberapa opsi konfigurasi utama pada properti `purge` di `tailwind.config.js` (Tailwind CSS v2) meliputi:<br>
• purge (array path): Menentukan daftar jalur berkas templat (`html`, `vue`, `jsx`, `js`) yang dipindai untuk mendeteksi nama kelas utilitas saat `NODE_ENV=production`.<br>
• enabled & content: Opsi pada sintaks objek untuk mengaktifkan proses *purging* secara manual beserta daftar templat yang dipindai.<br>
• safelist: Daftar nama kelas tertentu yang wajib dipertahankan agar tidak terhapus meskipun berasal dari data dinamis atau basis data.<br>
• preserveHtmlElements: Pengaturan bawaan (`true`) untuk mempertahankan gaya elemen dasar HTML seperti `html`, `body`, `p`, dan `h1`.<br>
• layers & mode: Menentukan lapisan gaya tertentu (`base`, `components`, `utilities`) atau mode `'all'` untuk menghapus seluruh CSS pihak ketiga yang tidak terpakai.<br>

## Example

###  code snipet 1
```javascript
module.exports = {
  purge: [
    './src/**/*.html',
    './src/**/*.vue',
    './src/**/*.jsx',
  ],
  theme: {},
  variants: {},
  plugins: [],
};
```

###  code snipet 2
```javascript
const manualPurgeConfig = {
  purge: {
    enabled: true,
    content: ['./src/**/*.html'],
  },
};
```

###  code snipet 3
```javascript
const safelistPurgeConfig = {
  purge: {
    content: ['./src/**/*.html'],
    safelist: [
      'bg-blue-500',
      'text-center',
      'hover:opacity-100',
      'lg:text-right',
    ],
  },
};
```

###  code snipet 4
```javascript
const remark = require('remark');
const transformPurgeConfig = {
  purge: {
    content: ['./src/**/*.{html,md}'],
    transform: {
      md: (content) => {
        return remark().process(content);
      },
    },
  },
};
```

###  code snipet 5
```javascript
const removeAllConfig = {
  purge: {
    mode: 'all',
    preserveHtmlElements: false,
    content: [
      './src/**/*.js',
      './node_modules/flatpickr/**/*.js',
    ],
  },
};
```

## Security and Privacy
• Pembatasan Jalur Pemindaian (Path Traversal): Pastikan pola *glob* pada opsi `content` hanya mengarah ke direktori sumber proyek yang relevan dan tidak memindai direktori sistem atau berkas sensitif guna mencegah kebocoran informasi melalui hasil kompilasi CSS maupun perlambatan proses *build*.<br>
• Validasi Input Kelas Dinamis: Kelas utilitas yang berasal dari input pengguna atau basis data eksternal tidak boleh disisipkan secara mentah tanpa daftar putih (*safelist*), agar tampilan antarmuka tidak dapat dimanipulasi untuk menyembunyikan elemen keamanan halaman.

## Technical Summary
• Pencocokan String Mentah (PurgeCSS): PurgeCSS memindai berkas templat menggunakan ekspresi reguler `/[^<>"'`\s]*[^<>"'`\s:]/g` tanpa mengeksekusi JavaScript, sehingga nama kelas harus ditulis secara utuh dan tidak boleh digabung secara dinamis (string concatenation).<br>
• Strategi Alternatif: Selain menggunakan `purge`, ukuran berkas CSS dapat ditekan dengan membatasi palet warna (`colors`), mengurangi jumlah `breakpoints`, atau menonaktifkan plugin inti yang tidak dipakai melalui `corePlugins`.

## Spesifications
• Tailwind CSS v2 Documentation (Optimizing for Production) — Spesifikasi resmi konfigurasi `purge` dan integrasi build produksi pada Tailwind CSS v2.<br>
• PurgeCSS Engine — Pustaka *tree-shaking* CSS berbasis pencocokan pola string yang digunakan secara internal oleh Tailwind CSS v2.

## Compability

| Lingkungan / Alat Build | Dukungan | Keterangan |
| :--- | :---: | :--- |
| Tailwind CSS v2 (`NODE_ENV=production`) | Didukung Penuh | Mengaktifkan penghapusan CSS tidak terpakai secara otomatis saat build produksi. |
| PostCSS / Webpack / Laravel Mix | Didukung Penuh | Terintegrasi langsung dalam alur kompilasi aset frontend modern. |
| Browser Modern (Chrome, Edge, Firefox, Safari, Opera) | Didukung Penuh | Menghasilkan keluaran CSS standar yang ringkas dan kompatibel lintas browser. |

## Reference
- Tailwind Labs. (2026). Optimizing for Production - Tailwind CSS v2. tailwindcss.com
