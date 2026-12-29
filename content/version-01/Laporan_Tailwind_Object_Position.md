---
date: 2026-12-29T09:00:00+07:00
title: Tailwind, Object Positions
group: Tailwind
sorts: 27
terms: Programing
owner: Muhammad Taqy Asyam 
description: Dokumentasi Tailwind bagian Object Positions . Berisi fitur-fitur/properti yang dimiliki serta penjelasan dan juga contoh.
---

## General
Object Positions adalah fungsi untuk mengontrol bagaimana konten elemen yang diganti harus diposisikan di dalam wadahnya.

## Attribute

Kelas :
### object-top-left : Objek berada di bagian atas sebelah kiri.
### object-top : Objek berada di bagian atas.
### object-top-right : Objek berada di bagian atas sebelah kanan.
### object-left : Objek berada di bagian kiri.
### object-center : Objek berada di tengah.
### object-right : Objek berada di kanan
### object-bottom-left : Objek berada di bagian bawah sebelah kiri.
### object-bottom : Objek berada di bagian bawah.
### object-bottom-right : Objek berada di bagian bawah sebelah kanan

## Example

###  Code Snipet 1
Untuk meletakkan objek di bagian atas sebelah kiri :
- ``` <imgclass="size-24 object-top-left ..." src="/img/mountains.jpg" /> ```

###  Code Snipet 2
Untuk meletakkan objek di bagian atas :
- ``` <imgclass="size-24 object-top ..." src="/img/mountains.jpg" /> ```

###  Code Snipet 3
Untuk meletakkan objek di bagian atas sebelah kanan :
- ``` <imgclass="size-24 object-top-right ..." src="/img/mountains.jpg" /> ```

###  Code Snipet 4
Untuk meletakkan objek di bagian kiri :
- ``` <imgclass="size-24 object-left ..." src="/img/mountains.jpg" /> ```
 
###  Code Snipet 5
Untuk meletakkan objek di bagian tengah :
- ``` <imgclass="size-24 object-center ..." src="/img/mountains.jpg" /> ```

## Security and Privacy 
- Pembatasan input kelas melalui allowlist statis: Petakan nilai dari database ke daftar kelas statis yang sudah ditentukan agar penyerang tidak dapat menyisipkan properti CSS berbahaya.

## Technical Summary
- object-(<custom-property>) : Untuk menambahkan fungsi secara otomatis.
- object-[<value>] : Untuk mengatur posisi objek berdasarkan nilai yang sepenuhnya kustom.

## Spesification 
- Modul Gambar CSS Level 3
  
## Compability
| Versi | Dukungan | Keterangan |
| ----------- | ----------- | ----------- |
|Chrome Versi 32+ | Didukung  | Object_Position didukung sejak versi tersebut |
| Firefox Versi 36+ | Didukung | Object_Position didukung sejak versi tersebut

## Reference
- Tailwind. (n.d.). CSS_Object_Position. Retrieved December 29,2026, from https://tailwindcss.com/docs/object-position
- CanIUse. (n.d.).  CSS_Object_Position. Retrieved December 29,2026, from https://caniuse.com/mdn-css_properties_object-position
- Cheatsheetseries_owasp. (n.d.). Retrieved December 29,2026,from https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
- w3.(2023). Images Module Level 3 from https://www.w3.org/TR/css-images-3/
