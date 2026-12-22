# ARJUNA – Aplikasi Skrining dan Pemeriksaan Sanitasi Transportasi

## Overview

ARJUNA mendigitalisasi proses pemeriksaan karantina dan higiene sanitasi untuk kapal laut dan pesawat udara dalam satu sistem multiplatform (Mobile Flutter & Web Next.js). Awak kapal/pesawat melakukan deklarasi mandiri (*self-declaration*) melalui aplikasi mobile, lalu petugas melakukan verifikasi deklarasi beserta bukti lapangan untuk memberikan keputusan final (setuju/tolak/revisi). Setelah disetujui, dokumen resmi (**PHQC** untuk kapal, **Berkas Verifikasi** untuk pesawat) diterbitkan secara otomatis.

## Monorepo Structure

```text
siskara-monorepo/
├── apps/
│   ├── mobile/        # Flutter (Dart) — Android & iOS
│   └── web/           # Next.js 16 (App Router) — TypeScript + Tailwind CSS v4
├── firebase/          # Shared Firestore security rules & indexes
├── .github/workflows/ # CI/CD pipelines
└── README.md
```

## Tech Stack

| Layer    | Technology                                           |
| -------- | ---------------------------------------------------- |
| Mobile   | Flutter + Dart + Riverpod + GoRouter                 |
| Web      | Next.js 16 (App Router) + React 19 + TypeScript + Tailwind CSS v4 |
| Backend  | Next.js API Routes (serverless) + Firebase Admin SDK |
| Services | Firebase (Auth, Firestore, FCM) + Cloudflare R2 (private object storage) |

## Roles

| Role                  | Platform | Description                                                        |
| --------------------- | -------- | ------------------------------------------------------------------ |
| `kepala_kapal`        | Mobile   | Nahkoda — mengisi deklarasi mandiri sanitasi kapal                 |
| `kepala_penerbangan`  | Mobile   | Pilot — mengisi deklarasi mandiri sanitasi pesawat udara           |
| `staf_bbkk`           | Mobile   | Petugas pemeriksa — meninjau pengajuan & memberi keputusan final   |
| `validator_admin`     | Web      | Admin — mengelola pengguna, skrining, template, data master, ekspor, dan audit log |

## Getting Started

### Prerequisites

- **Flutter SDK** ≥ 3.19
- **Node.js** ≥ 18
- **Firebase CLI** (`npm install -g firebase-tools`)

### Mobile App (Flutter)

Konfigurasi platform Android/iOS dan Firebase perlu disesuaikan dengan proyek Anda sebelum menjalankan aplikasi:

```bash
cd apps/mobile
flutterfire configure --project=<your-firebase-project-id>
flutter pub get
flutter run --dart-define=ARJUNA_API_BASE_URL=https://<your-web-host>/api
```

Pastikan izin kamera, mikrofon, dan lokasi telah dikonfigurasi sebelum menguji pengambilan bukti lapangan. Registrasi, PIN tanda tangan, unggahan media, dan verifikasi diproses melalui API server terautentikasi.

### Web App (Next.js)

```bash
cd apps/web
cp .env.example .env.local
# Lengkapi konfigurasi Firebase & Cloudflare R2 di .env.local
npm install
npm run dev
```

### Database, Migrations & Security Rules

Firestore bersifat *schemaless* dengan struktur koleksi dan subkoleksi. Skrip migrasi baseline menyediakan data peran (`roles`) serta *template checklist* awal (kapal dan pesawat) dan mencatat statusnya di koleksi `schema_migrations`. Migrasi tidak menimpa data master yang sudah ada. Selalu lakukan *dry-run* terlebih dahulu dan uji pada Firebase Emulator atau proyek *staging*.

Konfigurasikan ID proyek Firebase, ID database Firestore, serta kredensial *service account* Firebase Admin melalui file `.env.local` yang diabaikan Git (*git-ignored*). Jangan pernah melakukan *commit* kunci *service account* atau kredensial akun ke repositori.

```bash
# Dry-run (tidak terhubung atau menulis ke Firebase)
npm --prefix apps/web run db:migrate -- --project <your-firebase-project-id> --database <your-database-id>

# Preview migrasi skema data master
npm --prefix apps/web run db:migrate-master-data -- --project <your-firebase-project-id> --database <your-database-id>

# Terapkan pada Firestore Emulator lokal
firebase emulators:exec --project <your-firebase-project-id> --only firestore \
  "npm --prefix apps/web run db:migrate -- --project <your-firebase-project-id> --database <your-database-id> --apply"

# Deploy aturan dan indeks Firestore setelah memverifikasi proyek target
firebase deploy --only firestore:rules,firestore:indexes \
  --project <your-firebase-project-id>
```

### Private Media Storage (Cloudflare R2)

Tanda tangan digital, foto/video bukti lapangan, dan dokumen PDF hasil pemeriksaan disimpan di *bucket* **Cloudflare R2 privat** (bukan akses publik). Firestore hanya menyimpan *object path* dan metadata media.

- Unggahan dari aplikasi mobile menggunakan *presigned URL* berjangka pendek yang diverifikasi oleh API backend.
- Akses unduhan hanya diberikan kepada pengirim dan petugas/admin yang berwenang melalui endpoint terautentikasi.
- Hash PIN tanda tangan disimpan di koleksi khusus sisi server (`user_security`) dan tidak dapat dibaca langsung oleh klien.
- Jangan aktifkan akses publik (*public bucket*) pada *bucket* R2.

### Web Admin & Template Features

Portal Web Admin menyediakan manajemen akun pengguna (CRUD), pengelolaan hasil skrining, manajemen *template checklist* berversi, pengelolaan data master (`master_ships`, `master_aircraft`, `master_locations`), penelusuran dokumen hasil, ekspor terfilter (CSV/XLSX/PDF), serta pemantauan *audit log*.

- Seluruh endpoint API memverifikasi Firebase ID Token dan *custom claim* peran di sisi server.
- Versi *template checklist* yang sudah digunakan oleh pengajuan tidak ditimpa; perubahan dilakukan dengan membuat versi baru.
- Pengajuan menyimpan *snapshot* `data_umum`, sehingga pembaruan pada data master tidak mengubah catatan deklarasi historis.
- Item *checklist* mendukung konfigurasi `nilai_gagal`, `nilai_perlu_alasan`, `nilai_perlu_media`, `wajib_diisi`, dan aturan bersyarat `wajib_jika`.

## Full Specification

Lihat [`siskara_app_spec.json`](../siskara_app_spec.json) untuk spesifikasi arsitektur dan model data lengkap.
