---
tanggal: 27 Desember 2026
judul: TAILWIND Space Between (Jarak Otomatis Antar Elemen Anak) 
kelompok: ""
jenis: 7
ketentuan: pemograman
pemilik: Raisha Robiatus Sholihah
keterangan: Penjelasan TAILWIND Space Between (Jarak Otomatis Antar Elemen Anak) beserta contoh kode
---

#### General ####

Space Between adalah kumpulan utility class pada Tailwind CSS (`space-x-*` dan `space-y-*`) untuk mengatur jarak antar elemen anak secara otomatis secara horizontal maupun vertikal. Cukup dipasang pada elemen induk (*parent*), sehingga tidak perlu memberi margin satu per satu pada setiap anak sangat cocok untuk susunan satu arah seperti menu navigasi, deretan tombol, formulir, dan tumpukan kartu.

#### Attribute ####

Atribut utama dan modifier dokumentasi untuk Space Between pada Tailwind CSS meliputi:
* **Horizontal:** `space-x-{ukuran}`, `space-x-px`, `-space-x-{ukuran}`, `-space-x-px`, `space-x-()`, `space-x-[]`, dan `space-x-reverse` (mengatur jarak kiri–kanan serta arah margin saat urutan dibalik).
* **Vertikal:** `space-y-{ukuran}`, `space-y-px`, `-space-y-{ukuran}`, `-space-y-px`, `space-y-()`, `space-y-[]`, dan `space-y-reverse` (mengatur jarak atas–bawah serta arah margin saat urutan dibalik).
* **Varian responsif & state:** seperti `md:space-x-8`, `md:space-y-0`, atau `hover:space-x-8` (pada Tailwind v3+ varian state aktif bawaan, sedangkan pada v2 perlu `variants.extend.space`).

#### Example ####

##### code snipet 1 #####

```
html
<nav class="flex space-x-6">
  <a href="#">Beranda</a>
  <a href="#">Profil</a>
  <a href="#">Kontak</a>
</nav>
```

##### code snipet 2 #####
```
<form class="space-y-4">
  <input type="text" placeholder="Nama pengguna" class="block border p-2">
  <input type="password" placeholder="Kata sandi" class="block border p-2">
  <button class="bg-blue-500 text-white px-4 py-2">Masuk</button>
</form>
```

##### code snipet 3 #####
```
<div class="flex flex-row-reverse space-x-4 space-x-reverse">
  <span>1</span>
  <span>2</span>
  <span>3</span>
</div>
```

##### code snipet 4 #####
```
<div class="flex -space-x-3">
  <img class="w-10 h-10 rounded-full" src="a.jpg" alt="Anggota A">
  <img class="w-10 h-10 rounded-full" src="b.jpg" alt="Anggota B">
  <img class="w-10 h-10 rounded-full" src="c.jpg" alt="Anggota C">
</div>
```

##### code snipet 5 #####
```
<div class="flex flex-col space-y-4 md:flex-row md:space-y-0 md:space-x-4">
  <div class="bg-gray-200 p-4">Kartu 1</div>
  <div class="bg-gray-200 p-4">Kartu 2</div>
  <div class="bg-gray-200 p-4">Kartu 3</div>
</div>
```

#### Security and Privacy ####

Space Between bekerja sepenuhnya di sisi klien sebagai aturan CSS (margin dan variabel CSS) sehingga tidak mengirim data ke server, menyimpan cookie, maupun melacak aktivitas pengguna. Tetap terapkan praktik keamanan web standar (seperti escaping input pengguna) saat merender konten dinamis di dalam elemen anak agar terhindar dari celah Cross-Site Scripting (XSS).

#### Technical Summary ####

Class space-x-* dan space-y-* menerapkan margin pada elemen anak berikutnya (bukan anak pertama), menggunakan selektor seperti > * + * atau > :not([hidden]) ~ :not([hidden]) agar elemen tersembunyi tidak memicu jarak ekstra. Variabel CSS (--tw-space-x-reverse dan --tw-space-y-reverse) digunakan oleh space-x-reverse dan space-y-reverse untuk memindahkan sisi margin saat tata letak dibalik (flex-row-reverse atau flex-col-reverse), sementara awalan - menghasilkan margin negatif untuk efek tumpang tindih (avatar stack).

#### Spesifications ####

* Skala ukuran bawaan: Asumsi bawaan 1rem = 16px, dengan rumus umum angka × 4px (misalnya space-x-1 = 0.25rem / 4px, space-x-4 = 1rem / 16px, space-x-6 = 1.5rem / 24px, space-x-8 = 2rem / 32px, space-x-96 = 24rem / 384px), serta 0 (0px) dan px (1px).
* Kustomisasi & nilai arbitrer: Mendukung penambahan ukuran lewat theme.extend.space (misalnya '18': '4.5rem'), nilai arbitrer [...], dan variabel CSS (...) sesuai versi Tailwind.
* Batasan tata letak: Kurang ideal untuk grid, flex-wrap multi-baris, urutan order-*, atau kombinasi divide-*; pada tata letak yang membungkus atau berbasis grid, gunakan gap-* (gap-x-*, gap-y-*).
  
#### Compability ####

|Teknologi / Fitur|Kompatibilitas & Catatan|
|-----------------|------------------------|
|CSS Flexbox (flex, flex-col, flex-row-reverse)|Kompatibel untuk tata letak satu baris/kolom; gunakan space-x-reverse atau space-y-reverse saat arah dibalik.|
|CSS Grid (grid) & flex-wrap|Terbatas; margin pada anak tidak sejajar rapi antar baris/kolom seperti gap-* pada elemen induk.|
|Tailwind divide-*|Dapat berinteraksi/berbenturan antara batas (border) dan margin anak; perlu pengujian tata letak.|
|Browser modern (Chrome, Firefox, Safari, Edge)|Didukung luas melalui selektor turunan CSS, properti margin, dan variabel kustom CSS.|

#### Reference ####
Tailwind CSS. (t.t.). Space between. Diakses 27 Desember 2026, dari https://v2.tailwindcss.com/docs/space
