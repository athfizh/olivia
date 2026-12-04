# PlayTest ID — Game & App Testing Platform

![Laravel](https://img.shields.io/badge/Laravel_12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Filament](https://img.shields.io/badge/Filament_v5-FDAE4B?style=for-the-badge&logo=laravel&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Platform dua sisi yang mempertemukan developer aplikasi dengan tester nyata.** Developer membutuhkan 14 hari pengujian berkelanjutan untuk memenuhi syarat Google Play Console; tester mencari penghasilan tambahan. PlayTest ID menjembatani keduanya dengan pelacakan otomatis, bukan screenshot manual.

Arsitektur **hybrid wrapper**: backend Laravel 12 + Filament v5, klien Android native Kotlin yang menjalankan `UsageStatsManager` di background service.

[![GitHub last commit](https://img.shields.io/github/last-commit/athfizh/olivia?style=flat-square&color=f472b6)](https://github.com/athfizh/olivia)
[![Repo size](https://img.shields.io/github/repo-size/athfizh/olivia?style=flat-square&color=60a5fa)](https://github.com/athfizh/olivia)

---

<!-- ============================================================
     FOOTER: tempel blok di bawah ini di PALING BAWAH file README
     ============================================================ -->

---

## 🛠️ Tech Stack

| Layer | Teknologi |
|---|---|
| **Backend Framework** | Laravel 12 |
| **Admin Panel** | Filament v5 (3 panel: Admin, Developer, Tester) |
| **Language** | PHP 8.3+, Kotlin |
| **Database** | MySQL |
| **Frontend** | Blade, Tailwind CSS, Vite |
| **Android Client** | Kotlin, WebView, `UsageStatsManager`, Foreground Service |
| **Auth** | Filament Auth, multi-panel guard |
| **Version Control** | Git & GitHub |

## 📚 Referensi

| Referensi | Tautan |
|---|:---:|
| Laravel 12 Documentation | [Akses Docs](https://laravel.com/docs/12.x) |
| Filament v5 Documentation | [Akses Docs](https://filamentphp.com/docs) |
| Android `UsageStatsManager` | [Akses Docs](https://developer.android.com/reference/android/app/usage/UsageStatsManager) |
| Android Foreground Services | [Akses Docs](https://developer.android.com/develop/background-work/services/foreground-services) |
| Google Play Console — Closed Testing | [Akses Docs](https://support.google.com/googleplay/android-developer/answer/9845334) |
| Kotlin Documentation | [Akses Docs](https://kotlinlang.org/docs/home.html) |

---

## 👨‍💻 Author

**Athaulla Hafizh** — D-IV Teknik Informatika, Politeknik Negeri Malang

[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:athaullahafizh@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/athaullahafizh/)
[![Portfolio](https://img.shields.io/badge/Portfolio-111111?style=flat-square&logo=googlechrome&logoColor=white)](https://athfizh.github.io/portofolio-athaulla-hafizh/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/athfizh)

---

<div align="center">

<sub>🎮 PlayTest ID — zero-friction testing, tracked automatically</sub>

</div>

## 🏗️ Teknologi & Arsitektur Utama

1. **Backend Framework**: Laravel 12
2. **Admin/Dashboard Panel**: Filament v5 (Terdiri dari 3 Panel: `Admin`, `Developer`, `Tester`)
3. **Frontend Asset Tooling**: Vite & Tailwind CSS
4. **Android Client**: Kotlin (WebView + `UsageStatsManager` Background Service)

---

## 📜 ATURAN KODE (WAJIB DIBACA OLEH AI AGENT)

Bagi AI Agent atau developer yang akan melanjutkan proyek ini, **ATURAN INI MUTLAK DAN TIDAK BOLEH DILANGGAR**:

1. **Konvensi Database (SINGULAR)**:
   Semua nama tabel di database **WAJIB berbentuk tunggal (Singular)**.
   - ✅ Benar: `user`, `misi`, `aplikasi`, `misi_anggota`, `paket`, `pembayaran`.
   - ❌ Salah: `users`, `misis`, `aplikasis`, `packages`.
   - *Catatan: Model Eloquent diatur dengan `protected $table = 'nama_tabel';` secara eksplisit.*

2. **Arsitektur Controller (INVOKABLE)**:
   Semua API Controller baru **WAJIB** menggunakan **Single Action Controller** (metode `__invoke()`). Jangan membuat controller tradisional berbasis REST/CRUD untuk endpoint API.

3. **Styling & Tampilan**:
   UI harus berkelas, modern, dan menggunakan *micro-animations* atau gradient (bisa pakai custom CSS di Filament).

---

## 🎯 Fitur Unggulan: Zero-Friction Auto-Tracking

Ini adalah fitur inti (flagship) dari PlayTest ID. Daripada meminta tester terus-menerus mengambil *screenshot* secara manual, sistem melacak durasi penggunaan aplikasi secara otomatis.

### Alur Kerja (Workflow):
1. **Developer Membuat Misi**: Developer membuat kampanye (Misi) dan mengunggah detail aplikasi.
2. **Perekrutan Tester**: Developer menyalin daftar email tester (`MisiAnggota`) untuk diundang via Google Play Console.
3. **Magic Auto-Detect (Input Link)**: 
   - Setelah Google meng-ACC aplikasi, Developer menekan tombol **"Input Link Aplikasi"** di menu *Kelola Tester*.
   - Developer memasukkan link Play Store (contoh: `https://play.google.com/store/apps/details?id=com.namadev.game`).
   - Sistem **secara otomatis mengekstrak `package_name`** (`com.namadev.game`) menggunakan *Regex* tanpa developer perlu mengetik manual. Status misi berubah menjadi `running`.
4. **Android Background Tracking**:
   - Tester menginstal aplikasi PlayTest ID (Hybrid Kotlin).
   - Aplikasi Android menjalankan *Background Service* menggunakan `UsageStatsManager` untuk memantau aplikasi apa yang sedang dibuka di layar depan (*foreground*).
   - Jika `package_name` cocok, aplikasi mengirimkan *Ping* (POST request) ke server Laravel setiap 30 detik.
5. **Real-Time Progress**:
   - **Dashboard Tester (`MisiSaya.php`)**: Menampilkan bar progress ungu secara *real-time* (contoh: `30 / 180 dtk`).
   - **Dashboard Developer (`PantauProgress.php`)**: Developer dapat melihat matriks 14-hari dan bar progress Auto-Tracking dari semua testernya.

---

## 🗄️ Struktur Database Penting (Modul Tracking)

- **`aplikasi`**: Menyimpan master data aplikasi milik developer (`id`, `developer_id`, `nama`, `package_name`).
- **`misi`**: Menyimpan detail kampanye (`id`, `id_user`/developer, `nama_aplikasi`, `aplikasi_id`, `status`, `total_durasi_detik`, dll).
- **`misi_anggota`**: Menyimpan relasi Tester yang bergabung ke Misi (`id`, `id_misi`, `id_user`/tester, `status`).
- **`misi_sub`**: Menyimpan history/tugas harian selama 14 hari (`id`, `id_misi`, `id_user`, `hari_ke`, `status`, `image`).

---

## 📡 API Endpoint (Android to Laravel)

**`POST /api/track-session`**
Dikelola oleh `TrackSessionController::__invoke()`.

**Payload (JSON):**
```json
{
    "tester_id": 123,
    "package_name": "com.namadev.game",
    "durasi_tambahan_detik": 30
}
```
**Logika Server:**
1. Mencari `Aplikasi` berdasarkan `package_name`.
2. Mencari `Misi` aktif yang terhubung dengan `tester_id` dan aplikasi tersebut (dengan `status = 'running'`).
3. Melakukan *increment* pada `misi.total_durasi_detik`.
4. Jika total mencapai target (misal 180 detik), status misi otomatis diselesaikan.

---

## 🧪 Panduan Testing & Pengembangan

1. **Membuat Data Dummy**:
   Jalankan script di terminal untuk mengisi database dengan sampel data lengkap (Developer, Tester, Paket, Aplikasi, dan Misi):
   ```bash
   php artisan tinker create_dummy.php
   ```
   * Akun Developer: `dev_dummy@playtest.id` / `password`
   * Akun Tester: `tester_dummy@playtest.id` / `password`

2. **Testing UI/Dashboard di Local**:
   - Jika menggunakan Emulator Android, terkadang aset CSS/JS Filament gagal dimuat karena Vite Dev Server berjalan di `localhost` komputer.
   - **Solusi Wajib**: Matikan `npm run dev`, dan jalankan:
     ```bash
     npm run build
     ```
   - Lalu jalankan server PHP:
     ```bash
     php artisan serve --host=0.0.0.0 --port=8000
     ```

3. **Simulasi Tracking (Tanpa Emulator)**:
   Gunakan tools seperti **Thunder Client / Postman** untuk menembak endpoint `/api/track-session` sesuai payload JSON di atas. Refresh Dashboard Developer/Tester untuk melihat pergerakan Progress Bar.

---

## 📌 Catatan Historis (Bugs Resolved)
- Regex rendering logo image yang rusak telah diperbaiki dengan endpoint Wikimedia `Special:FilePath`.
- Konflik `TesterPanelProvider` saat registrasi halaman `MisiSaya` telah diatasi.
- Input package_name tidak lagi manual di awal, melainkan menggunakan sistem ekstrak URL di aksi "Input Link Aplikasi".

---

## 🚀 LATEST UPDATES (12 Mei 2026)

### 🛠️ Android Auto-Tracking Improvements
- **Foreground Service**: Implementasi `startForeground` agar service pelacakan tidak dimatikan oleh sistem Android (tetap stabil di latar belakang).
- **UsageEvents Logic**: Sistem deteksi aplikasi aktif kini menggunakan `UsageEvents` (bukan hanya `queryUsageStats`) sehingga sangat responsif saat user berpindah aplikasi lewat *Recent Apps*.
- **API `/api/track-session`**:
  - Mendukung pencarian `LIKE` untuk mencocokkan *Package Name* murni dengan URL Play Store yang panjang.
  - Data durasi kini disimpan per-tester di tabel `misi_anggota.total_durasi_detik`.

### 📊 Web & Logic Refinement
- **Mission Progress Capping**: Penambahan logika pembatasan agar hari aktif tidak melebihi 14 hari (mencegah progress bar melampaui 100% atau data error).
- **Auto-Extraction UI**: Input `link_aplikasi` pada form misi kini otomatis mengekstrak *Package Name* (ID) saat user mem-paste URL lengkap Play Store.
- **Database Schema**: Penambahan kolom `total_durasi_detik` pada tabel `misi_anggota` melalui migrasi terbaru.

### 📝 Notes for Next Session
- **Local Testing**: Gunakan IP lokal laptop (contoh: `192.168.1.78`) di `.env` dan `UsageTrackerService.kt` jika ingin mencoba di HP fisik (Samsung J7 Prime).
- **Server**: Selalu jalankan `php artisan serve --host=0.0.0.0` untuk testing jaringan lokal.
- **Database**: Pastikan MySQL di Laragon menyala sebelum membuka emulator.

---

## 🛠️ Tech Stack

| Layer | Teknologi |
|---|---|
| **Backend Framework** | Laravel 12 |
| **Admin Panel** | Filament v5 (3 panel: Admin, Developer, Tester) |
| **Language** | PHP 8.3+, Kotlin |
| **Database** | MySQL |
| **Frontend** | Blade, Tailwind CSS, Vite |
| **Android Client** | Kotlin, WebView, `UsageStatsManager`, Foreground Service |
| **Auth** | Filament Auth, multi-panel guard |
| **Version Control** | Git & GitHub |

## 📚 Referensi

| Referensi | Tautan |
|---|:---:|
| Laravel 12 Documentation | [Akses Docs](https://laravel.com/docs/12.x) |
| Filament v5 Documentation | [Akses Docs](https://filamentphp.com/docs) |
| Android `UsageStatsManager` | [Akses Docs](https://developer.android.com/reference/android/app/usage/UsageStatsManager) |
| Android Foreground Services | [Akses Docs](https://developer.android.com/develop/background-work/services/foreground-services) |
| Google Play Console — Closed Testing | [Akses Docs](https://support.google.com/googleplay/android-developer/answer/9845334) |
| Kotlin Documentation | [Akses Docs](https://kotlinlang.org/docs/home.html) |

---

## 👨‍💻 Author

**Athaulla Hafizh** — D-IV Teknik Informatika, Politeknik Negeri Malang

[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:athaullahafizh@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/athaullahafizh/)
[![Portfolio](https://img.shields.io/badge/Portfolio-111111?style=flat-square&logo=googlechrome&logoColor=white)](https://athfizh.github.io/portofolio-athaulla-hafizh/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/athfizh)

---

<div align="center">

<sub>🎮 PlayTest ID — zero-friction testing, tracked automatically</sub>

</div>

