---
date: 2026-12-24T09:00:00+07:00
title: "title"
group: ""
sorts: 1
terms: "programing"
owner: your name
description: "content description"
---
# 7. Materi Tailwind CSS

Tahap 1: Memulai & Konsep Dasar — Bagian 1–7.

**Sumber:** [Tailwind CSS v2 Installation](https://v2.tailwindcss.com/docs/installation)


## Bagian 1 — Konsep Utility-First

Memakai kelas utilitas kecil seperti p-4, text-lg, dan flex

Tailwind menyusun antarmuka langsung melalui utility classes. Contoh:

```html
<div class="p-4 text-lg flex items-center">
  Konten utility-first
</div>
```

> Penjelasan: Kelas p-4 memberi padding, text-lg memperbesar teks, flex mengaktifkan Flexbox, dan items-center meratakan isi secara vertikal.


## Bagian 2 — Instalasi Tailwind CSS v2

Node.js, npm, PostCSS, dan tailwind.config.js

Node.js, npm, PostCSS, dan tailwind.config.js

```bash
node --version
npm init -y
npm install -D tailwindcss@latest postcss@latest autoprefixer@latest
npx tailwindcss init
```

> Penjelasan: Perintah ini memeriksa Node.js, membuat package.json, memasang Tailwind CSS beserta PostCSS dan Autoprefixer, lalu membuat file konfigurasi awal.

```powershell
node --version
npm init -y
npm install -D tailwindcss@2 postcss autoprefixer
npx tailwindcss init
```

> Penjelasan: Versi Windows ini menjalankan proses yang sama melalui PowerShell, tetapi mengunci Tailwind pada versi 2 sesuai materi.

Di Windows, jalankan perintah berikut dari PowerShell pada folder proyek. Pastikan Node.js dan npm sudah terpasang sebelum membuat konfigurasi Tailwind.


### Instalasi Windows — Tailwind CSS v2


## Bagian 3 — Mengimpor Directive CSS

Memuat directive utama ke stylesheet

Memuat directive utama ke stylesheet

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

> Penjelasan: Directive ini memasukkan style dasar, komponen, dan utility Tailwind ke stylesheet utama agar dapat digunakan saat proses build.


## Bagian 4 — Spacing & Sizing

Padding, margin, lebar, dan tinggi

Padding, margin, lebar, dan tinggi

```html
<div class="max-w-md mx-auto p-6">
  <div class="w-full h-10 mt-4 bg-gray-100">Konten</div>
</div>
```

> Penjelasan: max-w-md membatasi lebar, mx-auto memusatkan elemen, p-6 memberi padding, dan kelas w-full, h-10, mt-4 mengatur ukuran serta jarak.


## Bagian 5 — Tipografi & Warna

Ukuran huruf, ketebalan, perataan, dan palet warna

Ukuran huruf, ketebalan, perataan, dan palet warna

```html
<h2 class="text-xl font-bold text-center text-gray-800">Judul</h2>
<p class="text-sm text-gray-600">Deskripsi</p>
```

> Penjelasan: Kelas text-xl mengatur ukuran teks, font-bold menebalkan judul, text-center meratakan teks, dan text-gray-800 memberi warna.


## Bagian 6 — Layout & Responsivitas

Flex, grid, dan breakpoint sm:, md:, lg:

Flex, grid, dan breakpoint sm:, md:, lg:

```html
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
  <div class="p-4 bg-blue-100">Item</div>
</div>
```

> Penjelasan: grid mengaktifkan CSS Grid. Jumlah kolom berubah dari satu menjadi dua pada sm dan empat pada lg, sedangkan gap-4 mengatur jarak antarelemen.


## Bagian 7 — State Variants

Gaya hover, focus, dan active

Gaya hover, focus, dan active

```html
<button class="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700 focus:outline-none active:bg-blue-800">
  Lanjut
</button>
```

> Penjelasan: px-4 dan py-2 mengatur padding, kelas warna memberi tampilan tombol, sedangkan hover, focus, dan active mengatur kondisi interaksi pengguna.
