# 15. Release Plan

## Release Strategy

### Milestone 1 — Foundation
- [x] Repository setup (GitHub, Wiki, Kanban Board)
- [ ] Project setup (Next.js App Router, Prisma, SQLite)
- [ ] Base UI configuration (Tailwind CSS, shadcn/ui, Lucide Icons)

### Milestone 2 — Core Feature
- [ ] Pembuatan API untuk validasi Magic Link & Update Counter
- [ ] Pembuatan UI Halaman Utama (Search, Filter, Detail Kos)
- [ ] Integrasi UI Halaman Booking & Dummy Payment (QRIS)

### Milestone 3 — Prototype
- [ ] Core user flow bekerja penuh (dari klik link WA hingga update UI Web)
- [ ] Memasukkan *Seed Data* (Data kos & ibu kos buatan untuk testing)
- [ ] Implementasi *Basic error states* (Link expired, Kos penuh, Gagal bayar)

### Milestone 4 — User Testing
- [ ] Merekrut partisipan (3 Mahasiswa dan 2 Ibu Kos / proxy lansia)
- [ ] Menjalankan skenario *testing* (Skenario update kamar & Skenario booking)
- [ ] Mendokumentasikan temuan (*feedback* dan hambatan UX)

### Milestone 5 — Iteration
- [ ] Memperbaiki *bug* kritis (*Crash* atau *Error 500*)
- [ ] Memperbarui UI/UX prototipe (misal: memperbesar tombol jika lansia masih kesulitan)
- [ ] Re-test singkat sebelum status produk dikunci (MVP Ready)

## Release Criteria
- [ ] *Core user flow* (alur utama pengguna) dapat berjalan dari awal hingga akhir tanpa hambatan.
- [ ] Tidak ada *critical bugs* yang mengganggu manipulasi data.
- [ ] Prototipe dapat dites (*testable*) dan responsif di *browser* HP secara langsung.
- [ ] Seluruh dokumentasi produk sudah *up-to-date*.

## Version
Current: `0.1.0`

## Changelog
### 0.1.0
- Initial MVP Prototype Release (Fokus penuh pada pembuktian validasi fitur Magic Link & sistem Escrow Booking).