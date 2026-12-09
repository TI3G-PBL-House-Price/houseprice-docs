# Rencana & Pedoman Pengujian Mutu (Software Testing & QA Plan) - HousePrice

Dokumen ini memuat rencana pengujian, rancangan kasus uji (*test cases*), matriks pengujian fungsional blackbox (BVA & EP), pengujian logika bisnis, pengujian keamanan & integrasi API, pengujian alur navigasi (*Auth Gate Navigation Guard*), serta otomasi pengujian **Flutter Unit/Widget Test**, **Backend Pytest**, dan **Appium E2E** untuk memenuhi standar mata kuliah Penjaminan Mutu Perangkat Lunak (PMPL) pada proyek HousePrice.

---

## 1. Struktur Tim & Pembagian Tanggung Jawab QA (PMPL)

| Anggota Tim | NIM | Fokus Pengujian PMPL | Ruang Lingkup & Metode |
| :--- | :--- | :--- | :--- |
| **Nurfinka Lailasari** | 244107020211 | **QA Lead & Defect Manager** | Manajemen Defect Tracking, verifikasi alur Splash/Onboarding, pengujian modul Profil & Riwayat per akun, serta penyusunan *Software Test Report* (STR). |
| **Jasmine Nasywa Nabilah** | 244107020119 | **Functional Blackbox QA** | Pengujian Blackbox formulir autentikasi (Register & Login) serta form input properti menggunakan metode *Boundary Value Analysis* (BVA) dan *Equivalence Partitioning* (EP). |
| **Abdul Rahman Hanif Darmawan** | 244107020232 | **API, Security & E2E QA** | Pengujian integrasi RESTful API terproteksi JWT, uji latensi, eksekusi otomasi Appium E2E pada perangkat fisik Android, dan generasi laporan SQA Excel. |
| **Muhammad Nuril Huda** | 244107020004 | **Usability & Navigation QA** | Pengujian *Navigation Guard* (Auth Gate), interaksi notifikasi in-app & FCM, tema Light/Dark Mode, serta responsivitas UI pada perangkat Android. |
| **Naufal Abid Aurizky** | 244107020212 | **Business Logic QA** | Pengujian logika bisnis matematis pada formula cicilan KPR metode anuitas, rasio DSR OJK, komparasi deviasi kewajaran harga, dan kalkulasi badge notifikasi. |

---

## 2. Pengujian Blackbox Form Input (EP & BVA)

### A. Formulir Autentikasi Pengguna (`RegisterPage` & `LoginPage`)

#### Matriks Partisi Kelas (Equivalence Partitioning - EP)
| Parameter Input | Partisi Valid | Partisi Tidak Valid (Ditolak) |
| :--- | :--- | :--- |
| **Nama Lengkap** | String teks alfabet: panjang $3 - 100$ karakter | Kurang dari 3 karakter, string kosong, $> 100$ karakter |
| **Alamat Email** | Format email baku (`user@domain.ext`), belum terdaftar di DB | Format tanpa `@`, tanpa domain (`user@.com`), email duplikat |
| **Nomor HP (Opsional)** | Kosong atau format `08...` / `+628...` | Karakter non-angka tidak valid / panjang di luar batas |
| **Kata Sandi (Register)** | String $8 - 72$ karakter | Kurang dari 8 karakter, $> 72$ karakter, kosong |
| **Konfirmasi Sandi** | Nilai string identik dengan kolom kata sandi | Nilai string berbeda dari kolom kata sandi |
| **Kredensial Login** | Pasangan email & sandi cocok dengan data di tabel `users` | Email tidak terdaftar, sandi salah, format email tidak valid |

#### Matriks Kasus Uji Nilai Batas (Boundary Value Analysis - BVA)
| Kode Uji | Parameter | Nilai Masukan Uji | Kategori Batas | Hasil yang Diharapkan |
| :--- | :--- | :--- | :--- | :--- |
| **TC-AUTH-01** | Nama Lengkap | `"Ab"` (2 karakter) | Batas bawah tidak valid | Pesan galat: nama minimal 3 karakter. |
| **TC-AUTH-02** | Nama Lengkap | `"Abi"` (3 karakter) | Batas bawah valid | Input diterima, tidak ada pesan galat. |
| **TC-AUTH-03** | Email | `"budi.santoso"` | Format salah (tanpa `@`) | Pesan galat: format alamat email tidak valid. |
| **TC-AUTH-04** | Email | `"budi@domain.com"` (duplikat) | Email sudah ada di DB | API mengembalikan `409 Conflict`. |
| **TC-AUTH-05** | Kata Sandi | `7` karakter (`Pass12!`) | Batas bawah tidak valid | Pesan galat: kata sandi minimal 8 karakter. |
| **TC-AUTH-06** | Kata Sandi | `8` karakter (`Pass123!`) | Batas bawah valid | Input diterima, validasi lolos. |
| **TC-AUTH-07** | Konfirmasi Sandi | Sandi: `Pass123!`, Konfirmasi: `Pass123?` | Nilai tidak cocok | Pesan galat: konfirmasi kata sandi tidak cocok. |
| **TC-AUTH-08** | Login Salah | Email benar, sandi keliru | Kredensial tidak valid | API `401 Unauthorized`. |

---

### B. Formulir Spesifikasi Properti (`PropertySpecificationFormFields`)

#### Matriks Partisi Kelas (Equivalence Partitioning - EP)
| Parameter Input | Partisi Valid | Partisi Tidak Valid (Ditolak) |
| :--- | :--- | :--- |
| **Luas Tanah ($m^2$)** | Bilangan riil positif: $x \ge 1$ (selaras skema API `surface_area >= 1`) | $x < 1$, nol, bilangan negatif, karakter huruf/simbol |
| **Luas Bangunan ($m^2$)** | Bilangan riil positif: $x \ge 1$ | $x < 1$, nol, bilangan negatif, karakter huruf/simbol |
| **Kamar Tidur (`bed`)** | Bilangan bulat non-negatif: $x \ge 0$ | $x < 0$, desimal, bukan angka |
| **Kamar Mandi (`bath`)** | Bilangan bulat non-negatif: $x \ge 0$ | $x < 0$, desimal, bukan angka |
| **Carport** | Bilangan bulat non-negatif: $x \ge 0$ | $x < 0$, desimal, bukan angka |
| **Kota & Kecamatan** | Pilihan terdaftar pada daftar *dropdown* master data | Nilai kosong (`null` / belum dipilih) |

#### Matriks Kasus Uji Nilai Batas (Boundary Value Analysis - BVA)
| Kode Uji | Parameter | Nilai Masukan Uji | Kategori Batas | Hasil yang Diharapkan |
| :--- | :--- | :--- | :--- | :--- |
| **TC-BVA-01** | Luas Tanah | `0` | Batas bawah tidak valid | Pesan galat: "Luas tanah harus berupa angka dan minimal 1 m²". |
| **TC-BVA-02** | Luas Tanah | `1` | Batas bawah valid | Input diterima, form lolos validasi. |
| **TC-BVA-03** | Luas Tanah | `-5` | Nilai negatif ekstrem | Form memunculkan peringatan kesalahan input. |
| **TC-BVA-04** | Luas Bangunan | `0` | Batas bawah tidak valid | Pesan galat: "Luas bangunan harus berupa angka dan minimal 1 m²". |
| **TC-BVA-05** | Luas Bangunan | `1` | Batas bawah valid | Input diterima, tombol prediksi aktif. |
| **TC-BVA-06** | Kamar Tidur | `-1` | Nilai negatif tidak valid | Pesan galat: jumlah kamar dan carport harus bilangan bulat (`>= 0`). |
| **TC-BVA-07** | Kamar Tidur | `0` | Batas bawah valid | Diterima (untuk rumah tipe studio). |
| **TC-BVA-08** | Carport | `0` | Batas bawah valid | Diterima (untuk rumah tanpa garasi/carport). |
| **TC-BVA-09** | Tipe Data | `"abc"` pada kolom luas | Karakter non-numerik | Ditolak validasi numerik form. |

---

## 3. Pengujian Alur Navigasi & Sesi (Auth Gate Navigation Guard)

Pengujian memastikan Beranda tetap dapat diakses publik, sementara seluruh fitur privat berada di balik gerbang login:

| Kode Uji | Kondisi Awal (*Initial State*) | Aksi Pengguna | Hasil yang Diharapkan (*Expected Outcome*) |
| :--- | :--- | :--- | :--- |
| **TC-NAV-01** | Instalasi Baru (*First Launch*) | Membuka aplikasi | Menampilkan `SplashPage` $\rightarrow$ otomatis beralih ke `OnboardingPage` (3 carousel). |
| **TC-NAV-02** | Selesai Onboarding | Menekan tombol "Mulai Sekarang" / "Lewati" | Navigasi ke `MainNavigationPage` (5 tab: `Beranda`, `Estimasi`, `Kewajaran`, `KPR`, `Profil`). |
| **TC-NAV-03** | Belum Login (*Guest*) | Mengetuk tab `Estimasi`, `Kewajaran`, atau `KPR` | Menampilkan SnackBar edukatif dan mengarahkan ke `LoginPage`. |
| **TC-NAV-04** | Belum Login (*Guest*) | Mengetuk tab `Profil` | Membuka tampilan *guest* `ProfilePage` (tombol Masuk, Daftar Akun, & pemilih tema). |
| **TC-NAV-05** | Login Berhasil | Kredensial valid dimasukkan | Token JWT tersimpan di `flutter_secure_storage` $\rightarrow$ header berganti dari tombol `Masuk` ke ikon `Notifikasi`. |
| **TC-NAV-06** | Tab `Kewajaran` | Membuka tab ke-3 `Kewajaran` dari navigasi bawah | Halaman `CekKewajaranPage` tampil tanpa tombol *back* (`showBackButton = false`). |
| **TC-NAV-07** | Token Kedaluwarsa / Dicabut | Memanggil API privat saat token invalid/revoked | API mengembalikan `401` $\rightarrow$ handler menghapus sesi lokal $\rightarrow$ redirect ke `LoginPage`. |
| **TC-NAV-08** | Aksi Logout | Menekan "Keluar dari Akun" & konfirmasi "Keluar" | Token dihapus, `token_version` di server dinaikkan $\rightarrow$ `ProfilePage` kembali ke tampilan *guest*. |
| **TC-NAV-09** | Riwayat (Belum Login) | Menekan ikon Riwayat di `HousePriceAppBar` | Menampilkan SnackBar dan mengarahkan ke `LoginPage`. |
| **TC-UI-01** | Layar Hasil Prediksi | Membuka `ResultPage` | Menampilkan hasil valuasi ML dengan `HousePriceAppBar` seragam, tombol tunggal **"Hitung Ulang"**, dan tanpa bagian Cek Kewajaran. |
| **TC-UI-02** | Layar Hasil KPR | Membuka `KprResultPage` | Menampilkan hasil simulasi KPR dengan `HousePriceAppBar` seragam dan tombol tunggal **"Hitung Ulang"**. |
| **TC-LOG-09** | Auto-Save Riwayat | Menekan "Prediksi Harga" / "Hitung Simulasi KPR" | Sistem otomatis mencatat riwayat terisolasi per akun tanpa tombol simpan manual. |

---

## 4. Pengujian Logika Bisnis (Business Logic Testing)

### A. Pengujian Logika Cek Kewajaran Harga (`CekKewajaranPage`)
Formula penentuan status kewajaran harga membandingkan penawaran aktual penjual ($P_{offer}$) terhadap estimasi model ML ($P_{pred}$):

$$\Delta\% = \frac{P_{offer} - P_{pred}}{P_{pred}} \times 100\%$$

| Skenario Uji | $P_{pred}$ (Model) | $P_{offer}$ (Penjual) | Selisih $\Delta\%$ | Label Evaluasi yang Diharapkan |
| :--- | :--- | :--- | :---: | :--- |
| **TC-LOG-01** | Rp 2.000.000.000 | Rp 1.700.000.000 | -15,0% | **Murah** ($\Delta < -10\%$) |
| **TC-LOG-02** | Rp 2.000.000.000 | Rp 1.800.000.000 | -10,0% | **Wajar** (Batas bawah toleransi) |
| **TC-LOG-03** | Rp 2.000.000.000 | Rp 2.050.000.000 | +2,5% | **Wajar** (Dalam batas deviasi $\pm 10\%$) |
| **TC-LOG-04** | Rp 2.000.000.000 | Rp 2.200.000.000 | +10,0% | **Wajar** (Batas atas toleransi) |
| **TC-LOG-05** | Rp 2.000.000.000 | Rp 2.400.000.000 | +20,0% | **Mahal** ($\Delta > +10\%$) |

### B. Pengujian Logika Rumus Bunga Anuitas KPR & Rasio DSR OJK
$$A = P \times \frac{i(1 + i)^n}{(1 + i)^n - 1}, \qquad \text{DSR} = \frac{\text{Angsuran Bulanan + Cicilan Lain}}{\text{Pendapatan Bersih Bulanan}} \times 100\%$$

| Kode Uji | Skenario | Hasil Evaluasi Sistem |
| :--- | :--- | :--- |
| **TC-LOG-06** | Plafon Rp 800 Jt, bunga 6%/thn, tenor 15 thn | Angsuran Rp 6.750.707/bulan (presisi anuitas identik) |
| **TC-LOG-07** | Angsuran Rp 8,42 Jt, pendapatan Rp 25 Jt | DSR 33,68% $\rightarrow$ Status **Aman / Ideal** ($\le 40\%$ OJK) |
| **TC-LOG-08** | Angsuran Rp 8,42 Jt, pendapatan Rp 15 Jt | DSR 56,13% $\rightarrow$ Status **Beresiko / Peringatan** ($> 40\%$) |

---

## 5. Otomasi Pengujian Lintas Repositori

### A. Backend API & ML (`pytest` — 53 Test Cases Lulus 100%)
Suite pengujian backend dijalankan secara lokal dan pada GitHub Actions CI (`backend-ci.yml`, Run `#47834715861` di PostgreSQL 15 + `flake8` + `docker build`), mencakup **53 kasus uji** yang terdokumentasi dalam laporan Excel SQA **`Laporan_PMPL_Backend_ML_HousePrice.xlsx`**:
* **`tests/test_admin_dataset.py` (17 uji):** Dashboard & Dataset Manager, unggah CSV valid/biner/ilegal, mode gabung vs data baru saja, sinkronisasi lokasi & metadata yatim, penolakan CSV `< 20` baris lewat staging, normalisasi wilayah + imputasi median, proteksi CSRF/POST logout, guard split ratio/Adj. $R^2$, dan broadcast notifikasi admin.
* **`tests/test_notifications_and_profile_api.py` (10 uji):** Pembaruan profil, validasi nomor HP, ganti password + pencabutan token JWT (`token_version`), sinkronisasi FCM token, logout, filter `?unread_only`, `read-all`, serta dispatch push FCM & cleanup token usang.
* **`tests/test_predict_api.py` (6 uji):** Penolakan tanpa JWT (`401`), validasi skema (`400`), penolakan `bool`/`NaN`/wilayah `> 50` karakter, batas toleransi $\pm 10\%$, dan isolasi riwayat pengguna.
* **`tests/test_fcm_service.py` (6 uji):** Parsing kredensial JSON/Base64 Firebase, flag `TESTING`/`force`, stringifikasi payload, deteksi `UnregisteredError`, serta deduplikasi & chunking batch $> 500$ token.
* **`tests/test_security_hardening.py` (6 uji):** Security headers HTTP, validasi secret produksi, penolakan password non-string/`> 72` karakter, rate limiting (`429`), batas payload (`413`), dan penolakan sesi admin non-aktif.
* **`tests/test_auth_api.py` (4 uji) & `tests/test_market_api.py` (4 uji):** Registrasi, login JWT, `/auth/me`, `/health`, serta daftar lokasi (`njop_per_m2`) dan statistik pasar.

### B. Mobile Unit & Widget Test (`flutter test` — 51 Test Cases Lulus 100%)
Seluruh pengujian statis (`flutter analyze`) dan pengujian Flutter di `houseprice-mobile-app/test/` lulus 100% (51/51):
* `test/api_client_and_prediction_service_test.dart`: Normalisasi URL API, parsing `/health`, HTTP `401`, registrasi `409`, login JWT, prediksi ML, offline fallback, dan `fetchLocations`.
* `test/auth_test.dart`: Validasi form Login & Register serta alur pembuatan akun lokal.
* `test/kpr_and_fairness_test.dart`: Presisi anuitas KPR, DSR OJK, batas $\pm 10\%$ cek kewajaran, validasi input BVA/EP (termasuk desimal koma), dan `CurrencyFormatter`.
* `test/navigation_flow_test.dart`: Alur Splash $\rightarrow$ Onboarding $\rightarrow$ 5-tab Beranda, Auth Gate pada rute privat, HistoryBottomSheet, tombol tunggal `Hitung Ulang` di `ResultPage`/`KprResultPage`, dan isolasi riwayat per akun.
* `test/bugfix_regression_test.dart`: Regresi tampilan guest `ProfilePage`, Auth Gate tab `Kewajaran` & kartu Home, serta safe no-op `PushNotificationService`.
* `test/theme_and_branding_test.dart`: Persistensi `ThemeController` (System/Light/Dark), perubahan `AppColorPalette`, varian `HousePriceLogo`, `HousePriceAppBar` (tamu vs login), serta visibilitas tombol *back* `CekKewajaranPage`.
* `test/widget_test.dart`: Verifikasi 5-tab `BottomNavigationBar` utama (`Beranda`, `Estimasi`, `Kewajaran`, `KPR`, `Profil`).

### C. Pengujian End-to-End Real Device (`Appium + UiAutomator2` — 10/10 Lulus 100%)
Pengujian kotak hitam otomatis langsung pada perangkat fisik Android menggunakan `appium_tests/test_houseprice_e2e.py` (dijalankan via `appium_tests/run_e2e.ps1` dengan keluaran laporan Excel `appium_tests/Laporan_SQA_HousePrice_Mobile.xlsx`):

| Kode Uji | Modul | Skenario yang Diuji | Hasil Aktual (Real Device) |
| :--- | :--- | :--- | :---: |
| **TC-E2E-01** | Navigasi & Header | Onboarding $\rightarrow$ Beranda publik dengan 5 tab, Statistik Wilayah, & `HousePriceAppBar` | **PASS** |
| **TC-E2E-02** | Auth Guard & Validasi | Ketuk tab `Kewajaran` sebagai tamu $\rightarrow$ Login + uji validasi sandi kosong | **PASS** |
| **TC-E2E-03** | Autentikasi | Login (atau auto-register bila DB bersih) melalui tombol `Masuk` di header | **PASS** |
| **TC-E2E-04** | Estimasi Harga (ML) | Pilih Kota/Kecamatan, submit `Prediksi Harga`, verifikasi `ResultPage` tanpa Cek Kewajaran | **PASS** |
| **TC-E2E-05** | Cek Kewajaran | Verifikasi tab `Kewajaran` tanpa tombol *back*, isi harga penawaran, evaluasi pasar | **PASS** |
| **TC-E2E-06** | Simulasi KPR | Isi form KPR, hitung simulasi, verifikasi `KprResultPage` dengan `HousePriceAppBar` | **PASS** |
| **TC-E2E-07** | Notifikasi | Akses `NotificationPage` melalui ikon lonceng `HousePriceAppBar` | **PASS** |
| **TC-E2E-08** | Riwayat Kalkulasi | Buka dan tutup `HistoryBottomSheet` melalui ikon Riwayat di header | **PASS** |
| **TC-E2E-09** | Profil & Dark Mode | Buka/tutup dialog `Edit Profil` & uji toggle tema `Gelap` / `Terang` / `Sistem` | **PASS** |
| **TC-E2E-10** | Autentikasi (Logout) | Konfirmasi `Keluar dari Akun`, kembali ke tampilan guest & tombol `Masuk` di header | **PASS** |

---

## 6. Pengujian Pengalaman Pengguna (Usability & Responsiveness)

Pengujian dieksekusi langsung pada perangkat fisik Android dan test widget:
1. **Uji Bebas Overflow:** Layar Onboarding, Login, Register, form Prediksi, form KPR, dan Profil bebas dari galat *RenderFlex overflow* (termasuk saat keyboard virtual terbuka).
2. **Uji Mode Gelap & Terang (`ThemeController`):** Perubahan mode `Sistem` / `Terang` / `Gelap` menjaga kontras keterbacaan komponen dan status card di seluruh layar.
3. **Uji Aksesibilitas Appium:** Input dan tombol utama dilengkapi `Semantics(identifier: ...)` dan `tooltip` untuk kestabilan inspeksi dan eksekusi skrip UiAutomator2.
4. **Uji Penanganan Sinyal Buruk (*Network Timeout*):** Kegagalan koneksi menampilkan dialog ramah atau opsi *Estimasi Offline* tanpa memicu crash.

---

## 7. Prosedur Pelacakan Cacat (Defect Tracking) & Format STR

### A. Siklus Hidup Cacat (Defect Lifecycle)
`Tercatat (Open)` $\rightarrow$ `Diperiksa PM (Assigned)` $\rightarrow$ `Diperbaiki Developer (Fixed)` $\rightarrow$ `Diverifikasi QA (Retested)` $\rightarrow$ `Selesai (Closed)`

### B. Defect Tracking Log
| Defect ID | Tanggal Temuan | Modul | Deskripsi Kendala | Tingkat Keparahan | Penanggung Jawab | Status Akhir |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **DEF-01** | 2026-10-10 | Mobile Form | Masukan angka desimal koma menyebabkan gagal parsing | High | Hanif | Closed |
| **DEF-02** | 2026-10-12 | API Backend | Latensi melebihi 2 detik karena model dimuat ulang tiap request | Critical | Nuril | Closed |
| **DEF-03** | 2026-10-15 | KPR Calc | Bunga 0% berisiko error pembagian nol | Medium | Naufal | Closed |
| **DEF-04** | 2026-10-26 | Mobile Auth | Token JWT tidak terhapus sempurna saat logout | High | Finka | Closed |
| **DEF-05** | 2026-10-26 | API Auth | Endpoint `/predict` dapat diakses tanpa header token | Critical | Hanif | Closed |
| **DEF-06** | 2026-10-26 | Mobile UI | Carousel onboarding mengalami overflow pada layar kecil | Medium | Jasmine | Closed |
| **DEF-07** | 2026-12-07 | Mobile Nav | Tab `Cek Kewajaran` menampilkan tombol *back* (`canPop`) yang keluar dari navigasi utama | Medium | Hanif | Closed |
| **DEF-08** | 2026-12-07 | Mobile UI | `ListTile` di dalam `DecoratedBox` berwarna pada `ProfilePage` memicu peringatan rendering | Low | Hanif | Closed |
| **DEF-09** | 2026-12-05 | Security / Deps | 20 alert kerentanan Dependabot pada Flask, Flask-CORS, PyJWT, dan python-dotenv (PR #22–#25) | High | Hanif | Closed |
| **DEF-10** | 2026-12-07 | Web Admin UI | Grafik Distribusi Kueri Wilayah masih memuat kota historis luar dataset aktif & label KPI terpotong (`67f9c2d`) | Low | Hanif | Closed |

### C. Ringkasan Kelayakan Rilis (Software Test Report)
Berdasarkan verifikasi otomatis **Backend (`flake8` + 53/53 `pytest` CI + `Laporan_PMPL_Backend_ML_HousePrice.xlsx`)**, **Mobile (`flutter analyze` 0 issues + 51/51 `flutter test`)**, dan **Appium E2E Real Device** (10/10 passed pada `Laporan_SQA_HousePrice_Mobile.xlsx`), ekosistem layanan backend `https://api.houseprice.me` dan build **`houseprice-app-release.apk`** dinyatakan **`LAYAK RILIS`**.
