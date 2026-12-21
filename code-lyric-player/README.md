# Code Lyric Player

Pemutar musik berbasis web yang menampilkan lirik dari file SRT seperti kode program yang sedang diketik, dengan sudut kamera 3D yang bergerak.

## Fitur

- Memuat file lagu dan subtitle SRT dari komputer sendiri
- Efek ketik mengikuti waktu tiap baris lirik
- Tampilan ala editor kode: tab, breadcrumb, nomor baris, dan warna sintaks
- Kamera 3D yang berganti sudut tiap baris (bisa dimatikan)
- Penggeser sinkronisasi lirik dan mode layar penuh
- Mode contoh tanpa file lagu

## Teknologi

HTML, Tailwind CSS 3.4 (Play CDN), dan JavaScript tanpa framework. Font: JetBrains Mono.

## Cara menjalankan

1. Clone atau unduh repository ini.
2. Buka `index.html` di Chrome atau Edge. Koneksi internet dibutuhkan untuk memuat Tailwind dan font.
3. Klik **Pilih lagu**, lalu **Pilih SRT**, kemudian **Putar**.

File lagu dan lirik diproses di browser dan tidak diunggah ke server.

## Shortcut

| Tombol | Fungsi |
| --- | --- |
| Spasi | Putar atau jeda |
| H | Sembunyikan atau munculkan panel |

## Format SRT

```
1
00:00:03,000 --> 00:00:06,000
Halo ini contoh lirik
```

## Kustomisasi

- `SHOTS`: sudut dan skala kamera
- `codify()`: gaya "kode" untuk tiap baris lirik

## Catatan

- Efek pantulan memakai `-webkit-box-reflect`, sehingga tidak tampil di Firefox.
- Repository ini tidak menyertakan lagu atau lirik. Gunakan file yang berhak kamu pakai.
