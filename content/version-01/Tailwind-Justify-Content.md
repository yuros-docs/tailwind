---
date: 2026-12-24T09:00:00+07:00
title: "Tailwind Justify Content"
group: "Tailwind"
sorts: 1
terms: "framework"
owner: "Salsabila Lutfiyah Azizah (1251170094, Kelas 3C)"
description: "Transliterasi dan 5 contoh penggunaan utilitas justify-content pada Tailwind CSS."
---
## General
Utilitas `justify-*` mengatur posisi item di sepanjang sumbu utama (*main axis*), yaitu horizontal secara bawaan pada tata letak flex (`flex-row`).

## Attribute
- `justify-start`
- `justify-center`
- `justify-end`
- `justify-between`
- `justify-around`
- `justify-evenly`

## Example
###  code snipet 1
Rata kiri (justify-start)
```
<div class="flex justify-start gap-2"><div>1</div><div>2</div></div>
```
###  code snipet 2
Rata tengah (justify-center)
```
<div class="flex justify-center gap-2"><div>1</div><div>2</div></div>
```
###  code snipet 3
Rata kanan (justify-end)
```
<div class="flex justify-end gap-2"><div>1</div><div>2</div></div>
```
###  code snipet 4
Jarak di antara item (justify-between)
```
<nav class="flex justify-between p-4"><span>Logo</span><a href="#">Menu</a></nav>
```
###  code snipet 5
Jarak merata (justify-evenly)
```
<div class="flex justify-evenly"><div>A</div><div>B</div><div>C</div></div>
```
## Security and Privacy
Tidak berkaitan langsung dengan keamanan data; pastikan tautan navigasi (seperti `<a href="#">`) diganti dengan URL tervalidasi dan atribut keamanan yang sesuai saat produksi.

## Technical Summary
Memetakan langsung ke properti CSS `justify-content` pada kontainer flex/grid untuk mengontrol distribusi ruang di sepanjang sumbu utama.

## Spesifications
- Framework: Tailwind CSS
- Kategori: Layout / Flexbox & Grid Alignment

## Compability
| Utilitas | Tailwind v2 | Tailwind v3 / v4 | Browser CSS Target |
| :--- | :--- | :--- | :--- |
| `justify-start`, `justify-center`, `justify-end` | Didukung | Didukung | Semua browser modern |
| `justify-between`, `justify-around` | Didukung | Didukung | Semua browser modern |
| `justify-evenly` | Didukung | Didukung | Semua browser modern |

## Reference
Justify Content—Tailwind CSS. (t.t.). Diambil 26 Desember 2026, dari https://tailwindcss.com/docs/justify-content
