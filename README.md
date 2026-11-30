# Mobile Legends: Bang Bang – Project Website

Website statis satu halaman tentang game **Mobile Legends: Bang Bang (MLBB)**, dibuat dengan HTML, CSS, dan JavaScript murni tanpa framework.

**Demo:** https://kei1233-art.github.io/mobile-legends-fan/

## Fitur

- Peta Land of Dawn interaktif: klik lane (gold, mid, EXP) untuk melihat fungsinya
- Penjelasan singkat tentang game dan cara bermain
- Daftar role hero: Tank, Fighter, Assassin, Mage, Marksman, Support
- Hero populer dengan filter berdasarkan role
- Tingkatan rank dari Warrior sampai Mythical Immortal
- Info esports: MPL, M-Series, dan MSC
- Responsif untuk ponsel dan desktop
- Mendukung mode terang dan gelap otomatis

## Teknologi

- HTML5
- CSS3 (CSS variables, grid, flexbox)
- JavaScript (vanilla)
- Google Fonts: Rajdhani dan Inter

## Struktur proyek

```
mobile-legends-fan/
├── index.html
└── README.md
```

## Cara menjalankan

1. Clone repository ini:
   ```bash
   git clone https://github.com/kei1233-art/mobile-legends-fan.git
   ```
2. Buka folder proyek, lalu buka `index.html` di browser.

## Cara menambah hero

Buka `index.html`, cari array `heroes` di bagian `<script>`, lalu tambahkan satu baris:

```js
["Nama Hero", "Role", "Deskripsi singkat."]
```

Role yang tersedia: `Tank`, `Fighter`, `Assassin`, `Mage`, `Marksman`, `Support`.

## Deploy dengan GitHub Pages

1. Buka **Settings → Pages**.
2. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Klik **Save** dan tunggu satu sampai dua menit.

## Catatan

Ini adalah project penggemar dan tidak berafiliasi dengan Moonton. Mobile Legends: Bang Bang adalah merek dagang Moonton.

## Lisensi

Bebas dipakai untuk belajar. Ganti bagian ini dengan lisensi pilihanmu, misalnya MIT.
