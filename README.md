# Digital 3D Flowers 🌸🌻🌹

Koleksi animasi **bunga digital 3D interaktif** berbasis *point-cloud / particle art* dan *WebGL* yang bisa langsung dijalankan di browser tanpa instalasi tambahan. Terinspirasi dari seni generatif bunga digital yang tidak pernah layu.

## 📂 Daftar File

| File | Deskripsi |
| :--- | :--- |
| **`index.html`** | **Buket Bunga Digital 3D** — Buket bunga lili & mawar dengan kertas pembungkus piksel, pita, animasi merangkai partikel dari debu, serta kupu-kupu biru 3D yang terbang mengorbit dengan jejak kilau (*sparkle trail*). |
| **`sunflower.html`** | **Buket Bunga Matahari 3D** — 7 bunga matahari berlapis dengan cakram tengah Fibonacci, kelopak kuning-oranye membulat, kertas *kraft* hangat, batang hijau, pita krem, kupu-kupu *golden-peach*, serta 2 lebah kecil. |
| **`rose.html`** | **Mawar Mekar 3D (Three.js)** — Satu batang mawar merah dengan kelopak parametrik yang bergerak halus dari kuncup ke mekar sempurna, lengkap dengan sepal, batang berduri, daun bergerigi, dan pencahayaan *ACESFilmic*. |
| **`rose2.html`** | **Mawar 3D Mekar (Assemble Pixel)** — Satu batang mawar berbasis partikel piksel dengan 2 fase animasi: partikel merangkai diri membentuk kuncup terlebih dahulu lalu mekar perlahan, lengkap dengan urat kelopak, putik keemasan, tetesan embun, kupu-kupu biru, dan lebah. |

## ✨ Fitur Utama

- **Interaktif 3D:** Geser dengan *mouse* atau sentuhan untuk memutar sudut pandang, serta *scroll* / cubit untuk *zoom in/out*.
- **Kontrol Animasi:** Dilengkapi tombol putar ulang (*replay*), *toggle* rotasi otomatis, dan *slider* untuk mengatur tahap mekar secara manual (pada versi mawar).
- **Single-File:** Setiap file sudah mencakup HTML, CSS, dan JavaScript sehingga sangat ringan dan mudah dibagikan.

## 🚀 Cara Menjalankan

1. **Langsung di Browser:**
   - Clone atau unduh repository ini.
   - Buka salah satu file (`.html`) langsung dengan *double-click* di browser favoritmu (Chrome, Edge, Safari, atau Firefox).

2. **Via GitHub Pages:**
   - Aktifkan **GitHub Pages** di pengaturan repository (*Settings → Pages → Branch: main*).
   - Akses `index.html` di URL utama GitHub Pages kamu, atau tambahkan nama file di belakang URL (contoh: `/sunflower.html`, `/rose.html`, `/rose2.html`).

## 🛠️ Teknologi

- HTML5 Canvas 2D (Proyeksi 3D kustom & *point-cloud rendering*)
- Three.js (untuk `rose.html`)
- Tailwind CSS (untuk tampilan panel kontrol kaca / *glassmorphism*)
