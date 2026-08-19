# 11. Design Guidelines

## Design Principles
1. **Simple:** Antarmuka fokus pada satu tujuan utama per halaman (misal: halaman Ibu Kos hanya untuk *update* angka).
2. **Clear:** Status sistem harus langsung terlihat jelas (misal: "Kamar Penuh", "Berhasil Disimpan").
3. **Consistent:** Menggunakan komponen visual yang seragam di seluruh aplikasi.
4. **Accessible:** Ukuran teks besar, area sentuh yang luas, dan kontras warna yang tajam, wajib ramah untuk mata pengguna lansia.

## UI Library
- **shadcn/ui** (Digunakan sebagai fondasi komponen antarmuka yang ringan, dapat diakses, dan dapat dikustomisasi penuh).

## Styling
- **Tailwind CSS** (Menggunakan sistem *utility-first* untuk memastikan konsistensi dan mempercepat proses pembuatan UI).

## Icons
- **Lucide Icons** (Menggunakan ikon bergaris yang bersih, modern, ringan, dan sejalan dengan standar *shadcn/ui*).

## Typography
- **Font Family:** Inter atau sistem *sans-serif* bawaan (bersih, netral, dan mudah dibaca di berbagai resolusi layar).
- **Heading (H1, H2):** Digunakan untuk Nama Kos atau pesan keberhasilan (*Font-weight*: Bold/Semibold).
- **Body Text:** Minimal ukuran 16px untuk antarmuka mahasiswa (Pencari Kos).
- **Accessibility Text:** Minimal ukuran 18px - 24px khusus untuk antarmuka *Magic Link* Ibu Kos agar angka mudah dibaca.

## Spacing
- Menggunakan sistem *Spacing* kelipatan 4 bawaan Tailwind CSS (misal: `p-4` untuk *padding* 16px, `gap-2` untuk jarak 8px).
- **Touch Target:** Setiap elemen interaktif yang bisa diklik (tombol `+`, `-`, dan "Simpan") wajib memiliki area sentuh minimal 48x48 pixel agar tidak terjadi salah pencet (*fat-finger error*).

## Components
- **Kos Property Card:** Kartu yang merangkum foto, nama kos, harga, fasilitas, dan stempel waktu.
- **Availability Badge:** Indikator visual ketersediaan (Warna Hijau = Tersedia, Warna Abu-abu = Penuh).
- **Magic Link Counter:** Komponen tombol tambah/kurang (+/-) berukuran raksasa khusus halaman Ibu Kos.
- **Sticky Bottom Action:** Tombol "Amankan Kamar" atau "Simpan Data" yang selalu menempel di bagian bawah layar HP pengguna (*mobile-first approach*).

## States
Every interactive component should consider:
- **Default:** Tampilan awal komponen saat belum ada interaksi.
- **Hover:** Perubahan bayangan/warna saat kursor di atas elemen (untuk akses *desktop*).
- **Focus:** *Outline* (garis luar) yang jelas saat elemen disorot (untuk aksesibilitas).
- **Loading:** *Skeleton loading* (kerangka bayangan) atau animasi memutar (*spinner*) saat memproses.
- **Empty:** Tombol dinonaktifkan (*disabled*) jika nilai mencapai batas, misal ketersediaan "0".
- **Error:** Teks warna merah dan ikon peringatan jika tautan kedaluwarsa atau koneksi terputus.
- **Success:** Animasi centang berukuran besar dan teks hijau cerah saat penyimpanan data berhasil.