# Jurnal Absensi Mahasiswa

> **UAS Pemrograman Multi Platform Lanjutan (IT312)** — Upgrade dari Project UTS  
> Fakultas Teknologi Informasi, Institut Sains dan Bisnis Atma Luhur Pangkalpinang  
> Dosen: Rezky Yuranda, M.Kom | Kelompok: **TA5J (Team SAR+H)**

---

## Anggota Kelompok

| No | NIM | Nama Mahasiswa | Peran |
|---|---|---|---|
| 1 | 2411500011 | Sandi Kurniawan | `main.dart`, `models/`, identitas aplikasi (`com.teamsarh.jurnalabsensi`), ikon, signing, build APK release, `models_test.dart` |
| 2 | 2411500014 | Hafizh Risqullah Iskandarsyah | `providers/` (`AuthProvider`, `JournalProvider`, `ApiProvider`, `ViewState`), sesi pertemuan client-side, anti-duplikat per sesi, `providers_test.dart` |
| 3 | 2411500005 | Rezaldi Pratama | `screens/`, `widgets/`, animasi Explicit (`SplashScreen`) & Hero (`UserListScreen` ke `UserDetailScreen`), widget test |
| 4 | 2411500039 | Anugrah Akbar | `services/`, `theme/`, Platform Channel Kotlin (`MainActivity.kt` & `native_service.dart`), `native_service_test.dart` |

---

## Fitur Aplikasi

### Fitur UTS
- **Firebase Auth**: Register, Login, Logout, dan auth state listener `Stream<User?>` (`authStateChanges()`) dengan `dispose()` subscription.
- **Cloud Firestore CRUD**: Koleksi `journals` (`CollectionReference`) dengan field `{nim, status, note, session, createdAt (Timestamp)}`. Mendukung tambah, lihat realtime (`snapshots()`), single-fetch (`get()`), ubah, dan hapus tanpa `orderBy` Firestore (sorting, filter, pengelompokan sesi pertemuan, dan validasi anti-duplikat dilakukan di sisi client).
- **State Management**: 3 `ChangeNotifier` dalam `MultiProvider` (`AuthProvider`, `JournalProvider`, `ApiProvider`) dengan pola `ViewState` (`initial`, `loading`, `loaded`, `empty`, `error`).
- **REST API Dio**: Daftar mahasiswa read-only dari ReqRes (`https://reqres.in/api/users`) dengan loading, error + retry, dan empty state.
- **Navigasi 4 Layar**: Login/Register, Home CRUD (tab Absensi), List API (tab Mahasiswa), dan Detail API.

### Fitur UAS
- **Animasi (2 kategori berbeda)**:
  - **Explicit**: `SplashScreen` (`SingleTickerProviderStateMixin`, `AnimationController` + `Interval` + `Tween`, `forward()`, `dispose()`).
  - **Hero**: Transisi avatar mahasiswa (`tag: avatar_<id>`) dari `UserListScreen` ke `UserDetailScreen`.
- **Platform Channel (`MethodChannel`)**: Channel `com.teamsarh.jurnalabsensi/native` antara `lib/services/native_service.dart` dan `MainActivity.kt` untuk `showToast`, `vibrate`, dan `getBatteryLevel`.
- **Testing**: 32 test lulus (`flutter test`) terdiri dari 3 file unit test (`models_test.dart`, `providers_test.dart`, `native_service_test.dart`) dan 4 file widget test (`login_screen_test.dart`, `home_screen_test.dart`, `splash_screen_test.dart`, `status_stamp_selector_test.dart`).
- **Build APK Release & Identitas**: `applicationId` `com.teamsarh.jurnalabsensi`, `android:label` `Jurnal Absensi`, ikon kustom `assets/icon/icon.png` (`flutter_launcher_icons`), dan `android/key.properties` + `*.jks` di `.gitignore`.

---

## Screenshot

| Splash | Login | Home (Absensi Kelas) | Tambah Absensi |
|---|---|---|---|
| <img src="docs/screenshots/1_splash.jpg" width="180" alt="Splash" /> | <img src="docs/screenshots/2_login.jpg" width="180" alt="Login" /> | <img src="docs/screenshots/3_home.jpg" width="180" alt="Home Absensi Kelas" /> | <img src="docs/screenshots/4_form.jpg" width="180" alt="Tambah Absensi" /> |

| Buat Sesi Pertemuan | Daftar Mahasiswa (API) | Pilih Mahasiswa | Konfirmasi Logout |
|---|---|---|---|
| <img src="docs/screenshots/5_sesi.jpg" width="180" alt="Buat Sesi Pertemuan" /> | <img src="docs/screenshots/6_mahasiswa.jpg" width="180" alt="Daftar Mahasiswa" /> | <img src="docs/screenshots/7_picker.jpg" width="180" alt="Pilih Mahasiswa" /> | <img src="docs/screenshots/8_logout.jpg" width="180" alt="Konfirmasi Logout" /> |

---

## Cara Menjalankan Aplikasi

1. **Clone repository & pindah ke branch `uas`**
   ```bash
   git clone -b uas https://github.com/Tim-SAR-H/Projek_Jurnal_Absensi.git
   cd Projek_Jurnal_Absensi
   ```

2. **Pasang dependensi**
   ```bash
   flutter pub get
   ```

3. **Konfigurasi Firebase (`flutterfire configure`)**  
   File `lib/firebase_options.dart` sudah di-commit dan tidak dimasukkan ke `.gitignore`, sehingga project dapat langsung dijalankan. Jika ingin menghubungkan ke project Firebase sendiri:
   ```bash
   npm install -g firebase-tools
   dart pub global activate flutterfire_cli
   firebase login
   flutterfire configure
   ```
   Aktifkan **Authentication (Email/Password)** dan **Cloud Firestore** di Firebase Console.

4. **Verifikasi, jalankan, dan build APK release**
   ```bash
   flutter analyze
   flutter test
   flutter run
   flutter build apk --release
   ```

---

## Link Video

- **UAS**: Presentasi langsung di kelas
- **UTS**: [Link Video UTS](https://drive.google.com/drive/folders/17JrUx3zqubZNeFm8PP4xlk9Lfozna0XS?usp=sharing)
