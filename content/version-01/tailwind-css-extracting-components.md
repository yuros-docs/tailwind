---
date: 2026-12-28 03:17:00 +0700
title: tailwind-css-extracting-components
group: tailwind
sorts: 19
terms: programming
owner: Anggita Nur Azzahra
description: Dokumentasi cara menghindari pengulangan class di Tailwind CSS v2 dengan membuat komponen
---
 
## General
 
nah Di Tailwind, tampilan biasanya dibuat langsung pakai *utility class*. Kalau proyeknya makin besar, gabungan class yang sama jadi sering diulang, misalnya di tombol, form, atau badge, dan susah dirawat. Solusinya, bagian yang berulang dipisah jadi komponen.
 
*Utility class* itu class kecil yang tugasnya satu, misalnya `py-2` untuk padding atas bawah. *Extract component* artinya membungkus kumpulan class itu supaya cukup ditulis sekali dan bisa dipakai berkali-kali.
 
Ada beberapa cara membuat komponen. Untuk bagian yang punya struktur HTML, dipakai template partial atau komponen JavaScript seperti Vue dan React. Untuk elemen kecil, class bisa digabung dengan `@apply`. Selain itu, komponen bisa dibuat lewat plugin dengan `addComponents()`.
 
## Attribute
 
| Cara | Kegunaan |
|---|---|
| Template partial atau komponen JavaScript | Untuk komponen yang punya struktur HTML, misalnya kartu |
| `@apply` | Menggabungkan *utility class* jadi satu class CSS |
| `@layer components` | Memberi tahu Tailwind bahwa style itu bagian komponen |
| `@variants` | Membuat varian seperti `responsive` dan `hover` |
| `addComponents()` | Menambah komponen lewat plugin |
 
## Example
 
### Code snippet 1
 
Tombol dengan class yang panjang. Kalau ditulis berulang di banyak tempat, repot mengubahnya.
 
```html
<button class="py-2 px-4 bg-green-500 text-white font-semibold rounded-lg shadow-md hover:bg-green-700 focus:outline-none focus:ring-2 focus:ring-green-400 focus:ring-opacity-75">
  Click me
</button>
```
 
### Code snippet 2
 
Komponen Vue, jadi struktur kartunya cukup ditulis sekali.
 
```html
<!-- components/VacationCard.vue -->
<template>
  <div>
    <img class="rounded" :src="img" :alt="imgAlt">
    <div class="mt-2">
      <div class="text-xs text-gray-600 uppercase font-bold">{{ eyebrow }}</div>
      <a :href="url" class="font-bold text-gray-700 hover:underline">{{ title }}</a>
      <div class="mt-2 text-sm text-gray-600">{{ pricing }}</div>
    </div>
  </div>
</template>
 
<script>
  export default {
    props: ['img', 'imgAlt', 'eyebrow', 'title', 'pricing', 'url']
  }
</script>
```
 
### Code snippet 3
 
Membuat class sendiri dengan `@apply` di dalam `@layer components`.
 
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
 
@layer components {
  .btn-blue {
    @apply py-2 px-4 bg-blue-500 text-white font-semibold rounded-lg shadow-md hover:bg-blue-700;
  }
}
```
 
### Code snippet 4
 
Menambahkan varian `responsive` dan `hover` pada komponen.
 
```css
@layer components {
  @variants responsive, hover {
    .btn-blue {
      @apply py-2 px-4 bg-blue-500 text-white rounded-lg;
    }
  }
}
```
 
### Code snippet 5
 
Membuat komponen lewat plugin di `tailwind.config.js`.
 
```javascript
const plugin = require('tailwindcss/plugin')
 
module.exports = {
  plugins: [
    plugin(function ({ addComponents, theme }) {
      addComponents({
        '.btn': {
          padding: `${theme('spacing.2')} ${theme('spacing.4')}`,
          borderRadius: theme('borderRadius.md'),
          fontWeight: theme('fontWeight.semibold'),
        },
        '.btn-indigo': {
          backgroundColor: theme('colors.indigo.500'),
          color: theme('colors.white'),
          '&:hover': {
            backgroundColor: theme('colors.indigo.600'),
          },
        },
      })
    }),
  ],
}
```
 
## Security and Privacy
 
jadi Fitur ini itu cuma mengatur tampilan, jadi tidak mengolah data pengguna. Kalau komponen menampilkan data dari user, misalnya judul atau tautan, datanya tetap harus divalidasi.
 
## Technical Summary
 
Komponen yang strukturnya rumit lebih cocok dibuat jadi template partial atau komponen JavaScript. Komponen kecil seperti tombol cukup pakai `@apply`. Dengan `@layer components`, urutan style diatur otomatis dan class yang tidak dipakai bisa dibuang saat *purge*. Cara Vue ini juga bisa dipakai di React, Blade, atau Twig.
 
Keuntungannya, kalau desain tombol mau diganti, cukup ubah di satu tempat.
 
## Specifications
 
Materi ini mengikuti dokumentasi Tailwind CSS v2 (v2.2.16). Di versi 3 ke atas ada yang berubah, misalnya `@variants` sudah tidak dipakai.
 
## Compatibility
 
| Versi Tailwind CSS | Mendukung | Catatan |
|---|---|---|
| v2 | Ya | Sesuai contoh di atas |
| v3 | Sebagian | `@apply`, `@layer`, dan plugin masih ada; `@variants` tidak dipakai lagi |
| v4 | Sebagian | Konfigurasinya banyak pindah ke CSS, jadi cek dokumentasi versinya |
 
## Reference
 
- Tailwind Labs. (n.d.). *Extracting components*. Tailwind CSS v2. https://v2.tailwindcss.com/docs/extracting-components
 
