# 05. Product Requirements Document

## Background
Pencarian kamar kos saat ini dipenuhi dengan informasi palsu atau usang karena pemilik kos (yang mayoritas lansia) merasa terlalu rumit untuk memperbarui data melalui aplikasi. Hal ini menyebabkan mahasiswa membuang waktu, biaya transportasi, dan tenaga hanya untuk menemukan bahwa kos yang mereka datangi sudah penuh.

## Objective
Membangun platform PWA (*Progressive Web App*) yang menampilkan ketersediaan kamar kos secara 100% *real-time*, didukung oleh sistem pembaruan data yang paling minim gesekan (*frictionless*) bagi pemilik kos melalui WhatsApp.

## Target User
1. **Pencari Kos:** Mahasiswa perantau usia 18-24 tahun.
2. **Pemilik Kos:** Ibu kos / pensiunan usia >50 tahun.

## User Needs
1. **Pencari Kos:** Butuh kepastian bahwa kamar benar-benar kosong sebelum didatangi, serta cara aman untuk membayarkan DP (*Booking Fee*).
2. **Pemilik Kos:** Butuh cara paling praktis untuk mengubah jumlah sisa kamar kosong tanpa harus mengingat *password* atau mengunduh aplikasi baru.

## Functional Requirements
| ID | Requirement | Priority |
|---|---|---|
| FR-001 | Sistem dapat mengirimkan *Magic Link* via WhatsApp otomatis ke pemilik kos. | Must |
| FR-002 | Halaman *Magic Link* memungkinkan pemilik kos menambah/mengurangi (+/-) angka sisa kamar tanpa *login*. | Must |
| FR-003 | Halaman utama web menampilkan daftar kos dengan label "Sisa Kamar" dan "Terakhir Diperbarui". | Must |
| FR-004 | Sistem menyediakan fitur *Instant Booking* untuk mahasiswa mengamankan kamar. | Must |
| FR-005 | Integrasi *Payment Gateway* (QRIS/E-Wallet) untuk pembayaran *Booking Fee* (Sistem Escrow). | Must |

## Non-Functional Requirements
- **Performance:** Waktu muat (*load time*) halaman utama web untuk mahasiswa maksimal 3 detik di jaringan 4G.
- **Security:** *Magic Link* harus menggunakan token unik terenkripsi. Uang *booking* dari mahasiswa wajib ditahan oleh sistem KosPasti (Escrow) sebelum pencari kos *check-in*.
- **Accessibility:** UI halaman *Magic Link* untuk pemilik kos harus memiliki teks berukuran besar (minimal 18px) dan kontras warna yang tinggi agar ramah untuk mata lansia.
- **Reliability:** Sistem *bot* WhatsApp harus memiliki *uptime* 99.9% agar pesan pembaruan selalu terkirim.

## MVP Requirements
1. Halaman Pencarian & Detail Kos (Untuk Mahasiswa).
2. Halaman *Checkout* dan Pembayaran QRIS Dummy (Untuk Mahasiswa).
3. Halaman *Update* Counter (+/-) yang super minimalis (Untuk Ibu Kos).
4. *Trigger Bot* WhatsApp API sederhana untuk mengirimkan *Magic Link*.

## Acceptance Criteria
- Pemilik kos berhasil mengubah status dari "1 Kamar" menjadi "0 Kamar" dalam waktu kurang dari 10 detik sejak membuka WhatsApp.
- Perubahan angka kamar dari pemilik kos langsung memantul (*real-time update*) ke layar pencarian mahasiswa tanpa perlu memuat ulang halaman (*refresh*).
- Mahasiswa dapat menyelesaikan alur *booking* dan menerima kuitansi digital penahanan dana kos.

## Out of Scope
- Pembuatan aplikasi *Native* yang harus diunduh lewat Google Play Store atau Apple App Store.
- Fitur *Virtual Tour 360°* untuk melihat isi kamar.
- Fitur manajemen tagihan listrik dan air bulanan anak kos.