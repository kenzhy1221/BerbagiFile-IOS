<div align="center">

# 📂 BerbagiFile untuk iPhone & iPad (iOS)

**Kirim dan terima file antar perangkat langsung lewat Wi-Fi / hotspot — tanpa internet.**

Bagian dari keluarga aplikasi **BerbagiFile** (Android, Windows, Linux, iOS).

<a href="https://github.com/kenzhy1221/BerbagiFile-IOS/raw/refs/heads/main/BerbagiFile-unsigned.ipa">
  <img src="https://img.shields.io/badge/Download-BerbagiFile%20iOS%20(.ipa)-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Download BerbagiFile iOS" height="48">
</a>

![Platform](https://img.shields.io/badge/Platform-iOS%2016%2B%20%7C%20iPadOS%2016%2B-000000?style=flat-square&logo=apple&logoColor=white)
![Versi](https://img.shields.io/badge/Versi-1.0-orange?style=flat-square)
![Tanpa Internet](https://img.shields.io/badge/Tanpa-Internet-success?style=flat-square)

</div>

---

## 📑 Daftar Isi

1. [Persyaratan](#-persyaratan)
2. [Download](#-download)
3. [Penting: Apa Itu IPA "Unsigned"?](#-penting-apa-itu-ipa-unsigned)
4. [Cara Instalasi](#-cara-instalasi)
5. [Izin yang Diperlukan](#-izin-yang-diperlukan)
6. [Panduan Penggunaan](#-panduan-penggunaan)
7. [Mengatasi Masalah](#-mengatasi-masalah)
8. [Menghapus Aplikasi](#-menghapus-aplikasi)
9. [Tentang](#-tentang)

---

## 💻 Persyaratan

| Kebutuhan | Keterangan |
|---|---|
| Perangkat | iPhone dan iPad (arsitektur arm64) |
| Sistem operasi | iOS / iPadOS **16.0** atau lebih baru |
| Jaringan | Perangkat berada di jaringan Wi-Fi yang sama dengan perangkat lain, atau tersambung ke hotspot |
| Internet | **Tidak diperlukan** untuk memakai aplikasi (internet hanya dibutuhkan saat proses pemasangan/penandatanganan) |
| Alat pemasang | Salah satu: **AltStore**, **SideStore**, **Sideloadly**, atau alat sideload lain (lihat di bawah) |

---

## ⬇️ Download

Klik tombol di bawah untuk langsung mengunduh file `.ipa`:

<p align="center">
  <a href="https://github.com/kenzhy1221/BerbagiFile-IOS/raw/refs/heads/main/BerbagiFile-unsigned.ipa">
    <img src="https://img.shields.io/badge/Download-BerbagiFile%20iOS%20(.ipa)-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Download BerbagiFile iOS" height="56">
  </a>
</p>

| Informasi | Nilai |
|---|---|
| Nama berkas | `BerbagiFile-unsigned.ipa` |
| Bundle ID | `id.berbagifile.app` |
| Versi | 1.0 |
| iOS minimum | 16.0 |

---

## ⚠️ Penting: Apa Itu IPA "Unsigned"?

File `.ipa` ini **belum ditandatangani** (*unsigned*) dan tidak tersedia di App Store. iPhone/iPad **tidak bisa** menginstalnya begitu saja dengan mengetuk file tersebut. File ini harus **ditandatangani dengan Apple ID Anda sendiri** lewat proses yang disebut *sideloading*.

Yang perlu diketahui:

| Jenis akun | Masa berlaku aplikasi | Catatan |
|---|---|---|
| Apple ID gratis | **7 hari**, lalu perlu dipasang/diperbarui ulang | Batas jumlah aplikasi sideload aktif berlaku |
| Apple Developer Program (berbayar) | 1 tahun | Berlaku untuk akun pengembang |

> Alat seperti AltStore/SideStore dapat memperbarui (*refresh*) aplikasi secara otomatis selama perangkat dan komputer/layanan pendampingnya terhubung.

---

## 🛠️ Cara Instalasi

Pilih **salah satu** metode di bawah ini.

### Persiapan umum: aktifkan Developer Mode

Pada iOS/iPadOS 16 ke atas, aplikasi sideload memerlukan **Developer Mode**:

1. Buka **Settings → Privacy & Security**.
2. Gulir ke bawah, ketuk **Developer Mode**, lalu aktifkan.
3. Ketuk **Restart** saat diminta, lalu pilih **Turn On** setelah iPhone menyala kembali.

> Menu **Developer Mode** biasanya baru muncul setelah Anda mencoba memasang aplikasi lewat alat sideload.

### Metode A — Sideloadly (dari komputer Windows / macOS)

1. Unduh dan pasang **Sideloadly** dari situs resminya.
2. Hubungkan iPhone/iPad ke komputer dengan kabel USB, lalu ketuk **Trust** pada perangkat.
3. Buka Sideloadly, lalu seret file **`BerbagiFile-unsigned.ipa`** ke jendelanya.
4. Masukkan **Apple ID** Anda.
5. Klik **Start** dan tunggu hingga proses selesai.
6. Lanjut ke bagian [Percayai aplikasi](#percayai-aplikasi-trust).

### Metode B — AltStore

1. Pasang **AltServer** di komputer Anda, lalu pasang **AltStore** ke iPhone/iPad lewat AltServer.
2. Pastikan komputer dan iPhone berada di Wi-Fi yang sama.
3. Pindahkan file `BerbagiFile-unsigned.ipa` ke iPhone (misalnya lewat AirDrop atau aplikasi **Files**).
4. Buka **AltStore → My Apps → tanda +**, lalu pilih file `.ipa` tersebut.
5. Tunggu hingga BerbagiFile muncul di layar utama.

### Metode C — SideStore

1. Pasang **SideStore** sesuai panduan resminya.
2. Buka SideStore → **My Apps → tanda +**.
3. Pilih `BerbagiFile-unsigned.ipa` dan masukkan Apple ID bila diminta.

### Percayai aplikasi (Trust)

Jika saat dibuka muncul pesan *Untrusted Developer*:

1. Buka **Settings → General → VPN & Device Management**.
2. Pilih profil dengan **Apple ID Anda** di bagian *Developer App*.
3. Ketuk **Trust**, lalu konfirmasi.
4. Buka kembali **BerbagiFile** dari layar utama.

---

## 🔐 Izin yang Diperlukan

### Jaringan Lokal (Local Network)

Saat pertama kali dibuka, iOS akan menampilkan izin:

> *"BerbagiFile mencari dan mengirim file ke perangkat di jaringan lokal Anda."*

Ketuk **Allow (Izinkan)**. Tanpa izin ini, aplikasi tidak dapat menemukan perangkat lain.

Jika Anda terlanjur menolak, aktifkan kembali di:

**Settings → Privacy & Security → Local Network → BerbagiFile → ON**

---

## 📖 Panduan Penggunaan

### 1. Hubungkan perangkat ke jaringan yang sama

Pilih salah satu cara:

- **Wi-Fi yang sama** — iPhone dan perangkat lain tersambung ke router/Wi-Fi yang sama.
- **Hotspot** — aktifkan **Personal Hotspot** di iPhone (atau hotspot di perangkat lain) lalu sambungkan perangkat satunya.

> Internet tidak diperlukan; yang penting keduanya berada di jaringan lokal yang sama.

### 2. Buka BerbagiFile

Buka aplikasi di iPhone/iPad dan di perangkat lain yang ingin dihubungkan. Aplikasi mencari perangkat di jaringan lokal melalui layanan Bonjour (`_berbagifile._tcp`).

### 3. Mengirim dan menerima file

1. Pilih perangkat tujuan yang tampil di aplikasi.
2. Pilih file yang ingin dikirim.
3. Penerima menyetujui permintaan transfer.
4. Pantau progres hingga selesai.

### 4. Mengakses file yang diterima

Aplikasi ini mengaktifkan akses folder lewat aplikasi **Files**. Buka:

**Files → Browse → On My iPhone (atau On My iPad) → BerbagiFile**

Anda juga dapat membuka file dari aplikasi lain lewat tombol **Share / Bagikan**.

---

## 🧯 Mengatasi Masalah

| Masalah | Solusi |
|---|---|
| Aplikasi tidak bisa dipasang | Pastikan **Developer Mode** aktif dan iOS Anda 16.0 atau lebih baru |
| Muncul *Untrusted Developer* | Ikuti langkah [Percayai aplikasi](#percayai-aplikasi-trust) |
| Aplikasi tiba-tiba tidak bisa dibuka setelah beberapa hari | Masa berlaku Apple ID gratis (7 hari) habis; pasang atau *refresh* ulang lewat alat sideload |
| Perangkat lain tidak muncul | Pastikan satu jaringan dan izin **Local Network** aktif untuk BerbagiFile |
| Izin Local Network tidak muncul | Hapus aplikasi, pasang ulang, lalu buka kembali |
| Jaringan kantor/kampus memblokir | Gunakan hotspot sebagai jaringan penghubung |
| File yang diterima tidak ditemukan | Cek **Files → On My iPhone → BerbagiFile** |

---

## 🗑️ Menghapus Aplikasi

Tekan lama ikon **BerbagiFile** di layar utama → **Remove App** → **Delete App**.

---

## ℹ️ Tentang

| | |
|---|---|
| **Aplikasi** | BerbagiFile |
| **Versi iOS** | 1.0 |
| **Bundle ID** | `id.berbagifile.app` |
| **Developer** | Jany Loji |
| **Deskripsi** | Aplikasi ini digunakan untuk berbagi file dengan menerapkan transfer dan receive menggunakan sinyal Wi-Fi AP & Client |

<div align="center">

Dibuat dengan ❤️ oleh **Jany Loji** · RSUD Kwaingga

</div>
