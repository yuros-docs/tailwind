---
date: 2026-12-27T09:00:00+07:00
title: "tailwind box shadow"
group: "tailwind"
sorts: 1
terms: "styling"
owner: Laras Kinanthi Annanto
description: "mengatur bayangan kotak elemen dengan Tailwind CSS"
---

## General
Box Shadow, kumpulan class utilitas untuk mengatur bayangan kotak pada elemen.

**Bayangan Luar**
Gunakan `shadow-sm`, `shadow`, `shadow-md`, `shadow-lg`, `shadow-xl`
```html
<div class="shadow-sm ..."></div>
<div class="shadow ..."></div>
<div class="shadow-md ..."></div>
<div class="shadow-lg ..."></div>
<div class="shadow-xl ..."></div>
<div class="shadow-2xl ..."></div>
```
**Bayangan Dalam**
`shadow-inner` memberi bayangan halus ke arah dalam elemen. cocok untuk elmen seperti kontrol formulis.
```html
<div class="shadow-inner ..."></div>
```
**Tanpa Bayangan**
`shadow-none` menghapus bayangan yang sudah ada, biasanya untuk menghapus bayangan yang dipasang pada breakpoint lebih kecil.
```html
<div class="shadow-none ..."></div>
```
**Rensponsive**
untuk mengatur bayangan pada ukuran layar tertentu, tambahkan awalan `{screen}:`. Misalnya `md:shadow-lg` menerapkan `shadow-lg` mulai dari layar ukuran medium ke atas.
```html
<div class="shadow md:shadow-lg ...">
  <!-- ... -->
</div>
```
**Kustomisasi**
Secara bawaan, Tailwind menyediakan enam bayangan luar, satu bayangan dalam dan satu class untuk menghapus bayangan. Kita bisa mengubah, menambah, atau menghapusnya lewat bagian `theme.boxShadow` di konfigurasi Tailwind.
Kunci `DEFAULT` dipakai class `shadow` tanpa akhiran. Kunci lain menjadi akhiran, misalnya kunci `2` menghasilkan `shadow-2`.
```js
 // tailwind.config.js
  module.exports = {
    theme: {
      boxShadow: {
        sm: '0 1px 2px 0 rgba(0, 0, 0, 0.05)',
        DEFAULT: '0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06)',
        md: '0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06)',
        lg: '0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05)',
        xl: '0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04)',
        '2xl': '0 25px 50px -12px rgba(0, 0, 0, 0.25)',
       '3xl': '0 35px 60px -15px rgba(0, 0, 0, 0.3)',
        inner: 'inset 0 2px 4px 0 rgba(0, 0, 0, 0.06)',
        none: 'none',
      }
    }
  }
```
**Variants**
Secara bawaan, class bayangan hanya dibuat untuk varian responsive, group-hover, focus-within, hover, dan focus. Kita bisa mengaturnya lewat bagian `variants`. 
Contoh ini menambahkan varian `active`:
```js
  // tailwind.config.js
  module.exports = {
    variants: {
      extend: {
        // ...
       boxShadow: ['active'],
      }
    }
  }
```
**Menonaktifkan**
Kalau tidak dipakai, class bayangan bisa dimatikan dengan mengatur `boxShadow` menjadi `false` di `corePlugins`:
```js
 // tailwind.config.js
  module.exports = {
    corePlugins: {
      // ...
     boxShadow: false,
    }
  }
```

## Attribute
- `shadow-sm`
- `shadow`
- `shadow-md`
- `shadow-lg`
- `shadow-xl`
- `shadow-2xl`
- `shadow-inner`
- `shadow-none`

## Example
###  code snipet 1
bayangan kecil
```html
<div class="shadow-sm">Buku</div>
```
###  code snipet 2
bayangan sedang
```html
<div class="shadow-md">Buku</div>
```
###  code snipet 3
bayangan besar
```html
<div class="shadow-lg">Buku</div>
```
###  code snipet 4
bayangan dalam
```html
<div class="shadow-inner">Buku</div>
```
###  code snipet 5
rensponsive
```html
<div class="shadow md:shadow-lg">Buku</div>
```

## Security and Privacy
Box Shadow hanya mengatur tampilan, sehingga tidak berdampak langsung pada keamanan atau privasi data.

## Technical Summary
Class `shadow-*` mengisi variabel `00tw-shadow`, lalu terapkan lewat properti CSS `box-shadow`.

## Spesifications
Berdasarkan properti CSS `box-shadow`, di atur lewat `theme.boxShadow` di `tailwind.config.js.`.

## Compability
| Teknologi | Dukungan |
| --- | --- |
| Tailwind CSS | Versi 2 |
| Properti CSS | `box-shadow` |
| Browser | Chrome, Firefox, Safari, dan Edge modern |

## Reference
- ref 1: Tailwind CSS. (n.d.). *Box shadow*. https://v2.tailwindcss.com/docs/box-shadow
