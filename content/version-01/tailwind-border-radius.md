---
date: 2026-12-27 11:04:00 +0700
title: Border Radius
group: Tailwind CSS
sorts: 32
terms: Programming
owner: Tazkiya Laila Ramadhani
description: Penjelasan Border Radius
---

## General
Border Radius mengatur kelengkungan sudut.

## Attribute
- rounded-{ukuran}
- rounded-t, rounded-l per sisi

## Example
### Code Snippet 1
```html
<div class="rounded bg-gray-200">Contoh</div>
```

### Code Snippet 2
```html
<div class="rounded-lg bg-gray-200">Contoh</div>
```

### Code Snippet 3
```html
<div class="rounded-full bg-gray-200">Contoh</div>
```

### Code Snippet 4
```html
<div clas="rounded-t-lg bg-gray-200">Contoh</div>
```

### Code Snippet 5
```html
<div class="rounded-tl-lg-bg-gray-200">Contoh</div>
```

## Security and Privacy
Tidak ada dampak khusus, karena hanya mengatur tampilan.

## Technical Summary
Utility class dipakai langsung di HTML dan bisa diubah di tailwind.config.js.

## Specifications
TailwindCSS versi 2.

## Compatibility
| Teknologi | Status |
| --- | --- |
| HTML, React, Vue | Didukung |
| Internet Explorer 11 | Tidak didukung |

## Reference
https://v2.tailwindcss.com/docs/border-radius
