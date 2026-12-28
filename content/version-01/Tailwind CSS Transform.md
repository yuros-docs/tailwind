---
date: 2026-12-28T20:06:00+07:00
title: "Tailwind CSS: Transform"
group: "Tailwind CSS"
sorts: 148
terms: "programing"
owner: Fakhrul Rozi Armadani
description: "Rangkuman lengkap utilitas Transform pada Tailwind CSS v2 dalam bahasa Indonesia berdasarkan dokumentasi resmi Tailwind CSS."
---

## General

Utilitas **`Transform`** pada **Tailwind CSS v2** digunakan untuk mengaktifkan atau menonaktifkan transformasi CSS (`scale`, `rotate`, `translate`, dan `skew`) pada sebuah elemen HTML. Pada Tailwind CSS v2, utilitas transformasi lainnya (seperti `scale-105`, `rotate-45`, atau `translate-x-4`) **wajib** dipasangkan dengan kelas `transform` agar properti CSS `transform` aktif. Selain itu, tersedia juga `transform-gpu` untuk memanfaatkan akselerasi perangkat keras (GPU) dan `transform-none` untuk menonaktifkan transformasi.

## Attribute

Berikut daftar kelas utilitas utama pada **`Transform`** di Tailwind CSS v2:

| Class | CSS Properties | Description |
| --- | --- | --- |
| `transform` | `transform: translateX(var(--tw-translate-x)) translateY(var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));` | Mengaktifkan transformasi elemen dengan nilai variabel transformasi Tailwind (default 2D). |
| `transform-gpu` | `transform: translate3d(var(--tw-translate-x), var(--tw-translate-y), 0) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y));` | Mengaktifkan transformasi dengan `translate3d(..., 0)` agar dirender menggunakan GPU (*hardware acceleration*). |
| `transform-none` | `transform: none;` | Menonaktifkan seluruh transformasi pada elemen (sering dipakai pada *breakpoint* responsif atau *state* tertentu). |

## Example

Berikut lima contoh sederhana penggunaan utilitas **`Transform`** pada Tailwind CSS v2:

### code snipet 1

Mengaktifkan transformasi dasar dengan `transform` dan kombinasi `rotate-12`:

```
<div class="transform rotate-12 bg-blue-500 text-white p-4 rounded w-32 text-center">
  Rotated 12°
</div>
```

### code snipet 2

Menggunakan `transform-gpu` untuk performa animasi dan transisi yang lebih mulus:

```
<button class="transform-gpu transition duration-300 hover:scale-105 bg-green-600 text-white px-4 py-2 rounded">
  Hover (GPU)
</button>
```

### code snipet 3

Menonaktifkan transformasi saat layar berukuran medium ke atas dengan `md:transform-none`:

```
<div class="transform rotate-6 md:transform-none bg-purple-500 text-white p-4 rounded w-48">
  Miring di ponsel, lurus di desktop
</div>
```

### code snipet 4

Menggabungkan beberapa utilitas transformasi (`rotate`, `scale`, dan `translate`) dalam satu elemen:

```
<div class="transform rotate-6 scale-110 translate-x-4 bg-indigo-500 text-white p-4 rounded w-40">
  Gabungan Transform
</div>
```

### code snipet 5

Menerapkan transformasi secara bersyarat saat *hover* menggunakan prefiks `hover:`:

```
<div class="transform transition duration-200 hover:-translate-y-1 hover:scale-105 bg-gray-800 text-white p-4 rounded w-48">
  Kartu Interaktif
</div>
```

## Security and Privacy

* **Tidak Ada Risiko Privasi Langsung:** Utilitas `transform` hanya memengaruhi lapisan visual CSS di sisi browser dan tidak memproses data sensitif.
* **Hindari *UI Redressing*:** Penggunaan transformasi ekstrem (seperti memindahkan elemen di luar layar atau menutupi tombol penting) sebaiknya dihindari agar tidak membingungkan pengguna.

## Technical Summary

* **Wajib di Tailwind CSS v2:** Berbeda dengan Tailwind CSS v3+ yang mengaktifkan `transform` secara otomatis saat utilitas `scale`/`rotate`/`translate` dipakai, pada **Tailwind CSS v2** kelas `transform` atau `transform-gpu` harus ditulis secara eksplisit.
* **Mengandalkan CSS Variables:** Utilitas transformasi Tailwind bekerja dengan mengubah nilai variabel `--tw-translate-x`, `--tw-rotate`, `--tw-scale-x`, dan lainnya.

## Spesifications

* **Versi Dokumentasi:** Tailwind CSS v2.x
* **Varian Default (v2):** `responsive`
* **Properti CSS Inti:** `transform`

## Compability

| Fitur | Chrome | Edge | Firefox | Safari | Opera |
| --- | --- |---| --- | --- | --- |
| **CSS `transform` 2D & 3D** | 36+ | 12+ | 16+ | 9+ | 23+ |

## Reference

* Tailwind CSS. (n.d.). *Transform*. Tailwind CSS v2 Documentation. https://v2.tailwindcss.com/docs/transform
