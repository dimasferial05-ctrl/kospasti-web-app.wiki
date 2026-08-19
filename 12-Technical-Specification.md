# 12. Technical Specification

## Technology Stack

| Layer | Technology |
|---|---|
| Framework / Frontend | Next.js (App Router) |
| UI Components | shadcn/ui |
| Styling | Tailwind CSS |
| Icons | Lucide Icons |
| Database | SQLite |
| ORM | Prisma |

## Architecture
KosPasti menggunakan arsitektur **Monolithic / Fullstack Serverless** berbasis Next.js.
- **Frontend:** Menggunakan *React Server Components* (RSC) untuk performa *load* yang cepat dan *Client Components* untuk interaktivitas pengguna.
- **Backend/API:** Menggunakan *Next.js Route Handlers* (`app/api/...`) untuk menangani logika bisnis (seperti validasi *Magic Link* dan *Booking*) secara langsung di dalam satu *codebase*.
- **Database:** Menggunakan SQLite lokal yang diatur menggunakan Prisma ORM. Ini mempercepat proses pembuatan prototipe tanpa perlu menyewa *server database* terpisah.

## Repository
[https://github.com/dimasferial05-ctrl/kospasti-web-app](https://github.com/dimasferial05-ctrl/kospasti-web-app)

## Environment
- Node.js: v20.x (LTS) atau versi terbaru
- Package manager: npm
- Version Control: Git

## Application Structure
```text
kospasti-web-app/
├── prisma/             # Skema database (schema.prisma) & file SQLite
├── public/             # Aset statis (gambar, logo, ikon)
├── src/
│   ├── app/            # Next.js App Router (Halaman UI & API Routes)
│   ├── components/     # UI Library shadcn/ui & Reusable Components
│   ├── lib/            # Fungsi utilitas (Prisma client, generator token)
│   └── styles/         # Konfigurasi Tailwind & CSS global
├── .env                # Variabel lingkungan (Rahasia/Tokens)
├── next.config.mjs     # Konfigurasi aplikasi Next.js
└── package.json        # Daftar dependensi aplikasi
```

## Technical Decisions
| Decision | Reason |
|---|---|
| **Pindah ke Next.js (dari React murni)** | Memungkinkan pembuatan fitur *backend* (API validasi tautan) secara instan di dalam folder yang sama tanpa membuat *server Node/Express* terpisah. |
| **SQLite vs Cloud Database** | Meminimalisir biaya dan hambatan teknis saat tahap pembuatan prototipe. Mudah dimigrasikan ke PostgreSQL di masa depan berkat Prisma. |
| **shadcn/ui vs Framework CSS konvensional** | Komponen jauh lebih modern, mudah diakses (*accessible* untuk lansia), dan *styling*-nya tidak akan bentrok karena terikat langsung dengan Tailwind. |

## Technical Risks
- **Keamanan Magic Link:** URL unik bisa disalin dan dikirim Ibu Kos ke orang yang salah. *(Mitigasi: Token kedaluwarsa otomatis dalam 24 jam dan bisa di-reset manual).*
- **Write-Locks pada SQLite:** Karena menggunakan file lokal tunggal, sistem bisa sedikit melambat jika ada puluhan orang yang melakukan transaksi *Booking* di milidetik yang sama persis. *(Mitigasi: Sangat aman untuk skala jumlah pengguna MVP saat ini).*