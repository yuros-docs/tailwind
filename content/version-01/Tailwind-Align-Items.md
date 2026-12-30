---
date: 2026-12-24T09:00:00+07:00
title: "Tailwind Align Items"
group: "Tailwind"
sorts: 2
terms: "framework"
owner: "Salsabila Lutfiyah Azizah (1251170094, Kelas 3C)"
description: "Transliterasi dan 5 contoh penggunaan utilitas align-items pada Tailwind CSS"
---

## General
Utilitas `items-*` mengatur perataan item di sepanjang sumbu silang (*cross axis*), yaitu vertikal secara bawaan pada tata letak flex (`flex-row`).

## Attribute
- `items-start`
- `items-center`
- `items-end`
- `items-baseline`
- `items-stretch`

## Example
###  code snipet 1
Rata atas (items-start)
```
<div class="flex items-start h-24"><div>Atas</div></div>
```
###  code snipet 2
Rata tengah vertikal (items-center)
```
<div class="flex items-end h-24"><div>Bawah</div></div>
```
###  code snipet 3
Rata bawah (items-end)
```
<div class="flex items-end h-24"><div>Bawah</div></div>
```
###  code snipet 4
Sejajar garis dasar teks (items-baseline)
```
<div class="flex items-baseline gap-2"><span class="text-sm">Kecil</span><span class="text-3xl">Besar</span></div>
```
###  code snipet 5
Meregang penuh (items-stretch)
```
<div class="flex items-stretch h-32"><div class="bg-blue-200">Penuh</div></div>
```
## Security and Privacy
Tidak berdampak langsung pada kerahasiaan data; perhatikan kontras warna (seperti `bg-blue-200`) agar teks tetap terbaca dengan baik.

## Technical Summary
Memetakan langsung ke properti CSS `align-items` untuk menyelaraskan elemen anak secara vertikal atau berdasarkan garis dasar tipografi (`baseline`).

## Spesifications
- Framework: Tailwind CSS
- Kategori: Layout / Flexbox & Grid Alignment

## Compability
| Utilitas | Tailwind v2 | Tailwind v3 / v4 | Browser CSS Target |
| :--- | :--- | :--- | :--- |
| `items-start`, `items-center`, `items-end` | Didukung | Didukung | Semua browser modern |
| `items-baseline` | Didukung | Didukung | Semua browser modern |
| `items-stretch` | Didukung | Didukung | Semua browser modern |

## Reference
Align Items—Tailwind CSS. (t.t.). Diambil 26 Desember 2026, dari https://tailwindcss.com/docs/align-items
