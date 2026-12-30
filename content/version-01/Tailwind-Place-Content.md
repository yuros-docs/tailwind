---
date: 2026-12-24T09:00:00+07:00
title: "Tailwind Place Content"
group: "Tailwind"
sorts: 3
terms: "framework"
owner: "Salsabila Lutfiyah Azizah (1251170094, Kelas 3C)"
description: "Transliterasi dan 5 contoh penggunaan utilitas place-content pada Tailwind CSS"
---
## General
Utilitas `place-content-*` mengatur `justify-content` dan `align-content` sekaligus, dan paling umum digunakan pada tata letak grid.

## Attribute
- `place-content-center`
- `place-content-start`
- `place-content-end`
- `place-content-between`
- `place-content-around`
- `place-content-evenly`
- `place-content-stretch`

## Example
###  code snipet 1
Semua konten di tengah (place-content-center)
```
<div class="grid grid-cols-2 place-content-center h-64"><div>1</div><div>2</div></div>
```
###  code snipet 2
Konten di awal (place-content-start)
```
<div class="grid grid-cols-2 place-content-start h-64"><div>1</div><div>2</div></div>
```
###  code snipet 3
Konten di akhir (place-content-end)
```
<div class="grid grid-cols-2 place-content-end h-64"><div>1</div><div>2</div></div>
```
###  code snipet 4
Jarak di antara konten (place-content-between)
```
<div class="grid grid-cols-2 place-content-between h-64"><div>1</div><div>2</div></div>
```
###  code snipet 5
Jarak di sekeliling konten (place-content-around)
```
<div class="grid grid-cols-2 place-content-around h-64"><div>1</div><div>2</div></div>
```
## Security and Privacy
Tidak berkaitan langsung pada keamanan data; pastikan tinggi kontainer (`h-64`) tidak memotong konten penting pada layar sempit.

## Technical Summary
Merupakan shorthand CSS Grid/Flexbox (`place-content`) untuk menyelaraskan blok konten secara horizontal dan vertikal sekaligus.

## Spesifications
- Framework: Tailwind CSS
- Kategori: Layout / Grid & Box Alignment

## Compability
| Utilitas | Tailwind v2 | Tailwind v3 / v4 | Browser CSS Target |
| :--- | :--- | :--- | :--- |
| `place-content-center`, `start`, `end` | Didukung | Didukung | Semua browser modern |
| `place-content-between`, `around`, `evenly` | Didukung | Didukung | Semua browser modern |
| `place-content-stretch` | Didukung | Didukung | Semua browser modern |

## Reference
Place Content—Tailwind CSS. (t.t.). Diambil 26 Desember 2026, dari https://tailwindcss.com/docs/place-content
