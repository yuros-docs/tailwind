---
date: 2026-12-24T09:00:00+07:00
title: "Tailwind: Background Color, Gradient & Image"
group: "Tahap 6: Tipografi & Warna"
sorts: 7
terms: programing
owner: Selly Chandra Kirana
description: Ringkasan dan contoh utilitas background color, gradient, serta background image di Tailwind CSS v2.
---

## General

Tailwind CSS v2 mengatur latar elemen lewat class `bg-{color}` untuk warna solid, `bg-gradient-to-{dir}` untuk arah gradasi, `from-`/`via-`/`to-` untuk warna titik gradasi, dan `theme.backgroundImage` untuk gambar latar kustom. Semuanya mendukung prefix responsif seperti `md:` maupun state seperti `hover:`.

## Attribute

- `bg-{color}` — warna latar solid dari palet Tailwind v2 (contoh: `bg-blue-500`).
- `bg-none` — menghapus gambar latar atau gradasi (`background-image: none;`).
- `bg-gradient-to-{dir}` — arah gradasi linear: `t`, `tr`, `r`, `br`, `b`, `bl`, `l`, `tl`.
- `from-{color}` / `via-{color}` / `to-{color}` — warna awal, tengah (opsional), dan akhir gradasi.
- `theme.backgroundImage` — mendaftarkan gambar latar kustom di `tailwind.config.js`.

## Example

### code snipet 1 — Background Color

```html
<div class="bg-blue-500 text-white p-4 rounded">
  Latar biru solid.
</div>
```

### code snipet 2 — Background Color Responsif

```html
<div class="bg-gray-200 md:bg-green-500 text-gray-800 md:text-white p-4 rounded">
  Abu-abu di layar kecil, hijau di layar medium ke atas.
</div>
```

### code snipet 3 — Gradient

```html
<div class="bg-gradient-to-r from-purple-500 via-pink-500 to-red-500 text-white p-6 rounded">
  Gradasi dari kiri ke kanan.
</div>
```

### code snipet 4 — Hapus Background Image

```html
<div class="bg-gradient-to-r from-blue-400 to-green-400 md:bg-none p-4 rounded">
  Gradasi hilang di layar medium ke atas.
</div>
```

### code snipet 5 — Custom Background Image

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      backgroundImage: {
        'hero-pattern': "url('/img/hero-pattern.svg')",
      }
    }
  }
}
```

```html
<div class="bg-hero-pattern p-8">
  Elemen dengan gambar latar kustom.
</div>
```

## Security and Privacy

Utilitas warna dan gradasi tidak memproses data pengguna. Jika memakai URL eksternal pada `backgroundImage`, pastikan menggunakan HTTPS dan sumber tepercaya agar aman dari konten berbahaya atau pelacakan pihak ketiga. Pastikan juga kontras warna teks tetap terbaca.

## Technical Summary

`bg-gradient-to-{dir}` menghasilkan `linear-gradient(..., var(--tw-gradient-stops))`, lalu `from-`, `via-`, dan `to-` mengisi variabel CSS tersebut. Secara bawaan, varian yang aktif untuk `backgroundImage` hanya varian responsif; varian lain seperti `hover` atau `focus` perlu diaktifkan manual di `tailwind.config.js`. Fitur ini juga bisa dimatikan lewat `corePlugins: { backgroundImage: false }`.

## Spesifications

- Framework: Tailwind CSS v2
- Properti CSS: `background-color`, `background-image`, `linear-gradient()`, `--tw-gradient-stops`
- Konfigurasi: `tailwind.config.js` (`theme.backgroundImage`, `variants.backgroundImage`, `corePlugins.backgroundImage`)

## Compability

| Teknologi | Dukungan | Catatan |
| --- | --- | --- |
| Chrome | Didukung | Mendukung `linear-gradient` dan CSS variables |
| Edge | Didukung | Mendukung warna, gradasi, dan gambar latar |
| Firefox | Didukung | Mendukung penuh properti latar CSS modern |
| Safari | Didukung | Mendukung penuh |
| Opera | Didukung | Mendukung penuh |
| Tailwind CSS v2 | Bawaan | Varian `hover`/`focus` untuk `backgroundImage` aktif manual di konfigurasi |

## Reference

- Tailwind CSS. (n.d.). *Background color*. https://v2.tailwindcss.com/docs/background-color
- Tailwind CSS. (n.d.). *Background image*. https://v2.tailwindcss.com/docs/background-image
- Tailwind CSS. (n.d.). *Gradient color stops*. https://v2.tailwindcss.com/docs/gradient-color-stops
