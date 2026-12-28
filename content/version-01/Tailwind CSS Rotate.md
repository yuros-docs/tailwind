---
date: 2026-12-28T20:06:00+07:00
title: "Tailwind CSS: Rotate"
group: "Tailwind CSS"
sorts: 151
terms: "programing"
owner: Fakhrul Rozi Armadani
description: "Rangkuman lengkap utilitas Rotate pada Tailwind CSS v2 dalam bahasa Indonesia berdasarkan dokumentasi resmi Tailwind CSS."
---

## General

Utilitas **`Rotate`** pada **Tailwind CSS v2** digunakan untuk memutar elemen berdasarkan sudut derajat tertentu (searah jarum jam dengan nilai positif atau berlawanan arah jarum jam dengan prefiks tanda minus `-`) menggunakan fungsi CSS `rotate()`. Utilitas ini sering digunakan untuk ikon panah (*dropdown*), *badge* miring, serta efek interaktif saat *hover*.

## Attribute

Berikut daftar kelas utilitas **`Rotate`** pada Tailwind CSS v2:

| Class | CSS Properties | Description |
| --- | --- | --- |
| `rotate-0` | `--tw-rotate: 0deg;` | Tidak ada rotasi (posisi normal). |
| `rotate-1` / `-rotate-1` | `--tw-rotate: 1deg;` / `-1deg;` | Memutar elemen sebesar 1° searah/berlawanan arah jarum jam. |
| `rotate-2` / `-rotate-2` | `--tw-rotate: 2deg;` / `-2deg;` | Memutar elemen sebesar 2° searah/berlawanan arah jarum jam. |
| `rotate-3` / `-rotate-3` | `--tw-rotate: 3deg;` / `-3deg;` | Memutar elemen sebesar 3° searah/berlawanan arah jarum jam. |
| `rotate-6` / `-rotate-6` | `--tw-rotate: 6deg;` / `-6deg;` | Memutar elemen sebesar 6° searah/berlawanan arah jarum jam. |
| `rotate-12` / `-rotate-12` | `--tw-rotate: 12deg;` / `-12deg;` | Memutar elemen sebesar 12° searah/berlawanan arah jarum jam. |
| `rotate-45` / `-rotate-45` | `--tw-rotate: 45deg;` / `-45deg;` | Memutar elemen sebesar 45° searah/berlawanan arah jarum jam. |
| `rotate-90` / `-rotate-90` | `--tw-rotate: 90deg;` / `-90deg;` | Memutar elemen sebesar 90° searah/berlawanan arah jarum jam. |
| `rotate-180` / `-rotate-180` | `--tw-rotate: 180deg;` / `-180deg;` | Memutar elemen sebesar 180° (terbalik). |

## Example

Berikut lima contoh sederhana penggunaan utilitas **`Rotate`** pada Tailwind CSS v2:

### code snipet 1

Memutar elemen searah jarum jam sebesar 45° dengan `rotate-45`:

```
<div class="transform rotate-45 bg-blue-500 text-white w-20 h-20 flex items-center justify-center rounded">
  45°
</div>
```

### code snipet 2

Memutar elemen berlawanan arah jarum jam menggunakan prefiks minus (`-rotate-12`):

```
<div class="transform -rotate-12 bg-red-500 text-white p-4 rounded w-36 text-center">
  -12°
</div>
```

### code snipet 3

Memutar elemen 180° (umum untuk ikon panah *accordion* atau *dropdown*):

```
<span class="inline-block transform rotate-180 text-2xl">
  ▼
</span>
```

### code snipet 4

Animasi rotasi halus saat kursor diarahkan ke elemen menggunakan `hover:rotate-12`:

```
<div class="transform transition duration-300 hover:rotate-12 bg-purple-600 text-white p-4 rounded w-40 text-center">
  Hover Saya
</div>
```

### code snipet 5

Mengembalikan posisi lurus pada layar besar menggunakan `md:rotate-0`:

```
<div class="transform rotate-6 md:rotate-0 bg-green-600 text-white p-4 rounded w-48 text-center">
  Miring di ponsel, lurus di desktop
</div>
```

## Security and Privacy

* **Tidak Ada Risiko Keamanan/Privasi Khusus:** Utilitas `rotate` hanya memengaruhi sudut orientasi visual elemen pada browser.

## Technical Summary

* **Wajib Dipasangkan dengan `transform`:** Pada Tailwind CSS v2, kelas `rotate-*` membutuhkan kelas `transform` (atau `transform-gpu`) agar efek rotasi aktif.
* **Titik Poros (*Transform Origin*):** Secara bawaan rotasi berpusat di tengah elemen (`origin-center`); poros dapat diubah dengan utilitas `origin-top-left`, `origin-bottom`, dan sebagainya.

## Spesifications

* **Versi Dokumentasi:** Tailwind CSS v2.x
* **Varian Default (v2):** `responsive`, `hover`, `focus`
* **Properti CSS Inti:** `--tw-rotate`, `transform`

## Compability

| Fitur | Chrome | Edge | Firefox | Safari | Opera |
| --- | --- | --- | ---| --- | ---|
| **CSS `rotate()` (2D)** | 36+ | 12+ | 16+ | 9+ | 23+ |

## Reference

* Tailwind CSS. (n.d.). *Rotate*. Tailwind CSS v2 Documentation. https://v2.tailwindcss.com/docs/rotate
