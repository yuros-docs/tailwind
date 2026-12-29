---
date: 2026-12-28T21:59:00+07:00
title: "Tailwind Ring Width (Outline Focus)"
group: "Tailwind"
sorts: 33
terms: "styling"
owner: Muhamad Rayhan Athallah
description: "Dokumentasi utilitas Ring Width pada Tailwind CSS v2 untuk membuat outline ring berbasis box-shadow, indikator fokus, dan ring inset."
---

## General

Utilitas **Ring Width** pada Tailwind CSS v2 digunakan untuk membuat *outline ring* (cincin garis luar) menggunakan `box-shadow` solid dengan ketebalan tertentu. Berbeda dari `border` yang memengaruhi ukuran kotak tata letak atau `outline` bawaan browser yang sering terpotong oleh *border-radius*, utilitas `ring-{width}` bekerja melalui *custom properties* CSS sehingga dapat dikombinasikan dengan `shadow-*`, warna ring, opasitas, maupun *offset*.

Catatan istilah: pada prompt tertulis *Tailwind Divide Width (Outline Focus)* dengan rujukan utama `v2.tailwindcss.com/docs/ring-width`. Secara teknis, *divide width* (`divide-x-*` / `divide-y-*`) mengatur garis pemisah antar elemen anak, sedangkan dokumentasi `ring-width` membahas *outline ring* dan fokus.

## Attribute

* **Kelas utilitas utama:** `ring-0`, `ring-1`, `ring-2`, `ring` (default `3px`), `ring-4`, `ring-8`.
* **Kelas mode dalam:** `ring-inset` (mengatur `--tw-ring-inset: inset` agar ring dirender di bagian dalam elemen).
* **Properti CSS yang dikontrol:** `box-shadow` berbasis variabel `--tw-ring-inset`, `--tw-ring-offset-width`, dan `--tw-ring-color`.
* **Variant bawaan (Tailwind v2):** `responsive`, `focus-within`, dan `focus` (dapat diperluas pada `variants.ringWidth` di `tailwind.config.js`).
* **Kustomisasi & penonaktifan:** `theme.ringWidth` / `theme.extend.ringWidth` (termasuk kunci `DEFAULT`) serta `corePlugins: { ringWidth: false }`.

## Example

Berikut contoh penerapan utilitas *ring width* pada komponen antarmuka, fokus aksesibilitas, *inset ring*, responsivitas, dan konfigurasi tema.

### code snipet 1

```html
<div class="flex items-center gap-4">
  <button class="ring-0 px-3 py-2 rounded">Ring 0</button>
  <button class="ring-1 px-3 py-2 rounded">Ring 1</button>
  <button class="ring-2 px-3 py-2 rounded">Ring 2</button>
  <button class="ring px-3 py-2 rounded">Ring Default</button>
  <button class="ring-4 px-3 py-2 rounded">Ring 4</button>
  <button class="ring-8 px-3 py-2 rounded">Ring 8</button>
</div>
```

### code snipet 2

```html
<button
  type="button"
  class="px-4 py-2 rounded bg-gray-900 text-white focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2"
>
  Simpan Perubahan
</button>
```

### code snipet 3

```html
<div class="overflow-hidden rounded-lg border border-gray-200">
  <button
    type="button"
    class="w-full px-4 py-3 text-left ring-2 ring-inset ring-blue-500"
  >
    Item dengan Ring Inset
  </button>
</div>
```

### code snipet 4

```html
<div class="p-6 bg-gray-100">
  <button
    type="button"
    class="px-4 py-2 rounded bg-white shadow-md ring-2 md:ring-4 ring-offset-2 ring-offset-gray-100"
  >
    Responsif + Shadow
  </button>
</div>
```

### code snipet 5

```js
// tailwind.config.js (Tailwind CSS v2)
module.exports = {
  theme: {
    extend: {
      ringWidth: {
        DEFAULT: '2px',
        '6': '6px',
        '10': '10px',
      },
    },
  },
  variants: {
    extend: {
      ringWidth: ['hover', 'active'],
    },
  },
}
```

## Compability

| Teknologi / Konteks | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| Tailwind CSS v2.x | Penuh | Menjadi rujukan utama dokumen ini (`ringWidth`, `variants.ringWidth`, `corePlugins.ringWidth`). |
| Tailwind CSS v3.x | Tinggi | Tetap mendukung `ring-*` dan `ring-inset`; konfigurasi memakai *JIT* dan *arbitrary values* (`ring-[6px]`). |
| `shadow-*` (Box Shadow) | Kompatibel | Berkomposisi melalui CSS *custom properties* pada elemen yang sama. |
| `ring-offset-*` | Kompatibel | Menambahkan simulasi jarak *offset* dengan lapisan `box-shadow` tambahan. |
| Browser modern (CSS Variables) | Didukung | Membutuhkan dukungan CSS *custom properties* (`var(--tw-*)`). |

## Reference

* Tailwind Labs. (n.d.). *Ring Width - Tailwind CSS (v2 documentation)*. https://v2.tailwindcss.com/docs/ring-width
