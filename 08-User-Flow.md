# 08. User Flow

## Core User Flow (Magic Link Update)
```text
Terima Notifikasi WhatsApp (Entry)
  ↓
Klik Link & Sesuaikan Angka Kamar (Action)
  ↓
Database Diperbarui Secara Real-time (System Response)
  ↓
Status Kamar Menjadi "100% Valid" di Web Mahasiswa (User Gets Value)
  ↓
Kamar Cepat Laku Tanpa Banyak Tanya Jawab (Desired Outcome)
```

## Detailed Flow

**Skenario: Ibu Kos memperbarui data kamar yang baru saja kosong.**
1. Sistem KosPasti mengirimkan pesan WhatsApp ke nomor Ibu Kos (contoh: *"Halo Bu, ada mahasiswa yang nanya nih, kamarnya masih sisa berapa? Klik link ini untuk update ya..."*).
2. Ibu Kos mengklik *Magic Link* tersebut. Tautan otomatis membuka *browser web* bawaan HP (Chrome/Safari) tanpa meminta *Login*.
3. Halaman web menampilkan UI sederhana dengan teks "Sisa Kamar Kosong" dan angka (misal: 0). Ibu Kos menekan tombol Plus (+) sehingga angka berubah menjadi 1.
4. Ibu Kos menekan tombol hijau besar bertuliskan **"Simpan & Tampilkan"**.
5. Sistem memvalidasi tautan, menyimpan perubahan angka ke pangkalan data (*database*), dan otomatis mengubah waktu `last_updated`.

## Alternative Flows

### Error
**Link Kedaluwarsa / Expired:**
Jika Ibu Kos mengklik tautan setelah lewat batas waktu (misal: lebih dari 24 jam), sistem akan mengarahkan ke halaman *Error* yang ramah bertuliskan: *"Maaf Bu, link ini sudah kedaluwarsa untuk keamanan. Silakan ketik kata **UPDATE** dan kirim ke nomor WA ini untuk mendapatkan link baru."*

**Koneksi Terputus:**
Jika internet terputus saat tombol "Simpan" ditekan, muncul *toast message* berwarna merah: *"Gagal menyimpan data. Pastikan internet HP Ibu menyala ya."*

### Empty State
**Kamar Habis (0 Kamar):**
Jika sisa kamar diatur menjadi angka "0", tombol minus (-) akan otomatis dimatikan (*disabled*) agar tidak menjadi angka minus. Tampilan UI akan berubah abu-abu dengan keterangan: *"Status saat ini: Kos Penuh."*

### Success State
**Data Berhasil Disimpan:**
Setelah penomoran berhasil disimpan, halaman langsung berubah menampilkan animasi Centang Hijau besar dengan teks: *"Berhasil! Data kamar Ibu sudah diperbarui dan sekarang tampil paling atas di pencarian mahasiswa."*