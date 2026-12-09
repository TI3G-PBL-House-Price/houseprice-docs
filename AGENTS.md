# Agent Instructions & Project Context (HousePrice)

Berkas ini adalah panduan operasional kontekstual untuk AI Coding Assistant (LLM/Agent) saat membaca, mengedit, atau menghasilkan kode pada repositori proyek HousePrice.

---

## 1. Identitas, Arsitektur & Batasan Proyek
- Proyek ini adalah tugas akhir perkuliahan **Project-Based Learning (PBL) Semester 5 Jurusan Teknologi Informasi Polinema**.
- Model pembelajaran: *Product-Based*. Seluruh luaran kode harus berjalan penuh (*runnable*), teruji, dan siap dideploy ke server staging/production (`https://api.houseprice.me`).
- Struktur repositori di GitHub Organization (`TI3G-PBL-House-Price`):
  1. `houseprice-docs`: Repositori dokumentasi terpusat (PRD, Arsitektur, Kontrak OpenAPI, Standar SQA, Database DDL).
  2. `houseprice-mobile-app`: Aplikasi klien mobile berbasis Flutter.
  3. `houseprice-backend-ml`: Layanan RESTful API, inferensi model ML (XGBoost + NJOP), dan Dashboard Web Admin berbasis Flask & PostgreSQL.
  4. `ml-model-testing`: Repositori eksperimen, exploratory data analysis (EDA), dan pelatihan model Machine Learning.
- **Prinsip Akses Mobile (Public Beranda + Auth Gate):** Halaman Beranda (`HomePage`) dapat diakses secara publik untuk menampilkan statistik pasar DKI Jakarta, sedangkan seluruh fitur transaksional dan personal (`Estimasi`, `Kewajaran`, `KPR`, `Riwayat`, dan `Notifikasi`) dilindungi oleh autentikasi JWT (*Auth Gate*).

---

## 2. Struktur Tim & Aturan Kepemilikan Kode
Agent wajib menjaga konsistensi tanggung jawab 5 anggota tim pada setiap kode dan dokumen yang dihasilkan:
- **Abdul Rahman Hanif Darmawan (PM & QA Integration):** Pemilik arsitektur otentikasi JWT backend, form auth & form input spesifikasi rumah di mobile, skrip pengujian integrasi API & Appium E2E, serta koordinasi kualitas sistem.
- **Muhammad Nuril Huda (ML & Networking):** Pemilik arsitektur training model regresi (`.pkl`), HTTP Networking mobile (`ApiClient`), State Management sesi & notifikasi (`AuthSession`, `NotificationService`), dan controller backend API.
- **Nurfinka Lailasari (Data Cleaning & Local Storage):** Pemilik pembersihan missing values dataset, manajemen penyimpanan sesi aman (`flutter_secure_storage`), layar Splash & Onboarding, modul Profil Pengguna & Riwayat Prediksi personal, serta Software Test Report (STR).
- **Naufal Abid Aurizky (Preprocessing & Business Logic):** Pemilik outlier handling IQR, feature encoding/scaling, logika bisnis evaluasi kelayakan harga properti (`CekKewajaranPage`), kalkulator KPR (anuitas), dan endpoint layanan notifikasi.
- **Jasmine Nasywa Nabila (Data Duplicate & Mobile UI):** Pemilik penanganan data duplikat, UI Design System mobile (komponen form, Light/Dark Mode, carousel onboarding), layar Beranda statistik pasar properti, dan Blackbox Testing (BVA/EP).

---

## 3. Alur Pengguna & Modul Aplikasi Mobile

AI Agent harus mengikuti hierarki alur antarmuka mobile berikut:

1. **Splash Screen (`SplashPage`):** Memeriksa ketersediaan JWT token aktif di `AuthSession` / `flutter_secure_storage` dan mengarahkan otomatis ke Onboarding atau Navigasi Utama.
2. **Onboarding Screen (`OnboardingPage`):** Memuat 3 *slide carousel* edukasi fitur (*Estimasi Harga*, *Simulasi KPR*, *Cek Kewajaran*) dilengkapi tombol *Lewati* dan CTA menuju `MainNavigationPage`.
3. **Auth Module (`LoginPage` & `RegisterPage`):**
   - **Register:** Input nama lengkap, email, nomor HP opsional, password, dan konfirmasi password.
   - **Login:** Input email dan password untuk memperoleh Bearer JWT Token dan menyinkronkan token FCM.
4. **Main Navigation (5 Tab Bottom Navigation Bar — `MainNavigationPage`):**
   - **Tab 1 — Beranda (`HomePage`):** Visualisasi tren rata-rata harga per meter persegi di DKI Jakarta (akses publik) dan kartu akses cepat.
   * **Tab 2 — Estimasi (`PredictFormPage` → `ResultPage`):** Formulir 7 parameter spesifikasi rumah untuk kalkulasi taksiran harga pasar ML; `ResultPage` hanya menampilkan hasil estimasi, ringkasan spesifikasi, dan tombol *"Hitung Ulang"*.
   - **Tab 3 — Kewajaran (`CekKewajaranPage`):** Menu terpisah untuk komparasi harga penawaran penjual terhadap estimasi ML (*Murah*, *Wajar*, *Mahal*).
   - **Tab 4 — KPR (`KprFormPage` → `KprResultPage`):** Simulasi angsuran anuitas dan evaluasi rasio DSR OJK.
   - **Tab 5 — Profil (`ProfilePage`):** Informasi akun, Edit Profil & ubah password, pemilih mode tampilan (**Sistem / Terang / Gelap** via `ThemeController`), akses riwayat, dan tombol *Logout* (atau tampilan guest bila belum masuk).
5. **Unified Header (`HousePriceAppBar`):**
   - Menampilkan logo vektor **Roofline Analytics** (`HousePriceLogo`), judul halaman aktif, tombol **Riwayat** (`HistoryBottomSheet`), serta tombol **Masuk** (tamu) atau ikon **Notifikasi** (`NotificationPage` + *unread badge*) untuk pengguna terautentikasi.

---

## 4. Konvensi Teknis Wajib (Rules for Code Generation)

### A. Python & Flask Backend
- Gunakan **Python 3.11+**.
- **Keamanan Kredensial:** Seluruh kata sandi pengguna wajib di-hash menggunakan `bcrypt` dengan minimal 12 *salt rounds*. Dilarang menyimpan kata sandi dalam bentuk *plain text*.
- **Mekanisme Autentikasi:** Menerapkan JSON Web Token (JWT) dengan algoritma HS256. Setiap token wajib memuat `user_id`, `email`, `jti`, `token_version`, dan `exp`.
- **Middleware Proteksi:** Wajib menggunakan decorator otentikasi (`@token_required`) untuk memvalidasi header `Authorization: Bearer <token>` dan mencocokkan `token_version` di DB pada endpoint privat (`/api/v1/predict`, `/api/v1/auth/me`, `/api/v1/auth/profile`, `/api/v1/notifications/*`).
- **Pencatatan Inferensi:** Endpoint `POST /api/v1/predict` wajib mengeksekusi model XGBoost (+ fitur `njop/m2` dan `total_njop_land`) dan menyimpan log ke tabel `prediction_logs` dengan `user_id`.
- **Serialisasi Model ML:** Berkas model disimpan menggunakan `joblib` (`.pkl`).
- **Format Respons API:** Seluruh endpoint wajib mengembalikan struktur JSON konsisten (`status`, `data`, `message`).

### B. Mobile Flutter
- Gunakan **Flutter 3.x** / **Dart SDK ^3.13.2** dengan kepatuhan penuh terhadap **Sound Null Safety**.
- **Arsitektur Folder (Feature-First):**
  - `lib/core/`: `constants/`, `network/` (`api_client.dart`, `api_constants.dart`), `notifications/` (`push_notification_service.dart`), `session/` (`auth_session.dart`), `theme/` (`app_color_palette.dart`, `app_theme.dart`, `theme_controller.dart`), `validators/`, `widgets/` (`house_price_app_bar.dart`, `house_price_logo.dart`, `gradient_button.dart`, `custom_text_field.dart`, `section_card.dart`, `status_badge.dart`).
  - `lib/features/`: `auth/`, `history/`, `home/`, `kpr/`, `navigation/`, `notification/`, `onboarding/`, `prediction/`, `profile/`.
- **Keamanan Token Lokal:** JWT access token **WAJIB** disimpan menggunakan `flutter_secure_storage`. Data profil non-rahasia, riwayat lokal per akun, dan preferensi tema (`ThemeController`) disimpan di `SharedPreferences`.
- **HTTP Client & State Reaktif:** Gunakan `ApiClient` (berbasis package `http`) yang otomatis menyematkan `Authorization: Bearer <token>`, menangani HTTP `401 Unauthorized` (pencabutan sesi + redirect ke `/login`), serta gunakan `ValueNotifier` / `ChangeNotifier` (`AuthSession.loginState`, `ThemeController.themeMode`, `NotificationService.unreadCountNotifier`).
- **Tema & Aksesibilitas:** Seluruh layar baru/edit wajib memakai `context.colors` (`AppColorPalette`) agar kompatibel dengan Light & Dark Mode, serta menyertakan `Semantics(identifier: ...)` dan `tooltip` pada input/tombol utama untuk kompatibilitas pengujian Appium.
- **Penanganan Galat Antarmuka:** Tangani `SocketException`, `TimeoutException`, dan error validasi secara ramah melalui `SnackBar` atau dialog informatif; dilarang membiarkan aplikasi crash.

### C. Basis Data (PostgreSQL) & Lingkungan Kerja
- Database utama adalah **PostgreSQL**.
- Skema tabel mencakup 9 tabel relasional: `admins`, `users`, `master_locations`, `market_statistics`, `notifications`, `system_audit_logs`, `dataset_metadata`, `ml_models`, `prediction_logs`.
- **Environment Variables:** Konfigurasi rahasia (`DATABASE_URL`, `JWT_SECRET_KEY`, `FLASK_ENV`, `FIREBASE_CREDENTIALS`, `PORT`) wajib dimuat melalui `.env` dan tidak boleh dimasukkan ke repositori git.
