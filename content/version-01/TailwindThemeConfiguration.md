---
date: 2026-12-29T09:00:00+07:00
title: "Theme configuration pada kustomisasi"
group: "TailwindCSS"
sorts: 18
terms: "programming"
owner: Naura Tsabita
description: "menjelaskan Theme configuration pada tailwind"
---

## General
Theme Configuration merupakan bagian dari Tailwind CSS yang digunakan untuk mengatur tampilan dan desain sebuah website. Pengaturannya dilakukan melalui file tailwind.config.js. Di dalam bagian theme, pengembang dapat menentukan warna, jenis dan ukuran tulisan, ukuran jarak, batas responsif (breakpoints), bentuk sudut, serta pengaturan tampilan lainnya.

Tailwind CSS sebenarnya sudah menyediakan pengaturan tema bawaan (default theme), sehingga tidak harus membuat semuanya dari awal. Namun, pengaturan tersebut bisa diubah atau ditambahkan sesuai kebutuhan website. Misalnya, jika warna bawaan dirasa kurang cocok, warna tersebut dapat diganti dengan warna pilihan sendiri.

## Attribute
1. **screens**	Mengatur ukuran layar yang digunakan sebagai batas perubahan tampilan website agar responsif.
2. **colors**	Menentukan kumpulan warna yang dapat digunakan pada teks, latar belakang, dan garis tepi.
3. **spacing**	Mengatur ukuran jarak dan ukuran elemen, seperti padding, margin, width, dan height.
4. **fontFamily** Menentukan jenis huruf yang digunakan pada website.
5. **fontSize**	Mengatur ukuran tulisan.
6. **fontWeight**	Mengatur ketebalan tulisan.
7. **borderRadius**	Mengatur tingkat kelengkungan sudut pada elemen.
8. **boxShadow**	Mengatur efek bayangan pada elemen.
9. **opacity**	Mengatur tingkat transparansi suatu elemen.
10. **animation**	Menentukan pengaturan animasi yang digunakan pada elemen.

## Example

### code snipet 1
```
// tailwind.config.js
module.exports = {
  theme: {
    colors: {
      navy: '#172554',
      cream: '#FFF7ED',
      green: '#15803D',
      white: '#FFFFFF',
    }
  }
}
```

### code snipet 2
```
// tailwind.config.js
module.exports = {
  theme: {
    screens: {
      'sm': '500px',
      'md': '800px',
      'lg': '1100px',
      'xl': '1400px',
    }
  }
}
```

###  code snipet 3
```
// tailwind.config.js
module.exports = {
  theme: {
    spacing: {
      '5': '1.25rem',
      '10': '2.5rem',
      '15': '3.75rem',
      '20': '5rem',
    }
  }
}
```

### code snipet 4
```
// tailwind.config.js
module.exports = {
  theme: {
    fontFamily: {
      sans: ['Arial', 'sans-serif'],
      serif: ['Georgia', 'serif'],
    },
    fontSize: {
      sm: '14px',
      base: '16px',
      lg: '20px',
      xl: '24px',
    }
  }
}
```

### code snipet 5
```
// tailwind.config.js
module.exports = {
  theme: {
    borderRadius: {
      'sm': '4px',
      'md': '10px',
      'lg': '18px',
      'xl': '25px',
      'full': '9999px',
    }
  }
}
```

## Security and Privacy

tema konfigurasi pada dasarnya hanya digunakan untuk mengatur tampilan website, seperti warna, ukuran tulisan, jarak, dan bentuk elemen. Pengaturan ini tidak secara langsung mengelola data pribadi pengguna maupun sistem keamanan website.

## Technical Summary

- `theme` digunakan ketika ingin mengganti pengaturan bawaan Tailwind CSS. Jika suatu properti diubah secara langsung, nilai bawaan untuk properti tersebut akan digantikan.
- `theme.extend` digunakan ketika ingin menambahkan pengaturan baru tanpa menghilangkan nilai bawaan yang sudah tersedia.

## Spesifications

Pengaturan tema pada Tailwind CSS dapat disesuaikan dengan kebutuhan proyek. Pengaturan ini mencakup warna, jenis dan ukuran huruf, jarak, ukuran tampilan, serta batas responsif. Jika diperlukan, pengguna juga dapat menambahkan atau mengubah pengaturan tema bawaan melalui file tailwind.config.js

## Compability

tema konfigurasi menggunakan file tailwind.config.js dan sesuai dengan struktur Tailwind CSS V2. Konfigurasi ini dapat digunakan untuk mengatur warna, ukuran tulisan, jarak, dan tampilan responsif. Jika digunakan pada versi Tailwind yang lebih baru, perlu menyesuaikan kembali aturan konfigurasinya.

## Reference
Tailwind Labs. (n.d.). *Theme configuration*. Tailwind CSS. https://v2.tailwindcss.com/docs/theme
