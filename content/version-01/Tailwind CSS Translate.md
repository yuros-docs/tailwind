---
date: 2026-12-28T20:06:00+07:00
title: "Tailwind CSS: Translate"
group: "Tailwind CSS"
sorts: 152
terms: "programing"
owner: Fakhrul Rozi Armadani
description: "Rangkuman lengkap utilitas Translate pada Tailwind CSS v2 dalam bahasa Indonesia berdasarkan dokumentasi resmi Tailwind CSS."
---

## General

Utilitas **`Translate`** pada **Tailwind CSS v2** digunakan untuk menggeser posisi elemen secara horizontal (sumbu X) maupun vertikal (sumbu Y) tanpa mengubah alur tata letak (*document flow*) elemen lain di sekitarnya. Utilitas ini mendukung nilai jarak tetap (skala `spacing` Tailwind), nilai pecahan persentase (`1/2`, `full`), serta nilai negatif menggunakan prefiks `-`.

## Attribute

Berikut daftar kelompok kelas utilitas **`Translate`** pada Tailwind CSS v2:

| Class | CSS Properties | Description |
| --- | --- | --- |
| `translate-x-{amount}` | `--tw-translate-x: {amount};` | Menggeser elemen ke kanan sebesar nilai `{amount}` (contoh: `translate-x-4`, `translate-x-1/2`, `translate-x-full`). |
| `-translate-x-{amount}` | `--tw-translate-x: -{amount};` | Menggeser elemen ke kiri sebesar nilai `{amount}`. |
| `translate-y-{amount}` | `--tw-translate-y: {amount};` | Menggeser elemen ke bawah sebesar nilai `{amount}`. |
| `-translate-y-{amount}` | `--tw-translate-y: -{amount};` | Menggeser elemen ke atas sebesar nilai `{amount}`. |

*(Nilai `{amount}` mengikuti skala `spacing` Tailwind seperti `0`, `px`, `0.5`, `1`, `2`, `4`, `8`, `12`, hingga `96`, serta pecahan `1/2`, `1/3`, `2/3`, `1/4`, `3/4`, dan `full`.)*

## Example

Berikut lima contoh sederhana penggunaan utilitas **`Translate`** pada Tailwind CSS v2:

### code snipet 1

Menggeser elemen ke kanan menggunakan `translate-x-8`:

```
<div class="transform translate-x-8 bg-blue-500 text-white p-4 rounded w-40">
  Geser Kanan
</div>
```

### code snipet 2

Menggeser elemen ke atas menggunakan nilai negatif `-translate-y-4`:

```
<div class="transform -translate-y-4 bg-green-600 text-white p-4 rounded w-40">
  Geser Atas
</div>
```

### code snipet 3

Efek kartu sedikit terangkat saat kursor diarahkan (`hover:-translate-y-2`):

```
<div class="transform transition duration-300 hover:-translate-y-2 bg-white border shadow p-4 rounded w-48">
  Kartu Terangkat
</div>
```

### code snipet 4

Memusatkan elemen absolut tepat di tengah menggunakan `-translate-x-1/2` dan `-translate-y-1/2`:

```
<div class="relative h-40 bg-gray-200">
  <div class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 bg-indigo-600 text-white px-4 py-2 rounded">
    Tepat di Tengah
  </div>
</div>
```

### code snipet 5

Menggeser elemen penuh sebesar 100% lebarnya sendiri dengan `translate-x-full` (umum untuk *sidebar*/*drawer* tersembunyi):

```
<div class="transform translate-x-full md:translate-x-0 bg-gray-800 text-white p-4 rounded w-48">
  Menu Geser
</div>
```

## Security and Privacy

* **Tidak Ada Risiko Keamanan/Privasi Langsung:** `translate` hanya memindahkan posisi visual elemen di layar. Hindari menggunakan `translate-x-full` untuk menyembunyikan data rahasia karena elemen tetap ada di DOM dan mudah dibaca pengguna.

## Technical Summary

* **Wajib Dipasangkan dengan `transform`:** Pada Tailwind CSS v2, tambahkan kelas `transform` (atau `transform-gpu`) agar kelas `translate-x-*` dan `translate-y-*` berfungsi.
* **Lebih Ringan dari `top`/`left`:** Menganimasikan posisi dengan `translate` jauh lebih mulus daripada mengubah `margin`, `top`, atau `left` karena tidak memicu *layout reflow*.

## Spesifications

* **Versi Dokumentasi:** Tailwind CSS v2.x
* **Varian Default (v2):** `responsive`, `hover`, `focus`
* **Properti CSS Inti:** `--tw-translate-x`, `--tw-translate-y`, `transform`

## Compability

| Fitur | Chrome | Edge | Firefox | Safari | Opera |
| --- | --- | --- | --- | --- | --- |
| **CSS `translateX()` / `translateY()`** | 36+ | 12+ | 16+ | 9+ | 23+ |

## Reference

* Tailwind CSS. (n.d.). *Translate*. Tailwind CSS v2 Documentation. https://v2.tailwindcss.com/docs/translate
