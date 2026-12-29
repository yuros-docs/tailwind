---
date: 2026-12-28T22:51:00+07:00
title: "Tailwind Divide Width"
group: "Tailwind"
sorts: 33
terms: "styling"
owner: "Muhamad Rayhan Athallah"
description: "Dokumentasi utilitas Ring Width pada Tailwind CSS v2 untuk membuat outline ring berbasis box-shadow, fokus aksesibilitas, inset ring, dan kustomisasi konfigurasi."
---

## General
**Tailwind Divide Width** adalah kelompok kelas utilitas pada Tailwind CSS yang digunakan untuk mengontrol ketebalan garis pemisah (*border*) di antara elemen-elemen anak (*child elements*) di dalam sebuah kontainer. Secara internal, utilitas ini bekerja menggunakan selektor turunan berdekatan (`> * + *`) sehingga garis pemisah hanya muncul di antara item yang bersebelahan—bukan di tepi luar pertama maupun terakhir.

Utilitas ini terbagi menjadi dua arah utama: `divide-x-*` untuk garis pemisah antar elemen yang tersusun horizontal (sumbu X) dan `divide-y-*` untuk elemen yang tersusun vertikal (sumbu Y). Nilai bawaannya mencakup `0`, default (`1px`), `2` (`2px`), `4` (`4px`), dan `8` (`8px`), serta mendukung *arbitrary values* (seperti `divide-y-[3px]`) dan modifier arah balik (`divide-x-reverse`, `divide-y-reverse`).

## Attribute
* **Utilitas Horizontal (`divide-x`, `divide-x-0`, `divide-x-2`, `divide-x-4`, `divide-x-8`):** Mengatur lebar *border* kiri/kanan di antara elemen anak yang berjajar ke samping.
* **Utilitas Vertikal (`divide-y`, `divide-y-0`, `divide-y-2`, `divide-y-4`, `divide-y-8`):** Mengatur lebar *border* atas/bawah di antara elemen anak yang bertumpuk ke bawah.
* **Utilitas Arah Balik (`divide-x-reverse`, `divide-y-reverse`):** Menyesuaikan sisi *border* ketika urutan elemen dibalik (misalnya dengan `flex-row-reverse` atau `flex-col-reverse`).
* **Nilai Kustom / Arbitrary (`divide-x-[<nilai>]`, `divide-y-[<nilai>]`):** Menetapkan ketebalan pemisah spesifik di luar skala bawaan.
* **Variant Modifiers:** Mendukung *breakpoint* responsif (`md:divide-y-8`), *state* (`hover:divide-y-8`), dan kombinasi warna pemisah (`divide-slate-200`).

## Example
Berikut lima contoh penggunaan kelas Divide Width pada struktur HTML + Tailwind CSS.

### code snipet 1
Pemisah vertikal default (`1px`) pada daftar menu atau kartu bertumpuk:

```html
<div class="divide-y divide-gray-200">
  <div class="py-3">Item 1</div>
  <div class="py-3">Item 2</div>
  <div class="py-3">Item 3</div>
</div>
```

### code snipet 2
Pemisah horizontal (`2px`) antar kolom dalam tata letak fleksibel:

```html
<div class="flex divide-x-2 divide-gray-300">
  <div class="px-4 py-2">Kolom A</div>
  <div class="px-4 py-2">Kolom B</div>
  <div class="px-4 py-2">Kolom C</div>
</div>
```

### code snipet 3
Menghapus pemisah pada rentang tertentu lalu mengaktifkannya kembali dengan `divide-*-0` dan *breakpoint* responsif:

```html
<div class="flex flex-col divide-y-4 md:flex-row md:divide-x-4 md:divide-y-0">
  <div class="p-4">Panel 1</div>
  <div class="p-4">Panel 2</div>
</div>
```

### code snipet 4
Menyesuaikan sisi garis pemisah saat urutan elemen dibalik (`flex-col-reverse` + `divide-y-reverse`):

```html
<div class="flex flex-col-reverse divide-y-2 divide-y-reverse divide-blue-500">
  <div class="p-3">Pertama</div>
  <div class="p-3">Kedua</div>
  <div class="p-3">Ketiga</div>
</div>
```

### code snipet 5
Menggunakan *arbitrary value* untuk ketebalan garis pemisah kustom:

```html
<div class="divide-y-[3px] divide-amber-500">
  <div class="py-2">Bagian Atas</div>
  <div class="py-2">Bagian Bawah</div>
</div>
```

## Compability

| Teknologi / Konteks | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Tailwind CSS v2 & v3 | Didukung penuh | Tersedia sebagai utilitas bawaan `divide-x-*` dan `divide-y-*`. |
| Tailwind CSS v4 | Perlu verifikasi migrasi | Periksa catatan rilis/konfigurasi proyek bila menggunakan ekosistem v4. |
| CSS Grid multi-baris (`divide-x-*`) | Terbatas | Kurang ideal untuk grid multi-baris karena selektor `> * + *` tetap memengaruhi perpindahan baris. |
| Nativewind (React Native) | Terbatas / Web-only | Utilitas `divide-x-*` / `divide-y-*` ditandai khusus web dan sempat mengalami penyesuaian pada v4. |
| Browser modern (Chrome, Firefox, Safari, Edge) | Didukung penuh | Mengandalkan *border* CSS standar dan selektor *adjacent sibling*. |

## Reference
- Tailwind Labs. (n.d.). *Divide Width - Tailwind CSS v3 Documentation*. Tailwind CSS. https://v3.tailwindcss.com/docs/divide-width
