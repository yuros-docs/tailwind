---
date: 2026-12-24T09:00:00+07:00
title: "Tailwind Flex Direction"
group: "Tailwind"
sorts: 41
terms: "programing"
owner: Muhamad Zulfi Alfa Rhizzi
description: "Penjelasan umum, contoh penerapan, keamanan, dan kompatibilitas Tailwind Flex Direction"
---

## General
Flex direction di Tailwind CSS itu kumpulan kelas utilitas buat ngatur arah susunan item di dalam kontainer flex flex-row, flex-row-reverse, flex-col, dan flex-col-reverse. Kita juga bisa ngubah arahnya sesuai ukuran layar pakai awalan breakpoint kayak md:flex-row, serta ngatur variants atau mematikan fiturnya lewat tailwind.config.js.

## Attribute
| Komponen | Peran dalam dokumentasi | Keterangan |
|---|-----|------|
| `flex-row` | Menyamping normal (kiri ke kanan) | Arah bawaan horizontal |
| `flex-row-reverse` | Menyamping terbalik | Urutan layar kebalik dari HTML |
| `flex-col` | Menumpuk ke bawah (atas ke bawah) | Cocok buat daftar atau form |
| `flex-col-reverse` | Menumpuk terbalik | Item paling akhir di HTML muncul paling atas |
| `{screen}:flex-` | Berubah sesuai ukuran layar | Contoh: md:flex-row |

## Example
### Code snippet 1
```
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="p-6">
  <div class="flex flex-row gap-2">
    <div class="bg-amber-500 text-white px-4 py-2 font-bold">1</div>
    <div class="bg-amber-500 text-white px-4 py-2 font-bold">2</div>
    <div class="bg-amber-500 text-white px-4 py-2 font-bold">3</div>
  </div>
</body>
</html>
```
Contoh 1 kita pakai flex flex-row. Jadi kalau kita mau bikin elemen yang secara bawaan block (misalnya <'div'>) jadi sejajar ke samping. flex bakal nyalain mode fleksibel, flex-rownya jdi ngunci arahnya biar mendatar normal dan gap 2 dipakai biar antar kotak tidak saling nempel.
### Code snippet 2
```
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="p-6">
  <div class="flex flex-row-reverse gap-2">
    <div class="bg-sky-500 text-white px-4 py-2 font-bold">1</div>
    <div class="bg-sky-500 text-white px-4 py-2 font-bold">2</div>
    <div class="bg-sky-500 text-white px-4 py-2 font-bold">3</div>
  </div>
</body>
</html>
```
Contoh 2 pakainya flex flex-row-reverse. Jadi saat kita mau urutan tampilan menyampingnya kebalik dari urutan HTML tanpa harus ngubah struktur tag di kode. Jadi secara data/HTML tetap 1, 2, 3, tapi secara visual di layar dibalik jadi 3, 2, 1.
### Code snippet 3
```
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="p-6">
  <div class="flex flex-col gap-2">
    <div class="bg-emerald-500 text-white py-2 text-center font-bold">1</div>
    <div class="bg-emerald-500 text-white py-2 text-center font-bold">2</div>
    <div class="bg-emerald-500 text-white py-2 text-center font-bold">3</div>
  </div>
</body>
</html>
```
Contoh 3 ini flex flex-col. Kita milih ini karena kalau kita mau maksa susunan turun ke bawah secara konsisten. misalnya buat daftar kartu atau kolom form dan tetap bisa pakai utilitas flex kayak gap 2 buat ngatur jarak antarbaris.
### Code snippet 4
```
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="p-6">
  <div class="flex flex-col-reverse gap-2">
    <div class="bg-rose-500 text-white py-2 text-center font-bold">1</div>
    <div class="bg-rose-500 text-white py-2 text-center font-bold">2</div>
    <div class="bg-rose-500 text-white py-2 text-center font-bold">3</div>
  </div>
</body>
</html>
```
Contoh 4 ini pakai flex flex-col-revers. Jadi waktu kita butuh item paling akhir di HTML muncul paling atas secara visual. misalnya riwayat terbaru atau log yang diubah dari bawah, tanpa nulis ulang urutan datanya.
### Code snippet 5
```
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="p-6">
  <div class="flex flex-col md:flex-row gap-2">
    <div class="bg-indigo-500 text-white px-4 py-2 font-bold">1</div>
    <div class="bg-indigo-500 text-white px-4 py-2 font-bold">2</div>
    <div class="bg-indigo-500 text-white px-4 py-2 font-bold">3</div>
  </div>
</body>
</html>
```
Contoh 5 pakainya flex flex-col md:flex-row. Kenapa, karena buat tata letak responsif: flex-col jadi default di layar kecil biar tidak sempit/kepotong, terus md:flex-row dipakai buat ngubah arahnya jadi menyamping otomatis pas layar udah cukup lebar.

## Security and Privacy
Tidak ada dampak langsung ke keamanan atau privasi data dari kelas flex direction jadi cuma kalau membalik urutan dengan *-reverse, hati-hati urutan baca layar/tab keyboard bisa terasa beda dari urutan visual.

## Technical Summary
Kelas utilitas ini memetakan langsung ke properti CSS flex-direction kayak row, row-reverse, column, column-reverse dan bisa diatur variant atau dinonaktifkan lewat tailwind.config.js.

## Spesifications
- Properti CSS yang dipakai: flex-direction.
- Kelas utilitas: flex-row, flex-row-reverse, flex-col, dan flex-col-reverse.
- Berlaku pada kontainer yang sudah pakai flex atau inline-flex.
- Mendukung awalan breakpoint seperti sm:, md:, lg:, dan xl:.

## Compability
| Sistem/Database | Status | Catatan singkat |
|--- |--- |--- |
| Tailwind CSS v2 | Tersedia | Mengacu ke dokumentasi v2 (variants.extend.flexDirection) |
| CSS Flexbox (flex-direction) | Tersedia | Jalan di browser modern |
| HTML5 | Tersedia | Dipakai bersama kelas flex di kontainer |

## Reference
- ref 1: Tailwind CSS. (n.d.). Flex direction. Tailwind CSS v2 Documentation. https://v2.tailwindcss.com/docs/flex-direction
