---
date: 2026-12-24T09:00:00+07:00
title: "Tailwind CSS Version 2"
group: "Web Programming"
sorts: 1
terms: "css framework"
owner: "Ideta Aicida Nurhaliza"
description: "Dokumentasi mengenai pengenalan Tailwind CSS versi 2, persiapan instalasi menggunakan Node.js dan NPM, konfigurasi Tailwind CSS, penggunaan direktif CSS, proses pembangunan CSS melalui Tailwind CLI, serta penggunaan Tailwind CSS melalui CDN beserta contoh kode."
---

## General
Tailwind CSS adalah *framework* CSS berbasis *utility-first* yang menyediakan berbagai kelas siap pakai untuk membantu pengembang membuat tampilan website. Dengan Tailwind CSS, pengaturan warna, ukuran, jarak, posisi, tipografi, dan tata letak dapat dilakukan langsung melalui *class* pada elemen HTML.

Dokumentasi ini mencakup tujuh bagian utama Tailwind CSS v2:
1. **Pengenalan Tailwind CSS:** Konsep *utility class* dan contoh penerapan dasar.
2. **Persiapan Instalasi:** Kebutuhan Node.js (versi 12.13.0 atau lebih tinggi) dan NPM.
3. **Instalasi via NPM:** Pemasangan `tailwindcss`, PostCSS, dan Autoprefixer.
4. **Konfigurasi (`tailwind.config.js`):** Pengaturan `purge`, `darkMode`, `theme`, `variants`, dan `plugins`.
5. **Direktif CSS:** Penggunaan `@tailwind base`, `@tailwind components`, `@tailwind utilities`, dan `@layer`.
6. **Tailwind CLI:** Kompilasi, *watch mode*, file input/output kustom, dan *minify* produksi.
7. **CDN:** Penggunaan cepat tanpa instalasi lokal beserta keterbatasannya.

## Attribute
- **Versi:** Tailwind CSS v2
- **Kebutuhan Minimum Node.js:** v12.13.0+
- **Manajer Paket:** NPM (Node Package Manager)
- **File Konfigurasi Utama:** `tailwind.config.js`
- **Direktif Utama:** `@tailwind base`, `@tailwind components`, `@tailwind utilities`, `@layer`, `@apply`
- **Alternatif Cepat:** CDN (`unpkg.com/tailwindcss@^2/dist/tailwind.min.css`)

## Example

### code snippet 1 — Dasar Utility Class & Konfigurasi Tailwind v2
```html
<h1 class="text-blue-500">Hello World</h1>
<div class="bg-red-500">Selamat Datang</div>
<p class="text-xl">Belajar Tailwind CSS</p>
<div class="p-4">Konten Website</div>
<h2 class="font-bold">Materi Pemrograman</h2>
JavaScript// tailwind.config.js (contoh konfigurasi dasar & warna kustom)
module.exports = {
  purge: ['./src/**/*.html', './src/**/*.js'],
  darkMode: false,
  theme: {
    extend: {
      colors: {
        ungu: '#800080',
      },
    },
  },
  variants: {},
  plugins: [],
};
```

### code snippet 2 — Persiapan Lingkungan Node.js & NPM
```
node --version
npm --version
mkdir proyek-tailwind
cd proyek-tailwind
npm init -y
```

### code snippet 3 — Instalasi Dependensi via NPM
```
npm install -D tailwindcss@latest
npm install -D postcss@latest
npm install -D autoprefixer@latest
npm install -D tailwindcss@latest postcss@latest autoprefixer@latest
npm list --depth=0
```

### code snippet 4 — Direktif CSS & Komponen Kustom

```
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .btn {
    @apply px-4 py-2 bg-blue-600 text-white rounded;
  }
}
```

### code snippet 5 — Tailwind CLI & Penggunaan CDN

```
npx tailwindcss -o tailwind.css
npx tailwindcss -o tailwind.css --watch
npx tailwindcss -i ./src/tailwind.css -o ./dist/tailwind.css
npx tailwindcss -i ./src/tailwind.css -c ./tailwind.config.js -o ./dist/tailwind.css
NODE_ENV=production npx tailwindcss -i ./src/tailwind.css -o ./dist/tailwind.css --minify
```
```
HTML<link href="[https://unpkg.com/tailwindcss](https://unpkg.com/tailwindcss)@^2/dist/tailwind.min.css" rel="stylesheet">

<h1 class="text-blue-500 text-2xl">Belajar Tailwind CSS</h1>
<button class="bg-blue-500 text-white px-4 py-2 rounded">Klik Saya</button>

<div class="bg-gray-100 p-6 rounded-lg">
  <h2 class="text-xl font-bold">Informasi</h2>
  <p>Selamat datang di website kami.</p>
</div>

<div class="bg-blue-100 p-6 text-center">
  <h1 class="text-2xl font-bold text-blue-700">Perpustakaan Digital</h1>
  <p class="text-gray-700">Temukan berbagai koleksi buku di sini.</p>
</div>
```

## Security and Privacy
- Saat menggunakan tautan CDN pihak ketiga, pastikan sumbernya tepercaya dan pertimbangkan kebijakan keamanan konten (Content Security Policy / SRI) pada lingkungan produksi.
- Pada proyek build lokal, pastikan purge hanya memindai berkas sumber proyek agar tidak menyertakan komentar atau data sensitif ke dalam hasil CSS.

## Technical Summary
Alur kerja standar Tailwind CSS v2 berbasis NPM adalah: inisialisasi proyek (```npm init -y```), pasang dependensi dev (```tailwindcss, postcss, autoprefixer```), buat ```tailwind.config.js``` (npx tailwindcss init), cantumkan direktif ```@tailwind``` pada stylesheet, lalu bangun berkas CSS melalui PostCSS atau Tailwind CLI (```--watch``` saat pengembangan dan ```--minify``` untuk rilis).

## Specifications
|Aspek|Spesifikasi|
|---------|--------|
|Framework|Tailwind CSS v2|
|Runtime Prasyarat|Node.js >= 12.13.0, NPM|
|Konfigurasi Purge (v2)|```purge: [...]``` di ```tailwind.config.js```|
|Perintah CLI|```npx tailwindcss -i ... -o ...```|
|Distribusi CDN|```https://unpkg.com/tailwindcss@^2/dist/tailwind.min.css```|

## Compatibility
|Teknologi / Lingkungan|Status|Catatan|
|--------|---------|--------|
|HTML& JavaScript|Didukung penuh|Class utility diterapkan langsung ke markup/DOM|
|PostCSS & Autoprefixer|Didukung penuh|Menambahkan vendor prefix lintas browser|
|Node.js (v12.13.0+)|Didukung|Diperlukan untuk CLI dan build lokal|
|Browser Modern|Didukung penuh|Termasuk dukungan prefix via Autoprefixer|
|CDN (Prototyping)|Didukung dengan batas|Tidak mendukung kustomisasi penuh ```tailwind.config.js``` /``` @apply```|

## Reference
- Tailwind Labs. (n.d.). Installation - Tailwind CSS. Tailwind CSS v2 Documentation. https://v2.tailwindcss.com/docs/installation
