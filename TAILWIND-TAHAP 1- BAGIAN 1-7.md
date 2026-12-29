

|date: |2026-12-24T09:00:00+07:00|
|----------|----------
|title: |"Tailwind CSS Version 2"|
|group: |"Web Programming"|
|sorts:| 1|
|terms:| "css framework"|
|owner: |Ideta Aicida Nurhaliza|
|description:| "Dokumentasi mengenai pengenalan Tailwind CSS versi 2, persiapan instalasi menggunakan Node.js dan NPM, konfigurasi Tailwind CSS, penggunaan direktif CSS, proses pembangunan CSS melalui Tailwind CLI, serta penggunaan Tailwind CSS melalui CDN beserta contoh kode."|

## TAIWIND CSS Version 2
### Bagian 1 - Pengenalan Tailwind CSS
Tailwind CSS adalah framework CSS yang menyediakan berbagai class siap pakai untuk membantu pengembang membuat tampilan website.

Dengan Tailwind CSS, pengguna tidak perlu menulis banyak aturan CSS secara manual. Pengaturan tampilan dapat dilakukan langsung melalui class yang ditambahkan pada elemen HTML.

Tailwind CSS menyediakan berbagai utility class untuk mengatur warna, ukuran, jarak, posisi, teks, dan tampilan elemen lainnya.

### 5 Contoh Tailwind CSS

1. Mengubah warna teks menjadi biru

<h1 class="text-blue-500">
  
  Hello World
  
</h1>

2. Memberikan warna merah pada latar belakang

<div class="bg-red-500">
  
  Selamat Datang
  
</div>

3. Mengatur ukuran teks menjadi lebih besar

<p class="text-xl">
  
  Belajar Tailwind CSS
  
</p>

4. Mengatur jarak dalam elemen

<div class="p-4">
  
  Konten Website
  
</div>

5. Membuat teks tebal

<h2 class="font-bold">
  
  Materi Pemrograman
  
</h2>

### Bagian 2 - Persiapan Instalasi TTailwind CSS
Sebelum menginstal Tailwind CSS, pengguna perlu menyiapkan lingkungan pengembangan terlebih dahulu.

Tailwind CSS versi 2 membutuhkan Node.js versi 12.13.0 atau lebih tinggi. Node.js digunakan untuk menjalankan berbagai perintah instalasi dan proses pengembangan.

Pengguna juga dapat menggunakan NPM (Node Package Manager) untuk mengelola paket yang diperlukan dalam proyek.

### 5 Contoh Perintah Persiapan

1. Memeriksa Node.js
   
node --version

2. Memeriksa NPM
   
npm --version

3. Membuat folder proyek

mkdir proyek-tailwind

4. Masuk ke folder proyek

cd proyek-tailwind

5. Membuat package.json

npm init -y

### Bagian 3 - Instalasi Tailwind CSS Menggunakan NPM 
Salah satu cara menginstal Tailwind CSS adalah menggunakan NPM. Melalui metode ini, pengguna dapat memasang Tailwind CSS beserta dependensi yang dibutuhkan.

Untuk proyek berbasis PostCSS, Tailwind CSS dapat diinstal bersama PostCSS dan Autoprefixer.

Autoprefixer berfungsi menambahkan prefix CSS yang diperlukan agar hasil CSS dapat bekerja pada berbagai browser.

### 5 Contoh Perintah Instalasi

1. Menginstal Tailwind CSS

npm install -D tailwindcss@latest

2. Menginstal PostCSS

npm install -D postcss@latest

3. Menginstal Autoprefixer

npm install -D autoprefixer@latest

4. Menginstal semua dependensi sekaligus
   
npm install -D tailwindcss@latest postcss@latest autoprefixer@latest

5. Memeriksa paket yang terinstal
   
npm list --depth=0

### bAGIAN 4 - Konfigurasi Tailwind CSS
Setelah Tailwind CSS berhasil diinstal, pengguna perlu melakukan konfigurasi agar Tailwind dapat digunakan dalam proyek.

Konfigurasi biasanya disimpan dalam file tailwind.config.js. File tersebut digunakan untuk mengatur tema, warna, ukuran, variasi tampilan, dan plugin yang digunakan.

Pengguna juga dapat mengatur lokasi file HTML dan JavaScript agar Tailwind dapat mendeteksi class yang digunakan dalam proyek.

### 5 Contoh Konfigurasi Tailwind CSS

1. Membuat file konfigurasi

npx tailwindcss init

2. Konfigurasi dasar

module.exports = {

  purge: [],
  
  darkMode: false,
  
  theme: {
  
    extend: {},
    
  },
  
  variants: {},
  
  plugins: [],
  
}

3. Mengatur lokasi file HTML

module.exports = {

  purge: [
  
    './src/**/*.html',
    
  ],
  
  theme: {
  
    extend: {},
  },
  
  variants: {},
  
  plugins: [],
  
}

4. Mengatur lokasi file JavaScript

module.exports = {

  purge: [
  
    './src/**/*.html',
    
    './src/**/*.js',
  ],
  
  theme: {
  
    extend: {},
    
  },
  
  variants: {},
  
  plugins: [],
  
}

5. Menambahkan warna khusus

module.exports = {

  theme: {
  
    extend: {
    
      colors: {
      
        ungu: '#800080',
        
      },
      
    },
    
  },
  
}

### Bagian 5 - Menghubungkan Tailwind CSS dengan File CSS 
Setelah proses instalasi dan konfigurasi selesai, pengguna perlu menghubungkan Tailwind CSS dengan file CSS proyek.

Tailwind menyediakan tiga direktif utama, yaitu @tailwind base, @tailwind components, dan @tailwind utilities.

Ketiga direktif tersebut berfungsi untuk memasukkan gaya dasar, komponen, dan utility class Tailwind ke dalam file CSS.

Ketika proses pembangunan CSS dilakukan, Tailwind akan mengganti direktif tersebut dengan hasil CSS yang sesuai dengan konfigurasi proyek.

### 5 Contoh Penggunaan Direktif CSS

1. Menggunakan Tailwind Base

@tailwind base;

2. Menggunakan Tailwind Components

@tailwind components;

3. Menggunakan Tailwind Utilities

@tailwind utilities;

4. Menggabungkan ketiga direktif

@tailwind base;

@tailwind components;

@tailwind utilities;

5. Membuat komponen tombol khusus

@tailwind base;

@tailwind components;

@tailwind utilities;

@layer components {

  .btn {
  
    @apply px-4 py-2 bg-blue-600 text-white rounded;
    
  }
  
}

### Bagian 6 Membangun CSS Menggunakan Tailwind CLI
Tailwind CSS dapat digunakan melalui CLI (Command Line Interface) untuk menghasilkan file CSS yang sudah diproses.

Pengguna dapat menggunakan perintah npx tailwindcss untuk membuat file CSS berdasarkan konfigurasi Tailwind.

Tailwind CLI juga menyediakan fitur --watch yang memungkinkan proses pembangunan CSS berjalan secara otomatis setiap kali terdapat perubahan pada file proyek.

Untuk kebutuhan produksi, pengguna dapat mengatur proses penghapusan class yang tidak digunakan agar ukuran file CSS menjadi lebih kecil.

### 5 Contoh Perintah Tailwind CLI

1. Membuat file CSS

npx tailwindcss -o tailwind.css

2. Memantau perubahan file

npx tailwindcss -o tailwind.css --watch

3. Menggunakan file input khusus

npx tailwindcss -i ./src/tailwind.css -o ./dist/tailwind.css

4. Menggunakan file konfigurasi khusus

npx tailwindcss -i ./src/tailwind.css -c ./tailwind.config.js -o ./dist/tailwind.css

5. Menghasilkan CSS yang lebih kecil

NODE_ENV=production npx tailwindcss -i ./src/tailwind.css -o ./dist/tailwind.css --minify

### Bagian 7 - Menggunakan Tailwind CSS melalui CDN
ailwind CSS juga dapat digunakan melalui CDN (Content Delivery Network). Metode ini memungkinkan pengguna menggunakan Tailwind CSS tanpa harus melakukan instalasi dan konfigurasi melalui NPM.

Pengguna cukup menambahkan tautan stylesheet Tailwind CSS ke dalam bagian HTML.

Namun, penggunaan CDN memiliki beberapa keterbatasan. Pengguna tidak dapat mengatur tema secara bebas melalui konfigurasi, menggunakan direktif seperti @apply, memasang plugin pihak ketiga, dan menghapus utility class yang tidak digunakan melalui proses build.

Penggunaan CDN lebih cocok untuk percobaan sederhana dan demonstrasi. Untuk proyek yang lebih besar, disarankan menggunakan instalasi melalui PostCSS.

### 5 Contoh Penggunaan Tailwind CSS CDN

1. Menghubungkan CDN

<link href="https://unpkg.com/tailwindcss@^2/dist/tailwind.min.css" rel="stylesheet">

2. Membuat judul berwarna biru

<h1 class="text-blue-500 text-2xl">
  
  Belajar Tailwind CSS
  
</h1>

3. Membuat tombol

<button class="bg-blue-500 text-white px-4 py-2 rounded">
  
  Klik Saya
  
</button>

4. Membuat kotak informasi

<div class="bg-gray-100 p-6 rounded-lg">
  
  <h2 class="text-xl font-bold">Informasi</h2>
  
  <p>Selamat datang di website kami.</p>
  
</div>

5. Membuat tampilan sederhana

<div class="bg-blue-100 p-6 text-center">
  
  <h1 class="text-2xl font-bold text-blue-700">
    
    Perpustakaan Digital
    
  </h1>
  
  <p class="text-gray-700">
    
    Temukan berbagai koleksi buku di sini.
    
  </p>
  
</div>
