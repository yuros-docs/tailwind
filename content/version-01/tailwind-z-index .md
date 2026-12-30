---
date: 2026-12-25T09:00:00+07:00
title: "Tailwind Z-Index"
group: "Tailwind"
sorts: 33
terms: "Framework"
owner: Shanaya Maudy Ayunda
description: "Mengatur urutan tumpukan elemen menggunakan utility z-index Tailwind CSS."
---

## General

Z-Index pada Tailwind CSS digunakan untuk mengatur urutan tumpukan elemen ketika beberapa elemen saling menutupi. Elemen dengan urutan tumpukan lebih tinggi biasanya tampil di depan elemen dengan urutan lebih rendah, selama keduanya berada dalam konteks penumpukan (*stacking context*) yang sama.

Tailwind menyediakan utility seperti `z-0`, `z-10`, `z-20`, `z-30`, `z-40`, `z-50`, dan `z-auto`. Contohnya, `z-20` dapat membuat elemen berada di depan elemen dengan `z-10`. Nilai negatif seperti `-z-10` juga dapat digunakan jika skala tersebut tersedia pada konfigurasi proyek.

Z-Index sering dipakai untuk mengatur lapisan menu, modal, notifikasi, gambar, atau teks yang saling bertumpuk. Penggunaan `z-index` biasanya perlu disertai pengaturan posisi seperti `relative` atau `absolute`. Item Flexbox dan Grid juga dapat menggunakan z-index. Nilainya tidak selalu dibandingkan langsung jika elemen berada pada stacking context yang berbeda.

## Attribute

- `z-0`, `z-10`, `z-20`, `z-30`, `z-40`, `z-50`: utility nilai z-index bawaan.
- `z-auto`: menggunakan nilai `z-index: auto`.
- `-z-*`: utility z-index negatif jika tersedia pada konfigurasi.
- `md:z-20`: menerapkan nilai z-index mulai breakpoint medium.
- `relative`, `absolute`, `fixed`: utility posisi yang sering digunakan bersama z-index.

## Example

### 1. Menampilkan Kotak di Depan

Kotak kedua diberi nilai z-index lebih tinggi agar tampil di depan kotak pertama.

**Source Code**

```html
<div class="relative h-44">
  <div class="absolute left-4 top-4 z-10 h-24 w-36 bg-blue-500 p-3 text-white">z-10</div>
  <div class="absolute left-16 top-12 z-20 h-24 w-36 bg-red-500 p-3 text-white">z-20</div>
</div>
```

**Output / Hasil:**

```text
Kotak merah z-20 terlihat di depan kotak biru z-10.
```

**Penjelasan:** Kedua kotak memakai `absolute`. Nilai `z-20` lebih tinggi daripada `z-10`, sehingga kotak merah berada di lapisan depan.

### 2. Menggunakan Beberapa Tingkat Z-Index

Tiga kotak dibuat bertumpuk dengan nilai z-index berbeda.

**Source Code**

```html
<div class="relative h-52">
  <div class="absolute left-4 top-4 z-10 h-28 w-36 bg-blue-500 p-3 text-white">Kotak 1</div>
  <div class="absolute left-12 top-10 z-20 h-28 w-36 bg-green-500 p-3 text-white">Kotak 2</div>
  <div class="absolute left-20 top-16 z-30 h-28 w-36 bg-red-500 p-3 text-white">Kotak 3</div>
</div>
```

**Output / Hasil:**

```text
Kotak merah z-30 berada paling depan, disusul hijau z-20 dan biru z-10.
```

**Penjelasan:** Dalam konteks penumpukan yang sama, angka lebih besar berada di depan angka yang lebih kecil.

### 3. Membuat Teks di Atas Latar

Teks diletakkan di atas latar gradasi dengan bantuan z-index.

**Source Code**

```html
<div class="relative h-48 rounded bg-gradient-to-r from-indigo-700 to-cyan-500">
  <div class="absolute inset-0 z-10 flex items-center justify-center">
    <h1 class="text-3xl font-bold text-white">Koleksi Perpustakaan</h1>
  </div>
</div>
```

**Output / Hasil:**

```text
Tulisan putih terlihat di atas latar gradasi.
```

**Penjelasan:** Kontainer menjadi acuan posisi. Lapisan teks menggunakan `absolute` dan `z-10` agar berada di atas latar.

### 4. Membuat Badge di Atas Kartu

Badge informasi ditempatkan di sudut kartu dan berada di atas kartu.

**Source Code**

```html
<div class="relative mt-4 w-64 rounded-lg border bg-white p-6 shadow">
  <span class="absolute -right-2 -top-3 z-20 rounded-full bg-red-600 px-3 py-1 text-white">Baru</span>
  <h2 class="text-xl font-bold">Buku Pilihan</h2>
  <p class="mt-2 text-gray-600">Rekomendasi bacaan minggu ini.</p>
</div>
```

**Output / Hasil:**

```text
Badge merah bertuliskan Baru muncul di atas sudut kartu.
```

**Penjelasan:** `relative` pada kartu menjadi acuan badge. Badge menggunakan `absolute` dan `z-20` agar tampil di atas isi kartu.

### 5. Mengatur Z-Index secara Responsif

Nilai z-index dapat berubah sesuai ukuran layar.

**Source Code**

```html
<div class="relative h-44">
  <div class="absolute left-4 top-4 z-20 h-24 w-36 bg-blue-500 p-3 text-white">Kotak A</div>
  <div class="absolute left-16 top-12 z-10 h-24 w-36 bg-orange-500 p-3 text-white md:z-30">Kotak B</div>
</div>
```

**Output / Hasil:**

```text
Pada layar kecil kotak A berada di depan. Pada layar medium ke atas, kotak B mendapat z-30 dan berada di depan.
```

**Penjelasan:** `z-10` berlaku sebagai nilai awal kotak B. `md:z-30` menaikkan urutan tumpukannya ketika breakpoint medium aktif.

## Security and Privacy

Penggunaan z-index tidak secara langsung memengaruhi keamanan data. Namun, pengaturan lapisan yang kurang tepat bisa menyebabkan elemen penting tertutup oleh elemen lain. Misalnya, pesan peringatan atau informasi privasi tidak terlihat karena berada di belakang elemen lain.

## Technical Summary

`Z-Index` digunakan untuk mengatur urutan elemen yang saling bertumpuk. Semakin besar nilainya, elemen biasanya akan tampil lebih depan jika berada dalam stacking context yang sama.

## Spesifications

| Spesifikasi | Keterangan |
| --- | --- |
| Properti CSS | `z-index` |
| Kelas bawaan | `z-0`, `z-10`, `z-20`, `z-30`, `z-40`, `z-50`, `z-auto` |
| Responsif | Awalan breakpoint, misalnya `md:z-50` |
| Nilai negatif | Ditambahkan melalui `theme.extend.zIndex` pada v2 |
| Konfigurasi | `tailwind.config.js` |


## Compability

| Teknologi | Dukungan | Keterangan |
| --- | --- | --- |
| Tailwind CSS v2 | Didukung | Acuan dokumentasi ini |
| Tailwind CSS v3 dan v4 | Sebagian berbeda | Contoh gradasi `bg-gradient-to-r` menjadi `bg-linear-to-r` pada v4 |
| HTML | Didukung | Ditulis pada atribut `class` |
| Flexbox dan Grid | Didukung | Dapat dikombinasikan |



## Reference

Z-Index—Tailwind CSS. (n.d.). Retrieved 27 December 2026, from https://tailwindcss.com/docs/z-index 


