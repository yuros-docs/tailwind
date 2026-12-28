---
date: 2026-12-28 T09:00:00+07:00
title: "Letter Spacing (Tracking)"
group: "Tailwind"
sorts: 1
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh tracking pada Tailwind CSS v2"
---

## General
### Letter Spacing (Tracking)
- Yaitu untuk mengatur jarak antarhuruf. Mulai dari yang paling rapat (tracking-tighter) hingga paling renggang (tracking-widest)

## Attribute
 Class | CSS |
 | --- | --- | 
| tracking-tighter | letter-spacing: -0.05em |
| tracking-tight | letter-spacing: -0.025em |
| tracking-normal |	letter-spacing: 0em |
| tracking-wide | letter-spacing: 0.025em |
| tracking-wider | letter-spacing: 0.05em |
| tracking-widest |	letter-spacing: 0.1em |

## Example
### Letter Spacing (Tracking)
#### Code Snipet 1: huruf dirapatkan
```
<p class="tracking-tighter">Halo Tailwind</p>
<p class="tracking-tight">Halo Tailwind</p>
```
#### Code Snipet 2: Jarak normal
```
<p class="tracking-normal">Halo Tailwind</p>;
```
#### Code Snipet 3: Huruf direnggangkan
```
<p class="tracking-wide">Halo Tailwind</p>
<p class="tracking-wider">Halo Tailwind</p>
<p class="tracking-widest">Halo Tailwind</p>
```
#### Code Snipet 4: Judul huruf besar
```
<h1 class="text-2xl font-bold uppercase tracking-widest">Pengumuman</h1>
```
#### Code Snipet 5: Berubah tergantung lebar layar
```
<p class="tracking-tight md:tracking-wide">Ubah lebar browser</p>
```

## Security and Privacy
- Tidak ada dampak keamanan atau privasi yang khusus dari Tailwind ini

## Technical Summary
- Secara bawaan hanya varian responsif yang dibuat.
- Nilai baru bisa ditambahkan lewat letterSpacing dan lineHeight di tailwind.config.js.

## Spesifications
- Framework: Tailwind CSS v2

## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Tailwind CSS v2 | Class dasar tetap ada, konfigurasinya bisa berbeda | 
| Tailwind CSS v3 ke atas | Ada optimize table, tapi tidak mendukung | 
| CSS biasa  | Setara dengan letter-spacing dan line-height | 


## Reference
- Tailwind CSS. (n.d.). Letter spacing (Version 2). https://v2.tailwindcss.com/docs/letter-spacing

