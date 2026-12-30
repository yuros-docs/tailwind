---
date: 2026-12-24T09:00:00+07:00
title: "Grid Template Columns & Column Span"
group: Tailwind
sorts: 1
terms: "programing"
owner: ALIFIA BUNGA HUMAIRA
description: "Mengatur jumlah kolom grid dan lebar elemen dengan Tailwind v2"
---

## General
Grid Template Columns menentukan jumlah kolom pada layout grid. Column Span menentukan berapa kolom yang ditempati sebuah elemen.

## Attribute
- `grid`: mengaktifkan layout grid
- `grid-cols-1` sampai `grid-cols-12`: jumlah kolom yang sama lebar
- `grid-cols-none`: menghapus aturan template kolom
- `col-span-1` sampai `col-span-12`: jumlah kolom yang ditempati
- `col-span-full`: menempati seluruh baris
- `col-start-*` dan `col-end-*`: garis awal dan akhir
- `gap-*`: jarak antar kotak
- `md:`, `lg:`: berlaku mulai ukuran layar tertentu

## Example

### Tiga kolom
Tiga kotak berdampingan dengan lebar sama.
```
<div class="grid grid-cols-3 gap-4">
  <div class="bg-blue-200 p-4">1</div>
  <div class="bg-blue-200 p-4">2</div>
  <div class="bg-blue-200 p-4">3</div>
</div>
```

### Column span
Kotak pertama dua kali lebih luas, ditambah jarak antar kolom.
```
<div class="grid grid-cols-3 gap-4">
  <div class="col-span-2 bg-green-200 p-4">Lebar 2 kolom</div>
  <div class="bg-green-200 p-4">1 kolom</div>
</div>
```

### Lebar penuh
Header memenuhi baris, lalu menu dan konten berbagi empat kolom.
```
<div class="grid grid-cols-4 gap-4">
  <div class="col-span-full bg-red-200 p-4">Header</div>
  <div class="bg-red-100 p-4">Menu</div>
  <div class="col-span-3 bg-red-100 p-4">Konten</div>
</div>
```

### Posisi awal dan akhir
Garis grid dimulai dari 1, sehingga col-end-4 berhenti setelah kolom ketiga.
```
<div class="grid grid-cols-6 gap-4">
  <div class="col-start-2 col-span-4 bg-yellow-200 p-4">Tengah</div>
  <div class="col-start-1 col-end-4 bg-yellow-200 p-4">Kiri</div>
</div>
```

### Responsif
Di layar kecil tersusun ke bawah, mulai ukuran md berdampingan.
```
<div class="grid grid-cols-1 md:grid-cols-4 gap-4">
  <div class="md:col-span-3 bg-purple-200 p-4">Konten</div>
  <div class="bg-purple-200 p-4">Sidebar</div>
</div>
```

## Security and Privacy

Class grid hanya mengatur tampilan. Menyembunyikan atau memindahkan elemen dengan CSS tidak melindungi datanya.

## Technical Summary
grid-cols-3 setara dengan grid-template-columns: repeat(3, minmax(0, 1fr)), sedangkan col-span-2 setara dengan grid-column: span 2 / span 2.

## Spesifications
Memakai Tailwind CSS v2 yang dibangun di atas CSS Grid Layout. Jumlah kolom bisa ditambah lewat tailwind.config.js.
```
module.exports = {
  theme: {
    extend: {
      gridTemplateColumns: {
        '16': 'repeat(16, minmax(0, 1fr))',
      },
    },
  },
}
```

## Compability

| Teknologi | Keterangan |
|-----------|------------|
| Browser modern | mendukung CSS Grid |
| Internet Explorer 11 | tidak didukung Tailwind v2 |
| Tailwind versi lebih baru | cara konfigurasinya bisa beda |

## Reference
- ref 1: Tailwind CSS. (n.d.-a). Grid column start / end (Version 2). https://v2.tailwindcss.com/docs/grid-column
- ref 2: Tailwind CSS. (n.d.-b). Grid template columns (Version 2). https://v2.tailwindcss.com/docs/grid-template-columns
