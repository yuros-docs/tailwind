---
date: 2026-12-28T09:00:00+07:00
title: Flex Grow
group: "Tailwind CSS"
sorts: 7
terms: CSS
owner: Nabila Zahra
description: "Dokumentasi penggunaan utilitas Flex Grow di Tailwind CSS untuk mengatur apakah item boleh membesar mengisi ruang kosong."
---

## General

**`flex-grow`** mengatur apakah sebuah item di dalam *flex container* boleh membesar untuk mengisi ruang kosong yang tersedia.

| Class | CSS | Fungsi |
| :--- | :--- | :--- |
| **`flex-grow`** | `flex-grow: 1;` | Item boleh membesar |
| **`flex-grow-0`** | `flex-grow: 0;` | Item tidak membesar |

## Attribute

| Atribut | Deskripsi |
| :--- | :--- |
| **`flex-grow`** | Mengatur `flex-grow: 1` sehingga item akan melebar mengisi sisa ruang kosong. |
| **`flex-grow-0`** | Mengatur `flex-grow: 0` sehingga item mempertahankan ukurannya dan tidak membesar. |
| **`md:flex-grow-0`** | Varian responsif agar item berhenti membesar mulai ukuran layar medium (`md`) ke atas. |

## Example

Berikut adalah contoh implementasi kode untuk **Tailwind Flex Grow**.

### code snipet 1

**Item tengah mengisi ruang**

```html
<div class="flex gap-2">
  <div class="flex-none w-16 h-16 bg-blue-300">A</div>
  <div class="flex-grow h-16 bg-blue-500">B</div>
  <div class="flex-none w-16 h-16 bg-blue-300">C</div>
</div>
```

### code snipet 2

**Kolom pencarian**

```html
<div class="flex gap-2">
  <input type="text" placeholder="Cari..." class="flex-grow border p-2">
  <button class="bg-blue-500 text-white px-4">Cari</button>
</div>
```

### code snipet 3

**`flex-grow-0` di antara item yang membesar**

```html
<div class="flex gap-2">
  <div class="flex-grow h-16 bg-green-400">Membesar</div>
  <div class="flex-grow-0 h-16 bg-green-200">Tetap</div>
  <div class="flex-grow h-16 bg-green-400">Membesar</div>
</div>
```

### code snipet 4

**Navbar**

```html
<nav class="flex items-center gap-4 bg-gray-800 text-white p-4">
  <span>Logo</span>
  <div class="flex-grow"></div>
  <a href="#">Beranda</a>
  <a href="#">Kontak</a>
</nav>
```

### code snipet 5

**Responsif `md:flex-grow-0`**

```html
<div class="flex">
  <button class="flex-grow md:flex-grow-0 bg-indigo-500 text-white px-6 py-2">
    Daftar
  </button>
</div>
```

## Security and Privacy

* **Keamanan Presentasi:** Sebagai *utility class* CSS murni, `flex-grow` tidak menyimpan atau memproses data pengguna.
* **Konsistensi UI:** Membatasi elemen seperti tombol dengan `md:flex-grow-0` mencegah area klik yang terlalu lebar dan membingungkan di layar desktop.

## Technical Summary

* **Distribusi Ruang:** Elemen dengan `flex-grow` akan menyerap sisa ruang kosong di sumbu utama (*main axis*) kontainer.
* **Penerapan Umum:** Sering digunakan pada *search bar*, *spacer* di dalam *navbar*, serta tombol responsif.

## Spesifications

* **Teknologi:** Tailwind CSS (Utility-First CSS Framework)
* **Properti CSS:** `flex-grow`
* **Nilai Bawaan:** `0` (`flex-grow-0`) atau `1` (`flex-grow`)

## Compability

| Teknologi / Platform | Dukungan | Keterangan |
| :--- | :--- | :--- |
| **Browser Modern (Chrome, Firefox, Safari, Edge)** | Kompatibel Penuh | Mendukung properti CSS `flex-grow`. |
| **Tailwind CSS (v3 / v4)** | Kompatibel Penuh | Tersedia sebagai utilitas bawaan (`grow` / `flex-grow`). |
| **HTML / React / Vue / Next.js** | Kompatibel Penuh | Dapat langsung diterapkan pada atribut `class` / `className`. |

## Reference

- Tailwind Labs. (2026). *Flex Grow — Tailwind CSS Documentation*. [https://tailwindcss.com/docs/flex-grow](https://tailwindcss.com/docs/flex-grow)

