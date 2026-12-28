---
date: 2026-12-28T20:06:00+07:00
title: "Tailwind CSS: Scale"
group: "Tailwind CSS"
sorts: 150
terms: "programing"
owner: Fakhrul Rozi Armadani
description: "Rangkuman lengkap utilitas Scale pada Tailwind CSS v2 dalam bahasa Indonesia berdasarkan dokumentasi resmi Tailwind CSS."
---

## General

Utilitas **`Scale`** pada **Tailwind CSS v2** digunakan untuk mengubah ukuran (memperbesar atau memperkecil) elemen secara proporsional pada sumbu X, sumbu Y, maupun keduanya menggunakan fungsi CSS `scale()`. Utilitas ini umum digunakan untuk memberikan umpan balik interaktif seperti efek *zoom* saat pengguna mengarahkan kursor (*hover*) ke kartu atau tombol.

## Attribute

Berikut daftar kelas utilitas **`Scale`** pada Tailwind CSS v2 (menggunakan sufiks `{n}`: `0`, `50`, `75`, `90`, `95`, `100`, `105`, `110`, `125`, `150`):

| Class | CSS Properties | Description |
| --- | --- | --- |
| `scale-{n}` | `--tw-scale-x: {n/100}; --tw-scale-y: {n/100};` | Mengubah ukuran elemen pada kedua sumbu (X dan Y) secara seragam. Contoh: `scale-105` (`1.05`). |
| `scale-x-{n}` | `--tw-scale-x: {n/100};` | Mengubah ukuran elemen hanya secara horizontal (sumbu X). |
| `scale-y-{n}` | `--tw-scale-y: {n/100};` | Mengubah ukuran elemen hanya secara vertikal (sumbu Y). |

*(Nilai skala umum: `0` = `0`, `50` = `.5`, `75` = `.75`, `90` = `.9`, `95` = `.95`, `100` = `1`, `105` = `1.05`, `110` = `1.1`, `125` = `1.25`, `150` = `1.5`.)*

## Example

Berikut lima contoh sederhana penggunaan utilitas **`Scale`** pada Tailwind CSS v2:

### code snipet 1

Memperkecil dan memperbesar elemen secara seragam dengan `scale-75` dan `scale-110`:

```
<div class="flex space-x-6 p-4">
  <div class="transform scale-75 bg-blue-500 text-white p-4 rounded">75%</div>
  <div class="transform scale-100 bg-blue-500 text-white p-4 rounded">100%</div>
  <div class="transform scale-110 bg-blue-500 text-white p-4 rounded">110%</div>
</div>
```

### code snipet 2

Mengubah skala hanya pada sumbu horizontal menggunakan `scale-x-125`:

```
<div class="transform scale-x-125 bg-green-500 text-white p-4 rounded w-32 text-center">
  Melebar X
</div>
```

### code snipet 3

Mengubah skala hanya pada sumbu vertikal menggunakan `scale-y-75`:

```
<div class="transform scale-y-75 bg-yellow-500 text-black p-4 rounded w-32 text-center">
  Menyusut Y
</div>
```

### code snipet 4

Membuat efek *hover zoom* pada gambar atau tombol dengan `transition` dan `hover:scale-105`:

```
<button class="transform transition duration-300 hover:scale-105 bg-indigo-600 text-white px-5 py-2 rounded">
  Arahkan Kursor
</button>
```

### code snipet 5

Mengatur skala responsif agar membesar hanya di layar besar (`lg:scale-125`):

```
<div class="transform scale-95 lg:scale-125 bg-pink-500 text-white p-4 rounded w-40 text-center">
  Responsif
</div>
```

## Security and Privacy

* **Tidak Ada Risiko Keamanan/Privasi Khusus:** `scale` murni bekerja pada dimensi visual elemen CSS tanpa mengubah isi DOM maupun data pengguna.

## Technical Summary

* **Wajib Dipasangkan dengan `transform`:** Di Tailwind CSS v2, kelas `scale-*` tidak akan berefek jika kelas `transform` (atau `transform-gpu`) tidak ditambahkan pada elemen yang sama.
* **Kustomisasi di `tailwind.config.js`:** Skala tambahan dapat ditambahkan pada bagian `theme.extend.scale`.

## Spesifications

* **Versi Dokumentasi:** Tailwind CSS v2.x
* **Varian Default (v2):** `responsive`, `hover`, `focus`
* **Properti CSS Inti:** `--tw-scale-x`, `--tw-scale-y`, `transform`

## Compability

| Fitur | Chrome | Edge | Firefox | Safari | Opera |
| --- |---|---|--- |---|---|
| **CSS `scale()` (2D)** | 36+ | 12+ | 16+ | 9+ | 23+ |

## Reference

* Tailwind CSS. (n.d.). *Scale*. Tailwind CSS v2 Documentation. https://v2.tailwindcss.com/docs/scale
