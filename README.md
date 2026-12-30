# Jiwoo App

Aplikasi mobile berbasis **Flutter** untuk manajemen catatan dan produktivitas harian yang dilengkapi autentikasi, integrasi API, operasi CRUD, serta berbagai fitur pendukung fokus.

## Fitur Utama
- **Autentikasi (Auth):** Login dan manajemen sesi pengguna.
- **CRUD & Integrasi API:** Tambah, baca, ubah, dan hapus data yang terhubung dengan REST API.
- **Pagination:** Pemuatan data secara bertahap agar performa aplikasi tetap ringan dan nyaman.
- **Notifikasi Lokal:** Pemberitahuan langsung di perangkat pengguna.

## Fitur Tambahan
- **Pomodoro Timer:** Pengatur waktu fokus untuk membantu sesi kerja atau belajar.
- **Scheduled Reminders:** Pengingat terjadwal untuk agenda dan tugas penting.
- **Analytics Dashboard:** Ringkasan statistik aktivitas pengguna.
- **Search & Pin:** Pencarian cepat dan penyematan catatan prioritas.
- **Markdown Export:** Ekspor catatan ke dalam format Markdown.

## Teknologi & Dependensi
- **Framework:** Flutter (Dart)
- **State Management:** `provider`
- **Networking:** `http`
- **Local Storage:** `shared_preferences`
- **Notifikasi:** `flutter_local_notifications`

## Cara Menjalankan Proyek

### Prasyarat
- Flutter SDK sudah terpasang
- Android Studio atau VS Code dengan plugin Flutter & Dart
- Emulator Android atau perangkat fisik (USB Debugging aktif)

### Langkah Instalasi
1. Clone repositori ini:
   ```bash
   git clone [https://github.com/shahansyah/jiwoo_app.git](https://github.com/shahansyah/jiwoo_app.git)
   ```
2. Masuk ke folder proyek:
   ```bash
   cd jiwoo_app
   ```
3. Unduh semua dependensi:
   ```bash
   flutter pub get
   ```
4. Jalankan aplikasi:
   ```bash
   flutter run
   ```
   *(Atau buka folder proyek di Android Studio lalu klik **Pub get** dan tekan tombol **Run**.)*

## Struktur Proyek
```text
jiwoo_app/
├── android/         # Konfigurasi native Android
├── ios/             # Konfigurasi native iOS
├── lib/             # Source code utama aplikasi Flutter
├── test/            # Unit & widget test
└── pubspec.yaml     # Konfigurasi proyek dan daftar dependensi
```

## Tim Pengembang
| Nama | NIM | GitHub | Peran |
| :--- | :--- | :--- | :--- |
| *(Isi Nama)* | *(Isi NIM)* | [@shahansyah](https://github.com/shahansyah) | *(Isi Peran)* |
| *(Isi Nama)* | *(Isi NIM)* | [@def-dhana](https://github.com/def-dhana) | *(Isi Peran)* |
| *(Isi Nama)* | *(Isi NIM)* | [@HaikalRafi](https://github.com/HaikalRafi) | *(Isi Peran)* |
