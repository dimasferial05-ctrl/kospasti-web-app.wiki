# 07. User Stories

## Epic: Real-time Data Update (Magic Link)

### US-001 — Menerima Tautan Magic Link via WA
**As a** Pemilik Kos (Ibu Hj. Ratna)  
**I want** menerima tautan (*link*) khusus melalui pesan WhatsApp  
**So that** saya bisa langsung memperbarui data ketersediaan kamar tanpa perlu repot membuka aplikasi dan memasukkan *password*.

#### Acceptance Criteria
- [ ] Sistem berhasil mengirim pesan WhatsApp ke nomor pemilik kos yang terdaftar.
- [ ] Tautan yang dikirimkan memiliki token unik terenkripsi untuk keamanan.
- [ ] Tautan langsung membuka *browser web* bawaan HP pengguna saat diklik.

#### Priority
Must

#### Related Feature
FR-001

---

### US-002 — Memperbarui Angka Sisa Kamar (Counter)
**As a** Pemilik Kos (Ibu Hj. Ratna)  
**I want** melihat angka sisa kamar saya dan menyesuaikannya menggunakan tombol tambah/kurang (+/-)  
**So that** informasi kamar saya di internet selalu akurat hanya dalam hitungan detik.

#### Acceptance Criteria
- [ ] Halaman web langsung terbuka dan menampilkan form *counter* (+/-) tanpa meminta *Login*.
- [ ] Tombol Minus (-) tidak dapat ditekan jika sisa kamar adalah 0.
- [ ] Saat tombol "Simpan" ditekan, data di *database* diperbarui dan menampilkan notifikasi sukses hijau berukuran besar.

#### Priority
Must

#### Related Feature
FR-002

---

## Epic: Kos Search & Discovery

### US-003 — Melihat Status Kamar Valid (Real-time Availability)
**As a** Mahasiswa Pencari Kos (Dimas)  
**I want** melihat label jumlah ketersediaan kamar beserta waktu terakhir data tersebut diperbarui  
**So that** saya merasa yakin dan tidak membuang waktu mendatangi kos yang ternyata sudah penuh (zonk).

#### Acceptance Criteria
- [ ] Kartu (*card*) kos di halaman utama menampilkan informasi ketersediaan (misal: "Sisa 2 Kamar").
- [ ] Kartu kos menampilkan stempel waktu (misal: "Diperbarui 10 Menit yang lalu").
- [ ] Kos yang sisa kamarnya 0 otomatis turun ke urutan bawah atau diberi label abu-abu "Penuh".

#### Priority
Must

#### Related Feature
FR-003

---

## Epic: Instant Booking & Escrow

### US-004 — Membayar Booking Fee dengan Aman
**As a** Mahasiswa Pencari Kos (Dimas)  
**I want** membayar biaya pemesanan (*Booking Fee*) melalui platform resmi KosPasti  
**So that** kamar incaran saya terkunci (diamankan) sebelum saya datang, dan uang saya aman dari penipuan.

#### Acceptance Criteria
- [ ] Pengguna dapat mengklik tombol "Amankan Kamar" di halaman detail kos.
- [ ] Pengguna diarahkan ke halaman *Checkout* yang memunculkan QRIS pembayaran.
- [ ] Saat pembayaran berhasil, status sisa kamar di *database* otomatis berkurang 1.
- [ ] Uang masuk ke *Escrow* (Rekening Bersama KosPasti), bukan langsung ke rekening pemilik kos.

#### Priority
Must

#### Related Feature
FR-004, FR-005