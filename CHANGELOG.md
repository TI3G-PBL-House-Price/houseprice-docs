# Catatan Perubahan (Changelog) - HousePrice

Seluruh pembaruan penting pada proyek HousePrice dicatat dalam berkas ini. Format pencatatan mengacu pada prinsip [Keep a Changelog](https://keepachangelog.com/id/1.0.0/) dan menganut penomoran versi [Semantic Versioning](https://semver.org/).

---

## [1.0.0] - 2026-12-07

### Ditambahkan & Diperbarui (Mobile Rebranding, Dark Mode, Unified UI, FCM & Appium E2E)

> Dikerjakan pada branch `develop` (`houseprice-mobile-app` & `houseprice-backend-ml`) — 2026-12-06 s/d 2026-12-07

- **Logo Resmi *Roofline Analytics* (`HousePriceLogo` & Adaptive Launcher Icon):**
  - Merancang monogram vektor $64 \times 64$ **Konsep B — Roofline Analytics** (`lib/core/widgets/house_price_logo.dart`) dengan varian `badge`, `markLight`, dan `markDark`, ikon launcher adaptif Android (`ic_launcher_foreground.xml` & `mipmap-*`), serta integrasi favicon/header Web Admin (`app/static/favicon.svg`, `dashboard.html`, `login.html`).
- **Sistem Tema Adaptif Light & Dark Mode:**
  - Penambahan `AppColorPalette` (`ThemeExtension`) di `lib/core/theme/app_color_palette.dart`, `ThemeController` persisten (`SharedPreferences` dengan pilihan *Sistem / Terang / Gelap*), pembaruan `AppTheme.lightTheme` & `AppTheme.darkTheme`, serta pemilih tema pada `ProfilePage`.
- **Restrukturisasi Navigasi 5 Tab & Penyeragaman Header (`HousePriceAppBar`):**
  - Menghapus tab *Notifikasi* dari bottom navigation bar (dipindahkan ke header `HousePriceAppBar` beserta *unread badge counter*).
  - Memisahkan fitur **Cek Kewajaran Harga** dari `ResultPage` menjadi tab mandiri ke-3 pada `MainNavigationPage` (`Beranda`, `Estimasi`, `Kewajaran`, `KPR`, `Profil`), serta menambahkan parameter `showBackButton` pada `CekKewajaranPage` agar tombol *back* tidak tampil saat dibuka dari tab bawah.
  - Menyeragamkan seluruh halaman utama dan halaman hasil (`ResultPage`, `KprResultPage`) menggunakan `HousePriceAppBar` (Logo, Judul Halaman, tombol Riwayat, dan tombol Masuk / Notifikasi).
- **Integrasi Push Notification Firebase (FCM — `BE-10`):**
  - Mobile (`PushNotificationService`): integrasi `firebase_core`, `firebase_messaging`, dan `flutter_local_notifications` dengan kanal Android *high-importance* (`houseprice_high_importance`) serta sinkronisasi token ke `/api/v1/auth/fcm-token`.
  - Backend (`FcmPushService` & `NotificationService` pada `houseprice-backend-ml`): integrasi Firebase Admin SDK FCM v1 dengan batch multicast maks. 500 token, pembersihan otomatis token usang (`UnregisteredError`), dan dukungan kredensial JSON/Base64/file untuk pengiriman in-app serta broadcast admin.
- **Pembaruan Web Admin Console (`houseprice-backend-ml`):**
  - Desain ulang antarmuka admin menjadi 1 halaman *glassmorphism + dot-matrix* (`dashboard.html` & split-glass `login.html`) lengkap dengan logo *Roofline Analytics* (`favicon.svg`), toggle **Light / Dark Mode** persisten (`localStorage`), 4 kartu KPI dengan micro-visual (`R²` radial ring, `MAE/RMSE`, sparkline latensi, progres dataset bersih), grafik horizontal *Statistik Pasar per Wilayah* (`Rp / m²` vs `Jumlah Unit`), switcher grafik telemetri (*Latensi*, *Distribusi Kueri Wilayah* terfilter kota aktif, *Model Registry*), serta perapian label KPI.
- **Pengujian Otomatis & Laporan SQA:**
  - Backend (`houseprice-backend-ml`): ekspansi cakupan uji otomatis menjadi **53/53 `pytest` lulus 100%** (termasuk 6 unit test baru pada `tests/test_fcm_service.py`) terverifikasi di GitHub Actions CI (`#47834715861` bersama `flake8` & `docker build`), serta penyusunan laporan Excel QA **`Laporan_PMPL_Backend_ML_HousePrice.xlsx`**.
  - Mobile (`houseprice-mobile-app`): penambahan `Semantics(identifier: ...)` dan `tooltip` pada input serta tombol utama untuk kestabilan Appium UiAutomator2; penambahan `test/theme_and_branding_test.dart` dan regresi 5-tab sehingga **51 unit & widget test Flutter lulus 100%** (`flutter analyze` bebas isu).
  - Mobile Appium E2E: pembuatan suite **Appium E2E** (`appium_tests/test_houseprice_e2e.py` — 10 skenario `TC-E2E-01` s/d `TC-E2E-10` dengan *auto-register fallback*), skrip pintasan `run_e2e.ps1`, dan generator Excel `export_qa_report.py` (**10/10 PASS** pada `Laporan_SQA_HousePrice_Mobile.xlsx`, status `LAYAK RILIS`).

---

## [Unreleased] *(Riwayat Iterasi Sebelumnya)*

### Keamanan (Security Hardening — 2026-12-05)

> Dikerjakan pada branch `fix/security-hardening` — 2026-12-05 (@abdulrahmanhanif)

- **Penghapusan Kredensial Hardcoded (`seed.py`, `README.md`, `.env.example`):** `seed.py` kini membaca `SEED_ADMIN_PASSWORD` dan flag opsional `SEED_DEMO_USERS=true` (`SEED_USER_PASSWORD`) dari environment variable tanpa menyertakan sandi bawaan di kode.
- **Perintah Flask CLI `flask reset-admin-password` (`app/__init__.py`):** mendukung opsi `--identity <username/email>` maupun `--all` untuk merotasi password akun admin di produksi/lokal secara aman.
- **Config Fail-Fast, Cookie, ProxyFix & Headers (`app/config.py`, `app/__init__.py`):**
  - Menolak startup di lingkungan `FLASK_ENV=production` jika `SECRET_KEY` atau `JWT_SECRET_KEY` belum diset unik, berbeda satu sama lain, dan minimal 32 karakter.
  - Mengaktifkan `MAX_CONTENT_LENGTH` (default 16 MB + error handler JSON/Flash HTTP `413`), flag cookie `HttpOnly`/`SameSite=Lax`/`Secure` (di produksi), durasi sesi admin 8 jam, `ProxyFix`, serta header `X-Content-Type-Options`, `X-Frame-Options`, dan `Referrer-Policy`.
- **In-Memory Rate Limiting (`app/middlewares/rate_limit.py`):** membatasi frekuensi permintaan pada `/admin/login` (10/menit), `/api/v1/auth/login` (15/menit), `/api/v1/auth/register` (10/jam), dan `/api/v1/predict` (60/menit) tanpa dependensi eksternal.
- **Hardening Sesi, Validasi & Sanitasi Error:** memverifikasi `is_active=True` di DB pada `@admin_login_required`, merotasi sesi/CSRF saat admin login, mencabut token JWT lama (`token_version += 1`) saat ganti kata sandi di `PUT /api/v1/auth/profile`, memperketat batas panjang/tipe password (`<= 72` karakter) & `fcm_token`, menyembunyikan detail pengecualian internal `str(e)` dari respons client, serta menambahkan `.dockerignore`.

---

### Diperbarui (Updated - Sinkronisasi Mobile-Backend, Notifikasi In-App & Keamanan JWT Revocation)

> Dikerjakan pada branch `feat/backend-mobile-sync` — 2026-12-05 (@abdulrahmanhanif)

#### Keamanan Sesi JWT Lintas Worker (`BE-08`)
- **Penambahan kolom `token_version`** (`INTEGER NOT NULL DEFAULT 1`) pada tabel `users` (`app/models/user.py`) beserta migrasi Alembic `migrations/versions/c3d4e5f6a7b8_add_token_version_to_users.py` (`down_revision = 'b2c3d4e5f6a7'`).
- **`generate_access_token()`** (`app/utils/jwt_helper.py`): menyertakan claim `jti` (UUIDv4) dan `token_version` di setiap token JWT HS256.
- **`@token_required`** (`app/middlewares/auth_guard.py`): memverifikasi kesesuaian `token_version` payload JWT terhadap nilai `users.token_version` di PostgreSQL dan menolak token lama dengan HTTP `401` (`error_code: "TOKEN_REVOKED"`).
- **`POST /api/v1/auth/logout`** (`app/blueprints/auth/routes.py`): menaikkan `token_version` pengguna dan menghapus `fcm_token` sehingga sesi dicabut seketika pada seluruh worker Gunicorn.

#### Layanan Notifikasi In-App, Filter & Konsol Broadcast (`BE-01`, `BE-02`, `BE-03`)
- **Penambahan `NotificationService`** (`app/services/notification_service.py`) untuk pembuatan notifikasi individual (`create_notification`) dan siaran ke seluruh pengguna aktif (`broadcast_notification`) beserta pembungkus fail-safe (`safe_create_notification`, `safe_broadcast_notification`).
- **Pemicu Otomatis (`BE-01`, `BE-02`)**:
  - Notifikasi sambutan otomatis (*welcome notification*) secara atomik saat `POST /api/v1/auth/register`.
  - Notifikasi pencapaian prediksi pertama (`PredictionLog.count == 1`) setelah `POST /api/v1/predict`.
  - Broadcast otomatis ke pengguna mobile aktif saat admin mengunggah dataset baru (`/admin/dataset/upload`), melatih ulang model (`/admin/retrain`), atau mengalihkan model aktif (`/admin/switch-model/<model_id>`).
- **Endpoint Notifikasi & Konsol Admin (`BE-03`)**:
  - `GET /api/v1/notifications`: mendukung query opsional `?unread_only=true` (atau `1`/`yes`) sembari tetap mempertahankan `unread_count` total.
  - `PATCH /api/v1/notifications/read-all` *(Baru)*: menandai seluruh notifikasi belum dibaca milik pengguna aktif menjadi terbaca dan mengembalikan `updated_count`.
  - `POST /admin/notifications/broadcast` *(Baru)* + panel form terproteksi CSRF pada `app/templates/admin/dashboard.html` untuk mengirim pengumuman (`MARKET_UPDATE`, `SYSTEM`, `MARKET_TREND`) lengkap dengan pencatatan `SystemAuditLog` (`NOTIFICATION_BROADCAST`).

#### Riwayat Prediksi, Konsistensi Validasi & Kontrak OpenAPI (`BE-04`, `BE-05`, `BE-06`)
- **`GET /api/v1/predict/history`** (`BE-04`): menyertakan atribut `bed`, `bath`, `carport`, dan `model_version` pada setiap item riwayat (tanpa memutus field yang sudah ada; tetap menggunakan paginasi `?limit=&offset=` dan array `data: [...]`).
- **Validasi Auth & Profil** (`BE-05`, `app/blueprints/auth/routes.py`): menambahkan `phone_number` pada payload respons `POST /api/v1/auth/register`, mengekstrak validator terpusat `_normalize_phone_number()`, menolak `full_name` kosong/hanya spasi pada `PUT /api/v1/auth/profile` (3–100 karakter), serta menormalisasi `phone_number` kosong menjadi `NULL`.
- **Sinkronisasi `docs/api/openapi.yaml`** (`BE-06`): memperbarui URL server produksi menjadi `https://api.houseprice.me/api/v1`, mendokumentasikan `token_version` / `TOKEN_REVOKED`, `phone_number` pada respons registrasi, parameter `?unread_only`, `PATCH /notifications/read-all`, field riwayat `bed`/`bath`/`carport`/`model_version`, serta menyelaraskan deskripsi `/admin/retrain` ke XGBoost.
- **Pengujian (`tests/`)**: memperbarui `tests/test_notifications_and_profile_api.py`, `tests/test_predict_api.py`, dan menambahkan `test_admin_broadcast_notification` pada `tests/test_admin_dataset.py`.
- **Catatan Gelombang 3:** `BE-07` (BVA luas minimum 30 m²), `BE-09` (kalkulasi KPR/offer_price cloud), dan `BE-10` (push FCM Firebase) sengaja ditunda sesuai kesepakatan prioritas sprint.

---

### Diperbarui (Updated - Real Retraining Pipeline, Hapus Model & Generalisasi UI)

> Dikerjakan pada branch `fix/bugfixes-and-data-cleanup` — 2026-12-01 (@nurilhuda)

#### Pipeline Pelatihan Ulang ML Nyata (`app/services/training_service.py`)
- **Penambahan `TrainingService`** (418 baris) untuk mengeksekusi pelatihan ulang model XGBoost langsung di backend:
  - `get_or_combine_dataset()`: menggabungkan dataset acuan historis (`jakarta_house_master.csv` / `jakarta_house_v3.csv`) dengan dataset baru yang diunggah, menormalisasi alias kolom (`surface_area`/`land_area`, `bed`/`bed_rooms`, `bath`/`bath_rooms`, `njop_per_m2`/`njop/m2`), menghapus duplikat, dan menyimpan akumulasi ke `uploads/datasets/jakarta_house_master.csv`.
  - `train_model()`: melatih `Pipeline` (`OneHotEncoder` + `XGBRegressor` tuned `n_estimators=300, max_depth=5, learning_rate=0.05`) dengan target `log1p(price)`, menghitung metrik evaluasi testing ($R^2$, Adjusted $R^2$, MAE & RMSE skala Rupiah dan log), menghasilkan versi semantik otomatis (`v1.1.0`, dst.), serta menyimpan artefak berversi (`house_price_xgb_v*.pkl` & `hasil_xgb_v*.pkl`) tanpa menimpa model utama.

#### Pembaruan Manajemen Model, Retrain & Dashboard (`app/blueprints/admin/routes.py`, `app/templates/admin/dashboard.html`)
- **`POST /admin/retrain`**: diubah dari simulasi menjadi eksekusi nyata `TrainingService.train_model()` dengan opsi `split_ratio` dan `activate`, mengembalikan HTTP `201` (JSON) beserta `model_id`, `version`, `r2_score`, `mae_score`, dan `rmse_score`.
- **`POST /admin/switch-model/<model_id>`**: menyalin artefak spesifik versi ke pointer utama `house_price_xgb_model.pkl` & `hasil_xgb.pkl`, lalu memanggil `MLService.reset_cache()`.
- **`POST /admin/delete-model/<model_id>`** *(Baru)*: menghapus model non-utama (`v1.0.0` dan model aktif diproteksi), menghapus berkas `.pkl` & dataset tambahan terkait, me-rebuild `jakarta_house_master.csv`, dan mencatat `SystemAuditLog` (`MODEL_DELETE`).
- **Generalisasi UI & Hapus Data Dummy (`dashboard.html`, `routes.py`)**: menghapus angka/label statis DKI Jakarta (`82.72%`, `Rp 1,06 Miliar`, fallback latensi `118.0`, dropdown kota statis), memperbaiki *Jinja2 HTML escaping* (`|tojson`) pada Chart.js, dan menyelaraskan tampilan dataset aktif dengan model yang sedang aktif.
- **Keamanan & Kesiapan Produksi (`login.html`, `Dockerfile`)**: menghapus tombol auto-fill kredensial demo (`fillDemoCredentials`) dari halaman login admin dan menambahkan `curl` pada `Dockerfile` untuk mendukung Healthcheck `/health` di Coolify.

#### Pembaruan Inferensi, Seeder & Pengujian (`ml_service.py`, `seed.py`, `tests/test_admin_dataset.py`)
- **`MLService`** (`app/services/ml_service.py`): menambahkan `reset_cache()`, resolusi path model aktif dari tabel `ml_models`, pelacakan `_model_mtime` untuk sinkronisasi cache multi-worker Gunicorn, dan kalkulasi latensi murni (`max(elapsed_ms, 1)` tanpa offset `+115`).
- **`POST /admin/retrain` & `delete_model()`**: `retrain()` mendukung pembacaan parameter JSON body (`split_ratio`, `activate`), dan `delete_model()` menambahkan guard keberadaan `jakarta_house_v3.csv` saat rebuild `jakarta_house_master.csv`.
- **`seed.py`**: jika dataset tersedia di `uploads/datasets/`, model awal dilatih & dievaluasi langsung via `TrainingService.train_model()` sebagai `v1.0.0` (`XGBRegressor (Utama)`).
- **`tests/test_admin_dataset.py`**: penambahan `test_admin_retrain_model_flow`, `test_admin_delete_model_flow`, serta fixture mandiri `ensure_retrain_dataset` agar pengujian retrain berjalan stabil di GitHub Actions CI (25/25 Pytest lulus).

---

### Diperbarui (Updated - Model ML v2 + Dataset jakarta_house_v3 + NJOP Integration)

> Dikerjakan pada branch `develop` — 2026-11-19

#### Pembaruan Model Machine Learning ke v2.0.0 (XGBoost + GridSearchCV)
- **Pembaruan artefak model** dari `house_price_xgb_model.pkl` v1.0.0 → **v2.0.0** yang dilatih pada dataset `jakarta_house_v3.csv` dengan tambahan fitur NJOP.
- **Peningkatan metrik evaluasi** (Testing): $R^2 = 88.93\%$ (↑ dari $83.08\%$), MAE = 0.2466, RMSE = 0.3639, Adjusted $R^2 = 88.58\%$.
- **Skema fitur model v2 (9 fitur total):**
  - `district`, `city` → kategorikal (One-Hot Encoded oleh sklearn Pipeline)
  - `bed_rooms`, `bath_rooms`, `carport`, `land_area`, `building_area` → numerik input pengguna
  - `njop/m2` → **BARU**: median NJOP per m² per kecamatan, diperoleh otomatis dari database
  - `total_njop_land` → **BARU**: `land_area × njop/m2`, dihitung di backend saat inferensi
- **Dataset pelatihan diperbarui** dari `jakarta_house_v2.csv` → **`jakarta_house_v3.csv`** (9.533 baris, 10 kolom dengan kolom `njop/m2`).
- **Pembaruan `models_artefacts/hasil_xgb.pkl`** memuat metrik evaluasi dan parameter hyperparameter terbaik (`GridSearchCV`).

#### Pembaruan Layer Inferensi (`app/services/ml_service.py`)
- **Penambahan method `get_njop_per_m2(city, district)`** yang mengambil median NJOP/m² secara otomatis dari tabel `master_locations` (kolom baru `njop_per_m2`) dengan fallback ke tabel hardcoded 42 kecamatan DKI Jakarta (sumber: `njop_jakarta_v2.csv`).
- **Kalkulasi `total_njop_land`** (`land_area × njop/m2`) dilakukan di backend sebelum inferensi — pengguna tidak perlu menginput nilai NJOP.
- **Pembaruan skema fitur inferensi** pada method `predict()` dari 7 fitur (v1) → 9 fitur (v2 dengan NJOP).
- **Penyederhanaan fallback** — tidak lagi memiliki dua blok `try/except` bertumpuk; fallback langsung ke `calculate_price_heuristic()`.
- **Penambahan tabel hardcoded `_NJOP_FALLBACK`** dan `_NJOP_CITY_FALLBACK` sebagai lapisan failsafe saat DB belum terseed.

#### Pembaruan Model Database & Migrasi Alembic
- **Kolom `njop_per_m2`** (Numeric 18,2, nullable) ditambahkan ke tabel `master_locations`.
- **File migrasi Alembic baru**: `migrations/versions/a1b2c3d4e5f6_add_njop_per_m2_to_master_locations.py`.
- **Model SQLAlchemy `MasterLocation`** diperbarui dengan kolom `njop_per_m2`.

#### Pembaruan Layanan Dataset (`app/services/dataset_service.py`)
- **Deteksi otomatis kolom `njop/m2`** pada CSV yang diunggah (kompatibel backward dengan dataset v1 dan v2 yang tidak memiliki kolom NJOP).
- **Penyimpanan median NJOP/m² per kecamatan** ke kolom `master_locations.njop_per_m2` saat dataset diproses.

#### Pembaruan Seeder Database (`seed.py`)
- **Seed dataset `jakarta_house_v3.csv`** secara otomatis dari `uploads/datasets/jakarta_house_v3.csv` untuk mengisi `master_locations` (dengan `njop_per_m2`) dan `market_statistics`.
- **Versi model diperbarui** ke `v2.0.0` di registri `ml_models` dengan metrik evaluasi terbaru.
- **Fallback graceful**: jika file dataset tidak ditemukan, tabel lokasi dikosongkan dan admin diarahkan untuk unggah via Web Admin.

#### Pembaruan API Master Lokasi (`app/blueprints/market/routes.py`)
- **Response `GET /api/v1/locations`** kini menyertakan field `njop_per_m2` per kecamatan (map `district → njop_per_m2`) untuk transparansi data NJOP kepada klien.

---

### Diperbarui (Backend ML, Web Admin Console, Keamanan & QA - Des 2026)
- **Integrasi Fitur NJOP & Penyelarasan Pipeline XGBoost (`xgboost_pbl`):**
  - Penambahan kolom `njop_per_m2` pada `master_locations` (migrasi `a1b2c3d4e5f6`), ekstraksi 42 kecamatan di 5 kota dan 47 entri statistik pasar dari `jakarta_house_v3.csv` (9.533 baris mentah → 8.887 baris bersih), serta kalkulasi `total_njop_land` (`land_area * njop/m2`) dengan performa aktif `R² = 88.74%` (`MAE = Rp 3,23 Miliar`).
  - Penyelarasan preprocessing `TrainingService` dan `MLService` dengan notebook `xgboost_pbl`: normalisasi spasi & penyamaan `'Setiabudi'` $\rightarrow$ `'Setia Budi'`, imputasi median sebelum `drop_duplicates()`, serta `OneHotEncoder(handle_unknown="ignore")`.
  - Penambahan proteksi `_parse_split_ratio()` (`0.05 <= test_size <= 0.50`) dan guard pembagian nol `Adjusted R²` pada dataset berukuran kecil.
- **Peningkatan Web Admin Console (`/admin`):**
  - Penambahan checkbox **Gabungkan dengan data lama** pada form unggah CSV (mode gabung `<awal>+<baru>.csv` sekaligus menghapus pecahan sementara vs mode latih dataset baru saja).
  - Staging sementara saat unggah CSV (`tempfile.TemporaryDirectory`) agar berkas gagal validasi atau `< 20` baris ditolak dan tidak masuk ke `uploads/datasets/`.
  - Sinkronisasi `dataset_metadata` (upsert unik per `file_name`, pembersihan metadata yatim di dashboard, penghapusan menyeluruh metadata & artefak non-utama saat `delete-model`), pengurutan model berdasarkan versi numerik semantik (`v1.0.0 .. v1.10.0`), toast alert *auto-dismiss*, modal konfirmasi hapus Dark Zinc, dan Live Workbench kosong tanpa nilai bawaan.
- **Penguatan Keamanan, Skema DB, Docker & Test Suite:**
  - Penambahan proteksi **CSRF sesi** pada seluruh form POST admin, pembatasan `/admin/logout` khusus `POST`, sanitasi `|tojson` pada `Chart.js`, anti-DOM-XSS pada dropdown kecamatan (`textContent`), serta *double-submit lock*.
  - Validasi ketat `POST /api/v1/predict` (menolak `bool`, `NaN`/`Infinity`, panjang `city`/`district` $> 50$ karakter) dan `POST/PUT /api/v1/auth/*` (validasi email & panjang nama/telepon).
  - Penambahan constraint `UNIQUE` pada `ml_models.version` (migrasi `b2c3d4e5f6a7`), penambahan bind mount `./uploads:/app/uploads` di `docker-compose.yml`, serta ekspansi test suite `pytest` menjadi **36 pengujian otomatis lulus 100%**.

### Ditambahkan (Added - Backend Flask Sprint 1 / Milestone 1 Foundation)
- **Inisialisasi Arsitektur Flask Application Factory:**
  - Setup modularitas backend berbasis `create_app()` pada `app/__init__.py`.
  - Pemisahan inisialisasi ekstensi pada `app/extensions.py` (`SQLAlchemy`, `Bcrypt`, `Migrate`, `CORS`).
  - Registrasi Blueprints: `/api/v1/auth`, `/api/v1/predict`, `/api/v1/notifications`, `/api/v1` (market & locations), dan `/admin`.
- **Implementasi Skema 9 Tabel Basis Data PostgreSQL & Migrasi Alembic:**
  - Pembuatan model data relasional lengkap pada `app/models/` (`admins`, `users`, `notifications`, `master_locations`, `dataset_metadata`, `ml_models`, `market_statistics`, `prediction_logs`, `system_audit_logs`) sesuai `docs/docs/data-model.md`.
  - Pembentukan berkas migrasi awal Alembic (`migrations/versions/e70def023971_create_initial_9_tables.py`) lengkap dengan tipe UUID native, *foreign keys*, *composite indexes*, *check constraints*, dan *partial index* `idx_ml_models_active`.
- **Eksekusi Database Seeder Mandiri (`seed.py`):**
  - Pengisian otomatis seluruh 9 tabel PostgreSQL: akun admin resmi tim (kredensial diatur via environment variable), pengguna mobile sampel (opsional di lokal/CI), master lokasi wilayah DKI Jakarta, agregasi statistik pasar, metadata dataset, model ML, telemetri prediksi, notifikasi, dan jejak audit.
- **Implementasi Strict Gate Authentication & Penyelarasan Kontrak OpenAPI 3.0:**
  - Hashing kata sandi Bcrypt minimal 12 putaran (`rounds=12`).
  - Penerbitan dan validasi token JWT berbasis algoritma HS256 dengan masa aktif 7 hari.
  - Middleware penjaga akses `@token_required` pada `app/middlewares/auth_guard.py`.
  - Endpoint `POST /api/v1/auth/register` dengan validasi kelengkapan nama, keabsahan email, kekuatan sandi (min 8 karakter), dan kecocokan `confirm_password`.
  - Endpoint `POST /api/v1/auth/login` dengan struktur payload bersarang (`data.access_token`, `data.token_type`, `data.expires_in`, dan `data.user` memuat `phone_number`).
  - Endpoint `GET /api/v1/auth/me` untuk pengembalian data profil pengguna aktif terotentikasi.
- **Web Admin Dashboard & Manajemen Sesi (`/admin` - PR #1 Merged):**
  - Antarmuka web administratif modern bertema *Dark Zinc Engineering Console* (`login.html` dan `dashboard.html`) dengan tipografi *JetBrains Mono* + *Plus Jakarta Sans*.
  - Sistem autentikasi sesi admin terproteksi dekorator `@admin_login_required` pada rute `/admin/login` dan `/admin/dashboard`.
  - Tombol cepat *Isi Otomatis Kredensial Demo* untuk efisiensi demonstrasi presentasi.
  - Pemantauan 4 metrik KPI utama ($R^2$, MAE, Latensi $118$ ms, Volume Dataset), 2 grafik interaktif Chart.js, konsol simulasi *Live Inference Workbench* (rekam langsung ke `prediction_logs`), dan 4 tab penjelajah data (Telemetri Prediksi, Registri Model dengan aksi switch model, Statistik Pasar, dan Audit Trail).
  - Pencatatan aktivitas login, logout, retrain trigger, dan switch model ke `system_audit_logs`.
- **Implementasi Blueprint Master Data & Statistik Pasar API (`/api/v1`):**
  - Endpoint publik `GET /api/v1/locations` yang menyajikan data 46 kecamatan dikelompokkan ke dalam 5 kota administratif DKI Jakarta untuk kebutuhan *cascading dropdown* mobile.
  - Endpoint publik `GET /api/v1/market-statistics` yang mengembalikan agregasi harga pasar per $m^2$ dengan dukungan filter query parameter `?city=` dan `?district=`.
- **Otomasi Pengujian Mutu (PMPL Pytest Test Suite):**
  - Pembuatan direktori `tests/` memuat fixture `conftest.py`, `test_market_api.py`, dan `test_auth_api.py`.
  - Seluruh 7 pengujian otomatis integrasi API (locations, market stats, register, login, me, invalid auth) berhasil lulus 100% (*7 passed in 2.65s*).
- **Implementasi ML Service Layer & Prediction API (`/api/v1/predict` - PR #3 Merged):**
  - Modul `app/services/ml_service.py` untuk pemuatan artefak Scikit-Learn (`models_artefacts/model.pkl`) dengan *memory caching* dan *smart heuristic fallback* berbasis rata-rata harga pasar riil DKI Jakarta.
  - Perhitungan otomatis rentang batas toleransi kewajaran harga ($\pm 10\%$) serta pengukuran latensi eksekusi komputasi server ($< 1.500$ ms).
  - Endpoint `POST /api/v1/predict` (Strict Gate JWT) dengan validasi skema masukan fisik properti (`surface_area >= 1`, `building_area >= 1`, `bed >= 0`, `bath >= 0`, `carport >= 0`), penolakan `400 INVALID_INPUT_SCHEMA` dengan rincian `details`, serta pencatatan otomatis ke tabel `prediction_logs` yang terikat ke akun pengguna.
  - Endpoint `GET /api/v1/predict/history` (Strict Gate JWT) untuk menyajikan riwayat kalkulasi pengguna aktif dengan isolasi data antarakun dan dukungan paginasi parameter `limit` dan `offset`.
  - Penambahan 5 skenario uji otomatis pada `tests/test_predict_api.py`, meningkatkan cakupan pengujian Pytest menjadi 12 test cases dengan tingkat kelulusan 100% (*12 passed in 8.67s*).
- **Implementasi Profil Pengguna, FCM Token, Logout & In-App Notifications API:**
  - Endpoint `PUT /api/v1/auth/profile` (Strict Gate JWT) untuk pembaruan profil nama, kontak telepon, dan alur penggantian kata sandi dengan verifikasi hash sandi lama serta syarat kekuatan sandi baru (min 8 karakter).
  - Endpoint `POST /api/v1/auth/fcm-token` (Strict Gate JWT) untuk sinkronisasi token Firebase Cloud Messaging milik perangkat pengguna ke kolom `users.fcm_token`.
  - Endpoint `POST /api/v1/auth/logout` (Strict Gate JWT) untuk terminasi sesi aplikasi mobile dan pengosongan `fcm_token`.
  - Endpoint `GET /api/v1/notifications` (Strict Gate JWT) untuk memuat daftar notifikasi pengguna dengan kalkulasi dinamis jumlah pesan belum dibaca (`unread_count`).
  - Endpoint `PATCH /api/v1/notifications/<id>/read` (Strict Gate JWT) untuk menandai notifikasi telah dibaca dengan penjagaan akses kepemilikan data (404 jika bukan milik pengguna aktif).
  - Penambahan 6 skenario uji otomatis baru pada `tests/test_notifications_and_profile_api.py`, menghasilkan total 18 skenario uji Pytest lulus 100% (*18 passed in 22.54s*).
- **Implementasi Manajemen Dataset CSV Web Admin (FR-WEB-03):**
  - Formulir unggah berkas CSV (`/admin/dataset/upload`) dengan opsi rasio pemisahan *train-test split* (80:20, 70:30, 85:15).
  - Validasi format berkas `.csv`, penyimpanan ke direktori terisolasi `uploads/datasets/`, serta kalkulasi otomatis `total_records` dan `file_size_bytes` ke tabel `dataset_metadata`.
  - Pencatatan jejak audit aktivitas ke `system_audit_logs` (`DATASET_UPLOAD` - FR-WEB-05).
  - Integrasi tab kelima (*Dataset Manager*) pada Web Admin Dashboard yang menyajikan ringkasan metadata dataset aktif dan pratinjau struktur data tabular (10 baris pertama).
  - Penambahan 4 skenario uji otomatis pada `tests/test_admin_dataset.py`, meningkatkan total cakupan pengujian Pytest menjadi 22 test cases dengan tingkat kelulusan 100% (*22 passed in 24.16s*).
- **Observabilitas Kesehatan Sistem & Keselarasan Kontrak Retrain (PR #6 Merged):**
  - Penambahan *active database healthcheck heartbeat query* (`SELECT 1`) pada rute `/health` sesuai standar `docs/observability.md`.
  - Penyelarasan endpoint `/admin/retrain` agar mengembalikan kode status HTTP `202 Accepted` saat diakses via klien API selaras spesifikasi `openapi.yaml`.
  - Penambahan skenario uji `test_health_check_endpoint` pada `tests/test_auth_api.py`, menghasilkan total 23 pengujian Pytest lulus 100% (*23 passed in 19.21s*).
- **Integrasi Model Machine Learning Produksi (XGBoost Regressor Tuned - v1.0.0):**
  - Pengadopsian artefak model biner `models_artefacts/house_price_xgb_model.pkl` hasil optimasi `GridSearchCV` oleh tim ML (@nurilhuda).
  - Capaian metrik evaluasi testing: $R^2 = 83.08\%$ (skor 0.8308), MAE = 0.2230, RMSE = 0.3350, sukses melampaui target PRD ($\ge 80\%$).
  - Pembaruan layer inferensi `app/services/ml_service.py` untuk pemetaan fitur input model (`district`, `city`, `bed_rooms`, `bath_rooms`, `carport`, `land_area`, `building_area`) dan deteksi otomatis inversi logaritmik `np.expm1()`.
  - Sinkronisasi dinamis basis data `seed.py`: ekstraksi otomatis 254 master wilayah, kalkulasi 259 agregasi statistik pasar, pemuatan metadata dataset riil 10.000 baris, mekanisme toleransi *auto-mapping* kolom (`surface_area` $\leftrightarrow$ `land_area`), dan pembersihan total data dummy.
  - Penyelarasan Web Admin Dashboard: visualisasi metrik akurasi dinamis dari `hasil_xgb.pkl`, konsol Quick Predict terhubung langsung ke pipeline XGBoost, dropdown pencarian kecamatan dinamis, dan filter waktu WIB (UTC+7).
  - Penambahan alur CI otomatis GitHub Actions pada `.github/workflows/backend-ci.yml` untuk validasi linter flake8, skema seeder basis data, dan eksekusi pengujian otomatis Pytest (23 passed 100%).
- **Orkestrasi Kontainerisasi & Panduan Handover:**
  - Konfigurasi multi-layanan `docker-compose.yml` (`db` PostgreSQL 15 Alpine dengan *healthcheck* dan `backend` Flask Gunicorn pada jaringan `houseprice-net`).
  - Penyiapan direktori paket `app/services/` sebagai kerangka layer logika bisnis dan ML runtime.
  - Penyusunan berkas panduan teknis dan alokasi tugas transisi Sprint 2 (`docs/tasks/backend-dev-notes.md`).

### Diubah & Diperbarui (Changed - Mobile App Sprint 1 Refinement)
- **Penyederhanaan Tombol Aksi Hasil Prediksi Harga Properti (`ResultPage`):**
  - Menghapus tombol **"Simpan"** dan tombol **"Bagikan Estimasi Nilai"**.
  - Menggantikannya dengan tombol aksi tunggal **"Hitung Ulang"** (`GradientButton` dengan ikon `Icons.refresh_rounded`) yang mengembalikan pengguna ke formulir input spesifikasi properti.
- **Penyederhanaan Tombol Aksi Hasil Simulasi KPR (`KprResultPage`):**
  - Menghapus tombol **"Simpan Hasil Simulasi ke Riwayat"**.
  - Menggantikannya dengan tombol aksi tunggal **"Hitung Ulang"** (`GradientButton` dengan ikon `Icons.refresh_rounded`) yang mengembalikan pengguna ke formulir kalkulator KPR.
- **Otomatisasi Penyimpanan Riwayat Perhitungan:**
  - Menambahkan method `HistoryBottomSheet.addRecord(...)` untuk otomatis menyimpan riwayat kalkulasi di urutan teratas tanpa memerlukan tombol simpan manual.
  - Form Prediksi (`PredictFormPage`) otomatis mencatat hasil estimasi nilai dan nama lokasi ke riwayat saat pengguna menekan tombol "Prediksi Harga".
  - Form KPR (`KprFormPage`) otomatis mencatat nominal angsuran per bulan dan tenor pinjaman ke riwayat saat pengguna menekan tombol "Hitung Simulasi KPR".
- **Pembaruan Alur Navigasi & Proteksi Akses Riwayat:**
  - Tombol **"Masuk"** ditambahkan di AppBar pojok kanan atas berdampingan dengan ikon riwayat pada `HomePage` dan `ResultPage` khusus bagi pengguna yang belum terautentikasi.
  - Akses riwayat kalkulasi (`HistoryBottomSheet.show`) kini wajib login terlebih dahulu; pengguna yang belum login akan dialihkan ke halaman login disertai pesan SnackBar edukatif.
  - Transisi Splash Screen diperbarui menjadi otomatis berpindah setelah timer 3 detik menuju Carousel Onboarding tanpa tombol masuk manual.
- **Penguatan Pengujian Otomatis (QA):**
  - Menambahkan pengujian widget untuk memastikan tombol "Hitung Ulang" tampil dan tombol "Simpan"/"Bagikan" tidak lagi muncul di layar hasil.
  - Menambahkan pengujian otomatisasi pencatatan riwayat kalkulasi lokal.
  - Seluruh 16 unit & widget tests dan analisis statis `flutter analyze` berhasil lulus 100%.

### Ditambahkan (Added - Mobile App Sprint 1)
- **Struktur Fondasi Clean Architecture:**
  - Setup folder arsitektur `lib/core/` (constants: `app_colors.dart`, `app_sizes.dart`, `app_typography.dart`; theme: `app_theme.dart`) dan `lib/features/` berorientasi fitur presentation (`pages/` dan `widgets/`).
  - Implementasi scaffold navigasi `MainNavigationWrapper` menggunakan Material 3 `NavigationBar` (Beranda, Prediksi, Riwayat, Favorit, Pengaturan).
- **Slicing Antarmuka & Validasi UI (UI Mockup):**
  - **Beranda (Home):** Header salam dinamis, kartu ringkasan pasar properti DKI Jakarta, tombol aksi cepat (Mulai Prediksi, Simulasi KPR, Cek Kewajaran, Riwayat), dan kartu rekomendasi properti.
  - **Form Prediksi Properti:** Form 7 parameter spesifikasi rumah lengkap dengan validasi lokal (luas tanah min. 30 m², luas bangunan, kamar tidur, kamar mandi, carport, dropdown wilayah kota administratif & kecamatan).
  - **Hasil Estimasi Properti:** Kartu nominal estimasi harga (Rp), rentang pasar wajar toleransi $\pm 10\%$, ringkasan spesifikasi, input evaluasi kewajaran harga penawaran penjual, dan tombol aksi "Hitung Ulang".
  - **Riwayat & Favorit:** Antarmuka daftar riwayat kalkulasi estimasi offline dan daftar properti tersimpan dengan kartu informasi interaktif.
  - **Pengaturan:** Halaman konfigurasi profil, preferensi notifikasi, mode gelap/terang, dan informasi pengembang PBL.

### Sedang Dikerjakan (In Progress - Target Menuju Milestone 2)
- **Machine Learning & Model Integration:**
  - Finalisasi artefak model serialisasi `.pkl` dari repositori `ml-model-testing` untuk disematkan ke `models_artefacts/model.pkl` (@nurilhuda).
  - Pembentukan service layer `app/services/ml_service.py` untuk pemuatan model dan evaluasi batas toleransi wajar $\pm 10\%$.
- **Backend & RESTful API (Flask):**
  - Endpoint `POST /api/v1/predict` (Strict Gate inferensi + pencatatan telemetri user) dan `GET /api/v1/predict/history`.
  - Endpoint pelengkap user profile (`PUT /api/v1/auth/profile`, `POST /api/v1/auth/fcm-token`, `POST /api/v1/auth/logout`).
  - Endpoint in-app notifications (`GET /api/v1/notifications`, `PATCH /api/v1/notifications/<id>/read`).
  - Web Admin CSV Dataset Management (Upload berkas & pratinjau tabel CSV).
- **Aplikasi Mobile (Flutter):**
  - Integrasi arsitektur State Management (Provider/BLoC) dan REST API client untuk menghubungkan form input ke endpoint backend di Sprint 2.

### Direncanakan (Planned - Target Milestone 2 & Final Expo)
- Integrasi server cloud berbasis Coolify dan konfigurasi SSL HTTPS Let's Encrypt.
- Fitur Cek Kewajaran Harga dengan indikator persentase deviasi penawaran penjual.
- Kalkulator simulasi pembiayaan KPR dengan metode bunga anuitas bulanan.
- Penyusunan Software Test Report (STR) komprehensif dan penutupan seluruh tiket cacat pada Defect Tracking Log.

---

## [0.1.0-proposal] - 2026-10-04

### Ditambahkan (Added)
- Dokumen Proposal Proyek PBL HousePrice yang disetujui untuk Program Studi D-IV Teknik Informatika Polinema.
- Dokumen Perencanaan Proyek mencakup pembagian fitur (Mobile, Web, Cloud) dan skema basis data 7 tabel.
- Diagram Entity Relationship Diagram (ERD) berbasis Eraser.io yang mendefinisikan entitas relasional sistem.
- Panduan percabangan Git (*Branching Ruleset*) untuk repositori mobile dan backend/ML.
- Penggunaan dataset properti DKI Jakarta dari Kaggle sebanyak 10.000 baris data sebagai data primer.
- Matriks alokasi peran dan tanggung jawab 5 anggota tim lintas 3 mata kuliah terintegrasi (Pemrograman Mobile, Pembelajaran Mesin, dan PMPL).
