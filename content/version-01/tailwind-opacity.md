---
date: 2026-12-28T09:00:00+07:00
title: "tailwind opacity"
group: "tailwind"
sorts: 2
terms: "styling"
owner: Laras Kinanthi Annanto
description: "mengatur transparansi elemen Tailwind CSS"
---

## General
Opacity adalah kumpulan class utilitas untuk mengatur transparansi elemen.
**Penggunaan**
Gunakan class `opacity-{amount}` untuk mengatur tingkat opacity elemen.
```html
<div class="bg-light-blue-600 opacity-100 ..."></div>
<div class="bg-light-blue-600 opacity-75 ..."></div>
<div class="bg-light-blue-600 opacity-50 ..."></div>
<div class="bg-light-blue-600 opacity-25 ..."></div>
<div class="bg-light-blue-600 opacity-0 ..."></div>
```
**Responsive**
Untuk mengatur opacity pada ukuran layar tertentu, tambahkan awalan `{screen}:`. Misalnya, `md:opacity-50` menerapkan `opacity-50` mulai dari layar ukuran medium ke atas
```html
<div class="opacity-100 md:opacity-50 ...">
  <!-- ... -->
</div>
```
**Kustomisasi Skala Opacity
Secara bawaan Tailwind menyediakan 5 class opacity berdasarkan skala angka sederhana. Kita bisa mengubah, menambah, atau menghapusnya lewat bagian `theme.opacity` di konfigurasi Tailwind.
```js
// tailwind.config.js
  module.exports = {
    theme: {
      opacity: {
        '0': '0',
       '25': '.25',
       '50': '.5',
       '75': '.75',
       '10': '.1',
       '20': '.2',
       '30': '.3',
       '40': '.4',
       '50': '.5',
       '60': '.6',
       '70': '.7',
       '80': '.8',
       '90': '.9',
        '100': '1',
      }
    }
  }
```
**Variants** 
Class opacity hanya dibuat untuk varian responsive, group-hover, focus-within, hover, dan focus. Mengaturnya lewat bagian `variants`.
Contoh ini menambahkan varian `active`:
```js
// tailwind.config.js
  module.exports = {
    variants: {
      extend: {
        // ...
       opacity: ['active'],
      }
    }
  }
```
**Menonaktifkan**
Kalau tidak dipakai, class oapcity bisa dimatikan dengan mengatur `opacity` menjadi `false` di `corePlugins`:
```js
  // tailwind.config.js
  module.exports = {
    corePlugins: {
      // ...
     opacity: false,
    }
  }
```

## Attribute
- `opacity-0`
- `opacity-5`
- `opacity-10`
- `opacity-20`
- `opacity-25`
- `opacity-30`
- `opacity-40`
- `opacity-50`
- `opacity-60`
- `opacity-70`
- `opacity-80`
- `opacity-90`
- `opacity-95`
- `opacity-100`

## Example
###  code snipet 1
penuh
```html
<dic class="opacity-100">Buku</div>
```
###  code snipet 2
agak transparan
```html
<dic class="opacity-75">Buku</div>
```
###  code snipet 3
setengah transparan
```html
<dic class="opacity-50">Buku</div>
```
###  code snipet 4
tidak terlihat
```html
<dic class="opacity-0">Buku</div>
```
###  code snipet 5
responsive
```html
<dic class="opacity-100 md:opacity-50">Buku</div>
```

## Security and Privacy
`opacity-0` hanya membuat elemen tidak terlihat, isinya tetep ada di halaman.
Jadi jangan pakai untuk menyembunyikan data rahasia.

## Technical Summary
Class `opacity-*` mengatur properti CSS `opacity` dengan nilai dari 0 sampai 1.

## Spesifications
Berdasarkan properti CSS `opacity`, diatur lewat `theme.opacity` di `tailwind.config.js.`

## Compability
| Dipakai di | Bisa atau nggak |
| --- | --- |
| Tailwind CSS versi 2 | Bisa |
| Elemen HTML (`<div>`) | Bisa |
| Uk. layar tertentu | bisa, pakai awalan seperti `md:` |

## Reference
- ref 1 : Tailwind CSS. (n.d.). *Opacity*. https://v2.tailwindcss.com/docs/opacity


