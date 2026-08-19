# 09. Feature Specification

## Feature List

| ID | Feature | Priority | Status |
|---|---|---|---|
| F-001 | WhatsApp Magic Link (Generator & Updater) | Must | Todo |
| F-002 | Real-time Kos Search & Filtering | Must | Todo |
| F-003 | Instant Booking & Escrow Payment | Must | Todo |
| F-004 | Detail Kos & Keterangan Fasilitas | Must | Todo |
| F-005 | WhatsApp Bot Notification Alerts | Should | Backlog |

---

## Feature Details

### F-001 — WhatsApp Magic Link (Generator & Updater)

**Objective:**  
Menghilangkan hambatan (*friction*) bagi pemilik kos lansia dalam memperbarui data ketersediaan kamar, sehingga platform memiliki data yang 100% akurat.

**User:**  
Pemilik Kos (Ibu Hj. Ratna)

**Input:**  
- Parameter URL (Token unik tersandi).
- Aksi klik tombol `+` (Tambah) atau `-` (Kurang).
- Aksi klik tombol `Simpan`.

**Process:**  
1. Sistem membaca dan memvalidasi `magic_token` pada URL.
2. Jika token valid, sistem menampilkan UI *counter* kamar.
3. Saat pengguna menekan "Simpan", sistem memperbarui nilai `available_rooms` dan `last_updated` di pangkalan data.

**Output:**  
- Tampilan layar sukses berlogo Centang Hijau.
- Angka sisa kamar berubah di aplikasi mahasiswa secara *real-time*.

**Business Rules:**
- Tautan (*link*) kedaluwarsa dalam 24 jam.
- Angka sisa kamar (`available_rooms`) minimum adalah 0.

**Acceptance Criteria:**
- [ ] Tautan dibuka langsung dari WA tanpa meminta form *Login*.
- [ ] Tombol Simpan berhasil mengubah data dan menampilkan pesan sukses.

---

### F-002 — Real-time Kos Search & Filtering

**Objective:**  
Memungkinkan mahasiswa mencari kamar kos sesuai kriteria (lokasi/kampus, harga, gender) dengan menyajikan data yang paling baru diperbarui.

**User:**  
Mahasiswa Pencari Kos (Dimas)

**Input:**  
- Teks pencarian (opsional).
- Pemilihan filter: Rentang Harga, Tipe Kos (Putra/Putri/Campur).

**Process:**  
1. Sistem menarik data tabel Kos dari *database*.
2. Sistem menyaring data berdasarkan input filter dari pengguna.
3. Sistem mengurutkan hasil (*sorting*): Kos dengan `available_rooms` > 0 dan `last_updated` paling baru akan berada di urutan teratas.

**Output:**  
Daftar kartu properti Kos yang menampilkan foto, nama, harga, dan *badge* status sisa kamar.

**Business Rules:**
- Kos dengan sisa kamar 0 tetap ditampilkan, tetapi warnanya diubah menjadi abu-abu dan dipindah ke urutan paling bawah pencarian.

**Acceptance Criteria:**
- [ ] Pencarian dan filter berhasil menampilkan data kos yang sesuai.
- [ ] Terdapat label "Terakhir diperbarui: [Waktu]" pada setiap kartu kos.

---

### F-003 — Instant Booking & Escrow Payment

**Objective:**  
Memungkinkan mahasiswa mengamankan kamar incaran dari jarak jauh secara aman menggunakan sistem Rekening Bersama.

**User:**  
Mahasiswa Pencari Kos (Dimas)

**Input:**  
- Klik tombol "Amankan Kamar".
- Pengisian data penyewa (Nama, No WA, Tanggal Masuk).
- Pemindaian/pembayaran QRIS atau *E-Wallet*.

**Process:**  
1. Sistem membuat ID Transaksi dengan status `Pending`.
2. Sistem memanggil *API Payment Gateway* untuk memunculkan QRIS.
3. Setelah pembayaran sukses, *webhook payment* dipanggil, dan status transaksi berubah menjadi `Paid`.
4. Sistem otomatis mengurangi angka `available_rooms` di *database* sebesar -1.

**Output:**  
Halaman sukses *booking* dan kuitansi digital penahanan dana.

**Business Rules:**
- Uang tidak ditransfer langsung ke pemilik kos, melainkan ditahan oleh KosPasti sampai mahasiswa datang dan serah terima kunci.
- Waktu pembayaran dibatasi (misal: 15 menit), jika lewat, *booking* otomatis dibatalkan.

**Acceptance Criteria:**
- [ ] QRIS muncul dan bisa disimulasikan pembayarannya.
- [ ] Status kamar langsung berkurang otomatis setelah sistem menerima respons pembayaran sukses.

---

### F-004 — Detail Kos & Keterangan Fasilitas

**Objective:**  
Memberikan informasi lengkap mengenai spesifikasi kamar dan aturan kos sebagai bahan pertimbangan akhir bagi pencari kos sebelum melakukan pembayaran.

**User:**  
Mahasiswa Pencari Kos (Dimas)

**Input:**  
- Klik pada salah satu Kartu Kos di halaman pencarian.

**Process:**  
Sistem menarik seluruh relasi data untuk `kos_id` tersebut, termasuk daftar fasilitas (WiFi, AC, Kamar Mandi Dalam), foto galeri, dan aturan kos.

**Output:**  
Halaman Detail Kos yang informatif dengan tombol aksi (CTA) menempel di bagian bawah (*sticky bottom*).

**Business Rules:**
- Jika `available_rooms` = 0, tombol CTA "Amankan Kamar" berubah menjadi "Kamar Penuh" dan dinonaktifkan (*disabled*).

**Acceptance Criteria:**
- [ ] Halaman menampilkan seluruh teks dan ikon fasilitas dengan rapi.
- [ ] Tombol CTA menempel di layar HP pengguna meski halaman di-*scroll*.

---

### F-005 — WhatsApp Bot Notification Alerts

**Objective:**  
Memberikan informasi instan kepada pemilik kos mengenai adanya mahasiswa yang memesan kamarnya.

**User:**  
Sistem KosPasti & Pemilik Kos

**Input:**  
- *Trigger internal*: Terjadi perubahan status transaksi menjadi `Paid` dari fitur F-003.

**Process:**  
1. Sistem menyusun *template* pesan teks berisi detail pemesanan (Nama Mahasiswa, Tanggal Masuk, dan Nominal).
2. Sistem mengirimkan *request* ke *WhatsApp API Gateway* untuk meneruskan pesan tersebut ke nomor HP pemilik kos.

**Output:**  
Pesan masuk di WhatsApp Ibu Kos secara instan.

**Business Rules:**
- Pesan otomatis dikirim selambat-lambatnya 1 menit setelah sistem menerima konfirmasi pembayaran berhasil.

**Acceptance Criteria:**
- [ ] Pesan WA diterima oleh Ibu Kos dengan format teks yang sesuai *template*.