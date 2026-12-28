---
date: 2026-12-28T20:06:00+07:00
title: "Tailwind CSS: Animation"
group: "Tailwind CSS"
sorts: 147
terms: "programing"
owner: Fakhrul Rozi Armadani
description: "Rangkuman lengkap utilitas Animation pada Tailwind CSS v2 dalam bahasa Indonesia berdasarkan dokumentasi resmi Tailwind CSS."
---

## General

Utilitas **`Animation`** pada **Tailwind CSS v2** menyediakan beberapa animasi CSS siap pakai menggunakan `@keyframes` untuk menarik perhatian pengguna atau menampilkan status proses (seperti indikator *loading*, notifikasi baru, dan efek *skeleton screen*). Seluruh animasi bawaan dapat diterapkan langsung hanya dengan satu kelas utilitas.

## Attribute

Berikut daftar lengkap kelas utilitas bawaan **`Animation`** pada Tailwind CSS v2:

| Class | CSS Properties | Description |
| --- | --- | --- |
| `animate-none` | `animation: none;` | Menonaktifkan seluruh animasi pada elemen. |
| `animate-spin` | `animation: spin 1s linear infinite;` | Memutar elemen 360° secara terus-menerus (umum untuk ikon *loading*). |
| `animate-ping` | `animation: ping 1s cubic-bezier(0, 0, 0.2, 1) infinite;` | Memperbesar dan memudarkan elemen seperti gelombang radar (umum untuk titik notifikasi). |
| `animate-pulse` | `animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;` | Mengatur opasitas elemen agar berkedip lembut (umum untuk *skeleton loader*). |
| `animate-bounce` | `animation: bounce 1s infinite;` | Membuat elemen memantul naik-turun secara berulang (umum untuk penanda gulir ke bawah). |

## Example

Berikut lima contoh sederhana penggunaan utilitas **`Animation`** pada Tailwind CSS v2:

### code snipet 1

Indikator *loading* berputar menggunakan `animate-spin`:

```
<button class="inline-flex items-center px-4 py-2 bg-indigo-600 text-white rounded">
  <span class="animate-spin h-4 w-4 mr-2 border-2 border-white border-t-transparent rounded-full"></span>
  Memproses...
</button>
```

### code snipet 2

Titik notifikasi aktif menggunakan `animate-ping`:

```
<span class="relative inline-flex h-3 w-3">
  <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-green-400 opacity-75"></span>
  <span class="relative inline-flex rounded-full h-3 w-3 bg-green-500"></span>
</span>
```

### code snipet 3

Efek *skeleton loading* kartu menggunakan `animate-pulse`:

```
<div class="animate-pulse flex space-x-4 p-4 border rounded max-w-sm">
  <div class="rounded-full bg-gray-300 h-12 w-12"></div>
  <div class="flex-1 space-y-2 py-1">
    <div class="h-4 bg-gray-300 rounded w-3/4"></div>
    <div class="h-4 bg-gray-300 rounded w-1/2"></div>
  </div>
</div>
```

### code snipet 4

Ikon panah memantul ke bawah menggunakan `animate-bounce`:

```
<div class="animate-bounce text-center text-2xl text-blue-600">
  ↓
</div>
```

### code snipet 5

Menonaktifkan animasi secara aksesibel bagi pengguna yang mengaktifkan preferensi *reduced motion* menggunakan `motion-reduce:animate-none`:

```
<div class="animate-spin motion-reduce:animate-none h-8 w-8 border-4 border-blue-500 border-t-transparent rounded-full"></div>
```

## Security and Privacy

* **Aksesibilitas & Kesehatan Pengguna:** Animasi berulang dapat memicu ketidaknyamanan bagi pengguna dengan sensitivitas gerakan (*vestibular disorders*). Gunakan varian `motion-safe:` atau `motion-reduce:animate-none` agar animasi menghormati pengaturan sistem operasi pengguna.

## Technical Summary

* **Kustomisasi Animasi:** Anda dapat menambahkan `@keyframes` dan kelas animasi baru melalui bagian `theme.extend.keyframes` dan `theme.extend.animation` di file `tailwind.config.js`.
* **Tidak Memerlukan Kelas `transform`:** Berbeda dengan `scale`/`rotate`/`translate`, utilitas `animate-*` berdiri sendiri dan tidak mewajibkan kelas `transform`.

## Spesifications

* **Versi Dokumentasi:** Tailwind CSS v2.x
* **Varian Default (v2):** `responsive` (serta dukungan `motion-safe` dan `motion-reduce` jika diaktifkan di konfigurasi)
* **Properti CSS Inti:** `animation` dan `@keyframes`

## Compability

| Fitur | Chrome | Edge | Firefox | Safari | Opera |
| --- | --- | ---|--- |--- | --- |
| **CSS `animation` & `@keyframes`** | 43+ | 12+ | 16+ | 9+ | 30+ |
| **`prefers-reduced-motion`** | 74+ | 79+ | 63+ | 10.1+ | 61+ |

## Reference

* Tailwind CSS. (n.d.). *Animation*. Tailwind CSS v2 Documentation. https://v2.tailwindcss.com/docs/animation
