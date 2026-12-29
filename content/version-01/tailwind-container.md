---
date: 2026-12-28T20:38:00+07:00
title: "Container"
group: "Tailwind"
sorts: 19
terms: "framework"
owner: Alisa Andini Berliana Fitri
description: "Documentation about the Container utility in Tailwind CSS"
---

## General

Container merupakan utility Tailwind CSS yang mengatur lebar maksimum suatu elemen agar menyesuaikan dengan breakpoint atau titik pemecahan layar yang sedang aktif. Utility ini berguna untuk membuat tata letak berdasarkan ukuran layar tertentu, bukan hanya mengikuti lebar viewport secara fleksibel.

Kelas `container` tidak secara otomatis menempatkan elemen di tengah dan tidak memiliki padding horizontal bawaan. Untuk menempatkannya di tengah, gunakan `mx-auto`, sedangkan untuk menambahkan padding horizontal, gunakan `px-{size}`. Container juga mendukung varian responsif, seperti `md:container`, sehingga perilakunya dapat diterapkan mulai breakpoint tertentu.

## Attribute

### Penggunaan

- `container`: mengatur lebar maksimum elemen berdasarkan breakpoint yang aktif.
- `mx-auto`: menempatkan container di tengah secara horizontal.
- `px-{size}`: menambahkan padding horizontal sesuai ukuran yang ditentukan.
- `md:container`: menerapkan perilaku container mulai breakpoint `md` ke atas.

### Penyesuaian

Pengaturan Container dapat disesuaikan melalui `tailwind.config.js`:

- **Center by default**: opsi `center: true` pada `theme.container` membuat container berada di tengah secara default.
- **Horizontal padding**: opsi `padding` pada `theme.container` menambahkan padding horizontal bawaan.
- **Breakpoint-specific padding**: padding dapat ditentukan berbeda untuk setiap breakpoint menggunakan objek, seperti `DEFAULT`, `sm`, `lg`, `xl`, dan `2xl`.
- **Disable responsive variants**: mengatur `container: []` pada bagian `variants` menonaktifkan varian responsif Container.
- **Disable completely**: mengatur `container: false` pada bagian `corePlugins` menonaktifkan utility Container sepenuhnya.

## Example

### 1. Container di tengah

```html
<div class="container mx-auto bg-blue-200">
  Saya berada di tengah
</div>
```

### 2. Container dengan padding horizontal

```html
<div class="container mx-auto px-4 bg-green-200">
  Ada jarak di kiri dan kanan
</div>
```

### 3. Container responsif

```html
<div class="md:container md:mx-auto bg-yellow-200">
  Ubah ukuran jendela browser
</div>
```

### 4. Container di tengah secara default

```javascript
module.exports = {
  theme: {
    container: {
      center: true,
    },
  },
}
```

### 5. Padding default berdasarkan ukuran layar

```javascript
module.exports = {
  theme: {
    container: {
      padding: {
        DEFAULT: '1rem',
        md: '2rem',
        lg: '4rem',
      },
    },
  },
}
```
## Security and Privacy
---

## Technical Summary
---

## Spesifications
---

## Compability

| Teknologi | Kompatibilitas |
| --- | --- |
| HTML | CSS diterapkan pada elemen link `<a>` |

## Reference
Container - tailwind CSS. (2025). Tailwindcss.Com. https://v2.tailwindcss.com/docs/container
