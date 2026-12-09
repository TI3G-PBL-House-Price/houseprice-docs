# Panduan Sistem Desain (Design System) - HousePrice

Dokumen ini mendefinisikan spesifikasi visual, token desain adaptif (Light & Dark Mode), identitas logo resmi (**Roofline Analytics**), hierarki tipografi, komponen header seragam (`HousePriceAppBar`), penataan widget Flutter, serta sistem navigasi **5 Tab** (`Beranda`, `Estimasi`, `Kewajaran`, `KPR`, `Profil`).

---

## 1. Identitas Visual & Logo Resmi (`HousePriceLogo`)

Aplikasi mobile dan web admin menggunakan monogram geometris **Konsep B — Roofline Analytics** pada grid vektor $64 \times 64$ (`lib/core/widgets/house_price_logo.dart` & `app/static/favicon.svg`), terdiri dari atap pelana tunggal di atas tiga batang komparasi bertingkat.

### Varian `HousePriceLogoVariant`
- **`badge`:** Lencana kotak membulat dengan latar gradasi Navy (`#001D4A` $\rightarrow$ `#0A58CA`) di Light Mode atau solid Navy (`#0B192E`) dengan border tipis aksen biru di Dark Mode. Digunakan pada `HousePriceAppBar`, `SplashPage`, dan `AuthHeader`.
- **`markLight`:** Simbol vektor tanpa latar (`#0B192E` & aksen `#0A58CA`) untuk permukaan terang.
- **`markDark`:** Simbol vektor tanpa latar (`#F8FAFC` & aksen `#3B82F6`) untuk permukaan gelap.
- **Launcher Icon Android:** Vector drawable adaptif `android/app/src/main/res/drawable/ic_launcher_foreground.xml` dan set `mipmap-*/ic_launcher.png`.

---

## 2. Fondasi Token Warna Adaptif (`AppColorPalette`)

Aplikasi mendukung **Mode Terang (Light)** dan **Mode Gelap (Dark)** melalui `ThemeExtension<AppColorPalette>` (`lib/core/theme/app_color_palette.dart`) yang dikelola oleh `ThemeController` (`Sistem`, `Terang`, `Gelap` tersimpan di `SharedPreferences`). Akses token di widget menggunakan `context.colors`.

| Token | Light Mode (`AppColorPalette.light`) | Dark Mode (`AppColorPalette.dark`) | Kegunaan |
| :--- | :---: | :---: | :--- |
| `canvas` | `#F4F6FA` | `#09111F` | Latar belakang utama `Scaffold` |
| `surface` | `#FFFFFF` | `#111C2E` | Kartu informasi, `AppBar`, `BottomNavigationBar` |
| `surfaceMuted` | `#EFF2F7` | `#17243B` | Latar field input, dropdown, dan kontainer sekunder |
| `border` | `#E2E8F0` | `#1E2E47` | Garis pembatas kartu, divider, dan border pasif |
| `borderStrong` | `#CBD5E1` | `#2C4163` | Border tombol sekunder dan kontrol fokus |
| `textPrimary` | `#0B192E` | `#F1F5F9` | Judul layar, label nilai utama, teks konten |
| `textSecondary` | `#475569` | `#94A3B8` | Subjudul, label form, deskripsi pendukung |
| `textHint` | `#64748B` | `#64748B` | Placeholder input dan ikon pasif |
| `accent` / `accentBg` | `#0A58CA` / `#EBF3FF` | `#3B82F6` / `#172554` | Aksen interaktif, tab aktif, status *Wajar* |
| `success` / `successBg` | `#059669` / `#E6F7F0` | `#34D399` / `#064E3B` | Status *Murah* ($\Delta < -10\%$), DSR *Aman* ($\le 40\%$) |
| `danger` / `dangerBg` | `#DC2626` / `#FEE2E2` | `#F87171` / `#450A0A` | Status *Mahal* ($\Delta > +10\%$), error, badge unread |
| `warning` / `warningBg` | `#D97706` / `#FEF3C7` | `#FBBF24` / `#451A03` | Peringatan risiko DSR / notifikasi perhatian |
| `heroStart` $\rightarrow$ `heroEnd` | `#0B192E` $\rightarrow$ `#132C52` | `#0F1E36` $\rightarrow$ `#162B4D` | Gradasi kartu hero Beranda & Hasil KPR |

- **Gradient Button Primary (`GradientButton`):** Gradasi horizontal `#001D4A` $\rightarrow$ `#0A58CA` (Light) atau `#0A58CA` $\rightarrow$ `#2563EB` (Dark) dengan teks putih.

---

## 3. Tipografi (`AppTypography`)

Aplikasi menggunakan jenis huruf **`Plus Jakarta Sans`** (`google_fonts` / `lib/core/constants/app_typography.dart`):

| Tipe Gaya Teks | Ukuran | Bobot (*Weight*) | Penerapan pada Layar |
| :--- | :---: | :---: | :--- |
| **Display Nominal** | 28–30sp | ExtraBold (`w800`) | Angka cicilan per bulan dan nominal hasil prediksi |
| **Headline Bold** | 22sp | Bold (`w700`) | Judul layar utama (*Selamat Datang*, *Estimasi Biaya Properti*, *Evaluasi Kewajaran Harga*, *Kalkulator KPR*) |
| **Section Header** | 16–18sp | Bold (`w700`) | Judul AppBar dan seksi kartu form |
| **Input Content** | 15sp | SemiBold (`w600`) | Nilai teks di dalam input box, dropdown, dan form auth |
| **Body Regular / Small** | 13–14sp | Regular (`w400`) | Paragraf penjelasan onboarding, deskripsi notifikasi, subteks kartu |
| **Caption & Units** | 11–12sp | Medium (`w500`) | Penanda satuan ($m^2$, Tahun), lencana pil status, dan disclaimer |

---

## 4. Komponen Antarmuka & Tata Letak Layar

### A. Header Seragam (`HousePriceAppBar`)
Seluruh tab utama (`HomePage`, `PredictFormPage`, `CekKewajaranPage`, `KprFormPage`, `ProfilePage`) dan layar hasil (`ResultPage`, `KprResultPage`) menggunakan `HousePriceAppBar`:
```text
+-------------------------------------------------------------+
| ([<-] opsional) [Logo]  Judul Halaman    [Riwayat] [Masuk/🔔]|
+-------------------------------------------------------------+
```
- **Sisi kiri:** Tombol *back* opsional (`showBackButton: true` pada `ResultPage`, `KprResultPage`, dan `/cek-kewajaran`), logo vektor `HousePriceLogo(size: 30)`, dan judul halaman aktif.
- **Sisi kanan:** Ikon **Riwayat** (`HistoryBottomSheet.show`) serta tombol **Masuk** (saat belum login) atau ikon lonceng **Notifikasi** lengkap dengan *unread counter badge* merah (saat sudah login).

### B. Splash & Onboarding (`onboarding/`)
1. **`SplashPage`:** Logo `HousePriceLogo` terpusat dengan indikator pemuatan sebelum masuk otomatis ke `OnboardingPage` atau `MainNavigationPage`.
2. **`OnboardingPage`:** 3 kartu geser interaktif (*Estimasi Harga*, *Simulasi KPR*, *Cek Kewajaran*) dengan preview kartu adaptif Light/Dark, *dot indicators*, tombol **"Lewati"** di kanan atas, dan CTA **"Mulai Sekarang"** menuju `MainNavigationPage`.

### C. Autentikasi (`auth/`)
- **`LoginPage` & `RegisterPage`:** Memakai `AuthHeader` (logo + judul) dan `AuthTextField` adaptif (`c.surfaceMuted`, prefix icon, toggle visibilitas password dengan `tooltip` aksesibilitas, dan pesan error `c.danger`), serta `GradientButton` untuk aksi utama.

### D. Form Spesifikasi Properti (`PropertySpecificationFormFields`) & Hasil (`ResultPage` & `CekKewajaranPage`)
1. **3 Seksi Kartu Input (`SectionCard`):**
   - **Wilayah & Lokasi (DKI Jakarta):** Dropdown `Kota Administrasi` & `Kecamatan` dinamis.
   - **Tata Ruang & Fasilitas:** Kamar Tidur, Kamar Mandi, Garasi / Carport.
   - **Dimensi Luas (`m²`):** Luas Tanah (*Min. 1 m²*) dan Luas Bangunan (*Akumulasi seluruh lantai*).
2. **Layar Hasil Estimasi (`ResultPage`):**
   - Menampilkan kartu nominal taksiran pasar ML, rentang batas wajar ($\pm 10\%$), ringkasan spesifikasi properti, `HousePriceAppBar(showBackButton: true)`, dan tombol tunggal **"Hitung Ulang"** (`GradientButton`).
   - *Catatan Pemisahan Fitur:* Bagian **Cek Kewajaran Harga** tidak lagi ditampilkan pada `ResultPage`, melainkan berada di halaman mandiri `CekKewajaranPage` (tab ke-3 `Kewajaran`).
3. **Layar Cek Kewajaran Harga (`CekKewajaranPage`):**
   - Memuat form spesifikasi properti + input **Harga Penawaran Penjual (Rp)**, tombol **"Evaluasi Kewajaran"**, serta lencana hasil (`StatusBadge`: *Murah*, *Wajar*, *Mahal*) dengan persentase deviasi.
   - Menggunakan parameter `showBackButton` (`false` saat dibuka sebagai tab BottomNav, `true` saat dibuka melalui `/cek-kewajaran` dari Beranda).

### E. Simulasi KPR (`KprFormPage` & `KprResultPage`), Notifikasi & Profil
- **`KprResultPage`:** Hero card nominal angsuran bulanan, bar komposisi pokok vs bunga, kartu evaluasi rasio DSR ($\le 40\%$ OJK), `HousePriceAppBar(showBackButton: true)`, dan tombol tunggal **"Hitung Ulang"**.
- **`NotificationPage`:** Diakses dari ikon lonceng `HousePriceAppBar`, mendukung filter/status baca (`Tandai semua dibaca`), *pull-to-refresh*, serta sinkronisasi badge unread.
- **`ProfilePage`:** Header profil pengguna, tombol **Edit Profil** (termasuk ubah kata sandi yang mencabut sesi JWT lama), pemilih **Tampilan Aplikasi** (**Sistem / Terang / Gelap** via `ThemeController`), tile **Riwayat Kalkulasi**, dan tombol **Keluar dari Akun**.

---

## 5. Sistem Navigasi & Struktur Berkas Flutter

Aplikasi menggunakan **5 Tab Navigasi Bawah Konsisten (`MainNavigationPage`)**:
1. **Beranda:** Statistik tren rata-rata harga pasar per kota DKI Jakarta dan kartu akses cepat.
2. **Estimasi:** Formulir spesifikasi rumah (`PredictFormPage`) untuk taksiran harga pasar berbasis ML.
3. **Kewajaran:** Halaman mandiri Cek Kewajaran Harga penawaran (`CekKewajaranPage`).
4. **KPR:** Kalkulator simulasi angsuran KPR dan evaluasi DSR (`KprFormPage`).
5. **Profil:** Informasi akun, pengaturan Light/Dark Mode, akses riwayat, edit profil, dan logout (`ProfilePage` / tampilan guest).

### Pemetaan Berkas Aktual (`houseprice-mobile-app`)
```text
lib/
├── main.dart                                      # Entrypoint, ThemeController & AuthSession init
├── routes.dart                                    # AppRoutes & Auth Gate onGenerateRoute
├── core/
│   ├── constants/
│   │   ├── app_colors.dart
│   │   ├── app_fonts.dart
│   │   ├── app_sizes.dart
│   │   └── app_typography.dart
│   ├── network/
│   │   ├── api_client.dart                        # HTTP client (package:http) + handler 401
│   │   └── api_constants.dart                     # Endpoint produksi (api.houseprice.me) & --dart-define
│   ├── notifications/
│   │   └── push_notification_service.dart         # FCM + flutter_local_notifications channel
│   ├── session/
│   │   └── auth_session.dart                      # JWT di FlutterSecureStorage + Auth Gate state
│   ├── theme/
│   │   ├── app_color_palette.dart                 # ThemeExtension Light & Dark palette
│   │   ├── app_theme.dart                         # AppTheme.lightTheme & AppTheme.darkTheme
│   │   └── theme_controller.dart                  # Persistensi ThemeMode via SharedPreferences
│   ├── validators/
│   │   └── app_validators.dart
│   └── widgets/
│       ├── custom_text_field.dart
│       ├── gradient_button.dart
│       ├── house_price_app_bar.dart               # Header seragam (Logo, Judul, Riwayat, Masuk/Notif)
│       ├── house_price_logo.dart                  # CustomPainter logo resmi Roofline Analytics
│       ├── section_card.dart
│       └── status_badge.dart
└── features/
    ├── auth/
    │   └── presentation/
    │       ├── pages/ (login_page.dart, register_page.dart)
    │       └── widgets/ (auth_header.dart, auth_text_field.dart)
    ├── history/
    │   ├── data/ (history_record.dart, history_storage.dart)
    │   └── presentation/widgets/history_bottom_sheet.dart
    ├── home/
    │   ├── data/market_service.dart
    │   └── presentation/pages/home_page.dart
    ├── kpr/
    │   ├── business_logic/kpr_calculator.dart
    │   ├── presentation/pages/ (kpr_form_page.dart, kpr_result_page.dart)
    │   └── utils/currency_formatter.dart
    ├── navigation/
    │   └── presentation/pages/main_navigation_page.dart
    ├── notification/
    │   ├── data/notification_service.dart
    │   ├── domain/notification_model.dart
    │   └── presentation/pages/notification_page.dart
    ├── onboarding/
    │   └── presentation/pages/ (splash_page.dart, onboarding_page.dart)
    ├── prediction/
    │   ├── data/ (prediction_result_data.dart, prediction_service.dart)
    │   ├── presentation/pages/ (predict_form_page.dart, result_page.dart, cek_kewajaran_page.dart)
    │   └── presentation/widgets/property_specification_form.dart
    └── profile/
        ├── data/profile_service.dart
        ├── domain/user_profile.dart
        └── presentation/
            ├── pages/profile_page.dart
            └── widgets/edit_profile_dialog.dart
```

---

## 6. Sistem Desain Web Admin Console (`houseprice-backend-ml`)

Antarmuka Web Admin (`app/templates/admin/dashboard.html` & `login.html`) menerapkan estetika *Precision Telemetry Glassmorphism* yang konsisten dengan identitas logo mobile:

1. **Identitas & Tata Letak 1-Halaman:**
   - Menggunakan ikon SVG `app/static/favicon.svg` (**Roofline Analytics**: latar `#0B192E`, atap putih `#F8FAFC`, dan 3 bar dengan aksen `#3B82F6`).
   - Top *glass header* lengket berisi identitas model aktif, tombol pengalih tema (**Light / Dark Mode** persisten di `localStorage` kunci `hp_admin_theme`), profil admin, dan tombol logout POST-CSRF.
   - Halaman `login.html` menggunakan desain *Split Glass Portal* (panel identitas produk `#0B192E` di kiri dan form autentikasi di kanan).
2. **Token Tema & Tipografi:**
   - **Dark Mode (`html.dark`):** Kanvas `#05080F` dengan pola *dot-matrix* + pencahayaan radial biru–cyan lembut dan panel `rgba(13, 18, 30, 0.78)` (`backdrop-filter: blur(14px)`).
   - **Light Mode:** Kanvas `#F3F6FA` dan panel putih elevasi `rgba(255, 255, 255, 0.92)`.
   - Tipografi memakai **`Inter`** untuk UI umum dan **`JetBrains Mono`** (`tabular-nums`) untuk seluruh angka metrik, nominal Rupiah, dan log telemetri.
3. **Komponen KPI & Visualisasi Chart.js:**
   - 4 kartu KPI dengan micro-visual: SVG radial ring `R²` (`#3B82F6` $\rightarrow$ `#06B6D4`), kartu Error Validasi (MAE/RMSE), sparkline SVG Latensi API, dan bar progres rasio dataset bersih.
   - Grafik **Statistik Pasar per Wilayah** menggunakan horizontal bar terurut menurun (bebas label terpotong di layar sempit/HP) dengan toggle metrik `Rp / m²` vs `Jumlah Unit`.
   - Panel kanan mendukung pergantian instan 3 mode grafik (`Latensi` area line, `Wilayah` doughnut distribusi kueri kota aktif, dan `Model` benchmark `R²`) dengan sinkronisasi warna dinamis saat tema berubah.
