---
date: 2026-12-24T09:00:00+07:00
title: "Tailwind Flex Wrap"
group: "Tailwind"
sorts: 42
terms: "programing"
owner: Muhamad Zulfi Alfa Rhizzi
description: "Penjelasan umum, contoh penerapan, keamanan, dan kompatibilitas Tailwind Flex Wrap"
---

## General
Flex wrap di Tailwind CSS itu kumpulan kelas utilitas buat ngatur apakah item di dalam kontainer flex boleh turun ke baris baru pas ruangnya tidak cukup. Ada flex-nowrap buat maksa tetap satu baris, terus ada flex-wrap buat turun baris secara normal, dan ada flex-wrap-reverse buat membungkus ke arah kebalikan. Kita juga bisa pasang awalan breakpoint kayak md:flex-wrap-reverse, serta ngatur variants atau matiin fiturnya di tailwind.config.js.

## Attribute
| Komponen | Peran dalam dokumentasi | Keterangan |
|---|-----|------|
| `flex-nowrap` | Tetap satu baris mendatar | Bisa bikin overflow kalau terlalu sempit |
| `flex-wrap` | Turun ke baris baru secara normal | Cocok buat kartu atau tag |
| `flex-wrap-reverse` | Membungkus ke arah kebalikan | Urutan baris visualnya terbalik |
| `{screen}:flex-wrap` | Berubah sesuai ukuran layar | Contoh: md:flex-wrap-reverse |

## Example
### Code snippet 1
```
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="p-6">
  <div class="w-64 overflow-hidden border p-2">
    <div class="flex flex-nowrap gap-2">
      <div class="shrink-0 w-28 bg-emerald-500 text-white py-2 text-center font-bold">1</div>
      <div class="shrink-0 w-28 bg-emerald-500 text-white py-2 text-center font-bold">2</div>
      <div class="shrink-0 w-28 bg-emerald-500 text-white py-2 text-center font-bold">3</div>
    </div>
  </div>
</body>
</html>
```
flex flex-nowrap dipakai saat kamu mau maksa barisan tetap memanjang ke samping, dengan w-64 dan shrink-0 sengaja dipasang biar kelihatan efek overflow di kontainer sempit
### Code snippet 2
```
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="p-6">
  <div class="w-64 border p-2">
    <div class="flex flex-wrap gap-2">
      <div class="w-28 bg-sky-500 text-white py-2 text-center font-bold">1</div>
      <div class="w-28 bg-sky-500 text-white py-2 text-center font-bold">2</div>
      <div class="w-28 bg-sky-500 text-white py-2 text-center font-bold">3</div>
    </div>
  </div>
</body>
</html>
```
Flex, flex-warp dipakai untuk tag atau kartu katalog biar kalau lebar kotaknya tidak cukup, item ketiga otomatis turun ke baris bawah, jadi tidak bikin scroll ke samping
### Code snippet 3
```
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="p-6">
  <div class="w-64 border p-2">
    <div class="flex flex-wrap-reverse gap-2">
      <div class="w-28 bg-purple-500 text-white py-2 text-center font-bold">1</div>
      <div class="w-28 bg-purple-500 text-white py-2 text-center font-bold">2</div>
      <div class="w-28 bg-purple-500 text-white py-2 text-center font-bold">3</div>
    </div>
  </div>
</body>
</html>
```
flex flex-wrap-reverse, disini pakai itu karena kita butuh baris wrap tersusun terbalik secara visual saat ruang mendatarnya terbatas.
### Code snippet 4
```
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="p-6">
  <div class="w-64 md:w-80 border p-2">
    <div class="flex flex-wrap md:flex-wrap-reverse gap-2">
      <div class="w-28 bg-indigo-500 text-white py-2 text-center font-bold">1</div>
      <div class="w-28 bg-indigo-500 text-white py-2 text-center font-bold">2</div>
      <div class="w-28 bg-indigo-500 text-white py-2 text-center font-bold">3</div>
    </div>
  </div>
</body>
</html>
```
Flex-wrap jadi aturan dasar di layar kecil, terus kalau md:flex-wrap-reverse dipakai biar saat layar melebar ke ukuran md ke atas arah wrapnya otomatis keganti.
### Code snippet 5
```
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="p-6">
  <div class="flex flex-wrap gap-2">
    <div class="flex-1 min-w-[140px] bg-amber-500 text-white py-2 text-center font-bold">1</div>
    <div class="flex-1 min-w-[140px] bg-amber-500 text-white py-2 text-center font-bold">2</div>
    <div class="flex-1 min-w-[140px] bg-amber-500 text-white py-2 text-center font-bold">3</div>
  </div>
</body>
</html>
```
Flex-wrap dipakai bareng min-w-[140px] dan flex-1 dipakai biar kotak tetap bisa ngebagi rata lebarnya di layar lega, tapi otomatis turun baris kalau udah kepencet

## Security and Privacy
Tidak ada dampak langsung ke keamanan atau privasi data dari kelas flex wrap, cuma kalau pakai flex-wrap-reverse, urutan baca visual ngerasa beda dari urutan HTML biasanya.

## Technical Summary
Kelas utilitas ini memetakan langsung ke properti CSS flex-wrap kayak nowrap, wrap, wrap-reverse dan bisa diatur lewat variants.extend.flexWrap atau corePlugins.flexWrap di tailwind.config.js
  
## Spesifications
- Properti CSS yang dipakai: flex-wrap.
- Kelas utilitas: flex-nowrap, flex-wrap, dan flex-wrap-reverse.
- Berlaku pada kontainer yang sudah pakai flex atau inline-flex.
- Mendukung awalan breakpoint seperti sm:, md:, lg:, dan xl:.

## Compability
| Sistem/Database | Status | Catatan singkat |
|--- |--- |--- |
| Tailwind CSS v2 | Tersedia | Mengacu ke dokumentasi v2 (variants.extend.flexWrap) |
| CSS Flexbox (flex-wrap) | Tersedia | Jalan di browser modern |
| HTML5 | Tersedia | Dipakai bersama kelas flex di kontainer |

## Reference
- ref 1: Tailwind CSS. (n.d.). Flex wrap. Tailwind CSS v2 Documentation. https://v2.tailwindcss.com/docs/flex-wrap
