<div align="center">
  <h1>YaraNime — Public Releases</h1>
  <p><b>Repositori distribusi resmi file instalasi (<code>.apk</code>) aplikasi Android YaraNime.</b></p>

  [![Latest Release](https://img.shields.io/github/v/release/fhriijrtt/YaraNime-Release?label=Latest%20Release&color=0EA5E9&style=for-the-badge&logo=github)](https://github.com/fhriijrtt/YaraNime-Release/releases/latest)
  [![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84.svg?style=for-the-badge&logo=android)](https://github.com/fhriijrtt/YaraNime-Release/releases/latest)
  [![Variants](https://img.shields.io/badge/APK-64--bit%20%7C%2032--bit%20%7C%20Universal-0284C7.svg?style=for-the-badge)](#unduh-versi-terbaru)

  <br>

  **[Web Landing Page (yara-nime.vercel.app)](https://yara-nime.vercel.app/)** &bull; **[Semua Rilis](https://github.com/fhriijrtt/YaraNime-Release/releases)** &bull; **[Portofolio fhrii](https://fhaori.vercel.app/)**
</div>

---

## Unduh Versi Terbaru

Seluruh tautan di bawah otomatis mengarah ke **rilis terbaru** tanpa perlu login akun GitHub atau mengekstrak file ZIP:

| Varian APK | File Unduhan | Arsitektur | Keterangan & Rekomendasi |
|---|---|---|---|
| **64-bit (ARM64)** | **[YaraNime-arm64.apk](https://github.com/fhriijrtt/YaraNime-Release/releases/latest/download/YaraNime-arm64.apk)** | `arm64-v8a` | **Direkomendasikan** — Paling ringan dan optimal untuk hampir semua HP Android modern. |
| **32-bit (ARMv7)** | **[YaraNime-arm32.apk](https://github.com/fhriijrtt/YaraNime-Release/releases/latest/download/YaraNime-arm32.apk)** | `armeabi-v7a` | Untuk HP Android 32-bit atau perangkat keluaran lama. |
| **Universal** | **[YaraNime-universal.apk](https://github.com/fhriijrtt/YaraNime-Release/releases/latest/download/YaraNime-universal.apk)** | `arm64-v8a` + `armeabi-v7a` | Kompatibel di hampir semua perangkat Android jika ragu memilih versi HP. |
| **Checksum** | **[SHA256SUMS.txt](https://github.com/fhriijrtt/YaraNime-Release/releases/latest/download/SHA256SUMS.txt)** | Verifikasi SHA-256 | Digunakan untuk memastikan keaslian dan integritas file APK. |

> [!TIP]
> Bingung memilih? Gunakan **`YaraNime-arm64.apk`** terlebih dahulu. Jika perangkat menolak instalasi karena arsitektur tidak cocok, gunakan **`YaraNime-universal.apk`** atau **`YaraNime-arm32.apk`**.

---

## Cara Install di Android

1. **Unduh APK** sesuai arsitektur perangkat dari tabel di atas (atau melalui [yara-nime.vercel.app](https://yara-nime.vercel.app/)).
2. **Buka file `.apk`** dari notifikasi browser atau folder **Unduhan / Downloads**.
3. Jika Android meminta izin keamanan, aktifkan **Izinkan dari sumber ini** untuk browser/file manager Anda, lalu ketuk **Install**.

> [!NOTE]
> **Update ke versi baru:** Anda cukup menginstal APK terbaru langsung menimpa aplikasi lama **tanpa perlu uninstall**. Riwayat tontonan, bookmark, profil lokal, dan video unduhan akan tetap aman di perangkat.

---

## Verifikasi Integritas File (Opsional)

Setiap rilis menyertakan berkas [`SHA256SUMS.txt`](https://github.com/fhriijrtt/YaraNime-Release/releases/latest/download/SHA256SUMS.txt) untuk memverifikasi keaslian file APK yang Anda unduh:

**Linux / macOS:**
```bash
sha256sum -c SHA256SUMS.txt
```

**Windows (PowerShell):**
```powershell
Get-FileHash .\YaraNime-arm64.apk -Algorithm SHA256
```

---

## Tentang Data & Privasi

- **Tersimpan Lokal di Perangkat:** Riwayat tontonan, bookmark, statistik, profil lokal, dan pengaturan disimpan di database **SQLite** pada HP Anda.
- **Backup & Restore:** Anda dapat mengekspor dan memulihkan database SQLite kapan saja melalui menu Pengaturan di aplikasi.
- **Catatan Rilis Lengkap:** Lihat seluruh riwayat versi dan changelog di tab **[Releases](https://github.com/fhriijrtt/YaraNime-Release/releases)**.
