---
date: 2026-12-28T20:38:00+07:00
title: "Box Sizing"
group: "Tailwind"
sorts: 21
terms: "programming"
owner: Alisa Andini Berliana Fitri
description: "Documentation about box-sizing utilities in Tailwind CSS"
---

# General

Box Sizing merupakan pengaturan yang menentukan bagaimana browser menghitung ukuran elemen, khususnya lebar dan tinggi, dengan memperhitungkan padding dan border. Tailwind menyediakan utility `box-border` dan `box-content` untuk mengatur perilaku tersebut.

Utility `box-border` menggunakan perhitungan `border-box`, sehingga padding dan border termasuk dalam ukuran lebar atau tinggi yang ditentukan. Sebaliknya, `box-content` menggunakan perhitungan `content-box`, sehingga padding dan border ditambahkan di luar ukuran yang ditentukan. Tailwind menetapkan `border-box` sebagai pengaturan default melalui Preflight.

# Attribute

## Jenis Box Sizing

- **`box-border`**: mengatur `box-sizing` menjadi `border-box`. Ukuran yang ditentukan sudah mencakup content, padding, dan border.
- **`box-content`**: mengatur `box-sizing` menjadi `content-box`. Ukuran yang ditentukan hanya berlaku untuk area content, sedangkan padding dan border ditambahkan di luar ukuran tersebut.

## Penggunaan Responsif

Varian responsif dapat digunakan untuk menerapkan utility box-sizing pada breakpoint tertentu. Contohnya, `md:box-content` menerapkan `box-content` mulai breakpoint `md` ke atas.

## Penyesuaian

- **Variants**: secara default, utility box-sizing menghasilkan varian responsif. Varian tambahan seperti `hover` dan `focus` dapat diatur melalui properti `boxSizing` pada bagian `variants.extend` di `tailwind.config.js`.
- **Disable**: utility box-sizing dapat dinonaktifkan melalui properti `boxSizing: false` pada bagian `corePlugins` di `tailwind.config.js`.

# Example

## 1. Menggunakan box-border

```html
<div class="box-border w-32 h-32 p-4 border-4 border-blue-500">
  Border
</div>
```

## 2. Menggunakan box-content

```html
<div class="box-content w-32 h-32 p-4 border-4 border-red-500">
  Content
</div>
```

## 3. Membandingkan box-border dan box-content

```html
<div class="flex gap-4">
  <div class="box-border w-32 h-32 p-4 border-4 bg-blue-200">Border</div>
  <div class="box-content w-32 h-32 p-4 border-4 bg-red-200">Content</div>
</div>
```

## 4. Box sizing responsif

```html
<div class="box-border md:box-content w-32 h-32 p-4 border-4">
  Responsif
</div>
```

## 5. Mengubah box sizing saat kursor diarahkan

```html
<div class="box-border hover:box-content w-32 h-32 p-4 border-4">
  Arahkan kursor
</div>
```

## Security and Privacy
---

## Technical Summary
---

## Spesifications
---

## Compability

HTML : CSS diterapkan pada elemen link `<a>`

## Reference
Box sizing - tailwind CSS. (2025). Tailwindcss.Com. https://v2.tailwindcss.com/docs/box-sizing
