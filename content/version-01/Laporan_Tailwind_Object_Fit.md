---
date: 2026-12-29T09:00:00+07:00
title: Tailwind, Object Fit
group: Tailwind
sorts: 26
terms: Framework
owner: Muhammad Taqy Asyam 
description: Dokumentasi Tailwind bagian Object Fit. Berisi fitur-fitur/properti yang dimilikinya serta penjelasan dan juga contoh.
---

## General
- Object Fit adalah kemampuan untuk mengontrol bagaimana ukuran konten elemen yang diganti harus diubah/disesuaikan ukurannya.

## Attribute
- object-contain : untuk mengubah ukuran konten elemen agar tetap berada di dalam wadahnya
- object-cover : untuk mengubah ukuran konten elemen agar menutupi wadahnya
- object-fill : untuk meregangkan konten elemen agar sesuai dengan wadahnya
- object-none : untuk menampilkan konten elemen pada ukuran aslinya dengan mengabaikan ukuran wadah
- object-scale-down : untuk menampilkan konten elemen dalam ukuran aslinya, tetapi perkecil ukurannya agar sesuai dengan wadahnya jika perlu

## Example

###  Code Snipet 1
1.) Contoh Kode untuk mengubah ukuran agar menutupi :
- ``` <imgclass="h-48 w-96 object-cover ..." src="/img/sky.jpg" /> ```

###  Code Snipet 2
Contoh Kode untuk mengubah ukuran konten elemen (misal gambar) agar tetap berada di wadahnya:
- ``` <imgclass="h-48 w-96 object-contain ..." src="/img/beach.jpg" /> ```

###  Code Snipet 3
Contoh kode untuk meregangkan konten elemen (misal gambar) agar sesuai dengan wadahnya:
- ``` <imgclass="h-48 w-96 object-fill ..." src="/img/river.jpg" /> ```

###  Code Snipet 4
Contoh kode untuk menampilkan konten elemen (misal seperti gambar) dalam ukuran aslinya, namun perkecil ukurannya jika perlu agar sesuai dengan wadahnya:
- ``` <imgclass="h-48 w-96 object-scale-down ..." src="/img/mountains.jpg" /> ```

###  Code Snipet 5
Contoh Kode untuk menampilkan konten elemen pada ukuran aslinya dengan mengabaikan ukuran wadah:
- ``` <imgclass="h-48 w-96 object-none ..." src="/img/lakes.jpg" /> ```

## Security and Privacy 
Uncropped Image Data Leak: Utilitas object-cover dan object-none hanya memotong tampilan gambar secara visual di dalam viewport kontainer. File gambar utuh tetap diunduh ke browser klien. Siapa pun yang membuka DevTools atau mengunduh langsung URL gambar tersebut dapat melihat area luar yang tersembunyi (misalnya nomor identitas, latar belakang ruangan pribadi, atau informasi rahasia di tepi foto).

## Technical Summary
- object-contain : untuk mengubah ukuran konten elemen agar tetap berada di dalam wadahnya
- object-cover : untuk mengubah ukuran konten elemen agar menutupi wadahnya
- object-fill : untuk meregangkan konten elemen agar sesuai dengan wadahnya
- object-none : untuk menampilkan konten elemen pada ukuran aslinya dengan mengabaikan ukuran wadah
- object-scale-down : untuk menampilkan konten elemen dalam ukuran aslinya, tetapi perkecil ukurannya agar sesuai dengan wadahnya jika perlu
## Spesifications
- Modul Gambar CSS Level 3
  
## Compability
| Versi | Dukungan | Keterangan|
| ----------- | ----------- | ----------- |
| Chrome 32 | Didukung  | Object-Fit didukung Chrome sejak versi tersebut |
| Opera 19 | Didukung | Object-Fit didukung Opera sejak versi tersebut|
  
## Reference
list of reference for documentation compilation, Use APA Style of citation
- Tailwind. (2026). CSS_Object Fit. https://tailwindcss.com/docs/object-fit 
- MDN Web Docs. (2026). CSS_Object-Fit. https://developer.mozilla.org/ru/docs/Web/CSS/Reference/Properties/object-fit
