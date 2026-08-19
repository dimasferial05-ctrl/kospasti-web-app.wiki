# 06. Product Specification

## Feature
Pembaruan Status Kamar via Magic Link WhatsApp

## Objective
Memungkinkan pemilik kos (terutama lansia) untuk memperbarui data ketersediaan kamar kosong dalam hitungan detik tanpa perlu mengunduh aplikasi, mengingat *password*, atau melakukan *login*.

## User
Ibu Hj. Ratna (Pemilik Kos / Secondary Persona)

## User Story
> As a **Pemilik Kos**, I want **mengubah jumlah sisa kamar kosong langsung melalui link yang dikirim ke WhatsApp**, so that **data kamar saya selalu akurat di internet tanpa saya harus repot membuka aplikasi dan memasukkan password**.

## User Flow
1. Sistem KosPasti mengirimkan pesan *broadcast* WhatsApp secara berkala (misal: seminggu sekali) atau di- *trigger* manual oleh pemilik dengan membalas pesan "UPDATE".
2. Pesan tersebut berisi teks sapaan dan sebuah URL *Magic Link* unik.
3. Pemilik kos mengklik URL tersebut.
4. *Browser* HP terbuka (tanpa minta *login*), menampilkan UI sangat sederhana: Nama Kos, Angka Sisa Kamar, dan tombol Plus (+) / Minus (-).
5. Pemilik menekan tombol (-) atau (+) untuk menyesuaikan jumlah kamar kosong saat ini.
6. Pemilik menekan tombol "Simpan".
7. Halaman menampilkan status "Berhasil Diperbarui" dan data langsung berubah secara *real-time* di aplikasi pencarian mahasiswa.

## Business Rules
- *Magic Link* menggunakan sistem Token Unik (bukan ID urut) yang dienkripsi demi keamanan.
- Masa aktif satu *Magic Link* kedaluwarsa (*expired*) dalam waktu 24 jam setelah dikirim.
- Jumlah ketersediaan kamar tidak boleh kurang dari 0.
- Pembaruan dari *Magic Link* otomatis mengubah data `last_updated` di sistem, yang akan memengaruhi peringkat pencarian (kos yang baru di-*update* tampil paling atas).

## UI Requirements
- **Desain Minimalis Ekstrem:** Tidak ada *header*, navigasi menu, atau *footer*. Hanya fokus ke kontrol angka.
- **Ramah Lansia (Accessibility):** Teks angka dan tombol (+/-) harus berukuran sangat besar (minimal *touch target* 48x48 pixel). Kontras warna tajam (misal: tombol hitam, teks putih).
- Status "Tersimpan" harus terlihat sangat jelas (gunakan warna hijau dengan centang besar).

## Data Requirements
- `kos_id` (Relasi ke tabel Kos)
- `magic_token` (String, Enkripsi unik per *generate*)
- `available_rooms` (Integer, data kamar yang dikirim)
- `last_updated` (Timestamp, merekam kapan terakhir tombol simpan ditekan)

## Acceptance Criteria
- [ ] *Magic Link* bisa dibuka langsung dari WhatsApp dan menampilkan antarmuka web tanpa meminta form *Login*.
- [ ] Tombol Minus (-) *disabled* / tidak bisa ditekan jika angka sisa kamar mencapai angka 0.
- [ ] Angka yang disimpan berhasil memicu pembaruan di pangkalan data (Database) dan langsung mengubah tampilan di layar pencari kos (*real-time*).

## Edge Cases
- **Link Kedaluwarsa:** Jika pemilik kos mengklik tautan setelah lewat 24 jam, tampilkan pesan *error* yang ramah: *"Tautan ini sudah kedaluwarsa. Silakan ketik UPDATE di nomor WA ini untuk meminta tautan baru."*
- **Koneksi Terputus:** Jika internet ibu kos mati saat menekan "Simpan", tampilkan *toast/alert*: *"Gagal menyimpan, periksa koneksi internet Ibu."*