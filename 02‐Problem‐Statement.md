# 02. Problem Statement

## Problem Statement
> Mahasiswa perantau mengalami kesulitan menemukan kamar kosong secara pasti ketika melakukan survei kos secara online dan offline, yang menyebabkan pemborosan waktu, biaya transportasi, dan kelelahan fisik.

## Target User
1. **Pencari Kos (Primary):** Mahasiswa perantau (usia 18-24 tahun) yang mencari tempat tinggal di sekitar area kampus.
2. **Pemilik Kos (Secondary):** Pemilik kos (mayoritas lansia >50 tahun) yang mengelola propertinya secara konvensional dan merasa kesulitan menggunakan teknologi rumit.

## Context
Masalah ini paling parah dirasakan pada masa penerimaan mahasiswa baru atau pergantian semester akademik, di mana ribuan mahasiswa berebut mencari kos di radius 1-3 km dari area kampus dalam waktu yang bersamaan.

## Pain Points
1. **Data Kosong Palsu:** Mahasiswa sering mendapati kos sudah penuh saat didatangi langsung, padahal di aplikasi/internet masih berstatus "Tersedia".
2. **Survei Fisik Melelahkan:** Harus berkeliling masuk gang-gang sempit di bawah terik matahari hanya untuk menebak-nebak dan membaca spanduk "Terima Kos".
3. **Gesekan Teknologi:** Ibu Kos malas memperbarui data karena harus menginstal aplikasi, mengingat *password*, dan mengisi form yang panjang.

## Root Cause
Aplikasi pencarian kos konvensional tidak memiliki sistem pembaruan data yang ramah bagi pengguna lansia (pemilik kos). Akibat rumitnya proses tersebut, pemilik kos membiarkan data kamarnya usang, sehingga menciptakan "rantai misinformasi" yang merugikan para pencari kos.

## Evidence
| Evidence | Source | Finding |
|---|---|---|
| Keluhan Pencarian Kos | User Discovery Interview | 4 dari 5 mahasiswa mengaku pernah mendatangi kos yang di internet berstatus kosong, namun aslinya sudah penuh. |
| Kesulitan Update Data | User Discovery Interview | Mayoritas pemilik kos sering lupa *password* aplikasi manajemen kos dan merasa membalas WA satu per satu sangat merepotkan. |

## Existing Solution
Saat ini, pencari kos mengandalkan pencarian manual (berkeliling gang), bertanya ke grup WhatsApp/Facebook, atau menggunakan aplikasi *listing* properti konvensional (seperti Mamikos) yang sayangnya status kamarnya sangat jarang di- *update* oleh pemilik.

## Impact
- **Time:** Membuang waktu hingga berhari-hari hanya untuk melakukan survei ketersediaan kamar secara fisik.
- **Cost:** Biaya ojek/bensin yang membengkak selama proses keliling, serta tingginya risiko kerugian uang akibat penipuan transfer DP *online* ke pihak yang tidak bertanggung jawab.
- **Revenue:** Pemilik kos kehilangan potensi pendapatan lebih cepat karena kamar yang sudah kosong terlambat diketahui oleh mahasiswa.
- **Operational:** Ibu Kos kelelahan menjawab pesan *"Kamarnya masih kosong, Bu?"* di WhatsApp puluhan kali sehari secara berulang.
- **Other:** Mahasiswa mengalami stres mental dan kecemasan karena takut tidak mendapatkan tempat tinggal sebelum masa kuliah dimulai.

## Validation Summary
Hasil *User Testing* memvalidasi bahwa "Ketidakpastian Data" adalah sumber masalah (*pain point*) terbesar bagi mahasiswa perantau, jauh mengalahkan faktor fasilitas maupun harga. Mengatasi masalah pembaruan status data kamar ini adalah kunci utama (*core value*) dari produk KosPasti.