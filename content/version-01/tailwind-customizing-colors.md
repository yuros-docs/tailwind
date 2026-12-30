---
date: 2026-12-29T06:30:00+07:00
title: "tailwind: customizing colors"
group: "tailwind CSS v2"
sorts: 1
terms: "framework"
owner: shalwa hilma
description: "mangatur dan menyesuaikan palet warna pada Tailwind CSS v2."
---

## General

Tailwind CSS sudah menyediakan palet warna bawaan yang dapat langsung digunakan dalam sebuah proyek. Namun, apabila proyek membutuhkan warna tertentu, palet tersebut dapat disesuaikan melalui bagian `theme.colors` pada file `tailwind.config.js`.

Ada beberapa cara untuk mengatur palet warna, yaitu menggunakan koleksi warna bawaan Tailwind, membuat warna sendiri, menambahkan warna tanpa menghapus warna bawaan, dan menggunakan nama warna berdasarkan fungsi.

## Attribute

Beberapa bagian yang digunakan dalam kustomisasi palet warna Tailwind CSS v2 antara lain:

| Attribute | Fungsi |
|---|---|
| `theme.colors` | Mengatur palet warna yang digunakan dalam proyek. |
| `tailwindcss/colors` | Mengambil koleksi warna bawaan Tailwind. |
| `theme.extend.colors` | Menambahkan warna baru tanpa menghapus warna bawaan. |
| `DEFAULT` | Menentukan warna utama yang digunakan tanpa akhiran nama class. |
| `primary` | Contoh nama warna berdasarkan fungsi atau peran warna. |
| `secondary` | Contoh nama warna kedua berdasarkan fungsi atau peran warna. |
| `var(--warna-utama)` | Menghubungkan warna Tailwind dengan variabel CSS. |

Tailwind juga menyediakan beberapa kelompok warna, seperti abu-abu, merah, kuning, hijau, biru, ungu, dan merah muda. Nama warna dapat disesuaikan dengan kebutuhan proyek.

## Example

Berikut lima contoh penggunaan kustomisasi palet warna pada Tailwind CSS v2.

### code snipet 1: Menggunakan Warna Bawaan Tailwind

Warna bawaan Tailwind dapat dipilih melalui `tailwindcss/colors`. Warna yang dipilih kemudian dimasukkan ke dalam konfigurasi `theme.colors`.

```js
const colors = require('tailwindcss/colors')

module.exports = {
  theme: {
    colors: {
      transparent: 'transparent',
      current: 'currentColor',
      white: colors.white,
      gray: colors.warmGray,
      green: colors.teal
    }
  }
}
```

**Output:**

```text
Palet warna yang tersedia:
- transparent
- current
- white
- gray
- green
```

Keterangan: Warna `teal` dari koleksi Tailwind digunakan dengan nama `green`. Nama warna dapat ditentukan sendiri melalui konfigurasi.

### code snipet 2: Membuat Warna Sendiri

Warna sendiri dapat dibuat menggunakan objek bertingkat. Nama warna di dalam objek akan menjadi akhiran class yang digunakan.

```js
module.exports = {
  theme: {
    colors: {
      laut: {
        light: '#7dd3e8',
        DEFAULT: '#1596b8',
        dark: '#0b5d73'
      }
    }
  }
}
```

**Output class yang dihasilkan:**

```text
bg-laut-light
bg-laut
bg-laut-dark

text-laut-light
text-laut
text-laut-dark
```

Keterangan:
- `light` menghasilkan warna dengan akhiran `-light`.
- `DEFAULT` digunakan tanpa akhiran nama warna.
- `dark` menghasilkan warna dengan akhiran `-dark`.

Dengan demikian, `DEFAULT` menghasilkan class `bg-laut`, bukan `bg-laut-DEFAULT`.

### code snipet 3: Menambahkan Warna Tanpa Menghapus Warna Bawaan

Untuk menambahkan warna baru tanpa mengganti seluruh palet bawaan Tailwind, gunakan `theme.extend.colors`.

```js
module.exports = {
  theme: {
    extend: {
      colors: {
        'biru-sekolah': '#1f3a68',
        blue: {
          450: '#4d8ff8'
        }
      }
    }
  }
}
```

**Output class yang dihasilkan:**

```text
bg-biru-sekolah
bg-blue-450
bg-blue-400
bg-blue-500
```

Keterangan: Class `bg-biru-sekolah` dan `bg-blue-450` merupakan warna tambahan. Sementara itu, warna bawaan seperti `bg-blue-400` dan `bg-blue-500` tetap tersedia.

### code snipet 4: Mengatur Nama Warna Berdasarkan Fungsi

Tailwind dapat menggunakan nama warna berdasarkan fungsi, seperti `primary` dan `secondary`. Penamaan ini memudahkan pengelolaan warna ketika proyek memiliki beberapa tema.

```js
module.exports = {
  theme: {
    colors: {
      primary: '#1596b8',
      secondary: '#f2a541'
    }
  }
}
```

**Output class yang dihasilkan:**

```text
bg-primary
text-primary

bg-secondary
text-secondary
```

Keterangan: Warna utama menggunakan nama `primary`, sedangkan warna kedua menggunakan nama `secondary`. Karena konfigurasi menggunakan `theme.colors`, palet bawaan digantikan oleh warna yang dituliskan tersebut.

### code snipet 5: Menggunakan Variabel CSS untuk Warna

Warna dapat dihubungkan dengan variabel CSS agar tema lebih mudah diganti. Variabel tersebut didaftarkan pada CSS, kemudian dipanggil melalui konfigurasi Tailwind.

**File tailwind.config.js**

```js
module.exports = {
  theme: {
    colors: {
      primary: 'var(--warna-utama)',
      secondary: 'var(--warna-kedua)'
    }
  }
}
```

**File CSS**

```css
:root {
  --warna-utama: #1596b8;
  --warna-kedua: #f2a541;
}
```

**Contoh penggunaan pada HTML**

```html
<div class="bg-primary text-white">
  Warna utama
</div>

<div class="bg-secondary text-white">
  Warna kedua
</div>
```

**Output:**

```text
Kotak pertama:
Background: #1596b8
Teks: putih

Kotak kedua:
Background: #f2a541
Teks: putih
```

Keterangan: Class `bg-primary` menggunakan warna dari variabel `--warna-utama`, sedangkan `bg-secondary` menggunakan variabel `--warna-kedua`. Warna dari variabel CSS tidak dapat langsung digunakan bersama utility transparansi seperti `bg-opacity-50` tanpa pengaturan tambahan.

## Security and Privacy

Kustomisasi warna pada Tailwind CSS berfokus pada pengaturan tampilan, bukan pengelolaan data pengguna. Namun, terdapat beberapa hal yang perlu diperhatikan:

1. Pengaturan warna sebaiknya dilakukan melalui file konfigurasi proyek agar penggunaan warna lebih terorganisasi.
2. Penggunaan variabel CSS membantu pengelolaan warna ketika proyek memiliki beberapa tema.
3. Penggunaan warna dari variabel CSS memiliki keterbatasan ketika dipadukan dengan utility transparansi seperti `bg-opacity-50`.

## Technical Summary

Tailwind CSS v2 menyediakan beberapa cara untuk mengatur palet warna sesuai kebutuhan proyek.

- `theme.colors` digunakan untuk mengatur atau mengganti palet warna.
- `tailwindcss/colors` digunakan untuk mengambil warna bawaan Tailwind.
- `theme.extend.colors` digunakan untuk menambahkan warna tanpa menghapus warna bawaan.
- `DEFAULT` digunakan untuk menentukan warna tanpa akhiran class.
- `theme()` digunakan untuk memanggil nilai warna berdasarkan jalur konfigurasi.
- Variabel CSS dapat digunakan untuk mengatur warna berdasarkan fungsi, seperti `primary` dan `secondary`.

Warna yang sudah didaftarkan dapat digunakan pada berbagai utility Tailwind, seperti teks, latar belakang, dan border.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Framework | Tailwind CSS |
| Versi materi | Tailwind CSS v2 |
| File konfigurasi | `tailwind.config.js` |
| Pengaturan warna | `theme.colors` |
| Penambahan warna | `theme.extend.colors` |
| Sumber warna bawaan | `tailwindcss/colors` |
| Format warna | Nama warna, kode warna, dan variabel CSS |
| Penamaan warna | Nama warna dan angka atau nama berdasarkan fungsi |
| Rentang warna bawaan | Angka 50 sampai 900, dari paling terang sampai paling gelap |

## Compability

Kustomisasi palet warna dapat digunakan bersama berbagai utility Tailwind CSS yang membutuhkan warna.

| Komponen | Keterangan |
|---|---|
| Background | Menggunakan class seperti `bg-laut` dan `bg-primary`. |
| Text | Menggunakan class seperti `text-laut-light` dan `text-primary`. |
| Border | Warna yang didaftarkan juga dapat digunakan pada utility border. |
| CSS Variables | Dapat dihubungkan dengan warna melalui `var(--nama-variabel)`. |
| Tailwind CSS v2 | Pengaturan warna dilakukan melalui `tailwind.config.js`. |

## Reference

Tailwind CSS. (n.d.). *Customizing colors*. Tailwind CSS v2 Documentation. https://v2.tailwindcss.com/docs/customizing-colors
