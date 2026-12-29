---
date: 2026-12-27T09:00:00+07:00
title: "Tailwind Base Styles dan Preflight"
group: "Tailwind"
sorts: 25
terms: "programing"
owner: Wafa Azizah
description: "Penjelasan Preflight, reset CSS bawaan Tailwind CSS v2"
---

## General

Preflight adalah kumpulan gaya dasar untuk proyek Tailwind yang dibuat di atas modern-normalize. Tujuannya mengurangi perbedaan tampilan antarbrowser dan memudahkan pengembang mengikuti sistem desainnya sendiri.

Preflight otomatis dimasukkan ketika CSS memakai `@tailwind base`.

## Attribute

- Margin bawaan heading, paragraf, dan elemen serupa dihapus.
- Ukuran dan ketebalan heading disamakan dengan teks biasa.
- Daftar tidak memakai bullet, nomor, margin, atau padding.
- Gambar dan elemen serupa menjadi `display: block`.
- Gaya border diatur ulang, sehingga class `border` menghasilkan garis solid 1px.
- Tombol diberi outline saat fokus.
- Preflight bisa ditambah lewat `@layer base`, atau dimatikan dengan `preflight: false`.

## Example

Contoh dengan tema perpustakaan.

###  code snipet 1

Heading polos diberi ukuran sendiri.

```html
<h1 class="text-3xl font-bold">Katalog Buku</h1>
```

###  code snipet 2

Memberi jarak antarparagraf.

```html
<p class="mb-4">Koleksi fiksi</p>
<p>Koleksi referensi</p>
```

###  code snipet 3

Menampilkan bullet pada daftar.

```html
<ul class="list-disc list-inside">
  <li>Novel</li>
  <li>Kamus</li>
</ul>
```

###  code snipet 4

Membuat gambar sebaris dengan teks.

```html
<p>Ikon <img class="inline" src="ikon.png" alt="ikon buku"> buku</p>
```

###  code snipet 5

Menambahkan gaya dasar sendiri.

```css
@tailwind base;

@layer base {
  h2 {
    @apply text-xl;
  }
}

@tailwind components;
@tailwind utilities;
```

## Security and Privacy

Preflight hanya mengatur tampilan dan tidak mengumpulkan data pengguna.

## Technical Summary

Daftar tanpa bullet tidak diumumkan sebagai daftar oleh VoiceOver. Jika isinya memang daftar, tambahkan `role="list"`. Gaya border bawaan Preflight juga bisa mengganggu pustaka pihak ketiga seperti Google Maps.

## Spesifications

Materi ini mengacu pada dokumentasi Tailwind CSS versi 2. Perintah `@apply` dan `@layer` diproses saat proses build CSS.

## Compability

| Teknologi | Kesesuaian |
|---|---|
| HTML | Class dipakai langsung pada elemen |
| PostCSS | Memproses `@tailwind`, `@layer`, dan `@apply` |
| React dan Vue | Class dapat dipakai di dalam komponen |

## Reference

- Tailwind CSS. (n.d.). *Preflight*. https://v2.tailwindcss.com/docs/preflight
