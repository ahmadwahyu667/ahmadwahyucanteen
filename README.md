
# 🍽️ Smart Canteen

**Aplikasi Pemesanan Kantin Sekolah Tanpa Antre**

Smart Canteen adalah aplikasi berbasis Android yang dibuat untuk mempermudah proses pemesanan makanan dan minuman di lingkungan sekolah. Aplikasi ini membantu siswa memesan makanan tanpa harus mengantre secara langsung, serta membantu penjual mengelola menu dan pesanan dengan lebih mudah.

## 📱 Fitur Utama

### 👨‍🎓 Siswa
- Registrasi dan login akun.
- Melihat daftar makanan dan minuman.
- Melihat detail menu dan harga.
- Melihat foto produk.
- Menambahkan menu ke keranjang.
- Melakukan checkout pesanan.
- Melihat status dan riwayat pesanan.
- Menerima notifikasi pesanan.

### 🧑‍🍳 Penjual
- Login sebagai penjual.
- Menambahkan menu makanan dan minuman.
- Mengedit informasi menu.
- Menghapus menu.
- Mengunggah foto produk.
- Mengelola stok menu.
- Melihat dan mengelola pesanan.
- Memperbarui status pesanan.

## 🛠️ Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| Flutter | Pengembangan aplikasi Android |
| Dart | Bahasa pemrograman |
| Firebase Authentication | Autentikasi pengguna |
| Cloud Firestore | Database aplikasi |
| Firebase Cloud Messaging | Notifikasi |
| ImgBB API | Penyimpanan gambar produk |
| Provider | State management |
| Material 3 | Desain antarmuka |

## 🎨 Tampilan Aplikasi

Smart Canteen menggunakan desain antarmuka modern dengan dominasi warna biru.

- Primary: `#1565C0`
- Secondary: `#42A5F5`
- Dark Navy: `#0D1B2A`
- Background: `#F4F8FF`

## ⚙️ Persyaratan

Sebelum menjalankan project, pastikan perangkat sudah memiliki:

- Flutter SDK
- Dart SDK
- Android Studio atau Android SDK
- Visual Studio Code atau Antigravity
- Koneksi internet

## 🚀 Cara Menjalankan Project

1. Clone repository:

   ```bash
   git clone https://github.com/USERNAME/REPOSITORY.git
   ```

2. Masuk ke folder project:

   ```bash
   cd ahmadwahyucanttenn
   ```

3. Install dependencies:

   ```bash
   flutter pub get
   ```

4. Konfigurasikan Firebase dan ImgBB sesuai konfigurasi project.

5. Jalankan aplikasi:

   ```bash
   flutter run
   ```

## 🔥 Konfigurasi Firebase

Project ini menggunakan Firebase untuk autentikasi, database, dan notifikasi.

Konfigurasi yang diperlukan:

- Firebase Authentication dengan Email/Password.
- Cloud Firestore.
- Firebase Cloud Messaging.
- File konfigurasi Android `google-services.json`.

## 🖼️ Konfigurasi ImgBB

ImgBB digunakan untuk mengunggah dan menyimpan gambar menu.

Pastikan API Key ImgBB sudah dikonfigurasikan pada file konfigurasi lokal project. Jangan membagikan API Key atau memasukkannya ke repository publik.

## 📂 Struktur Project

```text
ahmadwahyucanttenn/
├── android/
├── assets/
├── lib/
│   ├── models/
│   ├── providers/
│   ├── screens/
│   │   ├── auth/
│   │   ├── siswa/
│   │   └── penjual/
│   ├── services/
│   ├── utils/
│   └── main.dart
├── test/
├── pubspec.yaml
└── README.md
```

## 🎯 Tujuan Pengembangan

Aplikasi Smart Canteen dikembangkan untuk:

1. Mengurangi antrean saat jam istirahat sekolah.
2. Mempermudah siswa dalam memesan makanan.
3. Membantu penjual mengelola menu dan pesanan.
4. Memanfaatkan teknologi digital dalam lingkungan sekolah.

## 👨‍💻 Pengembang

**Ahmad Wahyu Abadi Setiawan**

- Kelas: XII RPL
- Sekolah: SMK Taruna Jaya Prawira Tuban
- Project: Smart Canteen
- Bidang: Rekayasa Perangkat Lunak (RPL)

---

**Smart Canteen — Pesan Mudah, Tanpa Antre!** 💙
