---
date: 2026-12-27T15:00:00+07:00
title: "Tailwind Overflow dan Visibility"
group: "Tailwind"
sorts: 10 & 14 (Layout)
terms: "programing"
owner: Refa Medina
description: "Dokumentasi 5 contoh Tailwind Overflow dan Visibility"
---

## General
Tailwind CSS Overflow digunakan untuk mengatur bagaimana konten ditampilkan ketika ukurannya melebihi area elemen atau container.

Tailwind CSS Visibility merupakan utility class yang digunakan untuk mengatur apakah suatu elemen ditampilkan atau disembunyikan pada halaman web.

## Attribute
overflow-auto: Menampilkan bilah gulir jika konten melebihi batas elemen.

overflow-hidden: Menyembunyikan konten yang keluar dari batas elemen.

overflow-visible: Menampilkan konten yang keluar dari batas elemen.

overflow-scroll: Menampilkan bilah gulir pada elemen.

overflow-x-auto: Mengatur gulir horizontal jika diperlukan.

overflow-y-auto: Mengatur gulir vertikal jika diperlukan.

overflow-x-hidden: Menyembunyikan konten yang berlebih secara horizontal.

overflow-y-hidden: Menyembunyikan konten yang berlebih secara vertikal.

overflow-x-scroll: Mengatur gulir horizontal secara tetap.

overflow-y-scroll: Mengatur gulir vertikal secara tetap.

visible: Menampilkan elemen pada halaman web.

invisible: Menyembunyikan elemen tanpa menghilangkan ruang tata letaknya.

## Example



###  contoh 1: Scroll Otomatis dan Terlihat

```
<div class="overflow-auto visible h-32 w-64">
</div>
```

###  contoh 2: Potong Konten dan Tersembunyi

```
<div class="overflow-hidden invisible h-32">
</div>
```

###  contoh 3: Scroll Tetap dan Terlihat

```
<div class="overflow-scroll visible h-32 w-64">
 </div>
```

###  contoh 4: Responsif Tersembunyi di Layar Sedang

```
<div class="overflow-auto visible md:invisible">
  </div>
```

###  contoh 5: Scroll Horizontal Saja & Terlihat

```
<div class="overflow-x-auto overflow-y-hidden visible">
</div>
```

## Security and Privacy

Penggunaannya perlu diperhatikan agar informasi penting tidak tersembunyi atau sulit diakses.

## Technical Summary
Tailwind CSS Overflow menggunakan utility class untuk mengatur perilaku konten yang melebihi batas container.

Tailwind CSS Visibility menggunakan utility class untuk mengatur visibilitas elemen melalui properti CSS visibility.


## Spesifications

Tailwind CSS v2 menggunakan utility-first CSS framework untuk mengatur Overflow dan Visibility pada elemen HTML.

## Compability

| Platform | Keterangan |
| :--- | :--- |
| **MariaDB Server** | Mendukung penuh perintah `DELETE` beserta seluruh klausa tambahannya (seperti `RETURNING` mulai versi 10.0.5). |
| **Database Client** | Dapat dijalankan melalui CLI (MariaDB Client) maupun aplikasi GUI (seperti DBeaver, phpMyAdmin, dan HeidiSQL). |

## Reference

Tailwind Labs. (n.d.). Overflow. Tailwind CSS v2 Documentation. [https://v2.tailwindcss.com/docs/overflow](https://v2.tailwindcss.com/docs/overflow)
Tailwind Labs. (n.d.). Visibility. Tailwind CSS v2 Documentation. [https://v2.tailwindcss.com/docs/visibility](https://v2.tailwindcss.com/docs/visibility)
