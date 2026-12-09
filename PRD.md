# Product Requirements Document (PRD) - HousePrice

- **Nama Produk:** HousePrice (Prediksi Harga Rumah DKI Jakarta)
- **Kategori:** Mobile Intelligent System (Integrated Machine Learning)
- **Target Platform:** Android OS 10.0+ (Klien Mobile) & Web Browser (Web Admin)
- **Status Dokumen:** Release Baseline v1.0.0 (5-Tab Nav, Auth Gate, Dark Mode & FCM)

---

## 1. Latar Belakang & Masalah Bisnis
Penetapan dan evaluasi harga rumah di wilayah DKI Jakarta memiliki tingkat volatilitas yang tinggi dipengaruhi oleh lokasi administratif, luas tanah/bangunan, NJOP wilayah, dan fasilitas properti. Pembeli awam dan keluarga muda sering menghadapi risiko *overpricing* (membeli di atas harga pasar wajar), sementara penjual kesulitan menentukan nilai pasar yang kompetitif.

HousePrice menjawab masalah ini dengan menyediakan taksiran harga berbasis bukti (*data-driven*) menggunakan machine learning yang dapat diakses secara transparan melalui gawai mobile. Untuk menjamin privasi data pencarian, personalisasi riwayat simulasi, serta penyaluran notifikasi tren properti, sistem menerapkan akses publik pada Beranda yang dipadukan dengan perlindungan gerbang autentikasi JWT (*Auth Gate*) pada seluruh fitur transaksi & personal.

---

## 2. Profil Pengguna (Personas)
1. **Pengguna Mobile (Publik & Terdaftar):** Pengunjung publik dapat melihat statistik tren pasar pada Beranda, sedangkan pengguna terdaftar dapat melakukan estimasi harga properti, mengevaluasi kewajaran penawaran penjual, menghitung simulasi angsuran KPR, memantau riwayat kalkulasi personal, mengatur tema tampilan (Light/Dark), serta menerima notifikasi in-app dan push notification (FCM).
2. **Administrator Teknis (Admin):** Tim pengelola sistem yang bertanggung jawab memantau metrik performa model inferensi ($R^2$, MAE, RMSE), mengelola berkas dataset pasar CSV, menjalankan pelatihan ulang model secara berkala (*retraining*), mengirim broadcast notifikasi, dan memeriksa jejak audit operasional melalui Web Dashboard.

---

## 3. Ruang Lingkup Sistem

### Yang Dikerjakan (In-Scope):
- **Alur Antarmuka Mobile (Flutter):**
  - Alur pre-otentikasi: Splash Screen dinamis, Onboarding *carousel* edukatif 3 slide, dan Beranda publik.
  - Alur otentikasi *Auth Gate*: Registrasi akun baru, Login kredensial, proteksi sesi via JWT, penyimpanan token aman (*Secure Storage*), dan sinkronisasi FCM token.
  - Alur fungsional inti (5 Tab Navigasi Bawah): Beranda tren pasar properti, Estimasi harga ML, Cek Kewajaran harga penawaran (tab mandiri), Kalkulator simulasi KPR (metode anuitas & DSR), serta Profil pengguna (pengaturan mode Terang/Gelap, edit profil, riwayat, & logout).
  - Modul komunikasi & histori: Header seragam (`HousePriceAppBar`) dengan akses cepat Riwayat Kalkulasi dan Pusat Notifikasi (didukung FCM Push Notification).
- **Backend & Cloud API (Flask & PostgreSQL):**
  - Modul otentikasi JWT (hashing kata sandi *bcrypt* minimal 12 salt rounds & `token_version` revocation).
  - Endpoint inferensi regresi properti terproteksi *Bearer Token*.
  - Penyedia agregasi statistik harga pasar properti dan master wilayah (`njop_per_m2`) DKI Jakarta.
  - Layanan penyaluran notifikasi in-app & push notification (**Firebase Admin SDK**).
- **Machine Learning Core:**
  - Model regresi berbasis **XGBoost Regressor (Tuned)** dengan fitur NJOP (`jakarta_house_v3.csv`) dan target performa $R^2 \ge 0{,}80$.
- **Web Dashboard Admin:**
  - Monitoring metrik performa model aktif, manajemen dataset properti (`.csv`), pemicu *retraining* & *switch/delete* model, konsol *broadcast* notifikasi, dan log audit sistem.
- **Skema Basis Data PostgreSQL (9 Entitas):**
  - `admins`, `users`, `master_locations`, `dataset_metadata`, `ml_models`, `market_statistics`, `notifications`, `system_audit_logs`, serta relasi kepemilikan data pada `prediction_logs`.

### Yang Tidak Dikerjakan (Out-of-Scope):
- Akses fitur kalkulasi estimasi ML, cek kewajaran, KPR, riwayat, atau notifikasi tanpa akun (wajib login).
- Visualisasi spasial interaktif berupa GIS *heatmap* berbasis koordinat lintang/bujur.
- Fitur transaksi jual-beli properti langsung atau listing iklan mandiri (bukan *marketplace* properti).
- Integrasi persetujuan pembiayaan KPR langsung ke core-banking lembaga perbankan.
- Pengembangan native untuk platform iOS (prioritas difokuskan penuh pada platform Android).

---

## 4. Spesifikasi Fitur Fungsional

### A. Aplikasi Mobile (Flutter Client)
- **FR-MOB-01 (Splash & Session Verification):** Memeriksa status instalasi dan sesi login; berpindah otomatis setelah timer menuju Onboarding Carousel (pengguna baru) atau ke Navigasi Utama (pengguna lama/sesi aktif).
- **FR-MOB-02 (Onboarding Carousel):** Menyajikan 3 kartu geser interaktif proposisi nilai aplikasi (*Estimasi Harga Akurat*, *Simulasi KPR & DSR*, *Cek Kewajaran Penawaran*) dilengkapi opsi lewati (*Lewati*) dan tombol aksi selesai (*Mulai Sekarang*).
- **FR-MOB-03 (Beranda Publik & 5-Tab Navigation):** `MainNavigationPage` menyediakan 5 tab bawah (`Beranda`, `Estimasi`, `Kewajaran`, `KPR`, `Profil`). Beranda dapat diakses tanpa login, dilengkapi `HousePriceAppBar` seragam yang memuat logo resmi, judul halaman, tombol Riwayat, serta tombol **"Masuk"** (tamu) atau ikon **Notifikasi** (login).
- **FR-MOB-04 (Autentikasi Akun - Gate):**
  - **Pendaftaran (Register):** Validasi nama (3–100 karakter), format email, nomor HP opsional, kata sandi (8–72 karakter), dan konfirmasi kata sandi.
  - **Masuk Akun (Login):** Autentikasi email dan kata sandi ke backend JWT serta penyimpanan sesi terenkripsi via `flutter_secure_storage`.
- **FR-MOB-05 (Beranda Tren Pasar):** Menyajikan statistik agregasi rata-rata harga per meter persegi ($m^2$) berdasarkan penyaringan kota administrasi di DKI Jakarta serta kartu akses cepat menuju fitur inti.
- **FR-MOB-06 (Form Prediksi ML):** Formulir masukan 7 parameter fisik properti: Kota (Dropdown), Kecamatan (Dropdown dinamis), Luas Tanah ($\ge 1\text{ m}^2$), Luas Bangunan ($\ge 1\text{ m}^2$), Kamar Tidur, Kamar Mandi, dan Carport. Saat disubmit, hasil prediksi otomatis tercatat ke riwayat pengguna.
- **FR-MOB-07 (Hasil Prediksi & Estimasi Nilai Pasar):** `ResultPage` menampilkan nilai taksiran pasar properti dalam nominal Rupiah, rentang batas deviasi wajar ($\pm 10\%$), ringkasan spesifikasi, `HousePriceAppBar` seragam, dan tombol aksi tunggal **"Hitung Ulang"** (fitur Cek Kewajaran dipisahkan dari halaman hasil prediksi ke tab tersendiri).
- **FR-MOB-08 (Cek Kewajaran Harga Mandiri):** Tersedia pada tab khusus **`Kewajaran`** (tanpa tombol *back* saat dibuka dari navigasi bawah, atau dengan tombol *back* saat diakses via rute `/cek-kewajaran`). Mengomparasikan nominal penawaran aktual penjual dengan estimasi model ML dan menampilkan evaluasi status (*Murah*, *Wajar*, *Mahal* deviasi $\pm 10\%$).
- **FR-MOB-09 (Kalkulator Simulasi KPR):** Menghitung proyeksi angsuran bulanan/tahunan (bunga anuitas), rasio DSR OJK $\le 40\%$, otomatisasi pencatatan ke riwayat saat tombol hitung ditekan, `HousePriceAppBar` seragam, dan tombol aksi tunggal **"Hitung Ulang"** pada `KprResultPage`.
- **FR-MOB-10 (Pusat Notifikasi & Push Notification FCM):** Diakses melalui ikon lonceng dengan *unread badge* pada `HousePriceAppBar` (bukan tab navigasi bawah), menampilkan daftar notifikasi in-app (`PATCH /read` & `PATCH /read-all`) dan menerima notifikasi push real-time via **Firebase Cloud Messaging**.
- **FR-MOB-11 (Profil Pengguna, Dark Mode & Riwayat Kalkulasi):** Menampilkan identitas akun aktif, dialog Edit Profil & ganti kata sandi (mencabut sesi JWT lama & mengarahkan login ulang), pemilih mode tampilan (**Sistem / Terang / Gelap** via `ThemeController`), akses riwayat kalkulasi terisolasi per akun, dan fungsi *Logout*.

### B. Web Dashboard Admin (Flask Web Interface)
- **FR-WEB-01 (Autentikasi Admin):** Login sesi aman khusus akun administrator yang terverifikasi pada tabel `admins`.
- **FR-WEB-02 (Dashboard Monitoring):** Menampilkan metrik model aktif ($R^2$, MAE, RMSE), total volume dataset pelatihan, grafik interaktif distribusi harga/komparasi model, serta tema Light/Dark pada konsol admin.
- **FR-WEB-03 (Manajemen Dataset):** Unggah berkas CSV properti (opsi gabung data lama vs dataset baru), pratinjau struktur data tabular, dan penentuan rasio pemisahan data latih/uji (*train-test split*).
- **FR-WEB-04 (Retraining, Switch & Delete Model):** Menjalankan pipeline pelatihan ulang algoritma XGBoost, menampilkan tabel perbandingan skor model berurut versi semantik, mengaktifkan model produksi, serta menghapus model non-utama.
- **FR-WEB-05 (Audit Aktivitas & Broadcast Notifikasi):** Pencatatan otomatis tindakan administratif ke tabel `system_audit_logs` serta pengiriman broadcast notifikasi in-app dan FCM.

### C. Cloud Services & RESTful API
- **FR-API-01 (`POST /api/v1/auth/register`):** Mendaftarkan akun mobile baru, memvalidasi keunikan email, menyimpan hash kata sandi *bcrypt* ke tabel `users`, dan memicu notifikasi sambutan.
- **FR-API-02 (`POST /api/v1/auth/login` & `POST /api/v1/auth/logout`):** Memvalidasi kredensial pengguna mobile, menerbitkan access token JWT (HS256), serta mencabut token via `token_version` saat logout/ganti sandi.
- **FR-API-03 (`GET /api/v1/auth/me`, `PUT /api/v1/auth/profile`, `POST /api/v1/auth/fcm-token`):** Mengelola profil pengguna dan sinkronisasi token perangkat FCM.
- **FR-API-04 (`POST /api/v1/predict` & `GET /api/v1/predict/history`):** Mengeksekusi inferensi model XGBoost + NJOP terproteksi JWT, mencatat ke `prediction_logs`, serta mengembalikan riwayat prediksi terisolasi per akun.
- **FR-API-05 (`GET /api/v1/locations` & `GET /api/v1/market-statistics`):** Menyediakan daftar wilayah DKI Jakarta (`njop_per_m2`) dan ringkasan statistik pasar untuk Beranda mobile.
- **FR-API-06 (`GET /api/v1/notifications`, `PATCH /notifications/<id>/read`, `PATCH /notifications/read-all`):** Mengelola daftar notifikasi pengguna dan status baca.
- **FR-API-07 (`/admin/retrain`, `/admin/switch-model/<id>`, `/admin/delete-model/<id>`, `/admin/notifications/broadcast`):** Rute administratif manajemen siklus hidup model ML dan siaran notifikasi.

---

## 5. Kebutuhan Non-Fungsional (NFR)

### A. Kinerja & Keandalan (Performance & Reliability)
- **Latensi Komputasi:** Waktu respons inferensi endpoint `/api/v1/predict` tidak melebihi 1.500 ms (1,5 detik) pada kondisi koneksi internet normal.
- **Ketersediaan Layanan (Uptime):** Backend API menargetkan ketersediaan 99% selama masa pengujian sprint dan demonstrasi evaluasi akhir.

### B. Keamanan & Privasi (Security & Privacy)
- **Proteksi Akses (Auth Gate):** Endpoint bisnis privat menolak akses anonim dan mengembalikan kode status `401 Unauthorized` jika token tidak disertakan, kedaluwarsa, atau telah dicabut (`TOKEN_REVOKED`).
- **Enkripsi Kredensial:** Seluruh kata sandi pengguna wajib dienkripsi searah menggunakan *bcrypt* dengan faktor kerja (*cost factor*) minimal 12 *salt rounds*.
- **Penyimpanan Klien:** Token otentikasi JWT pada perangkat mobile wajib disimpan dalam ruang aman OS (*Keystore* pada Android melalui library `flutter_secure_storage`).
- **Isolasi Data (Data Isolation):** Riwayat prediksi properti dan notifikasi diproteksi secara relasional di tingkat database maupun penyimpanan lokal; pengguna hanya dapat mengakses data miliknya sendiri.
- **Sanitasi Kredensial Repositori:** Variabel lingkungan dan kunci rahasia (`JWT_SECRET_KEY`, kredensial PostgreSQL, kredensial Firebase) dilarang dimasukkan ke sistem kontrol versi Git.

### C. Kompatibilitas Perangkat (Device Compatibility)
- Aplikasi klien mobile mendukung sistem operasi Android (API Level mengikuti konfigurasi `flutter.minSdkVersion` hingga target SDK 37).
- Antarmuka web admin kompatibel pada peramban web modern berbasis Chromium (Chrome, Edge) dan Mozilla Firefox.
