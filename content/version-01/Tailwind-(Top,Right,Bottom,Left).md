---
date: 2026-12-24T09:00:00+07:00
title: "Tailwind (Top,Right,Bottom, dan Left)"
group: "Tailwind"
sorts: 31
terms: "framework"
owner: Shanaya Maudy Ayunda
description: "Mengatur posisi elemen menggunakan utility Tailwind CSS"
---

## General

Tailwind CSS menyediakan utility class untuk mengatur posisi elemen melalui sisi atas (*top*), kanan (*right*), bawah (*bottom*), dan kiri (*left*). Utility ini digunakan pada elemen yang sudah memiliki pengaturan posisi, misalnya `absolute`, `relative`, atau `fixed`. Jadi, class `top-0` saja tidak otomatis memindahkan elemen jika jenis posisinya belum sesuai.

Class `top-0`, `right-0`, `bottom-0`, dan `left-0` mengatur jarak elemen dari sisi acuan. Class `inset-0` mengatur keempat sisi sekaligus. Tailwind juga menyediakan nilai jarak lain, seperti `top-4` atau `left-6`, serta nilai negatif seperti `-top-4` untuk menggeser elemen ke arah luar.

Pengaturan posisi dapat dibuat responsif dengan menambahkan awalan breakpoint, misalnya `md:top-4`. Artinya, aturan tersebut mulai digunakan pada ukuran layar medium dan lebih besar. Skala jarak dan utility juga dapat disesuaikan melalui konfigurasi proyek.

## Attribute

- `relative`: membuat elemen menjadi acuan posisi bagi elemen anak yang memakai `absolute`.
- `absolute`: menempatkan elemen berdasarkan elemen acuan terdekat yang memiliki pengaturan posisi.
- `fixed`: menempatkan elemen berdasarkan viewport.
- `top-*`, `right-*`, `bottom-*`, `left-*`: mengatur jarak dari sisi yang dipilih.
- `inset-*`: mengatur beberapa sisi sekaligus.
- `md:`, `lg:`: breakpoint untuk pengaturan responsif.

## Example

### 1. Menempatkan Kotak di Kiri Atas

Contoh ini menaruh kotak di sudut kiri atas area induk.

**Source Code**

```html
<div class="relative h-40 bg-gray-200">
  <div class="absolute top-0 left-0 bg-blue-600 p-4 text-white">
    Kotak kiri atas
  </div>
</div>
```

**Output / Hasil:**

```text
Kotak biru tampil di sudut kiri atas area abu-abu.
```

**Penjelasan:** Elemen induk memakai `relative` sebagai acuan. Elemen anak memakai `absolute`, lalu `top-0` dan `left-0` menempelkannya ke sisi atas dan kiri.

### 2. Membuat Elemen Memenuhi Area Induk

Contoh ini menggunakan `inset-0` agar elemen mengisi area induk.

**Source Code**

```html
<div class="relative h-40 w-72 bg-gray-200">
  <div class="absolute inset-0 flex items-center justify-center bg-green-600 text-white">
    Memenuhi area
  </div>
</div>
```

**Output / Hasil:**

```text
Kotak hijau memenuhi seluruh area abu-abu.
```

**Penjelasan:** `inset-0` memberi nilai 0 pada top, right, bottom, dan left. Elemen mengisi area yang tersedia.

### 3. Mengatur Jarak dari Kanan dan Bawah

Contoh ini menempatkan label di sudut kanan bawah.

**Source Code**

```html
<div class="relative h-40 bg-gray-200">
  <div class="absolute bottom-3 right-4 bg-purple-600 p-3 text-white">
    Informasi
  </div>
</div>
```

**Output / Hasil:**

```text
Label ungu berada dekat sudut kanan bawah.
```

**Penjelasan:** `bottom-3` mengatur jarak dari bawah, sedangkan `right-4` mengatur jarak dari kanan. Angka menunjukkan skala jarak Tailwind.

### 4. Menggeser Elemen dengan Nilai Negatif

Contoh ini membuat label sedikit keluar dari batas atas kotak induk.

**Source Code**

```html
<div class="relative mt-8 h-36 border-2 border-gray-400 bg-gray-100">
  <span class="absolute -top-4 left-4 bg-red-600 px-3 py-2 text-white">
    Label
  </span>
</div>
```

**Output / Hasil:**

```text
Label merah terlihat sedikit di atas batas kotak induk.
```

**Penjelasan:** `-top-4` adalah nilai negatif yang menggeser elemen ke arah atas melewati batas acuan.

### 5. Mengubah Posisi pada Layar Medium

Contoh ini mengubah posisi kotak ketika ukuran layar mencapai breakpoint medium.

**Source Code**

```html
<div class="relative h-48 bg-gray-200">
  <div class="absolute top-0 left-0 bg-blue-600 p-3 text-white md:top-8 md:left-12">
    Kotak responsif
  </div>
</div>
```

**Output / Hasil:**

```text
Pada layar kecil kotak berada di kiri atas. Pada layar medium ke atas, kotak bergeser ke bawah dan kanan.
```

**Penjelasan:** `top-0 left-0` menjadi posisi awal. `md:top-8 md:left-12` mengganti jarak saat breakpoint `md` aktif.

## Security and Privacy

Pengaturan posisi seperti `top`, `right`, `bottom`, dan `left` tidak berhubungan langsung dengan keamanan data pengguna. Namun, posisi elemen tetap perlu diperhatikan agar tidak menutupi informasi penting, seperti pemberitahuan atau tombol yang harus digunakan pengguna.

## Technical Summary

Materi ini membahas cara mengatur posisi elemen menggunakan utility class Tailwind CSS. Pengaturan ini bisa membantu menempatkan elemen sesuai kebutuhan tampilan halaman.

## Compability

Utility ini digunakan bersama HTML dan Tailwind CSS. Pengaturan posisi juga dapat dikombinasikan dengan Flexbox, Grid, dan utility responsive Tailwind agar tampilan bisa menyesuaikan ukuran layar.


## Reference
Top / Right / Bottom / Left—Tailwind CSS. (n.d.). Retrieved 28 December 2026, from https://tailwindcss.com/docs/top-right-bottom-left 


