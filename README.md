<div align="center">

# Dede Alan Wiratmana

**Senior Web Developer · Software Engineer**

ERP, POS, SaaS, dan e-commerce — dari skema database dan API sampai antarmuka yang dipakai setiap hari.

[Portofolio](https://dedealan.github.io) · [Email](mailto:admin@rekanpintar.id) · [LinkedIn](https://www.linkedin.com/in/dedealan) · [GitHub](https://github.com/dedealan)

</div>

---

## Tentang

Saya membangun dan merawat sistem web produksi: ERP dan POS untuk operasional harian, SaaS multi-tenant dengan data terisolasi per organisasi, toko online, serta layanan serverless di jaringan edge. Lebih dari 10 tahun menulis PHP/Laravel dan Go, dengan frontend TypeScript (React dan Angular).

Keseharian saya di **Solusi Rekan Pintar** — konsultan IT dan pengembangan perangkat lunak sejak 2022 — adalah membaca sistem yang sudah berjalan, menemukan akar masalah, lalu memilih solusi paling sederhana yang tetap benar: skema yang ternormalisasi, query tanpa N+1, transaksi yang aman dari race condition, otorisasi per peran, dan deployment yang bisa diulang.

## Produk yang saya bangun

Produk komersial yang saya rancang dan kembangkan. Kode sumbernya privat — milik perusahaan atau klien — jadi detail teknis saya bahas langsung, bukan lewat tautan repositori.

| Produk | Ringkasan | Stack |
| :--- | :--- | :--- |
| **SIMADU**<br>![Private](https://img.shields.io/badge/Private-30363d?style=flat-square) | ERP produsen burayot: master produk dan outlet, pembelian, inventori multi-gudang, produksi, kasir mobile, keuangan (jurnal dan chart of accounts), HR, plus company profile dan CMS. | `Laravel 13` `Angular 22` `PostgreSQL` |
| **PintuKos**<br>![Private](https://img.shields.io/badge/Private-30363d?style=flat-square) | SaaS manajemen kos multi-tenant: properti, kamar, penghuni, kontrak sewa, tagihan dan pembayaran, deposit, meteran listrik, tiket kerusakan dengan vendor, laporan keuangan (PDF/Excel), RBAC per organisasi, PWA. | `Go` `Goravel` `React` `Inertia` `PostgreSQL` |
| **PosNote**<br>![Private](https://img.shields.io/badge/Private-30363d?style=flat-square) | POS dan inventori multi-toko: kasir, shift, kategori, supplier, pembelian, stok per toko, kontainer yang bisa dikembalikan, paket langganan, dan audit log. | `Go` `Goravel` `React` `Inertia` `PostgreSQL` |
| **Konveera**<br>![Private](https://img.shields.io/badge/Private-30363d?style=flat-square) | Manajemen produksi konveksi: SPK, workshop dan penjahit, perhitungan HPP, pemakaian bahan, reject, kasbon, dan keuangan. | `Go` `Goravel` `React` `PostgreSQL` |
| **Catalogin**<br>![Private](https://img.shields.io/badge/Private-30363d?style=flat-square) | Platform toko online: katalog, keranjang, checkout tamu, voucher bertarget, COD, ongkir multi-kurir lewat Mengantar, pelacakan pesanan, dan feed SEO (Google Shopping, sitemap, llms.txt). Basis yang sama dipakai untuk Itsalia dan Hamaru. | `Laravel 13` `React 19` `Tailwind 4` `PostgreSQL` |
| **Rekapin**<br>![Private](https://img.shields.io/badge/Private-30363d?style=flat-square) | Back-office penjualan online: order masuk dari grup Telegram, monitoring pengiriman lintas ekspedisi (JNE, SiCepat, SPX, Ninja, SAP, dan lainnya), laporan iklan, pemetaan SKU, jurnal dan chart of accounts, serta asisten AI. | `Laravel 10` `PostgreSQL` `Telegram Bot API` |

## Tampilan

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/dedealan/dedealan/main/assets/screenshots/pintukos.webp" alt="Dashboard PintuKos: properti aktif, tagihan, kas bulan berjalan, dan laporan keuangan"><br><sub><b>PintuKos</b> — dashboard operasional</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/dedealan/dedealan/main/assets/screenshots/catalogin.webp" alt="Storefront Catalogin: koleksi pakaian dengan harga per item"><br><sub><b>Catalogin</b> — storefront</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/dedealan/dedealan/main/assets/screenshots/simadu.webp" alt="Situs perusahaan Burayot SIMADU di Garut"><br><sub><b>SIMADU</b> — company profile</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/dedealan/dedealan/main/assets/screenshots/bang-story.webp" alt="Editor timeline Bang Story: pratinjau, klip, caption, narasi, dan musik"><br><sub><b>Bang Story</b> — editor timeline</sub></td>
  </tr>
</table>

## Proyek open source

| Proyek | Ringkasan | Stack |
| :--- | :--- | :--- |
| **[KlipLink](https://github.com/dedealan/kliplink)**<br>![Public](https://img.shields.io/badge/Public-1f6feb?style=flat-square) | Pemendek tautan serverless di Cloudflare Workers dan D1: dasbor admin, statistik klik asinkron, kode QR, dan deploy satu klik. | `TypeScript` `Cloudflare Workers` `D1` |
| **[Bang Story](https://github.com/dedealan/pendongeng)**<br>![Public](https://img.shields.io/badge/Public-1f6feb?style=flat-square) | Aplikasi desktop yang mengubah ide cerita menjadi video: naskah dan storyboard AI, gambar dan video dari Higgsfield, narasi TTS, editor timeline, ekspor MP4. Kunci API sendiri, semua berkas tersimpan di komputer pengguna. | `Electron` `React` `TypeScript` |
| **[GASF](https://github.com/dedealan/GASF)**<br>![Public](https://img.shields.io/badge/Public-1f6feb?style=flat-square) | Framework backend untuk Google Apps Script: routing, autentikasi JWT, dan database spreadsheet. | `JavaScript` `Apps Script` |
| **[Angkot Cari](https://github.com/dedealan/angkot-cari)**<br>![Public](https://img.shields.io/badge/Public-1f6feb?style=flat-square) | Pencarian jadwal dan data angkutan kota, dengan autentikasi dan panel admin. | `Laravel` `Tailwind CSS` `SQLite` |

## Aplikasi live

- [Burayot SIMADU](https://simadu.temporer.web.id) — company profile dan CMS
- [Produk Catalog](https://produkcatalog.web.app) — katalog produk, Angular
- [Beli Onlen](https://belionlen.web.app) — e-commerce, Angular
- [DevPro Jabar](https://devprojabar.web.app) — laporan aktivitas lapangan, Angular
- [On Hand Report](https://onhandreport.web.app) — laporan stok dan aktivitas lapangan, Angular

## Tech stack

**Backend**
 ![PHP](https://img.shields.io/badge/PHP-475569?style=flat-square&logo=php&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-475569?style=flat-square&logo=laravel&logoColor=white) ![Go](https://img.shields.io/badge/Go-475569?style=flat-square&logo=go&logoColor=white) ![Goravel](https://img.shields.io/badge/Goravel-475569?style=flat-square&logo=go&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-475569?style=flat-square&logo=nodedotjs&logoColor=white)

**Frontend**
 ![TypeScript](https://img.shields.io/badge/TypeScript-475569?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-475569?style=flat-square&logo=react&logoColor=white) ![Angular](https://img.shields.io/badge/Angular-475569?style=flat-square&logo=angular&logoColor=white) ![Vue.js](https://img.shields.io/badge/Vue.js-475569?style=flat-square&logo=vuedotjs&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-475569?style=flat-square&logo=tailwindcss&logoColor=white)

**Data dan infrastruktur**
 ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-475569?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-475569?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-475569?style=flat-square&logo=redis&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-475569?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-475569?style=flat-square&logo=nginx&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-475569?style=flat-square&logo=cloudflare&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-475569?style=flat-square&logo=linux&logoColor=white)

## Statistik GitHub

<p align="center">
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=dedealan&theme=transparent" alt="Statistik GitHub dedealan">
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=dedealan&theme=transparent" alt="Bahasa yang paling sering dipakai">
</p>

Sebagian besar pekerjaan saya ada di repositori privat, jadi kartu di atas hanya menghitung repositori publik.

## Kontak

- **Email** — [admin@rekanpintar.id](mailto:admin@rekanpintar.id)
- **Portofolio** — [dedealan.github.io](https://dedealan.github.io)
- **LinkedIn** — [linkedin.com/in/dedealan](https://www.linkedin.com/in/dedealan)
- **GitHub** — [@dedealan](https://github.com/dedealan)
