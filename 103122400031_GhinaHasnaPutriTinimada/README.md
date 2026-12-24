# Jelajah Banyumas

Website informasi wisata dan kuliner khas Kabupaten Banyumas, Jawa Tengah, yang dibuat dalam versi **HTML murni** dengan dua pilihan framework CSS: **Bootstrap 5** dan **Tailwind CSS**.

## Struktur Folder

```text
103122400031_GhinaHasnaPutriTinimada/
├── bootstrap-version/
│   ├── css/
│   │   └── style.css
│   ├── images/
│   ├── index.html
│   ├── destinasi.html
│   ├── detail.html
│   ├── tentang.html
│   ├── rencana-kunjungan.html
│   └── kredit-foto.html
├── tailwind-version/
│   ├── images/
│   ├── index.html
│   ├── destinasi.html
│   ├── detail.html
│   ├── tentang.html
│   ├── rencana-kunjungan.html
│   └── kredit-foto.html
└── README.md
```

## Cara Menjalankan

Karena seluruh halaman menggunakan HTML statis dan CDN, tidak perlu instalasi Node.js atau proses build:

1. Buka folder `bootstrap-version/` atau `tailwind-version/`.
2. Klik dua kali `index.html` untuk membukanya langsung di browser, atau jalankan menggunakan **Live Server** di VS Code.

## Daftar Halaman

- `index.html` — Beranda (hero Menara Teratai, destinasi unggulan, kuliner khas, budaya, dan ajakan menjelajah).
- `destinasi.html` — Katalog 20 destinasi wisata dan 9 kuliner khas Banyumas dengan filter kategori (**Semua**, **Wisata**, **Kuliner**).
- `detail.html` — Halaman detail dinamis untuk setiap destinasi dan kuliner (`?tipe=...&slug=...`).
- `tentang.html` — Sekilas tentang alam, bahasa ngapak, dan kesenian Banyumas.
- `rencana-kunjungan.html` — Formulir interaktif rencana kunjungan dengan validasi dan ringkasan hasil.
- `kredit-foto.html` — Atribusi sumber dan lisensi foto dari Wikimedia Commons.
