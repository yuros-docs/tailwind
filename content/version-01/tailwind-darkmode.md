---
date: 2026-12-29T06:40:00+07:00
title: Tailwind CSS v2 Dark Mode
group: Tailwind
sorts: 6
terms: "framework/styling"
owner: Raihan Ahmad Priyono
description: Panduan singkat dan sederhana cara mengaktifkan dan menggunakan fitur dark mode pada Tailwind css v2
---

## General
Dark Mode adalah fitur bawaan pada Tailwind CSS v2 yang memudahkan mengatur tampilan halaman saat mode gelap aktif menggunakan varian dark:{class}

Secara default, fitur ini dinonaktifkan untuk menjaga ukuran file tetap kecil. Untuk mengaktifkannya, atur opsi darkMode di file tailwind.config.js dengan dua pilihan strategi:
media: Mengikuti pengaturan tema gelap/terang otomatis dari sistem operasi pengguna (prefers-color-scheme)

class: Mengaktifkan mode gelap secara manual jika ada kelas dark pada elemen induk (biasanya pada tag <html>)

## Attribute
darkMode: 'media': Menggunakan CSS media query prefers-color-scheme: dark

darkMode: 'class': Menggunakan parent class .dark agar pengguna bisa membuat tombol toggle manual

Varian dark:: Awalan kelas utilitas untuk menentukan gaya khusus saat mode gelap aktif

Stacking Variants: Varian dark dapat digabung dengan varian responsif atau state lain

## Example
 
###  code snipet 1
Mengaktifkan mode gelap otomatis berdasarkan sistem operasi (media) di tailwind.config.js
```
module.exports = {
  darkMode: 'media',
}
```
###  code snipet 2
Mengaktifkan mode gelap manual (class) di tailwind.config.js
```
module.exports = {
  darkMode: 'class',
}
```
###  code snipet 3
Penggunaan varian dark: pada komponen kartu HTML
```
<div class="bg-white dark:bg-gray-800">
  <h1 class="text-gray-900 dark:text-white">Mode Gelap</h1>
  <p class="text-gray-600 dark:text-gray-300">Teks ini menyesuaikan tema.</p>
</div>
```
###  code snipet 4
Mengaktifkan mode gelap secara manual dengan menambahkan kelas dark pada tag <html>
```
<html class="dark">
<body>
  <div class="bg-white dark:bg-black text-black dark:text-white">
    Halo Dunia
  </div>
</body>
</html>
```
###  code snipet 5
Menggabungkan varian responsif, mode gelap, dan hover (lg:dark:hover:)
```
<button class="bg-blue-500 lg:dark:hover:bg-white">
  Tombol
</button>
```
## Security and Privacy
Penyimpanan Preferensi Lokal: Jika menggunakan strategi class dengan tombol toggle, preferensi tema pengguna biasanya disimpan di localStorage browser tanpa perlu mengirim data pribadi ke server

Tanpa Dampak Keamanan Langsung: Fitur ini murni bekerja di sisi tampilan (CSS/HTML) dan tidak memproses data sensitif pengguna

## Technical Summary
Ukuran File: Mode gelap dinonaktifkan secara default agar tidak memperbesar ukuran CSS hasil build jika proyek belum membutuhkannya

Ekstensi Varian: Pada Tailwind v2.0, varian dark aktif secara default untuk utilitas berbasis warna (backgroundColor, borderColor, textColor, dll.) dan dapat ditambahkan ke utilitas lain melalui opsi variants.extend

## Spesifications
Versi: Tailwind CSS v2.0+

File Konfigurasi: tailwind.config.js

Opsi Konfigurasi: darkMode (false | 'media' | 'class')

Mekanisme CSS: Menggunakan media query @media (prefers-color-scheme: dark) atau selektor kelas .dark

## Compability
| Teknologi | Status Kompabilitas | Keterangan |
| --- | --- | --- |
| Tailwind CSS v2.0+ | didukung penuh| Fitur dark mode bawaan mulai tersedia pada versi 2.0 |
| HTML & CSS Modern | didukung penuh | Bekerja langsung menggunakan kelas utilitas dan CSS standar |
| JavaScript (localStorage) | didukung | Digunakan untuk menyimpan pilihan tema pengguna pada strategi class |
| OS Dark Mode (Windows/macOS/Linux) |didukung| Didukung otomatis melalui strategi media (prefers-color-scheme) |

## ReferenceTailwind 
CSS. (n.d.). Dark mode. Diakses pada 29 Desember 2026, dari https://v2.tailwindcss.com/docs/dark-mode
