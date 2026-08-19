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
Menghilangkan hambatan (*friction*) bagi pemilik kos lansia dalam memperbarui data ketersediaan kamar, sehingga platform KosPasti memiliki data yang 100% akurat.

**User:**  
Pemilik Kos (Ibu Hj. Ratna)

**Input:**  
- Parameter URL (Token unik tersandi).
- Aksi klik tombol `+` (Tambah) atau `-` (Kurang).
- Aksi klik tombol `Simpan`.

**Process:**  
1. Sistem membaca dan memvalidasi `magic_token` pada URL yang diakses.
2. Jika token tidak valid atau sudah melewati 24 jam, sistem memblokir akses dan me- *render* halaman *Error* / *Expired*.
3. Jika token valid, sistem menerima input angka sisa kamar terbaru dari pengguna.
4. Saat pengguna menekan "Simpan", sistem mengirimkan *request* ke *database* untuk menimpa (`update`) nilai `available_rooms` lama dengan angka yang baru.
5. Sistem memperbarui nilai `last_updated` ke stempel waktu (waktu saat ini).

**Output:**  
- Bagi Pemilik Kos: Tampilan layar sukses berlogo Centang Hijau ("Data Berhasil Disimpan").
- Bagi Pencari Kos: Angka ketersediaan kamar di kartu properti berubah seketika, dan posisi properti naik ke hasil pencarian teratas (karena data paling baru).

**Business Rules:**
- Tautan (*link*) hanya bisa digunakan selama batas waktu 24 jam sejak pesan WhatsApp dikirimkan.
- Angka sisa kamar (`available_rooms`) minimum adalah 0 (tidak boleh minus).
- Halaman ini dilarang memiliki sistem *autentikasi* (Login/Register) konvensional, akses sepenuhnya bersandar pada validasi Token URL.

**Acceptance Criteria:**
- [ ] Tautan yang dibuka dari WhatsApp langsung menampilkan antarmuka angka kamar dengan benar sesuai data terakhir di *database*.
- [ ] Tombol Simpan berhasil memperbarui data di tabel pangkalan data.
- [ ] Jika URL dimodifikasi sembarangan oleh pengguna (token diubah), sistem menolak akses (*Invalid Token*).