---
date: 2026-12-28T11:30:00+07:00
title: "TAILWIND: Adding New Utilities"
group: "TAILWIND"
sorts: 10
terms: "programing, TAILWIND"
owner: Habil Aditya Darmawan
description: "dokumentasi mengenai penambahan utilities pada Tailwind"
---

## General
Tailwind CSS menyediakan banyak utility class bawaan, yaitu class kecil yang umumnya mengatur satu keperluan tampilan. Ketika class yang dibutuhkan belum tersedia, pengembang dapat menambahkan utility sendiri. Pada Tailwind v2 ada dua cara, yaitu menulisnya langsung di file CSS atau membuat plugin.

### Menambahkan Utility Melalui CSS
Ini adalah cara yang paling mudah. Class baru ditulis di dalam `@layer utilities` pada file CSS utama.

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
 
@layer utilities {
  .scroll-snap-x {
    scroll-snap-type: x;
  }
}
```
 
Direktif `@layer` memindahkan style tersebut ke posisi yang sama dengan `@tailwind utilities`, sehingga masalah urutan dan specificity dapat dihindari. Style di dalamnya juga ikut diperiksa saat proses purge, yaitu pembuangan CSS yang tidak terpakai untuk versi produksi.
 
### Membuat Variant
Variant adalah awalan yang membuat sebuah utility hanya aktif pada kondisi tertentu. Utility buatan sendiri dapat diberi variant dengan membungkusnya di dalam direktif `@variants`.
 
- `responsive` menghasilkan class sesuai breakpoint, misalnya `md:scroll-snap-x`.
- `dark` menghasilkan class untuk mode gelap. Opsi `darkMode` pada `tailwind.config.js` harus diisi `media` atau `class` terlebih dahulu.
- State seperti `hover` dan `focus` menghasilkan class yang aktif saat elemen disorot atau sedang fokus.
 
Urutan penulisan state variant berpengaruh. Variant yang ditulis paling akhir akan lebih diutamakan. Contohnya, pada `@variants hover, focus`, gaya `focus` mengalahkan gaya `hover`.
 
### Menambahkan Utility Melalui Plugin
Utility juga dapat dibuat dengan plugin pada `tailwind.config.js` menggunakan fungsi `addUtilities`. Cara ini cocok jika utility ingin dipublikasikan sebagai library atau dipakai bersama di beberapa proyek.

## Attribute
Tabel berikut berisi informasi pelengkap mengenai direktif dan fungsi yang digunakan.
 
| Nama | Jenis | Fungsi |
|----|----|----|
| `@tailwind` | Direktif | Memasukkan style `base`, `components`, dan `utilities`. |
| `@layer` | Direktif | Menempatkan style buatan pada lapisan tertentu. |
| `@variants` | Direktif | Membuat variant untuk utility buatan. |
| `plugin()` | Fungsi | Membuat plugin Tailwind. |
| `addUtilities()` | Fungsi | Mendaftarkan utility baru dari plugin beserta variant-nya. |
 
Pada Tailwind v2 versi 2.1 ke atas tersedia mode Just-in-Time (JIT). Pada mode ini variant dibuat otomatis sesuai class yang dipakai, sehingga `@variants` tidak lagi diperlukan untuk mengaktifkannya.

## Example

###  code snipet 1
 
Utility sederhana di file CSS:
 
```css
@layer utilities {
  .scroll-snap-none {
    scroll-snap-type: none;
  }
  .scroll-snap-x {
    scroll-snap-type: x;
  }
  .scroll-snap-y {
    scroll-snap-type: y;
  }
}
```
 
###  code snipet 2
 
Utility dengan variant responsive:
 
```css
@layer utilities {
  @variants responsive {
    .text-shadow-soft {
      text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.3);
    }
  }
}
```
 
```html
<h1 class="md:text-shadow-soft">Judul Halaman</h1>
```
 
###  code snipet 3
 
Utility dengan variant dark:
 
```js
// tailwind.config.js
module.exports = {
  darkMode: 'media',
}
```
 
```css
@layer utilities {
  @variants dark {
    .img-gray {
      filter: grayscale(100%);
    }
  }
}
```
 
```html
<img src="foto.jpg" alt="Foto kegiatan" class="dark:img-gray">
```
 
###  code snipet 4
 
Utility dengan state variant:
 
```css
@layer utilities {
  @variants hover, focus {
    .img-color {
      filter: grayscale(0%);
    }
  }
}
```
 
```html
<a href="#" class="hover:img-color focus:img-color">
  <img src="logo.png" alt="Logo">
</a>
```
 
###  code snipet 5
 
Utility melalui plugin:
 
```js
// tailwind.config.js
const plugin = require('tailwindcss/plugin')
 
module.exports = {
  plugins: [
    plugin(function ({ addUtilities }) {
      const newUtilities = {
        '.writing-vertical': {
          writingMode: 'vertical-rl',
        },
      }
 
      addUtilities(newUtilities, ['responsive', 'hover'])
    }),
  ],
}
```

## Security and Privacy
Halaman sumber tidak membahas keamanan maupun privasi.

## Technical Summary
Untuk kebutuhan satu proyek, menulis utility di dalam `@layer utilities` sudah cukup. Plugin lebih sesuai jika utility akan digunakan berulang di banyak proyek. Saat purge atau JIT digunakan, nama class harus ditulis utuh di file proyek. Nama class yang disusun secara dinamis, misalnya `'scroll-snap-' + arah`, tidak akan terdeteksi sehingga CSS-nya dapat hilang pada versi produksi.

## Spesifications
Dokumentasi ini mengacu pada Tailwind CSS v2 (v2.2.16). Konfigurasi dilakukan melalui file `tailwind.config.js` dan file CSS utama.

## Compability

| Teknologi | Kompatibilitas | Keterangan |
|----|----|----|
| HTML | Didukung | Utility dipakai melalui atribut `class`. |
| React dan Vue | Didukung | React memakai atribut `className`, sedangkan Vue memakai `class`. |
| PostCSS | Didukung | Direktif Tailwind diproses melalui PostCSS. |
| Tailwind CSS v3 | Perlu penyesuaian | `@variants` digantikan oleh `@layer`, dan variant dibuat otomatis. |
| Tailwind CSS v4 | Perlu penyesuaian | `@tailwind` diganti `@import "tailwindcss"`, dan utility baru dibuat dengan `@utility`. |

## Reference

- Tailwind Labs. (n.d.). *Adding new utilities*. Tailwind CSS v2. https://v2.tailwindcss.com/docs/adding-new-utilities



