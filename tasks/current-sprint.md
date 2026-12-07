# Rencana Kerja Sprint Aktif (Current Sprint) - HousePrice

Dokumen ini memuat fokus kerja, papan aktivitas kanban, target capaian, serta pembagian tugas harian seluruh anggota tim untuk siklus **Sprint 1 (Minggu 5 s/d 8)** menuju demonstrasi **Milestone 1: Progres Tengah Semester** pasca penyesuaian kebutuhan *Strict Gate Authentication* dan penambahan modul antarmuka baru[cite: 8, 9].

---

## 1. Status & Realitas Repositori Terkini (Baseline Kondisi Riil)

* **Repositori `ml-model-testing` (Fokus Utama ML):**
  * Status: **Selesai (Eksperimen & Optimasi Hyperparameter Tuntas — Dataset v3 + NJOP)**.
  * Capaian: Telah menuntaskan komparasi multi-algoritma dan optimasi hyperparameter menggunakan `GridSearchCV`. Model terpilih resmi: **XGBoost Regressor (Tuned) v2.0.0** dilatih pada `jakarta_house_v3.csv` (9.533 baris + fitur NJOP) dengan performa testing $R^2 = 88.93\%$ (MAE = 0.2466, RMSE = 0.3639, Adj. $R^2 = 88.58\%$), melampaui ambang batas PRD ($\ge 80\%$). Artefak biner `house_price_xgb_model.pkl` dan berkas evaluasi `hasil_xgb.pkl` telah diekspor dan diintegrasikan ke backend.
* **Repositori `houseprice-backend-ml`:**
  * Status: **Aktif (Model ML XGBoost + NJOP, Real Retraining & Sinkronisasi Kontrak Mobile + JWT Revocation)**.
  * Capaian: Arsitektur Flask Application Factory, skema 9 tabel PostgreSQL (+ kolom `njop_per_m2` pada `master_locations` dan `token_version` pada `users`), **integrasi model XGBoost + NJOP**, **pipeline training ulang nyata (`TrainingService`)** dengan akumulasi dataset & artefak berversi, endpoint `POST /admin/retrain`, `switch-model` (dengan cache reset), `delete-model`, **`POST /admin/notifications/broadcast`**, **Notifikasi In-App otomatis + `PATCH /notifications/read-all` (`BE-01`–`BE-03`)**, pengayaan riwayat `bed`/`bath`/`carport`/`model_version` (`BE-04`), validasi auth/profil (`BE-05`), pencabutan JWT lintas worker via `token_version` (`BE-08`), sinkronisasi `openapi.yaml` (`BE-06`), migrasi Alembic `c3d4e5f6a7b8`, dan CI Pipeline GitHub Actions.
* **Repositori `houseprice-mobile-app`:**
  * Status: **Selesai Slicing Fondasi & Re-Slicing Modul Baru**.
  * Progres: Slicing antarmuka awal (Beranda pasar, Form Spesifikasi Properti, Hasil Estimasi, dan Kalkulator KPR) telah selesai diimplementasikan[cite: 8, 9]. Namun, akibat penambahan requirement kritis dari dosen di pertengahan Sprint 1 (*Strict Gate Authentication*, Splash, Onboarding, Landing Page, Notifikasi, dan Profil), dibuka tugas *slicing* antarmuka lanjutan yang ditugaskan khusus kepada **@nurilhuda**[cite: 2, 8].

---

## 2. Target Capaian Sprint 1 (Sprint Goals)

Sprint 1 difokuskan untuk menyelesaikan fondasi pada ketiga repositori serta menuntaskan seluruh antarmuka pengguna sebelum masuk ke tahap integrasi API penuh[cite: 8, 9]:
1. **Machine Learning:** Menuntaskan tabel komparasi metrik uji ($R^2$, MAE, RMSE) antar-algoritma pada repositori `ml-model-testing`, memilih satu algoritma dengan performa terbaik ($R^2 \ge 0,80$), serta mengekspor artefak model final `.pkl`[cite: 9].
2. **Mobile (Flutter Slicing & Flow):**
   * Menyelesaikan *slicing* modul pre-otentikasi: Splash Screen, 3 Slide Onboarding Carousel, dan Landing Page[cite: 8].
   * Menyelesaikan *slicing* formulir otentikasi: Login dan Registrasi akun (Strict Gate) lengkap dengan validasi visual lokal[cite: 7, 8].
   * Menyelesaikan *slicing* modul pelengkap: Layar Notifikasi In-App dan Layar Profil Pengguna (termasuk kartu riwayat prediksi)[cite: 2, 8].
   * Memperbarui scaffold navigasi utama menjadi 5 Tab Bottom Navigation Bar (Beranda, Estimasi, KPR, Notifikasi, Profil)[cite: 8].
3. **Backend Skeleton & Core API:** Menginisialisasi repositori `houseprice-backend-ml`, menyiapkan struktur dasar Flask, migrasi skema tabel PostgreSQL (`users`, `notifications`, `prediction_logs`), seeding data master, Web Admin Dashboard, dan endpoint publik/privat awal[cite: 2, 9].
4. **PMPL:** Menyusun matriks pengujian *Boundary Value Analysis* (BVA), *Equivalence Partitioning* (EP) untuk form auth dan properti, serta skenario verifikasi *Navigation Guard*[cite: 7, 9].

---

## 3. Papan Tugas Kanban Sprint 1 (Sprint 1 Kanban Board)

```
+---------------------------------------------------------------------------------------------------------+
| BACKLOG / TO DO                     | IN PROGRESS                             | DONE                    |
+---------------------------------------------------------------------------------------------------------+
| [MOB] Slicing Notifikasi & Profil   | [QA]  Penyusunan Test Case Auth & BVA   | [DOC] Proposal Baseline |
|       (@nurilhuda)                  | [OPS] Cloud Deployment Setup (Coolify)  | [DOC] Revisi PRD & Specs|
|                                     |                                         | [DES] UI Design Mockup  |
|                                     |                                         | [ML]  Eksperimen Model  |
|                                     |                                         | [ML]  GridSearchCV Tuned|
|                                     |                                         | [ML]  Export XGBoost.pkl|
|                                     |                                         | [ML]  Dataset v3 + NJOP |
|                                     |                                         | [ML]  Model v2 R2=88.9% |
|                                     |                                         | [MOB] Init Flutter Repo |
|                                     |                                         | [MOB] Slicing Beranda   |
|                                     |                                         | [MOB] Slicing Form ML   |
|                                     |                                         | [MOB] Slicing KPR Calc  |
|                                     |                                         | [MOB] Splash Timer 3s   |
|                                     |                                         | [MOB] Onboarding Slider |
|                                     |                                         | [MOB] Landing Page Pub  |
|                                     |                                         | [MOB] Auth Sesi & Gate  |
|                                     |                                         | [MOB] AppBar Login Btn  |
|                                     |                                         | [MOB] Result HitungUlang|
|                                     |                                         | [MOB] Auto-Save Riwayat |
|                                     |                                         | [BE]  Setup Backend Init|
|                                     |                                         | [BE]  Schema 9 DB & Migr|
|                                     |                                         | [BE]  Auth JWT OpenApi  |
|                                     |                                         | [BE]  Docker Multi-Serv |
|                                     |                                         | [BE]  Seed DB 9 Tables  |
|                                     |                                         | [BE]  Admin Dark Console|
|                                     |                                         | [BE]  API Locations&Mrkt|
|                                     |                                         | [BE]  ML Service&Predict|
|                                     |                                         | [BE]  Profile & FCM API |
|                                     |                                         | [BE]  In-App Notif API  |
|                                     |                                         | [BE]  Admin CSV Manager |
|                                     |                                         | [BE]  XGBoost ML Pipeline|
|                                     |                                         | [BE]  Dynamic DB Seeder |
|                                     |                                         | [BE]  GitHub Actions CI |
|                                     |                                         | [BE]  Model v2 + NJOP   |
|                                     |                                         | [BE]  Dataset v3 Seed   |
|                                     |                                         | [BE]  Alembic NJOP Migr |
|                                     |                                         | [BE]  Real Retrain & Del|
|                                     |                                         | [BE]  JWT Token Revocat |
|                                     |                                         | [BE]  Notif Triggers&All|
|                                     |                                         | [BE]  History&Auth Sync |
|                                     |                                         | [QA]  API Pytest Suite  |
|                                     |                                         | [DOC] OpenAPI & DB Sync |
|                                     |                                         | [DOC] Handover Tech Doc |
+---------------------------------------------------------------------------------------------------------+
```

### Rincian Pembagian Tugas Anggota Tim:

#### A. Trek Mobile App (Repo: `houseprice-mobile-app`)
* **Muhammad Nuril Huda (@nurilhuda):**
  * **[TASK-MOB-01] Slicing UI Splash Screen & Onboarding Carousel (Selesai):**
    * Splash Screen dengan timer otomatis 3 detik langsung mengarahkan ke Carousel Onboarding tanpa tombol masuk manual.
    * 3 kartu carousel edukasi proposisi nilai (Prediksi ML, Simulasi KPR, Evaluasi Pasar) dengan indikator titik (*dot indicators*) dan tombol Lewati/Mulai.
  * **[TASK-MOB-02] Slicing UI Landing Page & AppBar Action (Selesai):**
    * Halaman pembuka informasi publik yang dapat diakses tanpa login, dengan 5 Tab `BottomNavigationBar` (Beranda, Estimasi, KPR, Notifikasi, Profil) serta kartu Akses Cepat (Prediksi Harga & Cek Kewajaran).
    * Tombol **"Masuk"** di AppBar pojok kanan atas di samping ikon riwayat khusus untuk pengguna yang belum login.
  * **[TASK-MOB-03] Slicing UI Formulir Login & Register Sesi Mandiri (Selesai):**
    * Formulir Login & Registrasi dengan styling rounded `#EFF2F7`, toggle penyamaran kata sandi, validasi visual, dan integrasi penyimpanan akun ke `AuthSession`.
  * **[TASK-MOB-04] Penyederhanaan Layar Hasil & Tombol Hitung Ulang (Selesai):**
    * Layar Hasil Prediksi (`ResultPage`): Menghapus tombol *Simpan* dan *Bagikan*, digantikan dengan tombol utama **"Hitung Ulang"** (`GradientButton`).
    * Layar Hasil KPR (`KprResultPage`): Menghapus tombol *Simpan Hasil Simulasi ke Riwayat*, digantikan dengan tombol utama **"Hitung Ulang"** (`GradientButton`).
  * **[TASK-MOB-05] Proteksi Riwayat & Otomatisasi Pencatatan (Selesai):**
    * Akses bottom sheet riwayat diproteksi (*guard*): pengguna belum login dialihkan ke Login Page via SnackBar edukatif.
    * Riwayat kalkulasi mencatat secara otomatis (*auto-record*) setiap kali pengguna menekan tombol "Prediksi Harga" atau "Hitung Simulasi KPR" tanpa tombol simpan manual.
  * **[TASK-MOB-06] Slicing UI & Integrasi Pusat Notifikasi serta Profil Pengguna (Selesai):**
    * Membangun tampilan daftar pesan notifikasi in-app dan pengaturan profil pengguna.
* **Jasmine Nasywa Nabilah:**
  * Mengonfigurasi aset gambar vektor dan palet warna baru pada `app_colors.dart` untuk modul autentikasi dan notifikasi[cite: 8, 9].
  * Melakukan review tampilan UI untuk memastikan tidak ada *RenderFlex overflow* saat keyboard virtual terbuka pada layar auth dan form properti[cite: 7].
* **Abdul Rahman Hanif Darmawan:**
  * Memastikan logika validasi lokal form spesifikasi properti terhubung dengan benar ke alur navigasi hasil estimasi dan penyimpanan riwayat otomatis[cite: 8, 9].

#### B. Trek Sains Data & Machine Learning (Repo: `ml-model-testing`)
* **Muhammad Nuril Huda:**
  * Menyelesaikan pengujian algoritma komparasi (Random Forest vs Linear Regression vs Gradient Boosting/XGBoost)[cite: 9].
  * Mencatat perbandingan metrik evaluasi ($R^2$ Score, MAE, RMSE) untuk menentukan artefak model terbaik[cite: 9].
* **Abdul Rahman Hanif Darmawan:**
  * Mendokumentasikan hasil perbandingan performa model dan distribusi galat prediksi pada notebook EDA[cite: 9].
* **Naufal Abid Aurizky:**
  * Mengonfigurasi pipeline praproses fitur: pemfilteran *outlier* IQR dan skema encoding area wilayah (`master_locations`)[cite: 1, 9].
* **Nurfinka Lailasari:**
  * Menuntaskan evaluasi penanganan missing values pada atribut luas tanah dan luas bangunan[cite: 9].
* **Jasmine Nasywa Nabilah:**
  * Memverifikasi eliminasi baris duplikat pada dataset properti latih[cite: 9].

#### C. Trek Backend & Basis Data (Repo: `houseprice-backend-ml`)
* **Abdul Rahman Hanif Darmawan (@abdulrahmanhanif) & Muhammad Nuril Huda (@nurilhuda):**
  * **[TASK-BE-01] Inisialisasi Arsitektur Flask & Blueprint Modular (Selesai):** Setup Application Factory `create_app()` pada `app/__init__.py`, registrasi blueprint `/api/v1/auth`, `/predict`, `/notifications`, `/api/v1` (market), dan `/admin`.
  * **[TASK-BE-02] Skema Basis Data 9 Tabel & Migrasi Alembic (Selesai):** Definisi 9 model PostgreSQL pada `app/models/` dan pembentukan migrasi awal Alembic `e70def023971_create_initial_9_tables.py` lengkap dengan indeks dan batasan integritas data.
  * **[TASK-BE-03] Implementasi Strict Gate JWT & Kontrak API Auth (Selesai):** Hashing kata sandi Bcrypt 12 rounds, middleware `@token_required`, serta penyelarasan payload rute `/register` (validasi confirm password), `/login` (struktur nested token + user), dan `/me` sesuai `openapi.yaml`.
  * **[TASK-BE-04] Kontainerisasi Multi-Layanan Docker Compose (Selesai):** Pembaruan `docker-compose.yml` mencakup service `db` (PostgreSQL 15 dengan *healthcheck*) dan `backend` (Flask Gunicorn pada network `houseprice-net`).
  * **[TASK-BE-05] Penyusunan Dokumen Panduan Teknis & Handover (Selesai):** Pembuatan berkas `docs/tasks/backend-dev-notes.md` sebagai panduan integrasi Sprint 2 untuk seluruh anggota tim.
  * **[TASK-BE-06] Seeding Database Master Data (Selesai):** Eksekusi skrip `seed.py` mengisi 9 tabel PostgreSQL: 1 super admin (`admin_hanif`), 3 user mobile sampel, 46 lokasi DKI Jakarta, 9 statistik pasar, 1 metadata dataset, 2 model ML (RF v1.0.0 & LR v0.9.0), telemetri prediksi, notifikasi, dan audit log.
  * **[TASK-BE-07] Web Admin Dark Engineering Console & Auth Sesi (Selesai - PR #1 Merged):** Implementasi antarmuka dashboard monokromatik gelap (`login.html` & `dashboard.html`), proteksi sesi `@admin_login_required`, 4 KPI cards, 2 visualisasi Chart.js, *Live Inference Workbench* (rekam ke `prediction_logs`), dan 4 tab data explorer.
  * **[TASK-BE-08] API Master Lokasi & Statistik Pasar (Selesai):** Implementasi endpoint publik `GET /api/v1/locations` (data 46 kecamatan dikelompokkan per 5 kota) dan `GET /api/v1/market-statistics` (rata-rata harga/m² dengan filter query `city` dan `district`) selaras OpenAPI 3.0.
  * **[TASK-BE-09] ML Service Layer & Predict API (Selesai - PR #3 Merged):** Abstraksi `app/services/ml_service.py` untuk pemuatan model `.pkl`, kalkulasi toleransi wajar $\pm 10\%$, dan endpoint `POST /api/v1/predict` serta `GET /api/v1/predict/history`.
  * **[TASK-BE-10] User Profile & In-App Notifications API (Selesai):** Rute `PUT /api/v1/auth/profile`, `POST /api/v1/auth/fcm-token`, `POST /api/v1/auth/logout`, `GET /api/v1/notifications`, dan `PATCH /api/v1/notifications/<id>/read` lengkap dengan isolasi data antarakun dan perhitungan `unread_count`.
  * **[TASK-BE-11] Web Admin CSV Dataset Management (Selesai):** Modul unggah berkas CSV properti `jakarta_house_v1.csv`, kalkulasi metadata (`total_records` & `file_size_bytes`), pencatatan audit log (`DATASET_UPLOAD`), dan tab kelima dashboard dengan pratinjau tabel tabular 10 baris.
  * **[TASK-BE-12] Sinkronisasi Mobile-Backend & Keamanan JWT (`BE-01`–`BE-06`, `BE-08`) (Selesai):** Penambahan `NotificationService` (welcome & first-prediction triggers, admin upload/retrain/switch & manual broadcast), filter `?unread_only` + `PATCH /api/v1/notifications/read-all`, pengayaan field riwayat (`bed`, `bath`, `carport`, `model_version`), konsistensi validasi profil + `phone_number` register, pencabutan JWT multi-worker via `users.token_version` (`c3d4e5f6a7b8`), serta sinkronisasi `docs/api/openapi.yaml` (`https://api.houseprice.me/api/v1`). Gelombang 3 (`BE-07`, `BE-09`, `BE-10`) dijadwalkan ulang pada iterasi berikutnya.

#### D. Trek Penjaminan Mutu Perangkat Lunak (PMPL)
* **Nurfinka Lailasari & Abdul Rahman Hanif Darmawan:**
  * **[TASK-QA-01] Otomasi Pengujian Integrasi API & Web (Selesai):** Penyiapan framework Pytest pada direktori `tests/` (`test_admin_dataset.py`, `test_notifications_and_profile_api.py`, `test_predict_api.py`, `test_market_api.py`, dan `test_auth_api.py`) dengan 23 test cases otomatis yang lulus 100%.
  * **[TASK-QA-02] Matriks Pelacakan Cacat (In Progress):** Setup *Defect Tracking Log* untuk mendokumentasikan kendala integrasi mobile-backend.
* **Jasmine Nasywa Nabilah:**
  * Menyusun tabel skenario uji Blackbox (BVA dan EP) untuk formulir registrasi, formulir login, dan validasi form properti[cite: 7, 9].
* **Abdul Rahman Hanif Darmawan:**
  * Menyiapkan skrip uji coba Postman Collection Runner untuk pengujian rute endpoint auth dan inferensi terproteksi Bearer Token[cite: 2, 7].

---

## 4. Kriteria Penyelesaian Sprint 1 (Definition of Done)

Sprint 1 dinyatakan tuntas dan siap dipresentasikan pada evaluasi Milestone 1 jika memenuhi parameter berikut[cite: 9]:
1. **Model ML Terpilih & Terekspor:** Model regresi terbaik telah ditentukan dengan metrik $R^2 \ge 0,80$ dan berhasil diekspor menjadi berkas biner `.pkl` menggunakan `joblib`[cite: 9].
2. **Kelengkapan Slicing Antarmuka Mobile:** Aplikasi Flutter berjalan lancar pada perangkat dengan alur navigasi lengkap:
   * `Splash Screen` (Timer otomatis 3s) $\rightarrow$ `Onboarding Carousel` $\rightarrow$ `Landing Page` (5 Tab menu bawah: Beranda, Estimasi, KPR, Notifikasi, Profil dengan tombol Masuk di AppBar untuk tamu) $\rightarrow$ `Login / Register` (Sesi mandiri terhubung JWT + `FlutterSecureStorage`).
   * Layar Hasil Prediksi & KPR telah disederhanakan menggunakan tombol tunggal **"Hitung Ulang"** (`GradientButton`), dan pencatatan riwayat kalkulasi berjalan otomatis (*auto-record*) dengan proteksi login.
3. **Validasi Formulir & Otomasi Pengujian Berfungsi:** Seluruh form (pendaftaran, login, dan spesifikasi properti) menolak masukan kosong atau tidak valid secara visual, serta seluruh pengujian otomatis Flutter dan backend Pytest lulus 100%.
4. **Struktur Backend & DB Siap:** Repositori Flask telah terinisialisasi, skema 9 tabel PostgreSQL telah dimigrasikan & diisi seeder data, dashboard web admin operasional, dan API master data siap dikonsumsi[cite: 1, 2].
