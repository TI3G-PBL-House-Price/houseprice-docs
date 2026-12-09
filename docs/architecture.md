# Arsitektur Sistem Terintegrasi (System Architecture) - HousePrice

Dokumen ini mendefinisikan arsitektur perangkat lunak makro dan mikro sistem HousePrice, diagram kontainer model C4, struktur arsitektur fitur pada aplikasi mobile Flutter, alur kerja inferensi terproteksi JWT, pipeline retraining XGBoost di backend Flask, layanan push notification FCM, serta topologi infrastruktur *cloud*.

---

## 1. Arsitektur Makro Sistem (C4 Container Diagram)

Sistem HousePrice menerapkan pola arsitektur layanan terpisah (*decoupled client-server architecture*) dengan akses publik pada Beranda mobile dan gerbang autentikasi JWT (*Auth Gate*) pada fitur privat, memisahkan klien mobile dari mesin inferensi cloud dan portal manajemen admin:

```text
                      DIAGRAM KONTAINER SISTEM (C4 LEVEL 2)

  +-----------------------------------+         +------------------------------+
  |      Pengguna Mobile Klien        |         |     Administrator Sistem     |
  | (Publik Beranda / Akun Terdaftar) |         +------------------------------+
  +-----------------------------------+                        |
                  |                                            | (Web Browser)
                  | (Aplikasi Android Flutter)                 v
                  v                             +------------------------------+
  +-----------------------------------+         |      Web Admin Console       |
  |       Flutter Mobile Client       |         |  - Glassmorphism + Theme UI  |
  |  - Splash, Onboarding, 5-Tab Nav  |         |  - Metrik Model (R², MAE)    |
  |  - Auth (Auth Gate JWT)           |         |  - Dataset CSV Manager       |
  |  - Estimasi, Kewajaran, KPR       |         |  - ML Retrain & Switch/Del   |
  |  - Notifications, Profile & Theme |         |  - Broadcast FCM & Audit Log |
  |  - Secure Storage & Push FCM      |         +------------------------------+
  +-----------------------------------+                        |
                  |                                            |
                  | (HTTPS / Bearer JWT JSON API)              | (HTTPS / CSRF Form)
                  +---------------------+----------------------+
                                        |
                                        v
                     +--------------------------------------+
                     |   Reverse Proxy (Coolify / Traefik)  |
                     |   - Auto SSL/TLS Let's Encrypt       |
                     |   - CORS & HTTP Security Headers     |
                     +--------------------------------------+
                                        | (Internal Docker Network)
                                        v
                     +--------------------------------------+
                     |   Flask Application Service (WSGI)   |
                     |   +--------------------------------+ |
                     |   | Blueprints:                    | |
                     |   | - /api/v1/auth (Mobile User)   | |
                     |   | - /api/v1/predict (ML Core)    | |
                     |   | - /api/v1/notifications        | |
                     |   | - /api/v1/market-stats & locs  | |
                     |   | - /admin (Dashboard & Retrain) | |
                     |   +--------------------------------+ |
                     |   | Auth Guard (JWT + token_version) |
                     |   +--------------------------------+ |
                     |   | XGBoost + NJOP Preprocessing     | |
                     |   | Firebase Admin SDK (FCM Push)    | |
                     |   +--------------------------------+ |
                     +--------------------------------------+
                                        |
                                        | (TCP / Port 5432)
                                        v
                     +--------------------------------------+
                     |      PostgreSQL Database Service     |
                     |   - Schema: 9 Relational Tables      |
                     |   - Strict User & Prediction Link    |
                     |   - Persistent Docker Volume         |
                     +--------------------------------------+
```

---

## 2. Arsitektur Aplikasi Mobile (Flutter Feature-First & Auth Gate)

Aplikasi klien Android dibangun dengan pendekatan **Feature-First** (`lib/core/` dan `lib/features/`) serta pembatasan rute (*Route & Tab Auth Gate*) untuk memastikan fitur privat hanya dapat dijalankan saat sesi pengguna terverifikasi:

```text
  +--------------------------------------------------------------------------+
  | 0. ROUTING & AUTH GATEWAY (lib/routes.dart & MainNavigationPage)         |
  |    - SplashPage -> OnboardingPage / MainNavigationPage (5-Tab)           |
  |    - Publik: Beranda (HomePage), LoginPage, RegisterPage                 |
  |    - Terproteksi Auth: Estimasi, Kewajaran, KPR, Riwayat, Notifikasi     |
  +--------------------------------------------------------------------------+
                                     |
                                     v
  +--------------------------------------------------------------------------+
  | 1. PRESENTATION LAYER (PAGES, WIDGETS & REACTIVE NOTIFIERS)              |
  |    - Shared Branding & Theme:                                            |
  |      * HousePriceLogo (Roofline Analytics), HousePriceAppBar             |
  |      * AppColorPalette (Light & Dark), ThemeController (ValueNotifier)   |
  |    - Features:                                                           |
  |      * onboarding/ (SplashPage, OnboardingPage)                          |
  |      * auth/ (LoginPage, RegisterPage)                                   |
  |      * home/ (HomePage - Statistik Pasar DKI Jakarta & Akses Cepat)      |
  |      * prediction/ (PredictFormPage, ResultPage, CekKewajaranPage)       |
  |      * kpr/ (KprFormPage, KprResultPage)                                 |
  |      * notification/ (NotificationPage) & history/ (HistoryBottomSheet)  |
  |      * profile/ (ProfilePage, EditProfileDialog)                         |
  +--------------------------------------------------------------------------+
                                     |
                                     v
  +--------------------------------------------------------------------------+
  | 2. BUSINESS LOGIC & VALIDATORS                                           |
  |    - AppValidators & KprInputValidator (BVA/EP form validation)          |
  |    - KprCalculator: Formula bunga anuitas & evaluasi rasio DSR OJK       |
  |    - CekKewajaranSection: Evaluasi deviasi harga penawaran (+/- 10%)     |
  |    - PredictionService.offlineFallback: Estimasi darurat berbasis NJOP   |
  +--------------------------------------------------------------------------+
                                     |
                                     v
  +--------------------------------------------------------------------------+
  | 3. DATA, NETWORK, PUSH NOTIFICATION & STORAGE LAYER                      |
  |    - Network: ApiClient (package:http) + auto Bearer JWT + handler 401   |
  |    - Push Notification: PushNotificationService                          |
  |      (firebase_core, firebase_messaging, flutter_local_notifications)    |
  |    - Local Storage:                                                      |
  |      * flutter_secure_storage: Penyimpanan terenkripsi JWT token         |
  |      * shared_preferences: Profil non-rahasia, tema & riwayat per akun   |
  +--------------------------------------------------------------------------+
```

### Penjabaran Komponen Tiap Lapisan:
1. **Routing & Auth Gate (`AppRoutes` & `MainNavigationPage`):**
   * Rute publik (`SplashPage`, `OnboardingPage`, `MainNavigationPage` pada tab `Beranda`, `LoginPage`, `RegisterPage`) dapat diakses tanpa token.
   * Tab terproteksi (`Estimasi`, `Kewajaran`, `KPR`), aksi `Riwayat`, `Notifikasi`, dan rute privat pada `AppRoutes.onGenerateRoute` mengarahkan pengguna tamu ke `LoginPage` dengan pesan informatif.
2. **Presentation & Reactive Theme (`AppColorPalette`, `ThemeController`, `HousePriceAppBar`):**
   * State reaktif memakai `ValueNotifier` (`AuthSession.loginState`, `ThemeController.themeMode`, `NotificationService.unreadCountNotifier`) dan `ChangeNotifier` (`PropertySpecController`).
   * Seluruh antarmuka menyesuaikan tema Light/Dark secara real-time dan menyertakan `Semantics(identifier: ...)` + `tooltip` untuk aksesibilitas dan pengujian otomatis Appium.
3. **Data, Push Notification & Persistence Layer:**
   * `ApiClient` menyisipkan `Authorization: Bearer <token>`, menangani HTTP `401 Unauthorized` (pencabutan sesi lokal + redirect ke `/login`), serta memetakan error jaringan ke `Failure` (`AuthFailure`, `NetworkFailure`, `ServerFailure`).
   * `PushNotificationService` menginisialisasi Firebase Messaging, membuat kanal notifikasi Android *high-importance* (`houseprice_high_importance`), dan menyinkronkan token FCM perangkat ke `POST /api/v1/auth/fcm-token`.
   * `HistoryStorage` mengisolasi riwayat kalkulasi per akun pengguna dan menyinkronkannya dengan `GET /api/v1/predict/history`.

---

## 3. Alur Komputasi Inferensi Backend (Strict Gate Inference Pipeline)

Setiap permintaan estimasi harga yang dikirim dari klien mobile diproses melalui alur sekuensial yang terlindungi di backend Flask:

```text
  [ Klien Mobile ]
         |
         | 1. POST /api/v1/predict
         |    Headers: Authorization: Bearer <jwt_token>
         |    JSON Payload: {city, district, surface_area, building_area, bed, bath, carport}
         v
  +--------------------------------------------------------------------------+
  | [ Ingress & JWT Authentication Middleware ]                              |
  | - Pengecekan keberadaan header Authorization: Bearer                     |
  | - Verifikasi tanda tangan JWT, exp, & kecocokan users.token_version      |
  | - Jika token tidak valid / kedaluwarsa / dicabut -> Tolak HTTP 401       |
  +--------------------------------------------------------------------------+
         | (Token Terverifikasi, user_id Didapatkan)
         v
  +--------------------------------------------------------------------------+
  | [ Input Validation Gateway ]                                             |
  | - Validasi tipe & batas (1 <= surface_area, building_area <= 999999.99)  |
  | - Tolak boolean, NaN/Inf, serta city/district melebihi 50 karakter       |
  +--------------------------------------------------------------------------+
         | (Lolos Validasi Skema)
         v
  +--------------------------------------------------------------------------+
  | [ Feature Transformation Pipeline ]                                      |
  | - Normalisasi lokasi (strip() & 'Setiabudi' -> 'Setia Budi')             |
  | - Ambil njop/m2 (master_locations / fallback) & hitung total_njop_land   |
  | - ColumnTransformer: OneHotEncoder(handle_unknown='ignore') + passthrough|
  +--------------------------------------------------------------------------+
         | (9 Fitur -> Matriks Encoded Siap Inferensi)
         v
  +--------------------------------------------------------------------------+
  | [ Model Execution Engine ]                                               |
  | - Model XGBoost Pipeline aktif (.pkl) memprediksi log1p(price)           |
  | - Konversi balik ke Rupiah (np.expm1) & rentang toleransi (+/- 10%)      |
  | - Graceful fallback ke statistik harga/m² jika berkas .pkl absen         |
  +--------------------------------------------------------------------------+
         | (Nilai Estimasi Dihasilkan)
         v
  +--------------------------------------------------------------------------+
  | [ DB Logger, Notification Trigger & Response Dispatcher ]                |
  | - Simpan masukan fisik, nominal hasil, latensi, IP, serta `user_id`      |
  |   secara relasional ke tabel `prediction_logs`                           |
  | - Picu notifikasi pencapaian prediksi pertama bila relevan               |
  | - Kembalikan status HTTP 200 OK dengan JSON payload standar ke Mobile    |
  +--------------------------------------------------------------------------+
         |
         | 2. JSON Response (prediction_id, predicted_price, tolerance_range, latency_ms)
         v
  [ Klien Mobile ] (Tampilkan Hasil di ResultPage / Evaluasi di CekKewajaranPage)
```

---

## 4. Alur Manajemen & Retraining Model ML (Admin Pipeline)

Sistem menyediakan alur pembaruan model secara terprogram melalui antarmuka Web Admin (dilindungi sesi admin + CSRF token):

```text
  [ Web Admin ] ---> Unggah CSV Baru (Staging Sementara)
                            |
                            v
                  Validasi Biner/Encoding, Skema Kolom, & Normalisasi Wilayah
                            |
                            v
                  Mode: Gabung Data Aktif (<awal>+<baru>.csv) / Baru Saja
                            |
                            v
                  Imputasi Median (land_area, building_area) -> Deduplikasi
                            |
                            v
                  Cek Minimal 20 Baris (Gagal = Tolak & Tidak Masuk uploads/)
                            |
                            v
                  Hitung total_njop_land & Pemisahan Data (default 80:20)
                            |
                            v
                  Pelatihan Model XGBoost Pipeline (Target log1p(price))
                            |
                            v
                  Evaluasi Metrik Uji (R², Adj R², MAE & RMSE dalam Rp/Log)
                            |
                            v
                  Simpan Artefak Versi Baru (.pkl) ke `ml_models` (STANDBY)
                            |
                            v
  [ Web Admin ] <--- Tampilkan Tabel Model Urut Versi Semantik (v1.0.0 .. v1.x.0)
                            | (Admin Menyetujui Pengaktifan)
                            v
                  Perbarui `is_active = TRUE`, Sinkronisasi Lokasi & Reset Cache
                            |
                            v
                  Kirim Broadcast Notifikasi In-App & Push FCM -> Audit Logs
```

---

## 5. Topologi Jaringan & Komposisi Infrastruktur (Deployment Topology)

Komponen server dijalankan secara terisolasi menggunakan **Coolify** dan **Docker Compose** pada satu node Virtual Private Server (VPS) dengan domain produksi `https://api.houseprice.me`:

1. **Ingress Layer (Port 80 & 443):**
   * Menggunakan reverse proxy Traefik bawaan Coolify untuk manajemen sertifikat SSL/TLS otomatis (*Let's Encrypt*).
   * Melakukan terminasi SSL dan meneruskan trafik aman ke container internal Flask via port HTTP 5000.
2. **Application Network (`houseprice-net`):**
   * Jaringan jembatan (*Docker bridge network*) privat yang menghubungkan container `flask-backend` dan container `postgres-db`.
   * Port 5432 basis data PostgreSQL ditutup dari internet publik dan hanya dapat diakses melalui host internal `postgres-db`.
3. **Keamanan Kredensial & Enkripsi:**
   * Kunci rahasia JWT (`JWT_SECRET_KEY`), kredensial database, dan sertifikat service account **Firebase Admin SDK** diinjeksikan melalui *environment variables* / volume terisolasi.
   * Kata sandi akun pengguna mobile dan akun admin dienkripsi satu arah menggunakan modul `bcrypt` sebelum disimpan ke basis data.
4. **Persistent Storage:**
   * `postgres-data`: Docker volume untuk menyimpan 9 tabel relasional PostgreSQL.
   * `model-storage`: Direktori server terproteksi (`/app/models_artefacts/`) untuk menyimpan artefak serialisasi model `.pkl`.
   * `dataset-storage`: Direktori server (`/app/uploads/datasets/`) untuk menyimpan berkas CSV yang diunggah admin.
