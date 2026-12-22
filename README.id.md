<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Kopikita: aplikasi pesan kopi dengan poin hadiah

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Provider](https://img.shields.io/badge/Provider-5C6BC0?style=flat-square)](#tech-stack)

Kopikita adalah alur pemesanan kedai kopi yang lengkap. Pelanggan masuk, menjelajah kopi per kategori, mengatur ukuran, susu, dan tambahan shot, checkout dengan alamat dan metode pembayaran, melacak pesanan, dan mengumpulkan poin hadiah.

**Bentuk produk:** aplikasi seluler Android dan iOS dengan tema gelap. Ini studi UI dengan data contoh di memori, bukan toko sungguhan.

## Daftar isi

- [Tangkapan layar](#tangkapan-layar)
- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Tangkapan layar

|   |
|---|
| <img src="https://i.postimg.cc/nzC799GQ/Screenshot-2023-06-26-at-07-10-10.png" alt="Kopikita 1" width="200" /> |

## Latar belakang

Pesanan kopi penuh pilihan kecil yang mengubah harga. Proyek ini menyimpan pilihan itu, keranjang, dan riwayat pesanan di satu Provider agar setiap layar menampilkan total yang sama.

## Fitur

**Akun**
- Masuk, daftar, lupa kata sandi, dan keluar.
- Ubah profil.

**Pemesanan**
- Katalog beranda dengan tab kategori dan pencarian.
- Detail kopi dengan ukuran, jenis susu, dan tambahan shot.
- Keranjang dengan jumlah dan total berjalan.
- Checkout dengan alamat pengantaran dan metode pembayaran, lalu pesanan berhasil dan pelacakan.

**Loyalitas**
- Poin hadiah, favorit, dan riwayat pesanan.
- Halaman notifikasi, FAQ, dan tentang.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Halaman Flutter"]
    S --> P["CoffeeShopProvider<br/>keranjang, pesanan, poin"]
    P --> D["Data contoh di memori"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Manajemen state | Provider |
| Antarmuka | Google Fonts |
| Animasi | flutter_sequence_animation, Lottie |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/kopikita.git
cd kopikita
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
