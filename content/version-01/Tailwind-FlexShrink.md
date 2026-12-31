---
date: 2026-12-28T09:00:00+07:00
title: "Flex Shrink"
group: "Tailwind CSS"
sorts: 7
terms: CSS
owner: Nabila Zahra
description: "Dokumentasi penggunaan utilitas Flex Shrink di Tailwind CSS untuk mengatur apakah item boleh mengecil ketika ruang tidak cukup."
---

## General

**`flex-shrink`** mengatur apakah sebuah item di dalam *flex container* boleh mengecil ketika ruang yang tersedia tidak mencukupi.

| Class | CSS | Fungsi |
| :--- | :--- | :--- |
| **`flex-shrink`** | `flex-shrink: 1;` | Item boleh mengecil |
| **`flex-shrink-0`** | `flex-shrink: 0;` | Item tidak mengecil |

## Attribute

| Atribut | Deskripsi |
| :--- | :--- |
| **`flex-shrink`** | Mengatur `flex-shrink: 1` sehingga item diizinkan mengecil jika ruang kontainer sempit. |
| **`flex-shrink-0`** | Mengatur `flex-shrink: 0` sehingga item mempertahankan ukuran aslinya dan tidak menyusut. |
| **`md:flex-shrink-0`** | Varian responsif agar item tidak mengecil mulai ukuran layar medium (`md`) ke atas. |

## Example

Berikut adalah contoh implementasi kode untuk **Tailwind Flex Shrink**.

### code snipet 1

**Item yang boleh mengecil**

```html
<div class="flex gap-2 w-80">
  <div class="flex-grow w-16 h-16 bg-red-300">A</div>
  <div class="flex-shrink w-64 h-16 bg-red-500">B</div>
  <div class="flex-grow w-16 h-16 bg-red-300">C</div>
</div>
```

### code snipet 2

**`flex-shrink-0` menjaga lebar**

```html
<div class="flex gap-2 w-80">
  <div class="flex-1 h-16 bg-blue-200">A</div>
  <div class="flex-shrink-0 w-32 h-16 bg-blue-500">B</div>
  <div class="flex-1 h-16 bg-blue-200">C</div>
</div>
```

### code snipet 3

**Ikon agar tidak gepeng**

```html
<div class="flex items-start gap-2 w-64">
  <div class="flex-shrink-0 w-6 h-6 rounded-full bg-green-500"></div>
  <p>Data berhasil disimpan. Silakan lanjutkan ke langkah berikutnya.</p>
</div>
```

### code snipet 4

**Daftar kartu yang digeser**

```html
<div class="flex gap-4 overflow-x-auto w-80">
  <div class="flex-shrink-0 w-48 h-32 bg-yellow-300">Kartu 1</div>
  <div class="flex-shrink-0 w-48 h-32 bg-yellow-400">Kartu 2</div>
  <div class="flex-shrink-0 w-48 h-32 bg-yellow-300">Kartu 3</div>
</div>
```

### code snipet 5

**Responsif `md:flex-shrink-0`**

```html
<div class="flex gap-4">
  <div class="flex-shrink md:flex-shrink-0 w-64 bg-pink-300 p-4">Sidebar</div>
  <div class="flex-1 bg-pink-100 p-4">Konten utama</div>
</div>
```

## Security and Privacy

* **Keamanan Presentasi:** Sebagai *utility class* CSS murni, `flex-shrink` tidak memiliki risiko eksekusi skrip atau kebocoran data.
* **Pencegahan Distorsi Visual:** Menetapkan `flex-shrink-0` pada ikon, *sidebar*, dan *card* memastikan elemen penting tetap terbaca jelas dan tidak terdistorsi.

## Technical Summary

* **Perlindungan Dimensi:** Mencegah item menyusut melebihi lebar yang ditentukan saat ukuran layar atau kontainer menyempit.
* **Kombinasi Scroll:** Sering dipasangkan dengan `overflow-x-auto` untuk membuat daftar kartu horizontal yang dapat digeser (*scrollable carousel*).

## Spesifications

* **Teknologi:** Tailwind CSS (Utility-First CSS Framework)
* **Properti CSS:** `flex-shrink`
* **Nilai Bawaan:** `1` (`flex-shrink`) atau `0` (`flex-shrink-0`)

## Compability

| Teknologi / Platform | Dukungan | Keterangan |
| :--- | :--- | :--- |
| **Browser Modern (Chrome, Firefox, Safari, Edge)** | Kompatibel Penuh | Mendukung properti CSS `flex-shrink`. |
| **Tailwind CSS (v3 / v4)** | Kompatibel Penuh | Tersedia sebagai utilitas bawaan (`shrink` / `flex-shrink`). |
| **HTML / React / Vue / Next.js** | Kompatibel Penuh | Dapat langsung diterapkan pada atribut `class` / `className`. |

## Reference

- Tailwind Labs. (2026). *Flex Shrink — Tailwind CSS Documentation*. [https://tailwindcss.com/docs/flex-shrink](https://tailwindcss.com/docs/flex-shrink)

