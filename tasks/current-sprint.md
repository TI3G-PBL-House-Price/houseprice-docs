# Rencana Kerja Sprint & Status Terkini - HousePrice

Dokumen ini mencatat status terkini seluruh repositori HousePrice setelah penyelesaian **Sprint 1–3** menuju demonstrasi **Final / Expo PBL** (rilis mobile `v1.0.0`, backend produksi `https://api.houseprice.me`, dan pengujian mutu Appium SQA).

---

## 1. Status & Realitas Repositori Terkini

* **Repositori `ml-model-testing` (Fokus Utama ML):**
  * Status: **Selesai (Eksperimen & Optimasi Hyperparameter Tuntas — Dataset v3 + NJOP)**.
  * Capaian: Model terpilih resmi **XGBoost Regressor (Tuned) v2.0.0** dilatih pada `jakarta_house_v3.csv` (9.533 baris + fitur NJOP) dengan performa testing $R^2 = 88{,}93\%$ (MAE = 0,2466, RMSE = 0,3639, Adj. $R^2 = 88{,}58\%$), melampaui ambang batas PRD ($\ge 80\%$).
* **Repositori `houseprice-backend-ml`:**
  * Status: **Selesai & Aktif Produksi (`https://api.houseprice.me`)**.
  * Capaian: Flask Application Factory, 9 tabel PostgreSQL + migrasi Alembic (`c3d4e5f6a7b8`), inferensi XGBoost + NJOP, *TrainingService* retrain nyata, Web Admin Console (1 halaman *glassmorphism + dot-matrix*, Light/Dark toggle, logo *Roofline Analytics*, 3 grafik telemetri terfilter kota aktif, CSV manager, *Live Workbench*, broadcast & audit log), pencabutan JWT lintas worker (`token_version`), **Firebase Admin SDK push notification**, serta CI GitHub Actions (**53/53 `pytest`** + `flake8` + `docker build`).
* **Repositori `houseprice-mobile-app`:**
  * Status: **Selesai Rilis `v1.0.0` & Lulus Verifikasi E2E**.
  * Capaian:
    * Logo resmi **Roofline Analytics** (`HousePriceLogo` + Android adaptive launcher icon) dan header seragam `HousePriceAppBar` (Logo, Judul, Riwayat, Masuk/Notifikasi).
    * Sistem tema **Light & Dark Mode** persisten (`AppColorPalette`, `ThemeController`, `AppTheme`) dengan pemilih mode (`Sistem / Terang / Gelap`) di `ProfilePage`.
    * Navigasi **5 Tab** (`Beranda`, `Estimasi`, `Kewajaran`, `KPR`, `Profil`), pemisahan `CekKewajaranPage` dari `ResultPage`, penghapusan tab `Notifikasi` bawah (dipindahkan ke header), dan tombol tunggal `Hitung Ulang` pada layar hasil.
    * Integrasi penuh REST API (`ApiClient`), penyimpanan token aman (`FlutterSecureStorage`), riwayat per akun (`HistoryStorage`), dan **Firebase Cloud Messaging (`PushNotificationService`)**.
    * Verifikasi statis `flutter analyze` (0 issues), **51/51 `flutter test` lulus**, serta **10/10 skenario Appium UiAutomator2 E2E lulus** dengan keluaran laporan `Laporan_SQA_HousePrice_Mobile.xlsx`.

---

## 2. Rekap Papan Tugas Lintas Trek

```text
+---------------------------------------------------------------------------------------------------+
| KATEGORI | STATUS TUNTAS (DONE)                                                                   |
+---------------------------------------------------------------------------------------------------+
| [ML]     | EDA, Cleaning Duplicates & Missing Values, Fitur NJOP v3, GridSearchCV XGBoost v2.0.0  |
| [BE]     | 9 Tabel DB + Alembic, Auth JWT + token_version, Predict XGBoost, Locations & Market    |
| [BE]     | Notifications API + read-all, Firebase Admin FCM Push, Web Admin Glass UI & Retrain    |
| [MOB]    | Splash, Onboarding 3-slide, 5-Tab Nav (Beranda, Estimasi, Kewajaran, KPR, Profil)      |
| [MOB]    | Roofline Logo & Launcher Icon, Light/Dark Mode, HousePriceAppBar Seragam, FCM Push     |
| [MOB]    | ResultPage Cleanup (tanpa Cek Kewajaran), CekKewajaranPage Tab & Route, Appium Semantics|
| [QA]     | 53 Backend Pytest CI + Excel, 51 Flutter Unit/Widget Tests, 10/10 Appium E2E + Excel|
| [DOC]    | PRD, Architecture C4, OpenAPI 3.0, Data Model, Design System Light/Dark, Testing Plan  |
+---------------------------------------------------------------------------------------------------+
```

---

## 3. Rincian Penyelesaian Akhir per Trek

### A. Trek Mobile App (`houseprice-mobile-app`)
- **[TASK-MOB-01] Pre-Auth & Navigasi 5 Tab (Selesai):** `SplashPage`, `OnboardingPage`, dan `MainNavigationPage` (`Beranda`, `Estimasi`, `Kewajaran`, `KPR`, `Profil`) dengan *Auth Gate* untuk fitur privat.
- **[TASK-MOB-02] Integrasi API, Keamanan Sesi & Riwayat (Selesai):** `ApiClient`, `AuthSession` (`FlutterSecureStorage`), penanganan `401` + `token_version` password revocation, `HistoryStorage` per akun, dan `MarketService`.
- **[TASK-MOB-03] Pemisahan Cek Kewajaran & Penyederhanaan Hasil (Selesai):** `CekKewajaranPage` menjadi tab mandiri (`showBackButton: false` di tab, `true` via `/cek-kewajaran`); `ResultPage` & `KprResultPage` disederhanakan dengan tombol tunggal `Hitung Ulang`.
- **[TASK-MOB-04] Branding Logo, Dark Mode & Header Seragam (Selesai):** `HousePriceLogo`, `AppColorPalette` + `ThemeController` (Sistem/Terang/Gelap), serta `HousePriceAppBar` pada seluruh halaman utama dan hasil.
- **[TASK-MOB-05] Push Notification FCM & Aksesibilitas Appium (Selesai):** `PushNotificationService` dengan kanal Android *high-importance* serta `Semantics(identifier: ...)` dan `tooltip` pada seluruh input/tombol utama.

### B. Trek Machine Learning & Backend (`ml-model-testing` & `houseprice-backend-ml`)
- **[TASK-ML-01] Model XGBoost v2.0.0 + NJOP (Selesai):** Dataset `jakarta_house_v3.csv` + `njop/m2`, metrik $R^2 = 88{,}93\%$, terintegrasi penuh di `MLService` dan `TrainingService`.
- **[TASK-BE-01] Web Admin Console & Firebase Admin FCM (Selesai):** Redesign *glassmorphism* + theme toggle, logo *Roofline Analytics*, retrain/switch/delete model, manajemen CSV, broadcast in-app & push notification, serta deployment produksi di Coolify (`https://api.houseprice.me`).

### C. Trek Penjaminan Mutu Perangkat Lunak (PMPL)
- **[TASK-QA-01] Flutter Automated Test Suite (Selesai):** `flutter analyze` (0 issues) dan **51/51** test cases lulus di `test/`.
- **[TASK-QA-02] Appium E2E Real Device & Laporan SQA (Selesai):** 10 skenario E2E (`appium_tests/test_houseprice_e2e.py` + `run_e2e.ps1` dengan *auto-register fallback*) lulus **10/10** dan menghasilkan `appium_tests/Laporan_SQA_HousePrice_Mobile.xlsx` dengan kesimpulan **`LAYAK RILIS`**.

- **[TASK-QA-03] Laporan SQA Backend & ML (`Laporan_PMPL_Backend_ML_HousePrice.xlsx`) (Selesai):** Rekapitulasi 53/53 test `pytest`, evaluasi metrik XGBoost `hasil_xgb.pkl`, audit keamanan, kepatuhan NFR, Defect Log `DEF-01..DEF-09`, dan baseline `.coverage`.

---

## 4. Kriteria Kesiapan Demo & Expo Final (Definition of Done)
1. **Aplikasi Mobile Android (`houseprice-app-release.apk`):** Siap instal dan uji langsung ke backend produksi `https://api.houseprice.me`.
2. **Backend & Web Admin:** Aktif pada `https://api.houseprice.me` dengan model XGBoost v2 + NJOP, Firebase push notification, dan PostgreSQL 9 tabel.
3. **Bukti Verifikasi Mutu:** `flutter analyze` bersih, 51/51 `flutter test` lulus, 53/53 Pytest backend lulus di CI (`#47834715861`), 10/10 Appium E2E real device lulus (`Laporan_SQA_HousePrice_Mobile.xlsx`), serta laporan PMPL Backend/ML (`Laporan_PMPL_Backend_ML_HousePrice.xlsx`).
