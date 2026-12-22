# ARJUNA — Aplikasi Skrining dan Pemeriksaan Sanitasi Transportasi

Sistem digital **multiplatform** (Mobile & Web) untuk proses skrining, deklarasi mandiri (*self-declaration*), verifikasi lapangan, dan pengelolaan administrasi pemeriksaan higiene sanitasi transportasi **kapal laut** dan **pesawat udara**.

> **Catatan Keamanan & Lingkungan:** Seluruh konfigurasi pada repositori ini menggunakan *placeholder* umum. Kredensial proyek, *service account*, kunci akses *object storage*, dan akun pengguna dikelola secara terpisah melalui *environment variables* lokal maupun *deployment secrets* (tidak disimpan di repositori).

---

## Ringkasan Sistem

ARJUNA mendigitalisasi alur pemeriksaan sanitasi transportasi secara *end-to-end* dengan pendekatan berbasis peran (*Role-Based Access Control*) dan formulir dinamis berbasis *template*:

1. **Deklarasi Mandiri (Mobile):** Nahkoda kapal atau pilot mengisi data umum perjalanan, melengkapi daftar periksa (*checklist*) sanitasi dinamis, melampirkan bukti foto lapangan dengan koordinat GPS dan stempel waktu, lalu menandatangani pengajuan dengan konfirmasi PIN.
2. **Evaluasi Otomatis & Verifikasi Petugas (Mobile):** Sistem mengevaluasi jawaban secara otomatis berdasarkan aturan *template* aktif. Pengajuan yang memenuhi kriteria masuk ke antrean verifikasi petugas pemeriksa untuk diberikan keputusan final (setuju/tolak/revisi) disertai tanda tangan digital.
3. **Penerbitan Dokumen Otomatis:** Pengajuan yang disetujui menghasilkan dokumen hasil pemeriksaan dalam format PDF A4 (**PHQC** untuk kapal laut, **Berkas Verifikasi** untuk pesawat udara).
4. **Portal Administrasi (Web):** Administrator memantau statistik dan hasil skrining, mengelola pengguna, mengatur versi *template checklist*, mengelola data master (kapal, pesawat, pelabuhan/bandara), mengunduh dokumen, mengekspor laporan (CSV/XLSX/PDF), serta memantau *audit log*.

---

## Arsitektur Multiplatform

| Komponen | Platform | Teknologi Utama |
| --- | --- | --- |
| **Aplikasi Mobile** | Android & iOS | Flutter, Dart, Riverpod, GoRouter, Camera, Geolocator |
| **Portal Web Admin** | Web Browser | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4 |
| **Backend API** | Serverless API | Next.js API Routes + Firebase Admin SDK |
| **Database & Auth** | Cloud Services | Firebase Authentication (Custom Claims), Cloud Firestore, FCM |
| **Object Storage Privat** | Cloud Storage | Cloudflare R2 (S3-compatible) dengan *presigned URL* berjangka pendek |
| **Dokumen & Ekspor** | PDF & Spreadsheet | `pdf-lib`, `pdf` (Flutter), `exceljs` |

---

## Peran Pengguna (RBAC)

Peran pengguna ditetapkan dari sisi server melalui *custom claims* autentikasi sehingga aplikasi otomatis mengarahkan pengguna ke antarmuka yang sesuai setelah masuk:

| Role | Platform | Tanggung Jawab Utama |
| --- | --- | --- |
| `kepala_kapal` | Mobile | Mengisi deklarasi mandiri sanitasi kapal, melampirkan bukti foto + GPS, dan mengunduh dokumen hasil |
| `kepala_penerbangan` | Mobile | Mengisi deklarasi mandiri sanitasi pesawat udara, melampirkan bukti foto + GPS, dan mengunduh dokumen hasil |
| `staf_bbkk` | Mobile | Meninjau pengajuan, memverifikasi bukti lapangan, dan memberikan keputusan verifikasi dengan tanda tangan digital |
| `validator_admin` | Web | Mengelola akun pengguna, hasil skrining, *template checklist* berversi, data master, ekspor laporan, dan *audit log* |

---

## Fitur Utama

### Aplikasi Mobile (Flutter)
- **Antarmuka Adaptif per Peran:** Navigasi otomatis sesuai peran pengguna tanpa pemilih peran manual.
- **Formulir Checklist Dinamis:** Struktur pertanyaan, aturan gagal (*fail rules*), dan kondisi bersyarat dibaca dari *template* database sehingga pembaruan formulir tidak memerlukan rilis ulang aplikasi.
- **Auto-Save Draft & Riwayat:** Mendukung penyimpanan draf otomatis dan pelacakan status pengajuan secara *real-time*.
- **Bukti Lapangan Terverifikasi:** Pengambilan foto langsung melalui kamera in-app dengan metadata lokasi (GPS), waktu pengambilan, *photo viewer* interaktif (*zoom* & unduh), serta unggahan paralel ke penyimpanan privat.
- **Tanda Tangan Digital + Verifikasi PIN:** Tanda tangan tersimpan secara privat dan diverifikasi melalui PIN di sisi server sebelum diterapkan ke dokumen.
- **Unduh Sertifikat / Berkas PDF:** Menghasilkan dokumen pemeriksaan format A4 langsung bagi pengajuan berstatus final.

### Portal Web Admin (Next.js)
- **Ringkasan & Manajemen Skrining:** Pemantauan seluruh pengajuan berdasarkan status, tanggal, dan moda transportasi.
- **Manajemen Pengguna (CRUD):** Pembuatan, pembaruan profil, dan pengelolaan status akun lintas peran secara teraudit.
- **Manajemen Template Checklist Berversi:** Pengelolaan item pemeriksaan tanpa memengaruhi arsip pengajuan versi sebelumnya.
- **Data Master:** Pengelolaan referensi kapal, pesawat, pelabuhan, bandara, dan lokasi sandar dengan *snapshot* data pada pengajuan historis.
- **Ekspor Data & Audit Log:** Ekspor data terfilter ke CSV, XLSX, dan PDF serta pencatatan riwayat aktivitas sistem.

---

## Struktur Repositori

```text
BBKKSanitation-System/
├── siskara-monorepo/
│   ├── apps/
│   │   ├── mobile/          # Aplikasi Flutter (Android & iOS)
│   │   └── web/             # Portal Web Admin & Serverless API (Next.js)
│   ├── firebase/            # Konfigurasi Firestore Rules & Indexes
│   ├── .github/workflows/   # Pipeline CI/CD
│   └── README.md            # Dokumentasi teknis monorepo
├── siskara_app_spec.json    # Spesifikasi arsitektur dan model data sistem
└── README.md                # Dokumentasi umum repositori
```

---

## Panduan Menjalankan Secara Lokal

### Prasyarat
- **Node.js** ≥ 18
- **Flutter SDK** ≥ 3.19
- **Firebase CLI** (`npm install -g firebase-tools`)
- Proyek Firebase (Authentication & Cloud Firestore) dan *bucket* Cloudflare R2 privat

### 1. Menjalankan Portal Web & Backend API

```bash
cd siskara-monorepo/apps/web
cp .env.example .env.local
# Isi variabel Firebase Admin, Firebase Client, dan Cloudflare R2 di .env.local
npm install
npm run dev
```

### 2. Menjalankan Aplikasi Mobile (Flutter)

```bash
cd siskara-monorepo/apps/mobile
flutterfire configure --project=<your-firebase-project-id>
flutter pub get
flutter run --dart-define=ARJUNA_API_BASE_URL=http://10.0.2.2:3000/api
```

> Untuk perangkat Android fisik di jaringan lokal, ganti `10.0.2.2` dengan alamat IP LAN komputer Anda atau URL *deployment* backend API.

### 3. Migrasi Skema & Aturan Firestore (Emulator / Staging)

```bash
# Dry-run migrasi baseline (tanpa menulis ke Firebase)
npm --prefix siskara-monorepo/apps/web run db:migrate -- --project <your-firebase-project-id> --database <your-database-id>

# Terapkan pada Firebase Emulator lokal
firebase emulators:exec --project <your-firebase-project-id> --only firestore \
  "npm --prefix siskara-monorepo/apps/web run db:migrate -- --project <your-firebase-project-id> --database <your-database-id> --apply"

# Deploy aturan dan indeks Firestore
firebase deploy --only firestore:rules,firestore:indexes --project <your-firebase-project-id>
```

---

## Arsitektur Keamanan

- **Verifikasi Server-Side:** Setiap endpoint API memverifikasi Firebase ID Token dan *custom claim* peran pengguna melalui `firebase-admin`.
- **Penyimpanan Media Privat:** Foto bukti, tanda tangan digital, dan dokumen disimpan di *bucket* Cloudflare R2 non-publik; akses baca/tulis hanya diberikan melalui *presigned URL* berjangka pendek bagi pengguna yang berwenang.
- **Proteksi PIN:** Hash PIN disimpan pada koleksi khusus server (`user_security`) dan tidak dapat diakses langsung dari sisi klien.
- **Jejak Audit:** Setiap aksi penting (pengajuan, verifikasi, perubahan data master, dan manajemen akun) tercatat di koleksi `audit_log`.

---

## Dokumentasi Lanjutan

- Dokumentasi teknis monorepo: [`siskara-monorepo/README.md`](siskara-monorepo/README.md)
- Panduan aplikasi web: [`siskara-monorepo/apps/web/README.md`](siskara-monorepo/apps/web/README.md)
- Panduan aplikasi mobile: [`siskara-monorepo/apps/mobile/README.md`](siskara-monorepo/apps/mobile/README.md)
- Spesifikasi sistem: [`siskara_app_spec.json`](siskara_app_spec.json)
