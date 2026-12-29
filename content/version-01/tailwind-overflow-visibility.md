---
date: 2026-12-27
title: Tailwind Overflow dan Visibility
Group: Tailwind
sorts: 7
Terms: Programming
owner: Refa Medina
Description: Dokumentasi 5 Contoh dari Tailwind Overflow dan Visibility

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
###  Contoh 1

<div class="overflow-auto visible h-32 w-64">

</div>

###  Contoh 2

<div class="overflow-hidden invisible h-32">

</div>

###  Contoh 3

<div class="overflow-scroll visible h-32 w-64">

</div>

###  Contoh 4

<div class="overflow-auto visible md:invisible">
 
</div>

###  Contoh 5

<div class="overflow-x-auto overflow-y-hidden visible">

</div>

## Security and Privacy
Penggunaannya perlu diperhatikan agar informasi penting tidak tersembunyi atau sulit diakses.

## Technical Summary
Tailwind CSS Overflow menggunakan utility class untuk mengatur perilaku konten yang melebihi batas container.

Tailwind CSS Visibility menggunakan utility class untuk mengatur visibilitas elemen melalui properti CSS visibility.

## Spesifications
Tailwind CSS v2 menggunakan utility-first CSS framework untuk mengatur Overflow dan Visibility pada elemen HTML.

## Compability
HTML, CSS Web Browser

## Reference
Tailwind Labs. (n.d.). Overflow. Tailwind CSS v2 Documentation. https://v2.tailwindcss.com/docs/overflow
