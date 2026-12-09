# HousePrice: Sistem Prediksi Harga Rumah Wilayah DKI Jakarta Berbasis Machine Learning & Mobile

[![PBL Semester 5](https://img.shields.io/badge/PBL-D4%20Teknik%20Informatika%20Polinema-blue.svg)](https://www.polinema.ac.id/)
[![Flutter](https://img.shields.io/badge/Mobile-Flutter%203.x-02569B?logo=flutter)](https://flutter.dev)
[![Flask](https://img.shields.io/badge/Backend-Flask%20Python-000000?logo=flask)](https://flask.palletsprojects.com/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL%2015+-4169E1?logo=postgresql)](https://www.postgresql.org/)
[![XGBoost](https://img.shields.io/badge/ML-XGBoost%20v2%20%2B%20NJOP-2072AF?logo=xgboost)](https://xgboost.readthedocs.io/)
[![JWT](https://img.shields.io/badge/Auth-Auth%20Gate%20JWT-red.svg)](https://jwt.io/)

> Repositori Pusat Dokumentasi & Standar Arsitektur Sistem untuk Proyek Terintegrasi *Product-Based Learning* (PBL) Semester 5, Jurusan Teknologi Informasi, Politeknik Negeri Malang (T.A. 2026/2027).

---

## 📌 Ringkasan Eksekutif

Masyarakat dan keluarga muda sering menghadapi asimetri informasi saat membeli atau menjual rumah di DKI Jakarta, sehingga sulit menilai apakah harga penawaran tergolong murah, wajar, atau terlalu mahal.

**HousePrice** hadir sebagai solusi komprehensif terintegrasi berbasis keamanan autentikasi JWT (*Auth Gate*):
1. **Aplikasi Mobile (Flutter):** Mengimplementasikan alur Splash Screen dinamis, Onboarding Carousel 3 slide, Beranda tren pasar publik, pendaftaran akun & login terenkripsi, inferensi estimasi harga properti ML, tab khusus **Cek Kewajaran Harga**, kalkulator simulasi KPR (anuitas + DSR OJK), riwayat kalkulasi per akun, notifikasi in-app & **FCM Push Notification**, serta dukungan **Light & Dark Mode** persisten dengan identitas logo resmi *Roofline Analytics*.
2. **RESTful Inference & Services API (Flask):** Mesin inferensi cloud berlatensi rendah ($< 1{,}5$ detik) berbasis model Machine Learning **XGBoost Regressor + fitur NJOP** terproteksi Bearer JWT Token (dengan pencabutan sesi `token_version`), layanan otentikasi Bcrypt, agregasi statistik wilayah, serta pengiriman notifikasi in-app dan push notification via **Firebase Admin SDK**.
3. **Web Dashboard Admin (Flask, Tailwind CSS & Chart.js):** Portal administrator bertema *Glassmorphism & Dot-Matrix UI* (dengan logo *Roofline Analytics* serta toggle **Light / Dark Mode**) untuk pemantauan metrik model aktif ($R^2$, MAE, RMSE), visualisasi telemetri & statistik pasar per wilayah, manajemen dataset properti CSV, pemicu pelatihan ulang model nyata (*retraining*), broadcast notifikasi in-app/FCM, dan pencatatan jejak audit sistem (*system audit logs*).
4. **Basis Data Terpusat (PostgreSQL):** Arsitektur 9 tabel relasional yang mengelola kredensial admin, akun mobile pengguna (`token_version`, `fcm_token`), master referensi wilayah Jakarta (`njop_per_m2`), metadata dataset, registri model ML, statistik pasar, notifikasi pengguna, telemetri prediksi berelasi `user_id`, dan log audit keamanan.

---

## 👥 Tim Pengembang (Kelompok 2 - TI 3G)

| Nama Mahasiswa | NIM | Peran Utama & Fokus MK Terintegrasi |
| :--- | :--- | :--- |
| **Abdul Rahman Hanif Darmawan** | 244107020232 | **Project Manager & QA Integration**, EDA & Visualisasi ML, Form Input Spesifikasi & Validasi Mobile, Uji Integrasi API, Appium E2E & Keamanan Token JWT |
| **Muhammad Nuril Huda** | 244107020004 | **ML & Networking Engineer**, Training & Tuning Model XGBoost (`.pkl`), *Slicing* Antarmuka (Splash, Onboard, Auth, Notif, Profil), HTTP Client `ApiClient` & `AuthSession` |
| **Nurfinka Lailasari** | 244107020211 | **QA Lead & Local Storage**, Pembersihan Missing Values ML, Penyimpanan Sesi Aman (`flutter_secure_storage`), Profil & Riwayat Prediksi, Defect Tracking & STR |
| **Naufal Abid Aurizky** | 244107020212 | **Preprocessing & Business Logic**, Penanganan Outliers IQR & Feature Encoding ML, Logika Bisnis Evaluasi Kewajaran Harga, Formula Bunga Anuitas KPR, Endpoint Notifikasi API |
| **Jasmine Nasywa Nabilah** | 244107020119 | **Data Duplicate & Mobile UI**, Pembersihan Baris Duplikat ML, UI Design System Mobile (Light & Dark Mode), Slicing Beranda Pasar Properti, Blackbox Testing (BVA/EP) Form |

### 👨‍🏫 Dosen Pembimbing Mata Kuliah Terintegrasi
* **Pemrograman Mobile:** Habibie Ed Dien, S.Kom., M.T.
* **Pembelajaran Mesin:** Usman Nurhasan, S.Kom., M.T.
* **Penjaminan Mutu Perangkat Lunak:** M. Hasyim Ratsanjani, S.Kom., M.Kom.

---

## 🗺️ Struktur Repositori Organisasi

Proyek ini dikelola secara modular pada organisasi GitHub resmi [**TI3G-PBL-House-Price**](https://github.com/TI3G-PBL-House-Price):

* [**`houseprice-docs`**](https://github.com/TI3G-PBL-House-Price/houseprice-docs) (Repositori Ini): Sumber kebenaran tunggal dokumentasi, mencakup PRD, diagram arsitektur C4, spesifikasi OpenAPI 3.0, skema DDL data model, *Design System* (Light & Dark Mode), kebijakan privasi & keamanan, serta panduan pengujian mutu PMPL (Flutter test, Pytest, & Appium E2E).
* [**`houseprice-mobile-app`**](https://github.com/TI3G-PBL-House-Price/houseprice-mobile-app): Kode sumber aplikasi Android Flutter berbasis fitur (*feature-first*), penyimpanan sesi aman (`flutter_secure_storage`), 5 Tab Bottom Navigation (`Beranda`, `Estimasi`, `Kewajaran`, `KPR`, `Profil`), `HousePriceAppBar` seragam, FCM Push Notifications, dan skrip otomasi Appium E2E.
* [**`houseprice-backend-ml`**](https://github.com/TI3G-PBL-House-Price/houseprice-backend-ml): Layanan RESTful API Flask terproteksi JWT, Web Admin Dashboard, skrip migrasi 9 tabel PostgreSQL (Alembic), *TrainingService* XGBoost, Firebase Admin SDK, dan pemuat model produksi `.pkl`.
* [**`ml-model-testing`**](https://github.com/TI3G-PBL-House-Price/ml-model-testing): Notebook riset eksperimen Machine Learning, pipeline praproses tabular + NJOP, komparasi algoritma (XGBoost vs Random Forest vs Linear Regression), dan evaluasi metrik ($R^2 \ge 0{,}80$).

---

## 📱 Alur Antarmuka & Fitur Utama Mobile

Aplikasi mobile menerapkan *Public Landing + Auth Gate Flow* dengan header seragam (`HousePriceAppBar`) yang memuat logo **Roofline Analytics**, judul halaman aktif, tombol **Riwayat**, serta tombol **Masuk** (tamu) atau ikon **Notifikasi** dengan *unread badge* (pengguna terautentikasi):

1. **Inisialisasi & Pengenalan:** `SplashPage` (timer 3 detik & cek sesi) $\rightarrow$ `OnboardingPage` (3 slide carousel interaktif untuk pengguna baru) $\rightarrow$ `MainNavigationPage`.
2. **Gerbang Autentikasi (Auth Gate):** Layar `LoginPage` dan `RegisterPage` untuk verifikasi kredensial, penyimpanan token JWT di `flutter_secure_storage`, dan sinkronisasi token FCM.
3. **5 Tab Navigasi Bawah Utama (`MainNavigationPage`):**
   * **Beranda (`HomePage`):** Ringkasan statistik tren harga pasar properti per kota administrasi DKI Jakarta dan kartu akses cepat.
   * **Estimasi (`PredictFormPage` → `ResultPage`):** Formulir 7 parameter spesifikasi rumah untuk kalkulasi estimasi harga pasar ML dan rentang wajar (dengan tombol tunggal *"Hitung Ulang"*).
   * **Kewajaran (`CekKewajaranPage`):** Menu terpisah untuk mengevaluasi harga penawaran penjual terhadap taksiran model ML (*Murah*, *Wajar*, *Mahal*).
   * **KPR (`KprFormPage` → `KprResultPage`):** Kalkulator simulasi pembiayaan perbankan berbasis metode bunga anuitas dan evaluasi rasio kelayakan DSR OJK ($\le 40\%$).
   * **Profil (`ProfilePage`):** Identitas akun, edit profil & ubah kata sandi (dengan pencabutan token JWT lintas worker), pemilih mode tampilan (**Sistem / Terang / Gelap**), akses riwayat kalkulasi, dan tombol *Logout*.

---

## 🚀 Quick Start & Panduan Deployment

Backend Flask dan basis data PostgreSQL dijalankan secara terisolasi menggunakan **Coolify** dan **Docker Compose** (API produksi aktif di `https://api.houseprice.me`):

```bash
# Clone repositori backend
git clone https://github.com/TI3G-PBL-House-Price/houseprice-backend-ml.git
cd houseprice-backend-ml

# Salin konfigurasi lingkungan
cp .env.example .env

# Jalankan kontainer backend dan database PostgreSQL
docker compose up -d --build
```
