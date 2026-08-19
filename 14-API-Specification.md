# 14. API Specification

> Karena KosPasti menggunakan Next.js App Router, API di bawah ini akan diimplementasikan sebagai **Route Handlers** di dalam folder `src/app/api/...`.

## Base URL
`/api`

## Endpoints

### GET /api/properties
**Purpose:** Mengambil daftar kos beserta sisa kamarnya untuk ditampilkan di halaman pencarian mahasiswa.

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "prop_123",
      "name": "Kos Mawar Putra",
      "price_per_month": 500000,
      "available_rooms": 2,
      "last_updated": "2026-08-19T10:00:00Z"
    }
  ]
}
```

### POST /api/magic-link/update
**Purpose:** Memvalidasi token *Magic Link* dan memperbarui angka sisa kamar secara bersamaan saat Ibu Kos menekan tombol "Simpan".

**Request:**
```json
{
  "token": "abcde12345-token-rahasia",
  "available_rooms": 1
}
```

**Response:**
```json
{
  "success": true,
  "message": "Data kamar berhasil diperbarui",
  "data": {
    "property_id": "prop_123",
    "available_rooms": 1,
    "last_updated": "2026-08-19T11:05:00Z"
  }
}
```

### POST /api/bookings
**Purpose:** Merekam data pemesanan mahasiswa dan menginisiasi pembayaran (menghasilkan *link* QRIS/Payment).

**Request:**
```json
{
  "property_id": "prop_123",
  "student_name": "Dimas",
  "student_phone": "08123456789",
  "amount": 500000
}
```

**Response:**
```json
{
  "success": true,
  "transaction_id": "book_987",
  "status": "PENDING",
  "payment_url": "[https://dummy-payment-gateway.com/pay/book_987](https://dummy-payment-gateway.com/pay/book_987)"
}
```

## Error Handling
| Status | Meaning | Solusi UI (Frontend) |
|---|---|---|
| 400 | Bad Request | Tampilkan pesan validasi (contoh: "Nomor WA belum diisi"). |
| 401 | Unauthorized | Token *Magic Link* kedaluwarsa, tampilkan halaman peringatan ke Ibu Kos. |
| 404 | Not Found | Data tidak ditemukan di pangkalan data. |
| 500 | Server Error | Tampilkan *toast alert* berwarna merah: "Terjadi kesalahan, coba lagi." |