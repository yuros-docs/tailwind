---
date: 2026-12-28T09:00:00+07:00
title: "Tailwind Width, Height, mix-max width dan height"
group: "Tailwind"
sorts: 26 
terms: "programming"
owner: Susilawati
description: "Cara mengatur lebar, tinggi, serta batas min-max elemen menggunakan class utilitas Tailwind CSS"
---

## General
Tailwind CSS v2 menyediakan *utility classes* untuk mengatur ukuran elemen HTML langsung melalui atribut `class`. Materi ini membahas `Width`, `Height`, `Min-Width`, `Max-Width`, `Min-Height`, dan `Max-Height`. Masing-masing digunakan untuk menentukan ukuran atau batas ukuran elemen.

### Width (Lebar)
Class dengan awalan `w-` digunakan untuk menentukan lebar elemen.
- **Lebar tetap:** `w-24` menghasilkan `width: 6rem`, sedangkan `w-px` menghasilkan `width: 1px`.
- **Lebar persentase:** `w-1/2` menghasilkan `width: 50%`, dan `w-full` menghasilkan `width: 100%`.
- **Lebar layar:** `w-screen` menghasilkan `width: 100vw`.
- **Lebar otomatis:** `w-auto` membiarkan browser menghitung lebar elemen.
- **Lebar berdasarkan konten:** `w-min` dan `w-max` menggunakan ukuran intrinsik konten.

**Contoh:**
```html
<div class="w-24">Lebar tetap</div>
<div class="w-1/2">Setengah lebar</div>
<div class="w-full">Lebar penuh</div>
```
Dokumentasi Width juga menjelaskan *responsive width*. Misalnya, `w-full md:w-1/2` berarti lebar penuh pada layar kecil dan setengah lebar mulai breakpoint `md`.

### Height (Tinggi)
Class dengan awalan `h-` digunakan untuk menentukan tinggi elemen.
- `h-24` berarti `height: 6rem`.
- `h-auto` membuat tinggi dihitung otomatis oleh browser.
- `h-full` berarti `height: 100%` dari tinggi elemen induk yang terdefinisi.
- `h-screen` berarti `height: 100vh`, yaitu setinggi viewport.

**Contoh:**
```html
<div class="h-24">Tinggi tetap</div>
<div class="h-screen">Setinggi layar</div>
```
Class responsif juga dapat digunakan, seperti `h-24 md:h-48`, agar tinggi berubah sesuai ukuran layar.

### Min-Width (Lebar Minimum)
`min-w-` menentukan batas lebar terkecil yang diperbolehkan untuk suatu elemen.
- `min-w-0` berarti `min-width: 0`.
- `min-w-full` berarti `min-width: 100%`.
- `min-w-min` menggunakan `min-content`.
- `min-w-max` menggunakan `max-content`.

**Contoh:**
```html
<div class="min-w-0">Lebar minimum nol</div>
```
Class `min-w-0` sering membantu elemen di dalam Flexbox agar dapat mengecil sesuai ruang yang tersedia.

### Max-Width (Lebar Maksimum)
`max-w-` membatasi lebar terbesar elemen. Elemen tetap dapat lebih kecil dari batas tersebut.
- `max-w-md` berarti `max-width: 28rem`.
- `max-w-lg` berarti `max-width: 32rem`.
- `max-w-full` berarti `max-width: 100%`.
- `max-w-prose` digunakan untuk membatasi lebar teks agar nyaman dibaca.
- `max-w-screen-md` berarti `max-width: 768px` pada konfigurasi breakpoint bawaan v2.

**Contoh:**
```html
<div class="w-full max-w-md">Formulir pencarian buku</div>
```
Elemen tersebut dapat memakai lebar ruang yang tersedia, tetapi tidak melebihi `28rem`.

### Min-Height (Tinggi Minimum)
`min-h-` digunakan untuk menetapkan tinggi minimum.
- `min-h-0` berarti `min-height: 0`.
- `min-h-full` berarti `min-height: 100%`.
- `min-h-screen` berarti `min-height: 100vh`.

**Contoh:**
```html
<main class="min-h-screen">Daftar koleksi perpustakaan</main>
```
Area utama setidaknya setinggi viewport, tetapi tetap bisa bertambah tinggi jika kontennya panjang.

### Max-Height (Tinggi Maksimum)
`max-h-` digunakan untuk membatasi tinggi terbesar elemen.
- `max-h-64` berarti `max-height: 16rem`.
- `max-h-full` berarti `max-height: 100%`.
- `max-h-screen` berarti `max-height: 100vh`.

**Contoh:**
```html
<div class="max-h-64 overflow-y-auto">Daftar buku panjang</div>
```
Jika kontennya melebihi batas tinggi, `overflow-y-auto` memungkinkan area tersebut digulir secara vertikal bila diperlukan.

### Responsive dan Customizing
Pada Tailwind CSS v2, awalan breakpoint seperti `sm:`, `md:`, dan `lg:` digunakan untuk menerapkan ukuran pada lebar layar tertentu.

```html
<div class="w-full md:w-1/2 lg:w-1/3">Kartu koleksi</div>
```
Pengembang juga dapat menyesuaikan skala ukuran melalui file `tailwind.config.js`, termasuk `theme.spacing`, `theme.width`, `theme.height`, `theme.minWidth`, `theme.maxWidth`, `theme.minHeight`, dan `theme.maxHeight`. Dokumentasi v2 juga membahas pengaturan *variants* serta cara menonaktifkan utility tertentu.

## Attributes
| Class Tailwind CSS v2 | Properti CSS | Fungsi |
|---|---|---|
| `w-24` | `width: 6rem` | Menentukan lebar tetap. |
| `w-1/2` | `width: 50%` | Menentukan lebar berdasarkan persentase. |
| `w-full` | `width: 100%` | Memenuhi lebar elemen induk. |
| `h-24` | `height: 6rem` | Menentukan tinggi tetap. |
| `h-screen` | `height: 100vh` | Mengikuti tinggi viewport. |
| `min-w-0` | `min-width: 0` | Mengizinkan lebar minimum nol. |
| `max-w-md` | `max-width: 28rem` | Membatasi lebar maksimum. |
| `min-h-screen` | `min-height: 100vh` | Memberi tinggi minimum satu viewport. |
| `max-h-64` | `max-height: 16rem` | Membatasi tinggi maksimum. |

## Example
### Code Snippet 1: Lebar Kartu Buku
```html
<div class="w-64 bg-gray-100 p-4">Kartu Buku</div>
```
**Penjelasan:** `w-64` mengatur lebar kartu buku menjadi `16rem`.

### Code Snippet 2: Tinggi Gambar Buku
```html
<img class="h-48" src="sampul.jpg" alt="Sampul buku">
```
**Penjelasan:** `h-48` mengatur tinggi gambar menjadi `12rem`. File `sampul.jpg` harus tersedia.

### Code Snippet 3: Batas Lebar Formulir
```html
<form class="w-full max-w-md">
  <input class="w-full" type="text" aria-label="Cari buku">
</form>
```
**Penjelasan:** Formulir dapat memenuhi lebar ruang yang tersedia, tetapi dibatasi hingga `28rem`.

### Code Snippet 4: Tinggi Minimum Halaman
```html
<main class="min-h-screen bg-gray-50">Daftar Koleksi</main>
```
**Penjelasan:** `min-h-screen` membuat area utama setidaknya setinggi viewport.

### Code Snippet 5: Lebar Responsif Daftar Buku
```html
<section class="w-full md:w-1/2 max-w-lg">
  Daftar Buku
</section>
```
**Penjelasan:** Lebar penuh digunakan pada layar kecil, lalu setengah pada breakpoint `md` ke atas, dengan batas maksimum `32rem`.

## Security and Privacy
Utility ukuran Tailwind CSS mengatur tampilan, bukan keamanan data. Elemen yang disembunyikan atau diperkecil dengan CSS tetap dapat diakses melalui kode halaman. Karena itu, data pribadi anggota dan kontrol akses harus dilindungi di sisi aplikasi atau server, bukan hanya melalui tampilan.

## Technical Summary
Class `w-` dan `h-` mengatur ukuran elemen. Class `min-w-`, `max-w-`, `min-h-`, dan `max-h-` membatasi ukurannya. Awalan breakpoint seperti `md:` memungkinkan ukuran berubah sesuai lebar layar.

## Spesifications
- Nilai `rem` bergantung pada ukuran font akar dokumen.
- `w-screen` menggunakan `100vw`, sedangkan `h-screen` menggunakan `100vh`.
- Nilai persentase pada tinggi membutuhkan konteks tinggi induk yang sesuai.
- Skala dan breakpoint dapat diubah dalam konfigurasi Tailwind CSS v2.

## Compability
| Teknologi | Keterangan |
|---|---|
| HTML | Utility class dipasang melalui atribut `class` pada elemen HTML. |
| CSS | Class Tailwind menghasilkan properti CSS seperti `width`, `height`, dan `max-width`.

## Reference
Tailwind Labs. (n.d.). *Height*. Retrieved December 28, 2026, from Tailwind CSS v2. https://v2.tailwindcss.com/docs/height

Tailwind Labs. (n.d.). *Max-height*. Retrieved December 28, 2026, from Tailwind CSS v2. https://v2.tailwindcss.com/docs/max-height

Tailwind Labs. (n.d.). *Max-width*. Retrieved December 28, 2026, from Tailwind CSS v2. https://v2.tailwindcss.com/docs/max-width

Tailwind Labs. (n.d.). *Min-height*. Retrieved December 28, 2026, from Tailwind CSS v2. https://v2.tailwindcss.com/docs/min-height

Tailwind Labs. (n.d.). *Min-width*. Retrieved December 28, 2026 from Tailwind CSS v2. https://v2.tailwindcss.com/docs/min-width

Tailwind Labs. (n.d.). *Width*. Retrieved December 28, 2026, from Tailwind CSS v2. https://v2.tailwindcss.com/docs/width
