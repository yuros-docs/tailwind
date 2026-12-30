---
date: 2026-12-24T09:00:00+07:00
title: "configuration"
group: "tailwind"
sorts: 37
terms: "framework css/styling"
owner: Aston Kelana Untara
description: "dokumentasi konfigurasi tailwind"
---

## General

- npx tailwindcss init:
  Membuat file konfigurasi minimal `tailwind.config.js` secara otomatis di
  root proyek. Dapat menerima argumen nama file kustom, flag `-p` (untuk
  membuat `postcss.config.js`), atau flag `--full` (untuk menyertakan seluruh
  konfigurasi default Tailwind).

- theme:
  Mengatur seluruh desain visual situs seperti palet warna (`colors`), font
  (`fontFamily`), ukuran spasi (`spacing`), ukuran border, dan breakpoint.
  Mendukung sub-opsi `extend` untuk menambah nilai tanpa menimpa default.

- variants:
  Mengontrol variant (seperti `hover`, `focus`, `focus-visible`, `disabled`)
  yang dihasilkan untuk setiap core utility plugin.

- plugins:
  Mendaftarkan plugin resmi maupun plugin pihak ketiga/kustom untuk menghasilkan
  utility, komponen, base style, atau variant tambahan.

- presets:
  Menentukan konfigurasi dasar (base configuration) kustom sebagai pengganti
  konfigurasi default Tailwind.

- prefix:
  Menambahkan awalan (prefix) kustom pada seluruh utility class yang dihasilkan
  Tailwind (misalnya `tw-`) untuk mencegah bentrok nama class dengan CSS lain.

- important:
  Mengatur apakah utility Tailwind diberi `!important` (`true`) atau diawali
  selector ID tertentu (misalnya `'#app'`) untuk meningkatkan spesifisitas CSS
  tanpa merusak inline style dari library JavaScript pihak ketiga.

- separator:
  Mengubah karakter pemisah antara prefix variant (seperti `sm`, `hover`) dan
  nama utility. Nilai defaultnya adalah titik dua (`:`).

- variantOrder:
  Menyesuaikan urutan pengurutan (sorting order) ketika mengaktifkan variant
  tambahan menggunakan fitur `extend`.

- corePlugins:
  Mengaktifkan atau menonaktifkan plugin inti (core plugins) bawaan Tailwind
  secara spesifik menggunakan objek (`false`), array (safelist), atau array
  kosong (`[]`) untuk menonaktifkan semuanya.

## Attribute

- purge: Array path template file untuk menghapus CSS yang tidak terpakai saat
  build produksi.
- darkMode: Mengatur mode gelap (`false`, `'media'`, atau `'class'`).
- theme: Objek konfigurasi visual (`colors`, `fontFamily`, `spacing`,
  `borderRadius`, dan `extend`).
- variants: Objek untuk mengatur variant per plugin utility (serta `extend`).
- plugins: Array berisi fungsi/modul plugin yang dimuat via `require(...)`.
- presets: Array berisi konfigurasi dasar kustom.
- prefix: String awalan untuk seluruh class hasil generate Tailwind.
- important: Boolean (`true`/`false`) atau String selector ID (contoh: `'#app'`).
- separator: String pemisah antara variant dan utility (default `':'`).
- variantOrder: Array urutan prioritas variant saat menggunakan `extend`.
- corePlugins: Objek boolean, array daftar plugin (safelist), atau array kosong.

Setiap bagian/atribut di atas bersifat opsional; atribut yang tidak ditulis akan
otomatis menggunakan nilai default Tailwind CSS.

## Example

Snippet 1: Contoh File Konfigurasi Dasar `tailwind.config.js`
```js
// tailwind.config.js
const colors = require('tailwindcss/colors')

module.exports = {
  theme: {
    colors: {
      gray: colors.coolGray,
      blue: colors.lightBlue,
      red: colors.rose,
      pink: colors.fuchsia,
    },
    fontFamily: {
      sans: ['Graphik', 'sans-serif'],
      serif: ['Merriweather', 'serif'],
    },
    extend: {
      spacing: {
        '128': '32rem',
        '144': '36rem',
      },
      borderRadius: {
        '4xl': '2rem',
      }
    }
  },
  variants: {
    extend: {
      borderColor: ['focus-visible'],
      opacity: ['disabled'],
    }
  }
}
```

Snippet 2: Membuat File Konfigurasi dengan Tailwind CLI
```bash
npx tailwindcss init
npx tailwindcss init tailwindcss-config.js
npx tailwindcss init -p
npx tailwindcss init --full
```

Snippet 3: Mendaftarkan Plugin pada `tailwind.config.js`
```js
// tailwind.config.js
module.exports = {
  plugins: [
    require('@tailwindcss/forms'),
    require('@tailwindcss/aspect-ratio'),
    require('@tailwindcss/typography'),
    require('tailwindcss-children'),
  ],
}
```

Snippet 4: Menggunakan Prefix, Important (Selector Strategy), dan Separator
```js
// tailwind.config.js
module.exports = {
  prefix: 'tw-',
  important: '#app',
  separator: '_',
}
```

Snippet 5: Menonaktifkan atau Memilih Core Plugins
```js
// tailwind.config.js
module.exports = {
  corePlugins: {
    float: false,
    objectFit: false,
    objectPosition: false,
  }
}
```

## Security and Privacy

- Tidak Mengelola Data Pengguna: Materi Configuration Tailwind CSS v2 tidak
  membahas privasi pengguna akhir (seperti GDPR, autentikasi, atau enkripsi),
  melainkan fokus pada konfigurasi build-time CSS di sisi pengembang.
- Isolasi & Keamanan Gaya (Style Scoping): Penggunaan opsi `prefix` dan
  `important: '#app'` membantu mengisolasi class Tailwind agar tidak bertabrakan
  dengan CSS pihak ketiga maupun inline style dari library eksternal.
- Catatan Keamanan Konfigurasi:
  1. Saat menggunakan strategi selector pada `important`, pastikan file template
     yang berisi root selector (misal `#app`) masuk ke daftar `purge` agar CSS
     tidak terhapus saat proses build produksi.
  2. Gunakan hanya plugin atau preset dari sumber tepercaya di bagian `plugins`
     dan `presets` karena dieksekusi di lingkungan Node.js saat proses build.

## Technical Summary

- Definisi: Tailwind CSS v2 menggunakan file konfigurasi opsional bernama
  `tailwind.config.js` di root proyek yang berbasis CommonJS (`module.exports`)
  untuk menyesuaikan seluruh sistem desain dan perilaku generasi class CSS.
- Mekanisme Fallback: Semua bagian konfigurasi bersifat opsional. Jika suatu
  opsi tidak ditentukan, Tailwind secara otomatis menggunakan konfigurasi
  default internalnya.
- Kustomisasi Nama File: Jika menggunakan nama file konfigurasi selain
  `tailwind.config.js`, path file tersebut wajib dideklarasikan pada file
  `postcss.config.js` di dalam opsi plugin `tailwindcss: { config: '...' }`.
- Ekstensibilitas: Pengembang dapat memperluas desain tanpa menimpa bawaan
  melalui `theme.extend` dan `variants.extend`, menambahkan fungsi baru lewat
  `plugins`, atau memangkas ukuran CSS dengan menonaktifkan `corePlugins` yang
  tidak digunakan.

## Spesifications

Java threads are governed by the Java Language Specification (JLS Chapter 17), the Java Memory Model (JMM, revised in JSR 133), and the java.lang.Thread / java.util.concurrent APIs—defining how lightweight execution paths are created, scheduled, synchronized, and isolated across hardware architectures

## Compability

| Aspek | Detail | Catatan Kompatibilitas |
| --- | --- | --- |
| Versi Framework | Tailwind CSS v2 (`v2.2.16`) | Beberapa opsi dan perilaku (seperti `variants`, `purge`, `darkMode: false`) berbeda dengan Tailwind CSS v3+ |
| Lingkungan Runtime & Build | Node.js dengan format modul CommonJS (`module.exports` dan `require`) | Terintegrasi dengan PostCSS (`postcss.config.js`) dan Autoprefixer |
| Kompatibilitas Templating | Opsi `separator` | Disediakan khusus untuk bahasa templating seperti Pug yang tidak mendukung karakter khusus (misalnya `:`) pada nama class |
| Kompatibilitas CSS/Library Eksternal | Opsi `prefix` dan `important` (terutama selector strategy seperti `'#app'`) | Kompatibel untuk proyek yang menggabungkan Tailwind dengan CSS lama atau library JavaScript pihak ketiga |

## Reference

Tailwind Labs. (n.d.). *Configuration*. https://v2.tailwindcss.com/docs/configuration
