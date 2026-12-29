---
date: 2026-12-29T09:00:00+07:00
title: "breakpoint dan spacing pada kustomisasi"
group: TailwindCSS
sorts: 1
terms: "programming"
owner: Naura Tsabita
description: "dokumentasi bahasa pemrograman paada tailwind bagian  breakpoint dan spacing"
---

## General
Breakpoints pada Tailwind CSS berfungsi untuk mengatur tampilan website agar dapat menyesuaikan ukuran layar perangkat, seperti HP, tablet, dan komputer. Pengaturan ini terdapat pada bagian screens di file tailwind.config.js. Ukuran breakpoint yang digunakan juga bisa diubah atau ditambahkan sesuai kebutuhan.

Sementara itu, Customizing Spacing digunakan untuk mengatur jarak dan ukuran pada elemen website, seperti margin, padding, lebar, dan tinggi. Pengaturannya terdapat pada bagian spacing di file tailwind.config.js. Fitur ini memungkinkan penggunaan ukuran bawaan Tailwind CSS maupun penambahan ukuran baru sesuai kebutuhan desain website.

## Attribute
1. **screens**: Digunakan untuk menentukan ukuran layar yang menjadi batas perubahan tampilan.
2. **theme**: Bagian konfigurasi untuk mengatur breakpoint dan spacing.
3. **extend**: Digunakan untuk menambahkan ukuran baru tanpa menghapus pengaturan bawaan.
4. **spacing**: Digunakan untuk mengatur nilai jarak dan ukuran elemen.
5. **min-width**: Menentukan batas minimal ukuran layar.
6. **max-width**: Menentukan batas maksimal ukuran layar.

## Example

### code snipet 1
```
<div class="text-center md:text-left">
  Hello World
</div>
```

### code sinpet 2
```
module.exports = {
  theme: {
    screens: {
      'tablet': '640px',
      'laptop': '1024px',
      'desktop': '1280px',
    }
  }
}
```

### code snipet 3
```
module.exports = {
  theme: {
    spacing: {
      '1': '8px',
      '2': '12px',
      '3': '16px',
    }
  }
}
```

### code snipet 4
```
module.exports = {
  theme: {
    extend: {
      spacing: {
        '13': '3.25rem',
        '15': '3.75rem',
      }
    }
  }
}
```

### code snipet 5
```
<div class="p-4 m-6 w-32 h-20">
  Content
</div>
```

### Security and Privacy

Breakpoints dan Customizing Spacing tidak mengatur keamanan atau penyimpanan data pengguna secara langsung. Keduanya lebih berfokus pada pengaturan tampilan dan ukuran elemen website.

## Technical Summary

Breakpoints bekerja menggunakan media query CSS untuk menyesuaikan tampilan berdasarkan ukuran layar. Pengaturannya dilakukan melalui theme.screens. Sementara itu, Customizing Spacing menggunakan theme.spacing untuk mengatur nilai jarak dan ukuran yang dapat diterapkan pada berbagai utility Tailwind CSS.

## Specifications

pada kedua halaman dokumentasi tersebut tidak membahas spesifikasi teknis khusus dari suatu produk atau sistem yang dibangun

## Compability

- HTML: Digunakan untuk menerapkan class Tailwind CSS pada elemen website.
- CSS: Digunakan untuk mengatur tampilan, ukuran, dan jarak elemen.
- JavaScript: Digunakan untuk mengatur konfigurasi breakpoint dan spacing.
- PostCSS: Digunakan untuk memproses kode Tailwind CSS menjadi CSS.

## Reference
- Tailwind CSS. (n.d.). *Breakpoints*. Tailwind CSS v2. https://v2.tailwindcss.com/docs/breakpoints
- Tailwind CSS. (n.d.). *Customizing spacing*. https://v2.tailwindcss.com/docs/customizing-spacing
