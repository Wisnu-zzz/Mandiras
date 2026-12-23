# MANDIRAS — PWA Pura Mandira Taman Sari (Laravel)

Platform Komunitas Spiritual dan Operasional Pura Mandira Taman Sari Palopo berbasis **Progressive Web App (PWA)** dengan **Laravel 11/12**, Tailwind CSS, dan SQLite.

---

## 🌟 Fitur Utama

### 1. PWA (Progressive Web App) Native Capabilities
- **Web App Manifest (`/manifest.json`)**: Konfigurasi lengkap standalone app, orientasi potret, tema warna Deep Navy (`#0B172B`) dan Primary Navy (`#10213D`), ikon 192x192, 512x512, maskable icon, dan pintasan layar (shortcuts).
- **Service Worker Caching (`/sw.js`)**: Strategi *Network First dengan Cache Fallback* untuk halaman navigasi, serta *Stale-While-Revalidate* untuk aset gambar dan file statis.
- **Halaman Offline Cadangan (`/offline`)**: Tampilan offline bernuansa pura Bali yang tetap memberikan akses ke panduan doa dan jadwal persembahyangan tersimpan saat koneksi internet terputus.
- **Banner Deteksi Offline Real-time**: Indikator otomatis saat perangkat umat berpindah status online/offline.
- **Banner Instalasi Aplikasi (A2HS)**: Tombol interaktif untuk memasang aplikasi Mandiras langsung ke layar beranda ponsel atau desktop (`beforeinstallprompt`).
- **Navigasi Mobile App Bar**: Bottom navigation bar khas aplikasi mobile native untuk kemudahan navigasi umat.

### 2. Modul Umat (Devotee Portal)
- **Beranda (Home)**: Banner upacara terdekat dengan aksen motif Candi Bentar, akses cepat layanan, jadwal sembahyang hari ini, dan kegiatan ngayah unggulan.
- **Jadwal Sembahyang (`/schedule`)**: Waktu Tri Sandhya harian dan upacara suci dengan filter kategori (*Tri Sandhya, Purnama, Tilem, Odalan*).
- **Kalender Saka & Rahina (`/calendar`)**: Kalender Saka 1948 interaktif dengan penanggalan Sasih Bali, navigasi bulan, dan penanda hari suci.
- **Kegiatan & Ngayah (`/activities`)**: Informasi gotong royong, latihan Sekaa Gong, dan siraman rohani dilengkapi konfirmasi kehadiran umat (**RSVP**).
- **Warta & Pengumuman (`/announcements`)**: Surat edaran resmi pengurus pura dengan penanda sematan (*Pinned*).
- **Galeri Pura (`/gallery`)**: Dokumentasi piodalan agung, rangkaian canang sari/banten, dan aktivitas Bale Gong.
- **Panduan Doa Puja Tri Sandhya & Panca Sembah (`/panduan-puja`)**: Tuntunan mantram suci Tri Sandhya bait 1–6 (Latin dan arti bahasa Indonesia) serta tata urutan Kramaning Sembah (Panca Sembah).
- **Kartu Identitas Digital Umat (`/profile`)**: Kartu tanda anggota digital dengan ID Pura (contoh: `PMTS-0412`), status verifikasi, preferensi pengingat puja, dan bahasa tampilan.
- **Notifikasi (`/notifications`)**: Kotak masuk pengingat upacara dan warta pura.

### 3. Modul Pengurus Pura (Admin Portal)
- **Dasbor KPI (`/admin`)**: Ringkasan metrik total umat, umat terverifikasi, jadwal aktif, pengumuman, dan total partisipasi ngayah (RSVP).
- **Manajemen Jadwal (`/admin/schedules`)**: Tambah, edit, dan hapus jadwal persembahyangan.
- **Manajemen Kalender Saka (`/admin/calendar`)**: Tambah dan kelola hari suci, purnama, tilem, dan odalan.
- **Manajemen Pengumuman (`/admin/announcements`)**: Terbitkan warta, edit, hapus, dan atur status sematan (*Pin/Unpin*).
- **Direktori Umat (`/admin/devotees`)**: Data seluruh krama pura terdaftar dengan verifikasi anggota 1-klik.
- **Manajemen Galeri (`/admin/gallery`)**: Unggah dan kelola album foto dokumentasi pura.

---

## 🗄️ Konfigurasi & File Database

Aplikasi telah terhubung ke **MySQL (XAMPP)** secara otomatis:

- **Nama Database**: `mandiras`
- **Host**: `127.0.0.1:3306`
- **Username**: `root`
- **Password**: *(kosong / blank)*
- **Akses phpMyAdmin**: Buka peramban di `http://localhost/phpmyadmin` lalu pilih database `mandiras`.
- **File Dump SQL**: Berkas [mandiras.sql](file:///d:/proyekWBF/UAS/mandiras-laravel/mandiras.sql) telah disediakan di folder proyek untuk keperluan import atau pengumpulan tugas.

Jika ingin melakukan migrasi ulang dan pengisian data contoh:
```bash
php artisan migrate:fresh --seed
```

---

## 🔑 Akun Demo (1-Klik Login Tersedia di Halaman Masuk)

Pada halaman login (`/login`), telah disediakan tombol **1-Klik Masuk Cepat** untuk kemudahan pengujian:

| Peran (Role) | Nama | Email / ID Pura | Kata Sandi |
| :--- | :--- | :--- | :--- |
| **Umat (Devotee)** | Wisnu | `wisnu@mandiras.id` / `PMTS-0412` | `mandiras123` |
| **Pengurus (Admin)** | Admin Pura | `admin.pura@mandiras.id` / `PMTS-ADMIN` | `mandiras123` |

*Catatan: Pendaftaran umat baru (`/register`) juga langsung menerbitkan ID Pura otomatis (`PMTS-04xx`).*

---

## 🚀 Panduan Menjalankan Aplikasi

1. **Buka terminal dan masuk ke folder proyek:**
   ```bash
   cd mandiras-laravel
   ```

2. **Jalankan web server Laravel:**
   ```bash
   php artisan serve
   ```

3. **Buka aplikasi di peramban web:**
   Akses `http://localhost:8000` di Google Chrome, Microsoft Edge, Safari, atau Firefox.

4. **Uji Fitur PWA:**
   - Buka DevTools (`F12`) -> tab **Application** / **Lighthouse** -> **Progressive Web App**.
   - Cek **Manifest**: Valid, ikon 192x192 & 512x512 terdeteksi.
   - Cek **Service Worker**: Status `Activated and is running`.
   - Cek **Offline Mode**: Di tab Network pilih `Offline`, lalu muat ulang halaman atau klik tautan; aplikasi akan menampilkan data tersimpan dan halaman fallback offline secara mulus.
   - Cek **Install App**: Klik tombol "Install" pada banner atas atau ikon install di bilah alamat browser.
