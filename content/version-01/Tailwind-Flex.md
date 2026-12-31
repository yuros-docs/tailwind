---
date: 2026-12-28T09:00:00+07:00
title: "Flex"
group: "Tailwind CSS"
sorts: 7
terms: "CSS"
owner: Nabila Zahra
description: "Dokumentasi penggunaan utilitas Flex di Tailwind CSS untuk mengatur bagaimana item membesar dan mengecil sekaligus."
---

## General

**Flex** mengatur bagaimana sebuah item membesar dan mengecil sekaligus di dalam *flex container*. Tiga angka pada properti `flex` secara berurutan berarti `flex-grow`, `flex-shrink`, dan `flex-basis` (ukuran awal).

| Class | CSS | Membesar | Mengecil | Ukuran awal |
| :--- | :--- | :--- | :--- | :--- |
| **`flex-1`** | `flex: 1 1 0%;` | Ya | Ya | Diabaikan |
| **`flex-auto`** | `flex: 1 1 auto;` | Ya | Ya | Diperhitungkan |
| **`flex-initial`** | `flex: 0 1 auto;` | Tidak | Ya | Diperhitungkan |
| **`flex-none`** | `flex: none;` | Tidak | Tidak | Dipertahankan |

## Attribute

| Atribut | Deskripsi |
| :--- | :--- |
| **`flex-1`** | Mengizinkan item membesar dan mengecil sesuai kebutuhan dengan mengabaikan ukuran awalnya. |
| **`flex-auto`** | Mengizinkan item membesar dan mengecil dengan tetap memperhitungkan ukuran awal kontennya. |
| **`flex-initial`** | Mengizinkan item mengecil tetapi tidak membesar melebihi ukuran awalnya. |
| **`flex-none`** | Mencegah item membesar maupun mengecil sehingga ukuran awalnya selalu dipertahankan. |
| **`md:flex-1`** | Varian responsif agar item menggunakan `flex-1` mulai ukuran layar medium (`md`) ke atas. |

## Example

Berikut adalah contoh implementasi kode untuk **Tailwind Flex**.

### code snipet 1

**`flex-1` (kolom sama lebar)**

```html
<div class="flex gap-2">
  <div class="flex-1 bg-blue-200 p-4">Pendek</div>
  <div class="flex-1 bg-blue-300 p-4">Teks sedang</div>
  <div class="flex-1 bg-blue-400 p-4">Teks yang jauh lebih panjang</div>
</div>
```

### code snipet 2

**`flex-auto` (lebar mengikuti isi)**

```html
<div class="flex gap-2">
  <div class="flex-auto bg-green-200 p-4">Pendek</div>
  <div class="flex-auto bg-green-300 p-4">Teks sedang</div>
  <div class="flex-auto bg-green-400 p-4">Teks yang jauh lebih panjang</div>
</div>
```

### code snipet 3

**`flex-initial` (tombol aksi)**

```html
<div class="flex gap-2 bg-gray-100 p-2">
  <button class="flex-initial bg-red-300 px-4 py-2">Batal</button>
  <button class="flex-initial bg-green-300 px-4 py-2">Simpan perubahan</button>
</div>
```

### code snipet 4

**`flex-none` (avatar tetap)**

```html
<div class="flex items-center gap-3">
  <div class="flex-none w-12 h-12 rounded-full bg-purple-400"></div>
  <div class="flex-1">Nama pengguna dan deskripsi profil yang cukup panjang.</div>
</div>
```

### code snipet 5

**Responsif `md:flex-1`**

```html
<div class="flex gap-2">
  <div class="flex-none md:flex-1 bg-yellow-300 p-4">Menu</div>
  <div class="flex-1 bg-yellow-100 p-4">Konten</div>
</div>
```

## Security and Privacy

* **Stabilitas Tata Letak:** Sebagai utilitas murni CSS (tanpa JavaScript), kelas `flex-*` tidak memproses data pengguna sehingga aman dari risiko kerentanan *client-side* seperti XSS.
* **Keterbacaan Antarmuka:** Penggunaan `flex-none` pada elemen penting seperti avatar atau tombol aksi mencegah teks atau ikon terpotong secara tidak sengaja pada layar kecil.

## Technical Summary

* **Shorthand Properti:** Menggabungkan tiga properti Flexbox (`flex-grow`, `flex-shrink`, dan `flex-basis`) dalam satu *utility class*.
* **Dukungan Responsif:** Dapat dipasangkan dengan *breakpoint prefix* seperti `sm:`, `md:`, dan `lg:`.

## Spesifications

* **Teknologi:** Tailwind CSS (Utility-First CSS Framework)
* **Modul CSS:** CSS Flexible Box Layout (Flexbox)
* **Prefix Breakpoint:** Mendukung seluruh *responsive variants* (`sm`, `md`, `lg`, `xl`, `2xl`)

## Compability

| Teknologi / Platform | Dukungan | Keterangan |
| :--- | :--- | :--- |
| **Browser Modern (Chrome, Firefox, Safari, Edge)** | Kompatibel Penuh | Mendukung CSS Flexbox dan shorthand `flex`. |
| **Tailwind CSS (v3 / v4)** | Kompatibel Penuh | Merupakan *utility class* bawaan inti Tailwind. |
| **HTML / React / Vue / Next.js** | Kompatibel Penuh | Dapat langsung diterapkan pada atribut `class` / `className`. |

## Reference

- Tailwind Labs. (2026). *Flex — Tailwind CSS Documentation*. [https://tailwindcss.com/docs/flex](https://tailwindcss.com/docs/flex)

