---
date: 2026-12-25T16:25:00+07:00
title: "Tailwind CSS Grid Template Rows & Row Span"
group: "Tailwind CSS"
sorts: 1
terms: "programming"
owner: Meta Prihatini Nurdin (1251170092)
description: "Transliterasi dan 5 contoh penggunaan utilitas Grid Template Rows dan Row Span pada Tailwind CSS v2"
---

## General

Utilitas **`grid-rows-{n}`** di Tailwind CSS dipakai untuk menentukan jumlah baris dalam sebuah *grid container*. Dengan cara ini, kita bisa mengatur tata letak elemen secara vertikal menggunakan *class* langsung di HTML tanpa perlu menulis properti `grid-template-rows` secara manual di file CSS.

Sementara itu, **`row-span-{n}`** dipakai pada elemen anak (*grid item*) untuk mengatur seberapa banyak baris yang ingin digabungkan oleh elemen tersebut. Kombinasi keduanya sangat berguna untuk membuat tata letak dashboard, sidebar penuh tinggi layar, atau kartu galeri yang bervariasi.

## Attribute

Berikut *class* utilitas utama untuk *Grid Template Rows* dan *Row Span* di Tailwind CSS v2:

- **`grid-rows-{1-6}`** — membuat grid dengan jumlah 1 sampai 6 baris berukuran sama (`repeat(n, minmax(0, 1fr))`).
- **`grid-rows-none`** — menghapus aturan jumlah baris (`grid-template-rows: none`).
- **`row-auto`** — membiarkan ukuran dan posisi baris item ditentukan otomatis oleh browser.
- **`row-span-{1-6}`** — membuat elemen membentang sebanyak 1 hingga 6 baris.
- **`row-span-full`** — membuat elemen membentang dari baris pertama hingga baris terakhir (`grid-row: 1 / -1`).
- **`row-start-{1-7}` / `row-end-{1-7}`** — mengatur garis awal dan garis akhir posisi elemen secara presisi.

## Example

### code snipet 1

Membuat grid dengan 3 baris yang tersusun mengikuti alur kolom (`grid-flow-col`):

```html
<div class="grid grid-rows-3 grid-flow-col gap-4">
  <div class="bg-blue-200 p-4 rounded">1</div>
  <div class="bg-blue-200 p-4 rounded">2</div>
  <div class="bg-blue-200 p-4 rounded">3</div>
  <div class="bg-blue-200 p-4 rounded">4</div>
  <div class="bg-blue-200 p-4 rounded">5</div>
  <div class="bg-blue-200 p-4 rounded">6</div>
</div>
```

### code snipet 2

Menggunakan `row-span-3` agar elemen pertama memanjang ke bawah melintasi 3 baris:

```html
<div class="grid grid-rows-3 grid-flow-col gap-4">
  <div class="row-span-3 bg-green-300 p-4 rounded">Sidebar (3 baris)</div>
  <div class="col-span-2 bg-green-100 p-4 rounded">Header</div>
  <div class="row-span-2 col-span-2 bg-green-200 p-4 rounded">Konten Utama</div>
</div>
```

### code snipet 3

Memakai `row-span-full` agar satu elemen mengisi seluruh tinggi baris grid:

```html
<div class="grid grid-rows-4 grid-cols-3 gap-4 h-64">
  <div class="row-span-full bg-purple-300 p-4 rounded">Penuh 1 Kolom</div>
  <div class="col-span-2 bg-purple-100 p-4 rounded">Atas</div>
  <div class="row-span-3 col-span-2 bg-purple-200 p-4 rounded">Bawah</div>
</div>
```

### code snipet 4

Mengatur posisi baris secara responsif (1 baris di layar HP, 3 baris di layar `md` ke atas):

```html
<div class="grid grid-rows-1 md:grid-rows-3 grid-flow-col gap-4">
  <div class="bg-yellow-200 p-4 rounded">Item A</div>
  <div class="bg-yellow-200 p-4 rounded">Item B</div>
  <div class="bg-yellow-200 p-4 rounded">Item C</div>
</div>
```

### code snipet 5

Menggunakan `row-start-*` dan `row-end-*` untuk menentukan posisi mulai dan selesai elemen:

```html
<div class="grid grid-rows-3 grid-flow-col gap-4">
  <div class="row-start-2 row-span-2 bg-red-200 p-4 rounded">Mulai baris 2</div>
  <div class="row-end-3 row-span-2 bg-red-300 p-4 rounded">Selesai sebelum garis 3</div>
  <div class="row-start-1 row-end-4 bg-red-400 p-4 rounded">Penuh dari garis 1-4</div>
</div>
```

## Security and Privacy

- **Hanya Mengatur Tata Letak Visual:** Utilitas CSS seperti `grid-rows-*` dan `row-span-*` murni mengatur tampilan antarmuka, jadi tidak memengaruhi keamanan data maupun logika autentikasi.
- **Jangan Gunakan untuk Menyembunyikan Data:** Hindari menaruh informasi sensitif di balik elemen grid yang ditumpuk atau dipotong secara visual, karena isinya tetap ada dan bisa dibaca lewat *Inspect Element* browser.

## Technical Summary

- `grid-rows-{n}` menerjemahkan *class* menjadi properti CSS `grid-template-rows: repeat(n, minmax(0, 1fr));`.
- Agar `grid-rows-*` terlihat bekerja dengan jelas ke arah vertikal, biasanya dipasangkan dengan **`grid-flow-col`** atau tinggi tetap (seperti `h-64` / `h-screen`).
- Jika butuh lebih dari 6 baris pada Tailwind CSS v2, kita dapat menambahkannya di dalam file `tailwind.config.js` pada bagian `theme.extend.gridTemplateRows`.

## Spesifications

- Kategori: Tailwind CSS — Grid Layout Utilities.
- Versi dokumentasi: Tailwind CSS v2.
- Properti CSS dasar: `grid-template-rows`, `grid-row`, `grid-row-start`, `grid-row-end`.

## Compability

| Fitur CSS Grid | Chrome | Firefox | Safari | Edge |
| :--- | :--- | :--- | :--- | :--- |
| `grid-template-rows` | Ya | Ya | Ya | Ya |
| `grid-row: span N` | Ya | Ya | Ya | Ya |
| `grid-row: 1 / -1` (`row-span-full`) | Ya | Ya | Ya | Ya |

## Reference

- Tailwind CSS Documentation. (2026). *Grid Template Rows (v2)*. Diambil 25 Desember 2026, dari [https://v2.tailwindcss.com/docs/grid-template-rows]
