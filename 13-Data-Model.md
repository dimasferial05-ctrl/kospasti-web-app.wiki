# 13. Data Model

## Entities

### Owner (Pemilik Kos)
| Field | Type | Required | Notes |
|---|---|---|---|
| id | String (UUID) | Yes | Primary Key |
| name | String | Yes | Nama Ibu/Bapak Kos |
| phone_number | String | Yes | Nomor WhatsApp aktif untuk menerima link |
| created_at | DateTime | Yes | Default: now() |

### Property (Kamar Kos)
| Field | Type | Required | Notes |
|---|---|---|---|
| id | String (UUID) | Yes | Primary Key |
| name | String | Yes | Nama Kos (Contoh: "Kos Mawar Putra") |
| address | String | Yes | Alamat lengkap |
| price_per_month | Int | Yes | Harga sewa per bulan |
| available_rooms | Int | Yes | Sisa kamar (Target update Magic Link) |
| last_updated | DateTime | Yes | Kapan terakhir Ibu Kos klik simpan |
| owner_id | String (UUID) | Yes | Foreign Key -> Owner.id |

### MagicLink (Token Akses WA)
| Field | Type | Required | Notes |
|---|---|---|---|
| id | String (UUID) | Yes | Primary Key |
| token | String | Yes | String acak yang dienkripsi (Unik) |
| expires_at | DateTime | Yes | Waktu kedaluwarsa (24 jam dari pembuatan) |
| is_valid | Boolean | Yes | Default: true. Menjadi false jika direvoke |
| property_id | String (UUID) | Yes | Foreign Key -> Property.id |

### Booking (Transaksi Mahasiswa)
| Field | Type | Required | Notes |
|---|---|---|---|
| id | String (UUID) | Yes | Primary Key |
| student_name | String | Yes | Nama pencari kos |
| student_phone | String | Yes | Nomor kontak pencari kos |
| status | String | Yes | Enum: PENDING, PAID, CANCELLED |
| amount | Int | Yes | Nominal Booking Fee |
| property_id | String (UUID) | Yes | Foreign Key -> Property.id |
| created_at | DateTime | Yes | Waktu transaksi dibuat |

## Relationships

```text
Owner (1)
 └── (N) Property (1)
           ├── (N) MagicLink
           └── (N) Booking
```
*(Keterangan: 1 Owner bisa memiliki Banyak Property. 1 Property bisa memiliki Banyak riwayat MagicLink dan transaksi Booking).*

## Database Rules
- **Cascade Deletion:** Jika sebuah entitas `Property` dihapus dari pangkalan data, maka semua relasi `MagicLink` dan `Booking` yang terikat pada properti tersebut akan otomatis terhapus (Cascade) untuk mencegah data yatim (*orphan data*).
- **Available Rooms Constraint:** Nilai kolom `available_rooms` di entitas `Property` tidak boleh bernilai negatif (< 0).
- **Token Unique Index:** Kolom `token` pada tabel `MagicLink` harus di-indeks sebagai `Unique` agar pencarian data saat validasi link berjalan sangat cepat.

## Notes
- **No Student Auth Table:** Untuk meminimalisir hambatan (*friction*) pada versi MVP, mahasiswa (Pencari Kos) tidak diwajibkan mendaftar akun/Login. Data mereka (`student_name` dan `student_phone`) langsung dicatat sebagai pelengkap di dalam tabel `Booking` saat *checkout*.
- **Prisma Defaults:** `id` secara bawaan akan di- *generate* oleh Prisma menggunakan fungsi `cuid()` atau `uuid()` agar lebih aman dari serangan penebakan ID.