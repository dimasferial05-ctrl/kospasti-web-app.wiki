# 10. MVP Scope

## MVP Objective
Membuktikan dua asumsi paling berisiko (*riskiest assumptions*): 
1. Ibu Kos bersedia memperbarui ketersediaan kamar secara rutin hanya dengan mengklik *Magic Link* di WhatsApp tanpa harus *login*.
2. Mahasiswa perantau merasa aman dan bersedia mentransfer *Booking Fee* secara *online* untuk mengamankan kamar yang datanya tervalidasi.

## Must Have
- Sistem pengiriman dan validasi *Magic Link* WhatsApp untuk pemilik kos.
- Halaman UI *update counter* (+/-) sisa kamar yang super sederhana dan tidak membutuhkan *login*.
- Halaman web utama (PWA) untuk mahasiswa mencari kos dengan label "Sisa Kamar" & "Terakhir Diperbarui".
- Fitur *Checkout* dan pembayaran *Booking Fee* (sistem Escrow/Rekening Bersama untuk MVP).

## Should Have
- Filter pencarian kos berdasarkan rentang harga, jenis kelamin (Putra/Putri/Campur), dan fasilitas utama.
- Pesan otomatis (Notifikasi WA) ke pemilik kos saat ada mahasiswa yang berhasil membayar *booking*.

## Could Have
- Integrasi peta interaktif (Google Maps) di halaman detail kos.
- Fitur "Bagikan Kos Ini" ke media sosial atau grup WhatsApp (Share button).

## Not Now
- Pembuatan aplikasi *Native* yang harus di- *download* via Play Store/App Store.
- Fitur manajemen tagihan listrik/air/WiFi bulanan anak kos.
- Fitur *Virtual Tour 360°* atau ulasan video beresolusi tinggi.
- Sistem obrolan internal (*In-app messaging*) antara mahasiswa dan pemilik kos.

## MVP Core Flow
1. **Trigger:** Ibu Kos menerima pesan WA -> klik *Magic Link* -> perbarui angka sisa kamar menjadi "1".
2. **Discovery:** Mahasiswa membuka web KosPasti -> melihat Kos tersebut dengan label *100% Valid* -> klik *Amankan Kamar*.
3. **Action:** Mahasiswa membayar *Booking Fee* via QRIS -> Sistem KosPasti menahan uang tersebut (Escrow).
4. **Outcome:** Ibu Kos mendapat notifikasi WA bahwa kamarnya telah dipesan -> Sisa kamar di web otomatis menjadi "0" -> Mahasiswa datang mengambil kunci.

## MVP Success Criteria
- [ ] Pemilik kos dapat memperbarui ketersediaan kamar melalui WhatsApp dalam waktu kurang dari 10 detik.
- [ ] Perubahan angka sisa kamar langsung memantul (*real-time*) di halaman pencarian tanpa *delay* yang berarti.
- [ ] Konversi pembayaran: Minimal ada mahasiswa yang berhasil menyelesaikan transaksi *Booking Fee* secara *end-to-end* tanpa *error*.