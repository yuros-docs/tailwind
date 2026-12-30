---
date: 2026-12-29T09:00:00+07:00
title: TAILWIND CSS RESPONSIVE DESIGN
group: Tailwind CSS
sorts: 1
terms: framework
owner: Fiona Ardelia Syafa
description: Dokumentasi mengenai penggunaan Responsive Design pada Tailwind CSS untuk mengatur tampilan website berdasarkan ukuran layar menggunakan breakpoint.
---

## General

Responsive Design adalah fitur pada Tailwind CSS yang digunakan untuk membuat tampilan website menyesuaikan ukuran layar perangkat, seperti smartphone, tablet, laptop, dan desktop.

Tailwind CSS menggunakan sistem breakpoint. Breakpoint merupakan batas ukuran layar tertentu yang menentukan kapan suatu utility class mulai diterapkan.

**Breakpoint Bawaan Tailwind CSS**

| Prefix | Minimum Width | Keterangan |
|---|---|---|
| `sm` | 640px | Layar kecil |
| `md` | 768px | Layar sedang |
| `lg` | 1024px | Layar besar |
| `xl` | 1280px | Layar ekstra besar |
| `2xl` | 1536px | Layar sangat besar |

Untuk menggunakan breakpoint, nama prefix ditulis sebelum utility class dan dipisahkan dengan tanda titik dua (`:`). Contohnya, `md:text-center` berarti teks akan berada di tengah ketika ukuran layar mencapai minimal 768px.

## Attribute

- **sm:** Mengaktifkan utility pada layar dengan lebar minimal 640px.
- **md:** Mengaktifkan utility pada layar dengan lebar minimal 768px.
- **lg:** Mengaktifkan utility pada layar dengan lebar minimal 1024px.
- **xl:** Mengaktifkan utility pada layar dengan lebar minimal 1280px.
- **2xl:** Mengaktifkan utility pada layar dengan lebar minimal 1536px.
- **min-width:** Menentukan batas minimum ukuran layar untuk breakpoint.
- **:**:** Memisahkan prefix breakpoint dengan utility class.
- **tailwind.config.js:** File konfigurasi untuk mengatur breakpoint sesuai kebutuhan.
- **screens:** Bagian konfigurasi yang digunakan untuk menentukan ukuran breakpoint.

## Example

### Code Snipet 1: 
**Mengatur lebar gambar**

```html
<img class="w-16 md:w-32 lg:w-48" src="gambar.jpg" alt="Contoh gambar">
```

### Code Snipet 2: 
**Mengatur tata letak konten**

```html
<div class="md:flex">
  <div>
    <img class="h-48 w-full object-cover md:h-full md:w-48" src="gambar.jpg" alt="Contoh gambar">
  </div>
  <div class="p-8">
    <h2 class="text-xl font-bold">Judul Artikel</h2>
    <p>Ini adalah contoh konten yang menggunakan desain responsif.</p>
  </div>
</div>
```

### Code Snipet 3: 
**Mengatur posisi teks untuk mobile dan desktop**

```html
<div class="text-center sm:text-left">
  <h1>Belajar Tailwind CSS</h1>
  <p>Contoh penggunaan responsive design.</p>
</div>
```

### Code Snipet 4: 
**Mengatur warna berdasarkan breakpoint**

```html
<div class="bg-green-500 md:bg-red-500 lg:bg-green-500">
  Contoh perubahan warna berdasarkan ukuran layar.
</div>
```

### Code Snipet 5: 
**Mengatur breakpoint sendiri**

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    screens: {
      'tablet': '640px',
      'laptop': '1024px',
      'desktop': '1280px',
    },
  },
}
```

## Security and Privacy

Responsive Design pada Tailwind CSS tidak secara langsung mengatur keamanan data atau privasi pengguna. Fitur ini lebih berfokus pada penyesuaian tampilan website berdasarkan ukuran layar.

Pengembang tetap perlu memperhatikan keamanan dan privasi ketika membuat website. Informasi pribadi pengguna tidak boleh hanya disembunyikan melalui pengaturan tampilan responsif karena elemen yang disembunyikan pada halaman masih dapat tersedia dalam kode HTML.

## Specifications

Tidak ditemukan

## Technical Summary

Responsive Design bekerja menggunakan breakpoint untuk menentukan kapan suatu utility class diterapkan.

Tailwind CSS menggunakan pendekatan *mobile first*, yaitu desain dasar dibuat untuk layar kecil terlebih dahulu, kemudian disesuaikan untuk layar yang lebih besar.

## Compatibility

| No. | Responsive Design Tailwind CSS |
|---|---|
| 1. | Dapat digunakan bersama HTML untuk memberikan utility class pada elemen halaman website. |
| 2. | Sistem breakpoint memiliki konsep yang serupa dengan media query pada CSS. |
| 3. | Menggunakan pendekatan *mobile first* yang juga digunakan oleh framework lain seperti Bootstrap. |
| 4. | Tailwind CSS versi 2 menggunakan konfigurasi `tailwind.config.js` untuk menyesuaikan breakpoint. |
| 5. | Penulisan dan pengaturan konfigurasi perlu disesuaikan dengan versi Tailwind CSS yang digunakan. |

## Reference

Tailwind Labs. (n.d.). *Responsive design*. Tailwind CSS v2 Documentation. https://v2.tailwindcss.com/docs/responsive-design#customizing-breakpoints
