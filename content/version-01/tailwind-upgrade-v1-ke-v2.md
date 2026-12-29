- - -
**Date:** 2026-12-28 

**Title:** TAILWIND Upgrade v1 ke v2

**Group:** 3C  

**Sorts:** 7 

**Terms:** Programming 

**Owner:** Aulia Hersyafira Harahap (1251170020) 

**Description:** Penjelasan singkat mengenai panduan upgrade dari versi 1.0 ke versi 2.0 
- - -

### **General**
Tailwind CSS adalah framework CSS berbasis utility class, yaitu kelas kecil siap pakai yang ditulis langsung pada HTML. Versi 2.0 adalah versi mayor baru pertama sejak v1.0 (Mei 2019). Ada beberapa perubahan pada kode lama yang perlu diseusaikan. Untuk kebanyakan proyek, upgrade diperkirakan selesai kurang dari 30 menit. Langkah utama dalam proses memperbaruinya, yaitu: 
1. Pasang tailwind CSS v2.0 beserta PostCSS 8 dan Autoprefixer
2. Pastikan versi Node.js minimal 12.13.0
3. Perbarui plugin dan file tailwind.config.js
4. Ganti nama class yang berubah atau dihapus
5. Periksa kembali tampilan website

### **Attribute**
tailwind.config.js : file konfigurasi Tailwind, PostCSS: alat pemroses CSS yang digunakan Tailwind, Autoprefixer: Menambahkan awalan CSS untuk browser tertentu, purge: membuang CSS yang tidak dipakai, @apply: memakai utility class di dalam file CSS. Breakpoint: batas lebar layar untuk desain responsif.
**Perubahan nama class:**
| lama (v1) | baru (v2) |
| --- | --- |
| whitespace-no-wrap | whitespace-nowrap |
| flex-no-wrap | flex-nowrap |
| col-gap-{n} | gap-x-{n} |
| row-gap-{n} | gap-y-{n} |
| font-thin (200) | font-extralight |
| font-hairline (100) | font-thin |
| clearfix | flow-root |
| shadow-outline | ring |
| shadow-xs | ring-1 ring-black ring-opacity-5 |

### **Example**
1. Contoh memasang versi baru:

npm install tailwindcss@^2 postcss@^8 autoprefixer@^10 

2. Contoh mengganti nama class: 

< v1>
<div class="flex flex-no-wrap col-gap-4">...</div>
< v2>
<div class="flex flex-nowrap gap-x-4">...</div>

3. Contoh mengganti efek fokus:

<v1>
<button class="focus:shadow-outline">Simpan</button>
<v2 >
<button class="focus:ring">Simpan</button>

4. Contoh kata ‘default’ pada konfigurasi tema menjadi ‘DEFAULT’:

// tailwind.config.js
module.exports = {
  theme: {
    borderRadius: {
      DEFAULT: '0.25rem',
    },
  },
}

5. Contoh titik di depan class pada @apply tidak lagi didukung:

<v1>
.tombol { @apply .p-4 .bg-red-500; }
<v2>
.tombol { @apply p-4 bg-red-500; }

### **Security and Privacy**
Saat upgrade Tailwind CSS, paket yang dipasang lewat npm sebaiknya diperiksa dengan audit keamanan, yaitu penilaian terhadap dependensi paket untuk mencari celah keamanan. Celah semacam itu dapat menyebabkan kehilangan data, gangguan layanan, atau akses tidak sah ke informasi sensitif, sehingga berkaitan juga dengan privasi. Pemeriksaan dilakukan dengan menjalankan perintah ‘npm audit’ lalu ‘npm audit fix’ dapat digunakan untuk memasang pembaruan yang kompatibel secara otomatis pada dependensi yang rentan. 

### **Technical Summary**
Apabila telah melakukan upgrade, palet warna bawaan akan berubah cukup banyak. Website yang memakai warna bawaan v1 sebaiknya menuliskan kembali palet lamanya di konfigurasi. Selain itu, setiap utility ukuran font kini membawa line-height bawaan. Kemudian terdapat  breakpoint baru 2x1 yang mempengaruhi class container. Konfigurasi di dalam extend juga kini digabung secara mendalam. Terdapat opsi future dan experimental perlu dihapus. PurgeCSS naik ke 3.0, sehingga opsi wihtelist menjadi safelist.

### **Specifications**
Spesifikasi pada upgrade ke Tailwind CSS v2.0 membutuhkan Tailwind CSS versi 2.x, PostCSS 8, dan Node.js versi 12.13.0 atau lebih baru. Selain itu, autoprefixer perlu dipasang bersama PostCSS. Bagi proyek yang belum bisa memakai PostCSS 8, Tailwind menyediakan build kompatibilitas untuk PostCSS 7.

### **Compability**
| Teknologi | Tailwind CSS v2.0 |
| --- | --- |
| Internet explorer 11 | tidak didukung, tetap gunakan v1.9 bila masih dibutuhkan |
| Node.js 8 dan 10 | tidak didukung |
| @tailwindcss/typography | perbarui ke v0.3.0 |
| @tailwindcss/custom-forms | tidak kompatibel, ganti dengan @tailwindcss/forms |

### **Reference**

[npm.(n.d.) *Auditing package dependencies for security vulnerabilities.* npm Docs.](https://docs.npmjs.com/auditing-package-dependencies-for-security-vulnerabilities) 

[Tailwind CSS. (n.d.). *Upgrade guide.*](https://v2.tailwindcss.com/docs/upgrading-to-v2)
