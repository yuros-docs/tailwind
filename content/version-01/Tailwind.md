---
date: 2026-12-24T09:00:00+07:00
title: "Tailwind CSS Position (Static, Relative, Absolute, Fixed, Sticky)"
group: "Tailwind CSS Layout"
sorts: 11
terms: "programing"
owner: Alif Aswangga Sasikirana Firas
description: "Dokumentasi transliterasi dan 5 contoh penggunaan utilitas Position pada Tailwind CSS v2 (static, relative, absolute, fixed, sticky)."
---

## General

**Artinya:** Materi ini membahas kelas utilitas *Position* pada **Tailwind CSS v2** yang digunakan untuk mengatur bagaimana sebuah elemen diposisikan di dalam dokumen web (`static`, `relative`, `absolute`, `fixed`, dan `sticky`).

**Untuk apa:** Digunakan saat kamu ingin mengendalikan alur tata letak elemen—baik tetap mengikuti alur normal halaman, digeser terhadap posisi aslinya, ditempatkan di sudut kontainer tertentu, menempel di layar (*viewport*), maupun menempel saat halaman di-*scroll*.

**Fungsinya:**
- `static`: Menempatkan elemen mengikuti alur normal dokumen (nilai *default*). Properti offset (`top`, `right`, `bottom`, `left`) diabaikan.
- `relative`: Menempatkan elemen mengikuti alur normal dokumen, namun dapat digeser menggunakan utilitas offset (`top-*`, `right-*`, `bottom-*`, `left-*`) serta menjadi acuan posisi bagi elemen anak berkelas `absolute`.
- `absolute`: Mengeluarkan elemen dari alur normal dokumen dan memposisikannya terhadap leluhur terdekat yang memiliki posisi selain `static` (biasanya `relative`).
- `fixed`: Mengeluarkan elemen dari alur normal dokumen dan memposisikannya secara tetap relatif terhadap jendela browser (*viewport*), sehingga tidak ikut bergeser saat di-*scroll*.
- `sticky`: Memperlakukan elemen seperti `relative` hingga mencapai ambang batas *scroll* tertentu, lalu berubah menjadi seperti `fixed` di dalam kontainer induknya.

## Attribute

- **Kelas utilitas utama**: `static`, `relative`, `absolute`, `fixed`, `sticky`
- **Properti CSS yang dihasilkan**: `position: static;`, `position: relative;`, `position: absolute;`, `position: fixed;`, `position: sticky;`
- **Utilitas offset pendukung**: `inset-*`, `top-*`, `right-*`, `bottom-*`, `left-*`
- **Utilitas tumpukan (stacking)**: `z-0`, `z-10`, `z-20`, `z-30`, `z-40`, `z-50`, `z-auto`
- **Varian responsif**: Mendukung prefix breakpoint seperti `sm:`, `md:`, `lg:`, `xl:`, `2xl:` (misalnya `md:sticky`).

## Example

### code snipet 1

```html
<div class="relative p-6 bg-gray-100 rounded">
  <p class="static text-gray-800">Elemen dengan posisi static (mengikuti alur normal)</p>
  <div class="static mt-2 p-2 bg-blue-200">
    Offset seperti top/left diabaikan pada posisi static.
  </div>
</div>
```

### code snipet 2

```html
<div class="relative p-8 bg-gray-100 border rounded">
  <p class="text-gray-700">Kontainer dengan posisi relative</p>
  <div class="relative top-2 left-4 mt-2 p-3 bg-green-200 rounded">
    Elemen ini digeser sedikit dari posisi normalnya.
  </div>
</div>
```

### code snipet 3

```html
<div class="relative w-64 p-5 bg-white border rounded shadow">
  <span class="absolute top-2 right-2 px-2 py-1 text-xs font-bold text-white bg-red-500 rounded">
    Baru
  </span>
  <h3 class="font-semibold text-gray-800">Judul Kartu</h3>
  <p class="text-sm text-gray-600 mt-1">Deskripsi singkat konten kartu.</p>
</div>
```

### code snipet 4

```html
<button class="fixed bottom-4 right-4 px-4 py-2 bg-blue-600 text-white font-medium rounded-full shadow-lg">
  Bantuan
</button>
```

### code snipet 5

```html
<div class="h-48 overflow-y-auto border rounded">
  <div class="sticky top-0 bg-indigo-600 text-white px-4 py-2 font-semibold">
    Header Sticky
  </div>
  <div class="p-4 space-y-4">
    <p>Konten baris 1...</p>
    <p>Konten baris 2...</p>
    <p>Konten baris 3...</p>
    <p>Konten baris 4...</p>
    <p>Konten baris 5...</p>
  </div>
</div>
```

## Security and Privacy

- **Risiko *clickjacking* / UI redress**: Penggunaan `fixed` atau `absolute` dengan `z-index` tinggi yang menutupi area sensitif (seperti tombol konfirmasi) berpotensi menyesatkan pengguna jika disalahgunakan atau dimodifikasi oleh skrip berbahaya.
- **Jangan sembunyikan data rahasia dengan posisi**: Memindahkan elemen ke luar layar (misalnya `absolute -left-full`) tidak menghapus data dari DOM; data tetap dapat dibaca melalui *Inspect Element*.
- **Validasi konten pihak ketiga**: Jika merender HTML dari luar (user-generated content), sanitasi kelas CSS agar tidak merusak tata letak atau menutupi navigasi utama aplikasi.

## Technical Summary

Kelas utilitas posisi pada Tailwind CSS v2 secara langsung memetakan setiap kelas ke properti CSS `position` tanpa menambahkan aturan tata letak ekstra. Pada `absolute` dan `fixed`, elemen dilepas dari *normal document flow* sehingga tidak memengaruhi posisi elemen saudara (*siblings*), sedangkan `relative` tetap mempertahankan ruang aslinya di dalam alur dokumen. Untuk `sticky`, browser membutuhkan minimal satu properti offset (seperti `top-0`) dan kontainer induk tidak boleh memiliki `overflow: hidden` yang memutus konteks *scroll*.

## Spesifications

- **Framework / Teknologi**: Tailwind CSS v2.x
- **Kategori Utilitas**: Layout / Positioning
- **Properti CSS Terkait**: `position`, `top`, `right`, `bottom`, `left`, `z-index`
- **Responsivitas**: Mendukung seluruh *responsive variant* bawaan Tailwind CSS (`sm`, `md`, `lg`, `xl`, `2xl`)
- **Dukungan Pseudo-class**: Tidak aktif secara *default* pada varian seperti `hover:`/`focus:` di v2 kecuali diaktifkan manual di `tailwind.config.js`

## Compability

| Browser / Mesin | `static` / `relative` / `absolute` / `fixed` | `sticky` | Catatan |
| :--- | :--- | :--- | :--- |
| Chrome / Edge | Didukung penuh | Didukung penuh | Perilaku konsisten di seluruh versi modern |
| Firefox | Didukung penuh | Didukung penuh | Mendukung `sticky` pada elemen tabel maupun blok |
| Safari | Didukung penuh | Didukung penuh | Pada versi lama mungkin memerlukan `-webkit-sticky` |
| Internet Explorer 11 | Didukung penuh | Tidak didukung | IE11 tidak mendukung `position: sticky` |
| Email Clients | Sangat terbatas | Tidak didukung | Banyak klien email mengabaikan `position` CSS |

## Reference

- Tailwind Labs. (n.d.). *Position - Tailwind CSS v2*. Tailwind CSS Documentation. https://v2.tailwindcss.com/docs/position
- Mozilla Developer Network. (n.d.). *position - CSS: Cascading Style Sheets*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/CSS/position
```
