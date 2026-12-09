# Catatan Pengembangan Backend & Panduan Handover Teknis (Sprint 1 ke Sprint 2) - HousePrice

- **Dokumen:** Catatan Teknis & Panduan Handover Modul Backend Flask
- **Status:** Aktif (Transisi Milestone 1 menuju Milestone 2)
- **Penulis:** Abdul Rahman Hanif Darmawan (@abdulrahmanhanif) — *Project Manager & Backend/DB Lead*
- **Target Pembaca / Pelaksana:**
  - Muhammad Nuril Huda (@nurilhuda) — *ML & Networking Engineer*
  - Naufal Abid Aurizky (@naufalabid) — *Preprocessing & Business Logic*
  - Nurfinka Lailasari (@nurfinkalailasari) — *QA Lead & Local Storage*
  - Jasmine Nasywa Nabilah (@jasminenasywa) — *Mobile UI & Data Binding*

---

## 0.0. Pembaruan Terkini: Push Notification Firebase (`BE-10`), Redesign Web Admin Console & 53 Pytest (2026-12-07 s/d 2026-12-09)

> [!IMPORTANT]
> Item **`BE-10` (Firebase Cloud Messaging Push Notification)** kini telah **selesai diimplementasikan** (`60b7a27`), disusul redesign penuh **Web Admin Console** bertema *glassmorphism* + toggle tema + grafik telemetri baru (`a33fd12`, `67f9c2d`, PR #28 & #29 ke `main` @ `abe1559`), serta ekspansi pengujian otomatis menjadi **53 kasus uji `pytest`** di GitHub Actions CI.

### Ringkasan Perubahan (`main` @ `abe1559`)
1. **Integrasi Firebase Admin SDK (`BE-10` — `app/services/fcm_service.py`):**
   - `FcmPushService` mengirimkan push notification Android FCM v1 (*priority high*, channel `houseprice_high_importance`) melalui `send_to_token` dan `send_to_tokens` (deduplikasi + batch multicast maks. 500 token).
   - Membaca kredensial Firebase secara fleksibel dari `FIREBASE_CREDENTIALS_JSON` (JSON raw atau Base64) maupun `FIREBASE_CREDENTIALS_PATH` (dapat dimatikan via `FCM_ENABLED=false`).
   - Terintegrasi ke `NotificationService.safe_dispatch_push`: otomatis menghapus `users.fcm_token` yang sudah kedaluwarsa (`messaging.UnregisteredError`) dan dicakup oleh 6 unit test baru pada `tests/test_fcm_service.py`.
2. **Redesign Web Admin Console & Filter Telemetri (`dashboard.html`, `login.html`, `favicon.svg`, `admin/routes.py`):**
   - Mengadopsi ikon SVG resmi **Roofline Analytics** (`app/static/favicon.svg`), halaman login *split glass portal* (`login.html`), serta tata letak 1 halaman *glassmorphism + dot-matrix* dengan **Light / Dark Mode toggle** (`localStorage`).
   - Memperbarui 4 kartu KPI dengan micro-visual (radial progress ring $R^2$, MAE/RMSE, sparkline latensi API, dan progres dataset bersih) serta label versi ringkas agar tidak terpotong.
   - Mengganti 2 grafik lama dengan: **Statistik Pasar per Wilayah** (horizontal bar terurut dengan toggle `Rp / m²` vs `Jumlah Unit`) dan switcher **Tren Latensi API | Distribusi Kueri Wilayah | Model Registry**.
   - Memfilter `city_query_stats` pada `admin.dashboard()` agar hanya menghitung `PredictionLog.city.in_(cities)` (kota aktif `MasterLocation`) sehingga histori dataset lama di luar `jakarta_house_v3.csv` tidak mengotori chart wilayah.
3. **Verifikasi Model Produksi Aktif & 53 Pytest CI:**
   - Artefak aktif `models_artefacts/hasil_xgb.pkl` (`v1.0.0`, `jakarta_house_v3.csv`) mencatat evaluasi testing **$R^2 = 88.79\%$ (`0.8879`)**, **Adjusted $R^2 = 88.44\%$ (`0.8844`)**, **MAE `Rp 3.212.538.425`**, dan **RMSE `Rp 16.680.539.056`** dari `8.887` baris bersih (`9.533` mentah; 42 kecamatan di 5 kota DKI Jakarta).
   - Seluruh **53 test case `pytest`** (termasuk `test_fcm_service.py` dan `test_security_hardening.py`) lulus di GitHub Actions CI (`Run #47834715861`).

---

## 0. Sinkronisasi Mobile-Backend & Keamanan Sesi JWT (2026-12-05)

> [!IMPORTANT]
> Rilis inkremental pada branch `feat/backend-mobile-sync` menuntaskan **Gelombang 1 (`BE-01`, `BE-02`)**, **Gelombang 2 (`BE-03`–`BE-06`)**, serta prioritas keamanan **Gelombang 3 (`BE-08`)**. Item `BE-10` (Firebase FCM push) kemudian diselesaikan pada `2026-12-07` (`60b7a27`), sementara validasi BVA `BE-07` & kalkulator KPR `BE-09` ditangani sesuai pembagian modul mobile/backend.

### Ringkasan Perubahan (`feat/backend-mobile-sync`)
1. **Multi-Worker JWT Revocation (`BE-08`):**
   - Kolom `token_version` (`INTEGER NOT NULL DEFAULT 1`) ditambahkan ke model `User` (`app/models/user.py`) lewat migrasi Alembic `c3d4e5f6a7b8_add_token_version_to_users.py`.
   - `generate_access_token()` menyematkan `jti` dan `token_version`; `@token_required` memvalidasi kecocokan versi dan mengembalikan HTTP `401` (`error_code: "TOKEN_REVOKED"`) jika token sudah dicabut.
   - `POST /api/v1/auth/logout` menaikkan `token_version` (+1) dan mengosongkan `fcm_token`.
2. **NotificationService, Trigger Otomatis & Broadcast (`BE-01`, `BE-02`, `BE-03`):**
   - `app/services/notification_service.py`: layanan terpusat untuk `create_notification` dan `broadcast_notification` ke seluruh `users` aktif.
   - Trigger otomatis: notifikasi sambutan saat `POST /api/v1/auth/register`, notifikasi prediksi pertama (`PredictionLog.count() == 1`) pada `POST /api/v1/predict`, dan broadcast saat admin upload dataset, retrain model, atau switch model aktif.
   - Endpoint baru `PATCH /api/v1/notifications/read-all`, filter opsional `GET /api/v1/notifications?unread_only=true`, serta `POST /admin/notifications/broadcast` (JSON/Form + CSRF protection pada `dashboard.html`).
3. **Riwayat Prediksi, Validasi Profil & Kontrak OpenAPI (`BE-04`, `BE-05`, `BE-06`):**
   - `GET /api/v1/predict/history` kini mengembalikan `bed`, `bath`, `carport`, dan `model_version` di setiap item array `data` (tetap menggunakan paginasi `?limit=20&offset=0`, **bukan** `?page=&per_page=`).
   - `POST /api/v1/auth/register` mengembalikan field `phone_number`; `PUT /api/v1/auth/profile` menolak `full_name` hanya spasi (< 3 karakter non-spasi) dan menormalisasi `phone_number` kosong menjadi `NULL`.
   - `docs/docs/api/openapi.yaml` disinkronkan ke host produksi `https://api.houseprice.me/api/v1`.

### Langkah Wajib Setelah Deploy / Pull
1. Karena terdapat penambahan kolom `users.token_version` pada migrasi `c3d4e5f6a7b8`, jalankan migrasi basis data sebelum atau segera setelah container backend aktif:
   ```bash
   flask db upgrade
   ```
2. **Keamanan & Environment Variables Produksi (`fix/security-hardening`):**
   - Pastikan `FLASK_ENV=production`, serta `SECRET_KEY` dan `JWT_SECRET_KEY` terisi **dua string acak berbeda** (masing-masing minimal 32 karakter) — aplikasi akan menolak menyala (*fail-fast*) jika keduanya masih default/lemah.
   - `seed.py` kini membaca password dari `SEED_ADMIN_PASSWORD` dan hanya mengisi akun user demo bila `SEED_DEMO_USERS=true` (+ `SEED_USER_PASSWORD`); biarkan `SEED_DEMO_USERS=false` di produksi.
   - Gunakan `flask reset-admin-password --identity <username>` (atau `--all`) di terminal container untuk merotasi password akun admin tanpa menyentuh SQL manual.

---

## 0.1. Pembaruan Sebelumnya: Real Retraining Pipeline, Hapus Model & Generalisasi UI (2026-12-01)

> [!IMPORTANT]
> Endpoint `POST /admin/retrain` kini mengeksekusi **pelatihan ulang XGBoost nyata** melalui `app/services/training_service.py` (bukan lagi simulasi), lengkap dengan akumulasi dataset (`jakarta_house_master.csv`), versioning artefak, dan endpoint baru `POST /admin/delete-model/<model_id>`.

### Ringkasan Perubahan (`fix/bugfixes-and-data-cleanup`)
1. **`TrainingService` (`app/services/training_service.py`):**
   - Menggabungkan dataset acuan lama (`jakarta_house_master.csv` / `jakarta_house_v3.csv`) dengan unggahan baru ke `jakarta_house_master.csv` sambil menormalisasi kolom (`surface_area` → `land_area`, `bed` → `bed_rooms`, `bath` → `bath_rooms`, `njop_per_m2` → `njop/m2`).
   - Melatih pipeline `XGBRegressor` + `log1p(price)`, menghitung $R^2$, Adjusted $R^2$, MAE (Rupiah & log), RMSE (Rupiah & log), serta menyimpan artefak berversi (`house_price_xgb_v*.pkl` & `hasil_xgb_v*.pkl`).
2. **Lifecycle Model di Web Admin (`app/blueprints/admin/routes.py`):**
   - `POST /admin/retrain`: menjalankan `TrainingService.train_model()` (mendukung form maupun JSON payload) dan merespons `201` (JSON) / flash success.
   - `POST /admin/switch-model/<uuid:model_id>`: menyinkronkan file pointer utama dan memanggil `MLService.reset_cache()`.
   - `POST /admin/delete-model/<uuid:model_id>`: menghapus model standby non-utama (`v1.0.0` dan model aktif dilindungi), membersihkan artefak & dataset terkait, lalu merebuild `jakarta_house_master.csv` (aman jika `jakarta_house_v3.csv` belum ada di server).
3. **Pembersihan Data Dummy, Keamanan & Deployment (`dashboard.html`, `login.html`, `Dockerfile`, `ml_service.py`):**
   - Menghapus nilai fallback statis di dashboard (`82.72%`, `Rp 1,06 Miliar`, latensi `118.0`), memperbaiki escaping Chart.js (`|tojson`), serta menghapus tombol auto-fill kredensial demo dari `login.html`.
   - `MLService.get_model()` kini membaca `model_file_path` dari model aktif di PostgreSQL, memantau `_model_mtime` untuk sinkronisasi multi-worker Gunicorn, dan menghitung latensi murni (`max(elapsed_ms, 1)`).
   - Menambahkan `curl` di `Dockerfile` untuk mendukung Healthcheck `/health` pada Coolify.
4. **Pengujian Otomatis (`tests/test_admin_dataset.py`):**
   - Menambahkan `test_admin_retrain_model_flow`, `test_admin_delete_model_flow`, dan fixture `ensure_retrain_dataset` agar seluruh 25 test lulus mandiri di CI tanpa dependensi CSV ter-commit.

---

## 0.2. Pembaruan Sebelumnya: Integrasi Model v2 + Dataset jakarta_house_v3 + NJOP (2026-11-19)

> [!IMPORTANT]
> Model ML telah diperbarui ke **v2.0.0** dengan dataset `jakarta_house_v3.csv` yang mengandung fitur NJOP.
> Tim mobile **tidak perlu mengubah form input** — NJOP diperoleh otomatis oleh backend.

### Apa yang Berubah?

| Komponen | Sebelum (v1) | Sesudah (v2) |
|---|---|---|
| Dataset | `jakarta_house_v2.csv` | **`jakarta_house_v3.csv`** (9.533 baris + kolom `njop/m2`) |
| Model `.pkl` | `house_price_xgb_model.pkl` v1.0.0 | **v2.0.0** (dilatih ulang dengan NJOP) |
| Metrik Testing $R^2$ | 83.08% | **88.93%** (↑ 5.85pp) |
| Jumlah Fitur Model | 7 fitur | **9 fitur** (tambah `njop/m2` & `total_njop_land`) |
| Tabel DB | `master_locations` tanpa NJOP | **`master_locations` + kolom `njop_per_m2`** |
| Input Pengguna | `city`, `district`, `surface_area`, `building_area`, `bed`, `bath`, `carport` | **Sama persis** (NJOP otomatis dari backend) |

### Bagaimana Alur NJOP Bekerja?

```
Mobile App → POST /api/v1/predict
  { city, district, surface_area, building_area, bed, bath, carport }
              ↓
Backend (ml_service.py)
  1. Ambil njop_per_m2 dari master_locations WHERE city=... AND district=...
  2. Hitung total_njop_land = land_area × njop_per_m2
  3. Susun 9-fitur DataFrame untuk model
  4. Jalankan model.predict() → pred_log → np.expm1(pred)
              ↓
Response: predicted_price (Rupiah)
```

### Setup Migrasi Setelah Pull

Jika database sudah berjalan (kolom `njop_per_m2` belum ada), jalankan:
```bash
flask db upgrade
```
Ini akan menjalankan migrasi `a1b2c3d4e5f6` yang menambah kolom `njop_per_m2` ke `master_locations`.

### Setup Seeder Setelah Pull

```bash
# Pastikan file dataset ada di uploads/datasets/jakarta_house_v3.csv
python seed.py
```

Seeder akan:
1. Membaca `uploads/datasets/jakarta_house_v3.csv`
2. Mengisi `master_locations` dengan `njop_per_m2` per kecamatan
3. Mengisi `market_statistics` dari agregasi dataset v3
4. Mendaftarkan model v2.0.0 di tabel `ml_models`

---

## 1. Ringkasan Status Backend Terkini (Baseline Milestone 1)

Inisiasi repositori backend [`houseprice-backend-ml`](file:///c:/Users/HAMI/Downloads/PBL%20SMT%205/Repository/houseprice-backend-ml) telah berhasil diselesaikan dengan cakupan:
1. **Arsitektur Flask Application Factory:** 
   - Pola modular berbasis `create_app()` pada `app/__init__.py`.
   - Pemisahan inisialisasi ekstensi pada `app/extensions.py` (`SQLAlchemy`, `Bcrypt`, `Migrate`, `CORS`).
2. **Skema Basis Data Relasional 9 Tabel:**
   - Seluruh model basis data PostgreSQL telah didefinisikan pada `app/models/` sesuai spesifikasi `docs/docs/data-model.md` (`admins`, `users`, `notifications`, `master_locations`, `dataset_metadata`, `ml_models`, `market_statistics`, `prediction_logs`, `system_audit_logs`).
   - Berkas migrasi awal Alembic `migrations/versions/e70def023971_create_initial_9_tables.py` telah terbentuk dengan *constraints*, *composite indexes*, dan *partial index* `idx_ml_models_active`.
3. **Strict Gate Authentication Sesuai OpenAPI 3.0:**
   - Enkripsi kata sandi Bcrypt minimal 12 putaran (`rounds=12`).
   - Token JWT berbasis algoritma HS256 dengan masa aktif terkonfigurasi.
   - Endpoint `POST /api/v1/auth/register` telah memvalidasi kelengkapan nama, keabsahan email, kekuatan sandi, dan kecocokan `confirm_password`.
   - Endpoint `POST /api/v1/auth/login` telah diselaraskan dengan kontrak `openapi.yaml`, mengembalikan token dan identitas user di dalam objek `data` bersarang (`access_token`, `token_type`, `expires_in`, `user`).
   - Endpoint `GET /api/v1/auth/me` terproteksi dekorator `@token_required`.
4. **Orkestrasi Kontainerisasi (`docker-compose.yml`):**
   - Mendefinisikan layanan `db` (PostgreSQL 15 Alpine dengan *healthcheck*) dan `backend` (Flask Gunicorn).
5. **Struktur Layer Layanan:**
   - Direktori `app/services/` telah disiapkan untuk pemisahan logika bisnis dan *runtime* model ML.

---

## 2. Rincian Penugasan & Integrasi Modul Sprint 2 (Milestone 2)

> [!NOTE]
> Seluruh kerangka web backend, endpoint RESTful API (`auth`, `locations`, `market-statistics`, `predict`, `notifications`), integrasi PostgreSQL, Web Admin Dashboard, dan otomasi pengujian Pytest dikerjakan langsung secara terpusat oleh **Abdul Rahman Hanif Darmawan (@abdulrahmanhanif)**. Muhammad Nuril Huda difokuskan penuh pada penuntasan eksperimen ML dan pengeksporan model biner `.pkl`.

### A. Muhammad Nuril Huda (@nurilhuda) — Model ML Artefak & Client Networking
* **Penyediaan Artefak Model Machine Learning (`models_artefacts/house_price_xgb_model.pkl` - SELESAI):**
  - Eksperimen multi-algoritma pada repositori `ml-model-testing` telah selesai dengan hasil optimasi `GridSearchCV`.
  - Model terbaik terpilih: **XGBoost Regressor (Tuned)** dengan performa testing $R^2 = 83.08\%$ (skor 0.8308), MAE = 0.2230, RMSE = 0.3350, sukses melampaui target PRD ($\ge 80\%$).
  - Artefak biner `models_artefacts/house_price_xgb_model.pkl` dan berkas evaluasi `models_artefacts/hasil_xgb.pkl` telah diserahkan dan diintegrasikan ke backend `app/services/ml_service.py`.
* **Sinkronisasi Klien Mobile (Flutter):**
  - Sesuaikan `AuthInterceptor` pada repositori `houseprice-mobile-app` agar menangkap token JWT dari struktur respons baru: `response.data['data']['access_token']`.
  - Simpan token secara aman ke `flutter_secure_storage`.
  - Integrasikan pemanggilan `POST /api/v1/predict` dan konsumsi riwayat kalkulasi pada aplikasi mobile.

---

### B. Abdul Rahman Hanif Darmawan (@abdulrahmanhanif) — Backend, Web Admin & Test Automation
* **ML Service Layer & Predict API (`app/services/ml_service.py` & `app/blueprints/predict/`):**
  - Mengimplementasikan loader model `joblib.load()` dengan penanganan graceful fallback praproses.
  - Menghitung rentang deviasi toleransi wajar $\pm 10\%$:
    $$\text{Lower Bound} = \text{Predicted Price} \times 0.90$$
    $$\text{Upper Bound} = \text{Predicted Price} \times 1.10$$
  - Menyediakan endpoint `POST /api/v1/predict` (Strict Gate, simpan ke `prediction_logs`, latensi server $< 1.500$ ms) dan `GET /api/v1/predict/history` (paginasi per pengguna).
* **Master Lokasi & Statistik Pasar (`app/blueprints/market/` - Selesai):**
  - Menyediakan `GET /api/v1/locations` (data 46 kecamatan dikelompokkan per 5 kota administratif DKI Jakarta).
  - Menyediakan `GET /api/v1/market-statistics` (rata-rata harga/m² dengan filter query `city` dan `district`).
* **Pusat Notifikasi & Profil (`app/blueprints/notifications/` & `app/blueprints/auth/`):**
  - Endpoint `PUT /api/v1/auth/profile` dan `POST /api/v1/auth/fcm-token`.
  - Endpoint `GET /api/v1/notifications` (`unread_count`) dan `PATCH /api/v1/notifications/<uuid:id>/read`.
* **Web Admin Console (`/admin` - PR #1 Merged):**
  - Dashboard monokromatik gelap, proteksi sesi admin, 4 KPI cards, 2 visualisasi Chart.js, konsol simulasi *Live Inference Workbench*, dan 4 tab data explorer.
* **Otomasi Pengujian Integrasi API (Pytest Test Suite - Selesai):**
  - Pembuatan automated test suite pada direktori `tests/` (`conftest.py`, `test_market_api.py`, `test_auth_api.py`) dengan 7 skenario uji 100% lulus.

---

### C. Naufal Abid Aurizky (@naufalabid) & Jasmine Nasywa Nabilah (@jasminenasywa) — Mobile UI & Data Binding
* **Konsumsi API pada Form Properti & Beranda:**
  - Integrasikan respons dari `GET /api/v1/locations` ke komponen dropdown kota dan kecamatan dinamis pada form spesifikasi properti mobile.
  - Hubungkan kartu ringkasan tren pasar di Beranda Mobile dengan data dari `GET /api/v1/market-statistics`.
  - Validasi alur Cek Kewajaran deviasi $\pm 10\%$ pada tampilan mobile.

---

### D. Nurfinka Lailasari (@nurfinkalailasari) — QA Lead & Defect Tracking
* **Pencatatan Defect Tracking:**
  - Dokumentasikan setiap perbedaan respons atau kegagalan kontrak integrasi backend-mobile ke dalam lembar *Defect Tracking Log* untuk bahan penyusunan *Software Test Report* (STR).

---

## 3. Standar Format Respons Kontrak API (Wajib Dipatuhi)

Untuk menjaga konsistensi integrasi dengan aplikasi mobile Flutter, seluruh rute baru **wajib mengikuti format standar `openapi.yaml`**:

### Format Respons Sukses:
```json
{
  "status": "success",
  "message": "Pesan deskriptif keberhasilan operasi",
  "data": { ... }
}
```

### Format Respons Galat (Error):
```json
{
  "status": "error",
  "error_code": "KODE_ERROR_STANDAR",
  "message": "Penjelasan galat yang dapat dipahami pengguna",
  "details": [
    "Rincian spesifik parameter yang bermasalah (opsional)"
  ]
}
```
*Daftar `error_code` umum:* `UNAUTHORIZED`, `TOKEN_EXPIRED`, `INVALID_CREDENTIALS`, `INVALID_INPUT_SCHEMA`, `RESOURCE_NOT_FOUND`, `DUPLICATE_RESOURCE`, `INTERNAL_SERVER_ERROR`.

---

## 4. Konvensi Git & Alur Kolaborasi

1. **Selalu buat cabang kerja baru dari `develop`:**
   - Format penamaan cabang: `feat/<nama-singkat-fitur>` atau `fix/<nama-bug>`.
   - Contoh: `feat/ml-inference-service` (Nuril), `feat/master-location-endpoints` (Naufal), `test/api-postman-collection` (Nurfinka).
2. **Gunakan format *Conventional Commits*:**
   - `feat: implement prediction endpoint with token auth`
   - `fix: resolve null check on district query param`
   - `test: add automated test cases for login endpoint`
3. **Buka Pull Request (PR) ke cabang `develop`:**
   - Wajib ditinjau dan disetujui minimal oleh *Project Manager* (@abdulrahmanhanif) sebelum digabungkan.

