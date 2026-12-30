---
date: 2026-12-29
title: TAILWIND - Konsep utility first
group: 3
sorts: 3
terms: "Konsep utility first"
owner: SITI NUR HANIFAH
description: "DOKUMENTASI PENGGUNAAN TAILWIND"
---

## General
Tailwind CSS adalah framework CSS dengan pendekatan utility-first: Anda menyusun tampilan web dari class kecil bawaan Tailwind, misalnya flex, p-4, dan text-center.

## Attribute
1. Text: mengatur ukuran, warna, ketebalan, dan perataan teks
2. Background: memberi warna latar pemrograman
3. Margin: mengatur jarak di luar elemen
4. Flexbox: menyusun tata letak yang lentur
5. Display: menentukan cara elemen tampil atau menyembunyikannya

## Example

Conain of example of code

###  code snipet 1
```
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Profile Card - Tailwind CSS</title>

    <!-- Menghubungkan Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
</head>

<body class="bg-gray-100 min-h-screen flex items-center justify-center">

    <!-- Kartu Profil -->
    <div class="bg-white w-80 p-6 rounded-xl shadow-lg text-center">

        <img
            src="https://placehold.co/120x120"
            alt="Foto Profil"
            class="w-28 h-28 rounded-full mx-auto mb-4"
        >

        <h1 class="text-2xl font-bold text-gray-800">
            Hani
        </h1>

        <p class="text-blue-600 font-medium mb-3">
            Mahasiswa
        </p>

        <p class="text-gray-600 text-sm mb-5">
            Saya sedang belajar pemrograman web,
            khususnya HTML, CSS, dan Tailwind CSS.
        </p>

        <button class="bg-blue-600 text-white px-6 py-2 rounded-lg hover:bg-blue-800 transition">
            Lihat Profil
        </button>

    </div>

</body>
</html>
```
###  code snipet 2
```
Menyusun bar navigasi memakai utility Flexbox agar judul ada di sebelah kiri dan daftar menu ada di sebelah kanan.

```html
<nav class="bg-indigo-600 text-white px-6 py-4 rounded-xl shadow-md flex items-center justify-between">
  <div class="font-bold text-lg tracking-wide">Belajar 3C</div>
  <div class="flex items-center space-x-6 text-sm font-medium">
    <a href="#" class="hover:text-indigo-200">Materi</a>
    <a href="#" class="hover:text-indigo-200">Contoh</a>
    <a href="#" class="bg-white text-indigo-600 px-4 py-1.5 rounded-lg font-semibold hover:bg-indigo-50 transition">
      Mulai
    </a>
  </div>
</nav>
```
###  code snipet 3
```
Membuat dua variasi alert (sukses dan peringatan) cukup dengan mengganti utility warna dari `green` ke `yellow`.

```html
<!-- Alert Sukses -->
<div class="bg-green-50 border-l-4 border-green-500 text-green-800 p-4 rounded-r-lg shadow-sm flex items-center justify-between">
  <div>
    <p class="font-bold">Data Berhasil Disimpan</p>
    <p class="text-sm text-green-700">Perubahan profil kamu sudah diperbarui.</p>
  </div>
  <span class="px-2.5 py-0.5 text-xs font-semibold bg-green-200 text-green-900 rounded-full">
    Selesai
  </span>
</div>

<!-- Alert Peringatan -->
<div class="bg-yellow-50 border-l-4 border-yellow-500 text-yellow-800 p-4 rounded-r-lg shadow-sm flex items-center justify-between">
  <div>
    <p class="font-bold">Periksa Kembali Data</p>
    <p class="text-sm text-yellow-700">Masih ada beberapa kolom yang belum dilengkapi.</p>
  </div>
  <span class="px-2.5 py-0.5 text-xs font-semibold bg-yellow-200 text-yellow-900 rounded-full">
    Perhatian
  </span>
</div>
```
###  code snipet 4

Contoh tata letak *mobile-first*: di layar sempit susunannya vertikal, lalu saat lebar layar mencapai `sm` (`>= 640px`) otomatis berubah jadi menyamping horizontal.

```
<div class="py-8 px-8 max-w-sm w-full mx-auto bg-white rounded-xl shadow-md space-y-2 sm:py-4 sm:flex sm:items-center sm:space-y-0 sm:space-x-6">
  <div class="mx-auto sm:mx-0 flex-shrink-0 h-20 w-20 rounded-full bg-pink-500 flex items-center justify-center text-white text-2xl font-bold">
    AN
  </div>
  <div class="text-center space-y-2 sm:text-left">
    <div class="space-y-0.5">
      <p class="text-lg text-black font-semibold">Anifa</p>
      <p class="text-gray-500 font-medium">Mahasiswa Kelas 3C</p>
    </div>
    <button class="px-4 py-1 text-sm text-purple-600 font-semibold rounded-full border border-purple-200 hover:text-white hover:bg-purple-600 hover:border-transparent focus:outline-none focus:ring-2 focus:ring-purple-600 focus:ring-offset-2">
      Hubungi
    </button>
  </div>
</div>
```
###  code snipet 5

Kartu notifikasi dengan ikon, judul, pesan, sudut membulat, dan bayangan tanpa menulis CSS kustom.

```
<div class="p-6 max-w-sm mx-auto bg-white rounded-xl shadow-md flex items-center space-x-4">
  <div class="flex-shrink-0">
    <div class="h-12 w-12 rounded-full bg-indigo-500 flex items-center justify-center text-white font-bold text-lg">
      CC
    </div>
  </div>
  <div>
    <div class="text-xl font-medium text-black">ChitChat</div>
    <p class="text-gray-500">Kamu mendapat pesan baru dari Kelas 3C!</p>
  </div>
</div>
```
## Security and Privacy

Validasi data dari pengguna sebelum Anda memakainya untuk membentuk class CSS, misalnya dengan daftar pilihan yang diizinkan, dan tulis setiap nama class secara utuh

## Technical Summary
Dengan Tailwind CSS, framework CSS yang berdekatan utility-first, Anda mengatur tampilan web lewat utility class langsung di elemen HTML.


## Spesifications

Tailwind CSS memakai CSS untuk gaya dan HTML untuk memasang utility class, menerapkan pendekatan utility-first, memindai file HTML, JavaScript, dan template untuk menemukan class yang Anda pakai, serta memungkinkan Anda mengimpornya dan mengatur tema lewat @theme pada versi 4, menulis nilai kustom , dan membuat desain responsif dengan awalan breakpoint seperti md: dan lg:.

## Compability

Tailwind CSS dapat digunakan bersama berbagai teknologi pengembangan web. Namun, kompatibilitasnya perlu memperhatikan versi lainnya seperti Tailwind CSS, browser, dan teknologi yang digunakan dalam proses pengembangan.

## Reference

list of reference for documentation compilation, Use APA Style of citation
- [Utility-First Fundamentals (Tailwind CSS v2)](https://v2.tailwindcss.com/docs/utility-first)
