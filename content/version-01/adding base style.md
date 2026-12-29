---
date: 2026-12-28T11:00:00+0700
title: Tailwind CSS Adding Base Styles
group: Tailwind CSS
sorts: 12
terms: programing
owner: Aliffia Fitri Syaqillah
description: Menambahkan base styles pada Tailwind CSS v2
---

## General

Adding Base Styles merupakan cara untuk menambahkan gaya dasar atau tampilan global pada elemen HTML dalam proyek Tailwind CSS. Base styles digunakan untuk mengatur tampilan awal elemen seperti teks, judul, tautan, dan elemen lainnya agar memiliki tampilan yang konsisten.

### Using Classes in Your HTML

Cara pertama adalah menambahkan utility classes langsung pada elemen HTML, khususnya elemen `html` atau `body`. Cara ini digunakan apabila ingin mengatur tampilan global halaman tanpa harus menulis CSS tambahan.

### Using CSS

Cara kedua adalah menambahkan base styles secara langsung melalui CSS. Cara ini digunakan apabila ingin memberikan gaya khusus pada elemen HTML tertentu. Tailwind menyediakan directive `@layer base` untuk menempatkan gaya tambahan pada bagian base.

### @font-face Rules

`@font-face` merupakan aturan CSS yang digunakan untuk menambahkan jenis huruf khusus ke dalam proyek. Aturan ini memungkinkan pengguna menggunakan font dari file eksternal dan menentukan ketebalan huruf yang ingin digunakan.

### Using a Plugin

Cara keempat adalah menambahkan base styles melalui plugin dengan menggunakan fungsi `addBase`. Cara ini memungkinkan pengguna menambahkan gaya dasar melalui file konfigurasi Tailwind CSS, yaitu `tailwind.config.js`.

## Attribute

| Informasi | Penjelasan |
| --- | --- |
| Preflight | Tailwind CSS menyediakan Preflight, yaitu kumpulan gaya dasar yang berfungsi menyesuaikan tampilan elemen HTML agar lebih konsisten di berbagai browser. Selain menggunakan Preflight, pengguna juga dapat menambahkan gaya dasar sendiri melalui beberapa cara. |

## Example

### code snipet 1: Using Classes in Your HTML

```html
<!doctype html>
<html lang="en" class="text-gray-900 leading-tight">
  <body class="min-h-screen bg-gray-100">
    <h1>Welcome to My Website</h1>
  </body>
</html>
```

Penjelasan kode: Elemen `html` menggunakan class `text-gray-900` untuk mengatur warna teks menjadi abu-abu gelap dan `leading-tight` untuk mengatur jarak antarbaris agar lebih rapat. Sementara itu, elemen `body` menggunakan `min-h-screen` agar tinggi minimal halaman memenuhi layar dan `bg-gray-100` untuk memberikan warna latar belakang abu-abu muda.

### code snipet 2: Using CSS (h1 dan h2)

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  h1 {
    @apply text-2xl;
  }
  h2 {
    @apply text-xl;
  }
}
```

Penjelasan kode: Directive `@tailwind base`, `@tailwind components`, dan `@tailwind utilities` digunakan untuk memasukkan tiga kelompok gaya utama Tailwind CSS. Selanjutnya, `@layer base` digunakan untuk menambahkan gaya dasar pada elemen HTML. Class `@apply text-2xl` mengatur ukuran teks pada elemen `h1`, sedangkan `@apply text-xl` mengatur ukuran teks pada elemen `h2`.

### code snipet 3: Using CSS (paragraf dan tautan)

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  p {
    @apply text-gray-700;
  }
  a {
    @apply text-green-600 underline;
  }
}
```

Penjelasan kode: Kode tersebut menambahkan gaya dasar menggunakan `@layer base`. Elemen `p` menggunakan `@apply text-gray-700` untuk memberikan warna teks abu-abu, sedangkan elemen `a` menggunakan `@apply text-green-600 underline` untuk memberikan warna hijau dan garis bawah pada tautan. Dengan demikian, semua paragraf dan tautan pada halaman akan memiliki tampilan dasar yang sama.

### code snipet 4: @font-face Rules

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  @font-face {
    font-family: Montserrat;
    font-weight: 400;
    src: url(/fonts/montserrat/regular.woff) format("woff");
  }
  @font-face {
    font-family: Montserrat;
    font-weight: 600;
    src: url(/fonts/montserrat/semibold.woff) format("woff");
  }
}
```

Penjelasan kode: Directive `@layer base` digunakan untuk menambahkan aturan font ke dalam bagian base Tailwind. Properti `font-family` menentukan nama jenis huruf yang digunakan, yaitu Montserrat. Properti `font-weight` menentukan ketebalan huruf, yaitu 400 untuk normal dan 600 untuk semi-bold. Sementara itu, `src` menentukan lokasi file font yang akan digunakan dengan format WOFF.

### code snipet 5: Using a Plugin

```javascript
// tailwind.config.js
const plugin = require('tailwindcss/plugin')

module.exports = {
  plugins: [
    plugin(function({ addBase, theme }) {
      addBase({
        'h1': { fontSize: theme('fontSize.2xl') },
        'h2': { fontSize: theme('fontSize.xl') },
        'h3': { fontSize: theme('fontSize.lg') },
      })
    })
  ]
}
```

Penjelasan kode: Perintah `require('tailwindcss/plugin')` digunakan untuk memanggil fungsi plugin dari Tailwind CSS. Selanjutnya, `module.exports` digunakan untuk mengekspor konfigurasi Tailwind. Fungsi `plugin()` digunakan untuk membuat plugin khusus, sedangkan `addBase()` digunakan untuk menambahkan gaya dasar pada elemen HTML. Fungsi `theme()` digunakan untuk mengambil ukuran font yang telah ditentukan dalam konfigurasi tema Tailwind, yaitu 2xl untuk h1, xl untuk h2, dan lg untuk h3.

## Security and Privacy
Tailwind CSS digunakan untuk mengatur tampilan, sehingga penambahan base styles tidak secara langsung memproses atau menyimpan data pengguna. Namun, plugin merupakan kode JavaScript yang dijalankan saat proses build, sehingga sebaiknya hanya menggunakan plugin dari sumber tepercaya dan memperbaruinya secara berkala. File font yang dimuat dari server pihak lain dapat membuat informasi pengunjung, seperti alamat IP, diterima oleh penyedia font tersebut. Untuk menjaga privasi, file font dapat disimpan di server sendiri.

## Technical Summary
Adding base styles tidak memiliki ringkasan teknis khusus.

## Spesifications
Adding base styles tidak memiliki spesifikasi teknis khusus.

## Compatibility
| Aspek | Tailwind CSS v2 | Tailwind CSS v4 |
|---|---|---|
| Jenis proyek | Web berbasis HTML dan CSS | Web berbasis HTML dan CSS |
| Browser | Browser modern | Browser modern (Safari 16.4+, Chrome 111+, Firefox 128+) |
| Internet Explorer 11 | Tidak didukung | Tidak didukung |
| Cara memuat | `@tailwind base;`, `@tailwind components;`, `@tailwind utilities;` | `@import "tailwindcss";` |

Kode untuk v2 perlu disesuaikan jika digunakan di v4

## Reference
Tailwind CSS. (n.d.). *Adding base styles* (Version 2). https://v2.tailwindcss.com/docs/adding-base-styles
