---
date: 2026-12-24T09:00:00+07:00.
title: "Tailwind CSS Spacing (Padding and Margin)"
group: "Tailwind"
sorts: 70
terms: "Responsive Design"
owner: Mutia Irzaini Rahma
description: "Penggunaan utility padding dan margin pada Tailwind CSS v2"
---

## General

Spacing pada Tailwind CSS mengatur jarak melalui class utility. Padding (`p`) mengatur ruang di dalam elemen, antara konten dan tepinya. Margin (`m`) mengatur ruang di luar elemen, yaitu jarak dengan elemen lain.

## Attribute

Pola penulisan class: `p{sisi}-{ukuran}` dan `m{sisi}-{ukuran}`.

| Penanda sisi | Padding | Margin |
|---|---|---|
| Semua sisi | `p-4` | `m-4` |
| Kiri dan kanan | `px-4` | `mx-4` |
| Atas dan bawah | `py-4` | `my-4` |
| Atas | `pt-4` | `mt-4` |
| Kanan | `pr-4` | `mr-4` |
| Bawah | `pb-4` | `mb-4` |
| Kiri | `pl-4` | `ml-4` |

| Ukuran | Nilai CSS |
|---|---|
| `0` | 0px |
| `px` | 1px |
| `1` | 0.25rem |
| `2` | 0.5rem |
| `4` | 1rem |
| `8` | 2rem |
| `96` | 24rem |

Khusus margin, tersedia nilai `auto` (misalnya `mx-auto`) dan nilai negatif (misalnya `-mt-4`).

## Example

### code snipet 1

Padding pada semua sisi dan satu sisi.

```html
<div class="p-4 bg-gray-200">Jarak dalam 1rem di semua sisi</div>
<div class="pl-8 bg-gray-300">Jarak dalam 2rem di kiri</div>
```

### code snipet 2

Tombol dengan jarak horizontal dan vertikal berbeda.

```html
<button class="px-6 py-2 bg-blue-500 text-white">Simpan</button>
```

### code snipet 3

Memusatkan kotak secara horizontal.

```html
<div class="w-64 mx-auto mt-8 p-4 border">Kotak di tengah</div>
```

### code snipet 4

Margin negatif untuk menumpuk elemen.

```html
<div class="h-16 bg-blue-200"></div>
<div class="-mt-8 mx-4 p-4 bg-white shadow">Kartu menimpa bagian atas</div>
```

### code snipet 5

Jarak yang berubah sesuai ukuran layar.

```html
<div class="p-2 md:p-8 mb-4 md:mb-10 bg-gray-100">Konten responsif</div>
```

## Security and Privacy

Class spacing hanya mengatur tampilan dan tidak memiliki risiko keamanan secara langsung. Jarak atau margin negatif tidak boleh dijadikan cara menyembunyikan data sensitif karena isinya tetap ada di HTML.

## Technical Summary

- Secara bawaan, padding dan margin hanya menghasilkan varian responsif. Varian `hover` atau `focus` perlu diaktifkan di `tailwind.config.js`.
- Menulis `theme.spacing` langsung akan mengganti skala bawaan. Untuk menambah nilai saja, gunakan `theme.extend.spacing`.

```js
module.exports = {
  theme: { extend: { spacing: { '18': '4.5rem' } } },
}
```

## Spesifications

| Item | Keterangan |
|---|---|
| Framework | Tailwind CSS v2 |
| Satuan utama | rem |
| File konfigurasi | `tailwind.config.js` |
| Breakpoint `md` bawaan | 768px ke atas |

## Compability

| Teknologi | Dapat dipakai? | Catatan |
|---|---|---|
| HTML biasa | Ya | CSS Tailwind harus dimuat |
| React | Ya | gunakan atribut `className` |
| Vue | Ya | gunakan atribut `class` |
| Tailwind v3 | Sebagian besar | class spacing dasar tetap sama, konfigurasi ada perubahan |
| Internet Explorer 11 | Tidak | tidak didukung Tailwind v2 |

## Reference

- Tailwind Labs. (n.d.). *Padding*. Tailwind CSS v2 documentation. Retrieved December 29, 2026, from https://v2.tailwindcss.com/docs/padding
- Tailwind Labs. (n.d.). *Margin*. Tailwind CSS v2 documentation. Retrieved December 29, 2026, from https://v2.tailwindcss.com/docs/margin
