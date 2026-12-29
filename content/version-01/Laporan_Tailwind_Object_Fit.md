---
date: 2026-12-29
title: Tailwind, Object Fit
group: Tailwind
sorts: 26
terms: Programing
owner: Muhammad Taqy Asyam 
description: Dokumentasi Tailwind bagian Object Fit. Berisi fitur-fitur/properti yang dimilikinya serta penjelasan dan juga contoh.
---

## General
### Object Fit adalah kemampuan untuk mengontrol bagaimana ukuran konten elemen yang diganti harus diubah/disesuaikan ukurannya.

## Attribute
### object-contain : untuk mengubah ukuran konten elemen agar tetap berada di dalam wadahnya
### object-cover : untuk mengubah ukuran konten elemen agar menutupi wadahnya
### object-fill : untuk meregangkan konten elemen agar sesuai dengan wadahnya
### object-none : untuk menampilkan konten elemen pada ukuran aslinya dengan mengabaikan ukuran wadah
### object-scale-down : untuk menampilkan konten elemen dalam ukuran aslinya, tetapi perkecil ukurannya agar sesuai dengan wadahnya jika perlu

## Example
Conain of example of code

###  code snipet 1
1.) Contoh Kode untuk mengubah ukuran agar menutupi :
- <imgclass="h-48 w-96 object-cover ..." src="/img/sky.jpg" />

###  code snipet 2
Contoh Kode untuk mengubah ukuran konten elemen (misal gambar) agar tetap berada di wadahnya:
- <imgclass="h-48 w-96 object-contain ..." src="/img/beach.jpg" />

###  code snipet 3
Contoh kode untuk meregangkan konten elemen (misal gambar) agar sesuai dengan wadahnya:
- <imgclass="h-48 w-96 object-fill ..." src="/img/river.jpg" />

###  code snipet 4
Contoh kode untuk menampilkan konten elemen (misal seperti gambar) dalam ukuran aslinya, namun perkecil ukurannya jika perlu agar sesuai dengan wadahnya:
- <imgclass="h-48 w-96 object-scale-down ..." src="/img/mountains.jpg" />

###  code snipet 5
Contoh Kode untuk menampilkan konten elemen pada ukuran aslinya dengan mengabaikan ukuran wadah:
- <imgclass="h-48 w-96 object-none ..." src="/img/lakes.jpg" />

## Technical Summary
Contain of information about tecnical things

## Spesifications
- Modul Gambar CSS Level 3
## Compability
Contain of compability of subject to another technology, using table for this kind of informtion.
Object-fit:

- Chrome – Dukungan penuh.Versi Chrome 32
- Edge – Dukungan penuh. Versi Tepi 79
Firefox – Dukungan penuh. Versi Firefox 36
- Opera – Dukungan penuh. Versi Opera 19
- Safari – Dukungan penuh.Versi Safari 10
- Chrome Android – Dukungan penuh.Versi Chrome Android 32
- Firefox untuk Android – Dukungan penuh.Versi Firefox untuk Android 36
- Opera Android – Dukungan penuh.Opera Android 19
- Safari di iOS – Dukungan penuh.Safari di iOS 10
  
## Reference
list of reference for documentation compilation, Use APA Style of citation
- Tailwind CSS - Object Fit - Tailwind : https://tailwindcss.com/docs/object-fit 
- CSS object-fit - MDN Web Docs : https://developer.mozilla.org/ru/docs/Web/CSS/Reference/Properties/object-fit
