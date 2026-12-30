---
date: 2026-12-28T21:00:00+07:00
title: "Display (Block, Inline, Flex, Grid, Hidden)"
group: "TAILWIND"
sorts: 30
terms: "programing"
owner: puja rahma andini
description: "Dokumentasi kelas utilitas display di Tailwind CSS (block, inline, flex, grid, hidden), breakpoint responsif, serta konfigurasi variants dan corePlugins."
---

## General
Display:
Block: digunakan untuk membuat elemen tingkat blok
inline: Gunakan untuk membuat elemen inline.
Flex: Gunakan untuk membuat wadah fleksibel tingkat blok.
Gird: Digunakan untuk membuat kontainer grid.
Hidden: Gunakan untuk mengatur elemen dan menghapusnya dari tata letak halaman (bandingkan dengan dari dokumentasi visibilitas).

## Attribute
Dokumentasi ini disusun pada tingkat dasar hingga menengah dengan fokus pada pemanfaatan *utility-first CSS* untuk tata letak elemen di Tailwind CSS. Cakupan materinya mencakup kelas `display` inti, *flow control*, responsivitas *breakpoint*, serta penyesuaian konfigurasi melalui 5 contoh kode acuan.

## Example
### cotoh 1: Mengubah elemen `span` menjadi blok vertikal menggunakan `block`.
```html
<div class="space-y-4 ...">
  <span class="block ...">1</span>
  <span class="block ...">2</span>
  <span class="block ...">3</span>
</div>
```
### contoh 2 Membuat kontainer fleksibel dan grid dengan utilitas flex serta grid.
```<div class="flex space-x-4 ...">
  <div class="flex-1 ...">1</div>
  <div class="flex-1 ...">2</div>
  <div class="flex-1 ...">3</div>
</div>
<div class="grid gap-4 grid-cols-3">
  <!-- ... -->
</div>
```
### Contoh 3: contents sebagai wadah phantom di dalam susunan flex
```<div class="flex ...">
  <div class="flex-1 ...">1</div>
  <div class="contents">
    <div class="flex-1 ...">2</div>
    <div class="flex-1 ...">3</div>
  </div>
  <div class="flex-1 ...">4</div>
</div>
```
### contoh 4: Menghapus elemen dari tata letak dengan hidden dan mengubah tipe tampilan pada breakpoint md.
```<div class="flex ...">
  <div class="hidden ...">1</div>
  <div>2</div>
  <div>3</div>
</div>
<div class="flex md:inline-flex ...">
  <!-- ... -->
</div>
```
### Contoh 5: Konfigurasi variants dan penonaktifan utilitas display pada tailwind.config.js.
```// tailwind.config.js
module.exports = {
  variants: {
    extend: {
      display: ['hover', 'focus'],
    }
  },
  corePlugins: {
    display: false,
  }
}
```
## Security and Privacy
Kelas utilitas display bekerja murni di sisi presentasi sehingga tidak memproses data sensitif secara langsung. Namun menyembunyikan informasi menggunakan hidden (display: none) bukan mekanisme otorisasi atau keamanan—data sensitif tetap dapat terbaca pada respons HTML atau DOM inspector jika tidak difilter di sisi server.

## Technical Summary
menerjemahkan nama kelas menjadi aturan display standar saat fase build CSS, memengaruhi pembuatan formatting context (block, flex, grid, table) dan box tree peramban, sementara contents menghilangkan kotak pembungkus elemen induk dari pohon tata letak visual.

## Spesifications
Mengacu pada kelas utilitas display Tailwind CSS (block, inline-block, inline, flex, inline-flex, grid, inline-grid, flow-root, contents, table*, list-item, hidden) beserta prefiks breakpoint dan berkas konfigurasi tailwind.config.js.

## Compability

| Lingkungan / Versi | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Tailwind CSS v3.x | Didukung penuh | Utilitas *display* / *layout* standar tersedia |
| Tailwind CSS v4.x | Didukung penuh | Pastikan konfigurasi *content* / CSS *import* sesuai versi |
| Browser Modern (Chromium, Firefox, Safari) | Didukung penuh | Bergantung pada *autoprefixer* / *build* CSS yang dipakai |

## Reference
Tailwind Labs. (n.d.). Display. Tailwind CSS Documentation.
