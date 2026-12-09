# Product Backlog Proyek (Tasks Backlog) - HousePrice

Dokumen ini memuat daftar inventaris seluruh kebutuhan kerja, tugas implementasi, dan pengujian sistem HousePrice yang terdistribusi ke dalam tiga mata kuliah terintegrasi (Pemrograman Mobile, Pembelajaran Mesin, dan Penjaminan Mutu Perangkat Lunak).

---

## 1. Tata Kelola & Skala Prioritas Backlog

Setiap item backlog diklasifikasikan menggunakan metode prioritas **MoSCoW**:
* **Must Have (M):** Kebutuhan inti fungsional yang wajib tersedia agar produk dianggap berjalan (*runnable product*) pada evaluasi *Milestone* dan *Expo*.
* **Should Have (S):** Fitur pendukung penting yang melengkapi pengalaman pengguna dan keandalan sistem.
* **Could Have (C):** Fitur pelengkap bernilai tambah yang dieksekusi bila waktu pengembangan memungkinkan.
* **Won't Have (W):** Fitur di luar ruang lingkup proyek (*out of scope*, seperti *heatmap* spasial, akses kalkulasi anonim tanpa login, dan pengajuan resmi KPR bank).

---

## 2. Backlog Mata Kuliah Pemrograman Mobile (Flutter)

Repositori: `houseprice-mobile-app` (Kondisi saat ini: Rilis v1.0.0 — 51 Flutter tests & 10 Appium E2E PASS)

| Kode Task | Modul / Fitur | Deskripsi Pekerjaan | Prioritas | Target Sprint | Penanggung Jawab | Status Riil |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| **MOB-01** | Fondasi Arsitektur | Inisialisasi struktur fitur (`core/` & `features/`), konfigurasi tema Light/Dark (`AppColorPalette`, `AppTheme`, `ThemeController`), dan 5-tab `MainNavigationPage`. | M | Sprint 1 | Jasmine | **Done** |
| **MOB-02** | Beranda (Fitur 1) | *Slicing* & integrasi data statistik pasar DKI Jakarta (`GET /api/v1/market-statistics`), kartu akses cepat, dan tampilan adaptif Dark Mode. | M | Sprint 1–2 | Jasmine | **Done** |
| **MOB-03** | Form Input (Fitur 2) | Form 7 spesifikasi properti (`PropertySpecificationFormFields`, luas tanah min. 1 m², cascading dropdown wilayah dari API) dan validasi masukan lokal. | M | Sprint 1 | Hanif | **Done** |
| **MOB-04** | Core Networking & FCM | Integrasi `ApiClient` (package `http` + `AuthSession` JWT di `FlutterSecureStorage` + handler `401`) serta `PushNotificationService` (FCM + local notifications). | M | Sprint 2 | Nuril | **Done** |
| **MOB-05** | Layar Hasil Estimasi | Kartu nominal estimasi harga ML, rentang pasar wajar, ringkasan spesifikasi, `HousePriceAppBar` seragam, dan tombol tunggal **Hitung Ulang** (tanpa Cek Kewajaran di layar hasil). | M | Sprint 1–3 | Nurfinka & Nuril | **Done** |
| **MOB-06** | Cek Kewajaran Mandiri | Pemisahan `CekKewajaranPage` menjadi tab ke-3 (`Kewajaran`) pada navigasi bawah & rute `/cek-kewajaran`, serta logika deviasi ($\pm 10\%$ *Murah / Wajar / Mahal*). | M | Sprint 1–3 | Naufal | **Done** |
| **MOB-07** | Simulasi KPR (Fitur 4) | Kalkulator cicilan KPR bunga anuitas bulanan/tahunan, komposisi pokok vs bunga, evaluasi DSR OJK ($\le 40\%$), dan `KprResultPage` dengan tombol **Hitung Ulang**. | M | Sprint 1–2 | Naufal & Nuril | **Done** |
| **MOB-08** | Riwayat & Notifikasi | Penyimpanan riwayat terisolasi per akun (*auto-record* + sinkronisasi cloud) dengan guard login, serta pusat notifikasi in-app (`HousePriceAppBar`) & push FCM. | M | Sprint 1–2 | Nurfinka & Nuril | **Done** |
| **MOB-09** | Rebranding, Dark Mode & Polish | Logo resmi *Roofline Analytics* (`HousePriceLogo` & adaptive launcher icon), `HousePriceAppBar` seragam, tema Light/Dark persisten, bebas overflow, dan `Semantics` Appium. | S | Sprint 3 | Jasmine & Hanif | **Done** |
| **MOB-10** | Pre-Auth Flow & Auth Gate | Alur `SplashPage`, `OnboardingPage` 3 slide, Beranda publik, Login/Register JWT (`token_version`), Edit Profil & Logout, serta tombol `Masuk` di `HousePriceAppBar`. | M | Sprint 1–2 | Nuril | **Done** |

---

## 3. Backlog Mata Kuliah Pembelajaran Mesin & Backend

Trek Eksperimen ML: `ml-model-testing` | Trek Backend Produksi: `houseprice-backend-ml`

| Kode Task | Repositori | Modul / Fitur | Deskripsi Pekerjaan | Prioritas | Target | Penanggung Jawab | Status Riil |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| **ML-01** | `ml-model-testing` | Eksplorasi Data (EDA) | Analisis statistik deskriptif dan visualisasi korelasi fitur pada dataset properti DKI Jakarta. | M | Sprint 1 | Hanif | **Done** |
| **ML-02** | `ml-model-testing` | Data Cleaning (Duplicates) | Pembersihan dan verifikasi pembuangan baris data ganda pada dataset latih. | M | Sprint 1 | Jasmine | **Done** |
| **ML-03** | `ml-model-testing` | Data Cleaning (Missing) | Penanganan nilai kosong (*missing values*) dan imputasi median pada atribut `land_area` dan `building_area`. | M | Sprint 1 | Nurfinka | **Done** |
| **ML-04** | `ml-model-testing` | Preprocessing & Encoding | Penambahan fitur NJOP (`jakarta_house_v3.csv`), normalisasi wilayah, *outlier* handling, `OneHotEncoder`, dan split 80:20. | M | Sprint 1 | Naufal | **Done** |
| **ML-05** | `ml-model-testing` | Benchmarking & Seleksi Model | Komparasi model regresi, optimasi `GridSearchCV` pada **XGBoost Regressor v2.0.0** ($R^2 = 88{,}93\% \ge 80\%$), dan ekspor `.pkl`. | M | Sprint 1 | Nuril | **Done** |
| **ML-06** | `houseprice-backend-ml` | Setup Backend & Keamanan | Flask Application Factory, Blueprints API, JWT HS256 + `token_version` revocation, rate limiting, `Dockerfile`, dan `docker-compose.yml`. | M | Sprint 1–2 | Hanif | **Done** |
| **ML-07** | `houseprice-backend-ml` | REST API Inferensi, Notif & FCM | Endpoint `/predict`, `/history`, `/market-statistics`, `/locations` (`njop_per_m2`), `/notifications` + `read-all`, serta push notification **Firebase Admin SDK**. | M | Sprint 2 | Hanif & Nuril | **Done** |
| **ML-08** | `houseprice-backend-ml` | Basis Data PostgreSQL | Skema 9 tabel relasional, migrasi Alembic (`e70def023971` $\rightarrow$ `a1b2c3d4e5f6` $\rightarrow$ `b2c3d4e5f6a7` $\rightarrow$ `c3d4e5f6a7b8`), dan seeder dinamis. | M | Sprint 1–2 | Hanif | **Done** |
| **ML-09** | `houseprice-backend-ml` | Web Admin Console | Dashboard glassmorphism + theme toggle, logo *Roofline Analytics*, *Live Workbench*, *TrainingService* retrain nyata, switch/delete model, CSV manager, broadcast, & audit log. | S | Sprint 2–3 | Hanif & Nuril | **Done** |
| **ML-10** | `houseprice-backend-ml` | Cloud Deployment | Penerapan backend dan PostgreSQL ke platform Coolify PaaS dengan SSL HTTPS di `https://api.houseprice.me`. | M | Sprint 2–3 | Hanif | **Done** |

---

## 4. Backlog Mata Kuliah Penjaminan Mutu Perangkat Lunak (PMPL)

Keterlibatan lintas repositori

| Kode Task | Modul / Fitur | Deskripsi Pekerjaan | Prioritas | Target | Penanggung Jawab | Status Riil |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| **QA-01** | Uji Form Blackbox | Skenario uji dan eksekusi BVA (luas tanah min. 1 m²) serta EP pada form auth, properti, dan KPR (`test/auth_test.dart`, `test/kpr_and_fairness_test.dart`). | M | Sprint 1–2 | Jasmine | **Done** |
| **QA-02** | Uji Logika Bisnis | Verifikasi matematis kalkulasi bunga anuitas KPR, evaluasi rasio DSR OJK $\le 40\%$, dan deviasi kewajaran harga ($\pm 10\%$). | M | Sprint 2 | Naufal | **Done** |
| **QA-03** | Uji Integrasi, Flutter & Appium E2E | Otomasi backend **53/53 `pytest`** (GitHub Actions CI), **51 test cases** `flutter test` (`flutter analyze` 0 issues), serta **10 skenario Appium E2E** pada real device Android (**10/10 PASS**). | M | Sprint 2–3 | Hanif & Nurfinka | **Done** |
| **QA-04** | Uji Pengalaman Pengguna | Pengujian Usability, tema Light/Dark Mode Mobile & Web Admin, bebas *RenderFlex overflow*, dan verifikasi visual langsung di Android. | M | Sprint 3 | Nuril & Jasmine | **Done** |
| **QA-05** | Defect Management & STR | Penutupan tiket cacat (`DEF-01` s.d. `DEF-10` Closed) serta pembuatan laporan SQA Excel Mobile & Backend (`Laporan_SQA_HousePrice_Mobile.xlsx` & `Laporan_PMPL_Backend_ML_HousePrice.xlsx` — `LAYAK RILIS`). | M | Sprint 1–3 | Nurfinka & Hanif | **Done** |

---

## 5. Alokasi Milestone PBL (Garis Waktu 16 Minggu)

* **Sprint 0 (Minggu 1–4) [SELESAI]:** Penyusunan proposal produk, skema ERD, studi kelayakan dataset, dan pembagian peran tim.
* **Sprint 1 (Minggu 5–8) [SELESAI]:** Benchmarking model ML di `ml-model-testing`, fondasi & slicing Flutter, kerangka Flask + 9 tabel PostgreSQL, auth JWT, dan uji BVA form.
* **Sprint 2 (Minggu 9–12) [SELESAI]:** Integrasi REST API Flask + XGBoost v2 NJOP, fitur KPR & DSR, Cek Kewajaran, riwayat per akun, notifikasi in-app + FCM, Web Admin Console + retraining nyata, dan deployment Coolify (`https://api.houseprice.me`).
* **Sprint 3 (Minggu 13–16) [SELESAI]:** Rebranding logo *Roofline Analytics*, Dark Mode adaptif, pemisahan tab `Kewajaran` & penyeragaman `HousePriceAppBar`, penutupan defect, 51 `flutter test`, 10/10 Appium E2E, dan pembuatan laporan SQA Excel (`LAYAK RILIS`) untuk persiapan Expo PBL.
