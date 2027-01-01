---
date: 2026-12-29T09:00:00+07:00
title: "Text Alignment, Decoration, & Transform"
group: "Tailwind"
sorts: 1
terms: "framework/styling"
owner: Dimas Adikara Syamsuddin
description: "Penjelasan dan contoh dari Tailwind."
---

## General

Dalam pengembangan antarmuka web menggunakan **Tailwind CSS**, pengelolaan tampilan teks tidak hanya terbatas pada ukuran dan warna, tetapi juga mencakup tata letak serta gaya penulisan hurufnya. Tiga utilitas tipografi penting yang sering digunakan secara bersamaan adalah **Text Alignment**, **Text Decoration**, dan **Text Transform**.

* **Text Alignment (`text-*`):** Utilitas untuk mengatur perataan teks di dalam sebuah elemen blok, seperti rata kiri, rata tengah, rata kanan, maupun rata kiri-kanan (*justify*).
* **Text Decoration:** Utilitas untuk menambahkan atau menghapus dekorasi garis pada teks, seperti garis bawah (*underline*) untuk tautan atau garis coret (*line-through*) untuk harga diskon.
* **Text Transform:** Utilitas untuk mengubah format kapitalisasi huruf secara visual melalui CSS tanpa perlu mengubah teks aslinya di dalam HTML (misalnya mengubah seluruh teks menjadi huruf kapital atau huruf kecil).

## Attribute

Berikut adalah daftar kelas utilitas bawaan pada Tailwind CSS v2 untuk ketiga kategori tersebut:

* **Text Alignment:**
  * `text-left` (`text-align: left;`) — Meratakan teks ke sisi kiri.
  * `text-center` (`text-align: center;`) — Meratakan teks ke tengah.
  * `text-right` (`text-align: right;`) — Meratakan teks ke sisi kanan.
  * `text-justify` (`text-align: justify;`) — Meratakan teks pada sisi kiri dan kanan secara sejajar.
* **Text Decoration:**
  * `underline` (`text-decoration: underline;`) — Menambahkan garis di bawah teks.
  * `line-through` (`text-decoration: line-through;`) — Menambahkan garis melintang (coret) di tengah teks.
  * `no-underline` (`text-decoration: none;`) — Menghapus seluruh dekorasi garis pada teks.
* **Text Transform:**
  * `uppercase` (`text-transform: uppercase;`) — Mengubah semua huruf menjadi kapital.
  * `lowercase` (`text-transform: lowercase;`) — Mengubah semua huruf menjadi huruf kecil.
  * `capitalize` (`text-transform: capitalize;`) — Mengubah huruf pertama setiap kata menjadi kapital.
  * `normal-case` (`text-transform: none;`) — Mengembalikan teks ke format kapitalisasi aslinya.

## Example

Berikut adalah lima contoh implementasi sederhana dari utilitas *Text Alignment*, *Text Decoration*, dan *Text Transform* pada Tailwind CSS.

### code snipet 1

**Mengatur Perataan Teks (*Text Alignment*)**

```html
<p class="text-left">Teks ini rata kiri.</p>
<p class="text-center">Teks ini rata tengah.</p>
<p class="text-right">Teks ini rata kanan.</p>
<p class="text-justify">
  Teks paragraf ini menggunakan rata kiri-kanan (justify) agar tepi kiri dan kanannya tampak rapi.
</p>
```

### code snipet 2

**Mengatur Dekorasi Garis (*Text Decoration*)**

```html
<a href="#" class="underline text-blue-600">Tautan dengan garis bawah</a>

<p>
  Harga lama: <span class="line-through text-gray-500">Rp100.000</span>
  <span class="font-bold text-red-600">Rp75.000</span>
</p>

<a href="#" class="no-underline text-green-600">Tautan tanpa garis bawah</a>
```

### code snipet 3

**Mengatur Kapitalisasi Huruf (*Text Transform*)**

```html
<p class="uppercase">semua huruf menjadi kapital</p>
<p class="lowercase">SEMUA HURUF MENJADI KECIL</p>
<p class="capitalize">huruf pertama setiap kata menjadi kapital</p>
<p class="normal-case">Format Teks Tetap Seperti Aslinya</p>
```

### code snipet 4

**Penerapan Responsif dan Efek *Hover***

```html
<div class="text-left md:text-center">
  <h2 class="uppercase font-bold">Pengumuman Penting</h2>
  <a href="#" class="no-underline hover:underline text-blue-500">
    Baca selengkapnya
  </a>
</div>
```

### code snipet 5

**Menonaktifkan atau Mengatur Varian di `tailwind.config.js`**

```javascript
// tailwind.config.js
module.exports = {
  variants: {
    extend: {
      textAlign: ['hover', 'focus'],
      textDecoration: ['active'],
    }
  },
  corePlugins: {
    // Contoh jika ingin menonaktifkan utilitas textAlign
    // textAlign: false,
  }
}
```

## Security and Privacy

Utilitas *Text Alignment*, *Text Decoration*, dan *Text Transform* bekerja sepenuhnya di sisi klien (*client-side styling*) menggunakan CSS standar, sehingga tidak memproses data sensitif maupun membuka celah keamanan jaringan. Meski demikian, ada beberapa hal terkait aksesibilitas dan pengalaman pengguna yang perlu diperhatikan:

* **Kejelasan Tautan (*Link Accessibility*):** Jika menghapus garis bawah tautan dengan `no-underline`, pastikan tautan tetap mudah dibedakan dari teks biasa (misalnya dengan warna kontras dan efek `hover:underline`) agar tidak membingungkan pengguna.
* **Keterbacaan `text-justify`:** Hindari penggunaan `text-justify` pada kolom yang sangat sempit (seperti layar ponsel kecil) karena dapat menciptakan celah spasi yang terlalu lebar antar kata (*rivers of white*) sehingga menyulitkan pengguna dengan disleksia.
* **Pemrosesan Data Form:** Ingat bahwa `uppercase` atau `lowercase` hanya mengubah tampilan visual di browser, bukan nilai data sebenarnya yang dikirim ke server. Validasi dan normalisasi teks tetap harus dilakukan di sisi *backend*.

## Technical Summary

Secara teknis, Tailwind CSS menerjemahkan kelas utilitas ini langsung menjadi properti CSS standar (`text-align`, `text-decoration`, dan `text-transform`) saat proses kompilasi:

1. **Varian Bawaan (Tailwind v2):** Secara default, `textAlign` hanya menghasilkan varian `responsive`, sedangkan `textDecoration` menghasilkan varian `responsive`, `group-hover`, `focus-within`, `hover`, dan `focus`.
2. **Modularitas Core Plugins:** Pengembang dapat menonaktifkan masing-masing utilitas (seperti `textAlign: false`, `textDecoration: false`, atau `textTransform: false`) pada bagian `corePlugins` di `tailwind.config.js` apabila tidak digunakan dalam proyek.
3. **Efisiensi Berkas Akhir:** Dengan fitur *PurgeCSS* pada mode produksi, hanya kelas yang benar-benar ditulis di dalam kode sumber yang akan disertakan ke dalam berkas CSS akhir.

## Spesifications

* **Kategori Teknologi:** Kerangka Kerja CSS Berbasis Utilitas (*Utility-First CSS Framework*).
* **Versi Referensi:** Tailwind CSS v2.x.
* **Properti CSS Terkait:** `text-align`, `text-decoration`, dan `text-transform`.
* **Konfigurasi:** Dikelola melalui properti `variants` dan `corePlugins` pada berkas `tailwind.config.js`.

## Compability

Tabel berikut merangkum kompatibilitas properti CSS hasil kompilasi utilitas *Text Alignment*, *Text Decoration*, dan *Text Transform* pada berbagai browser dan teknologi web:

| Platform / Teknologi | `text-align` | `text-decoration` | `text-transform` | Keterangan |
| :--- | :--- | :--- | :--- | :--- |
| **Google Chrome / Edge** | Penuh | Penuh | Penuh | Mendukung seluruh nilai standar CSS tipografi. |
| **Mozilla Firefox** | Penuh | Penuh | Penuh | Render konsisten di versi desktop maupun mobile. |
| **Apple Safari (macOS & iOS)** | Penuh | Penuh | Penuh | Mendukung penuh seluruh properti tanpa perlu *vendor prefix*. |
| **React / Vue / Angular** | Penuh | Penuh | Penuh | Langsung dapat diterapkan pada atribut `class` atau `className`. |
| **Tailwind CSS v3 / v4** | Penuh | Penuh | Penuh | Seluruh nama kelas utilitas tetap kompatibel di versi terbaru. |

## Reference

- Tailwind Labs. (2026). *Text Alignment - Tailwind CSS v2*. Tailwind CSS Documentation. https://v2.tailwindcss.com/docs/text-align
