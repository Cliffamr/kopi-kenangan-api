# Satu Kenangan API (Loyalty)

Base: `https://order.kopikenangan.com/web_order/api/satu_kenangan/`

Sumber: `/sk/asset/api-iqBu4Ynb.js` (SPA "Satu Kenangan"). Semua `POST` JSON.

Auth: header `authorization: <token>` — token didapat setelah login OTP WhatsApp.

## Login / Registrasi

Tidak ada endpoint "daftar akun". Akun dibuat otomatis saat nomor WhatsApp pertama kali login (implicit registration).

### 1. Mulai Login OTP

```bash
POST /whatsapp_reply_otp
# headers: Accept, language
{
  "device_id": "abc123",        # bebas, identitas device
  "device_type": "Android",     # "Android" | "IOS" | ""
  "otp_type": 1004              # konstanta login web
}
```

Respons:
```json
{
  "error_code": 0,
  "data": {
    "serial_num": "9d390d68-...",       # simpan untuk polling
    "reply_to_phone": "6287785308205",  # nomor WA tujuan
    "whatsapp_content": "Halo Satu Kenangan! ... OTP 78678.",
    "otp_code": "78678",                # ⚠️ bocor di response (bug KK)
    "expired_at": "2026-09-02T20:07:02Z"
  }
}
```

Flow asli: user kirim `whatsapp_content` (atau klik link `wa.me`) ke `reply_to_phone` via WhatsApp, lalu server OTP memverifikasi balasan WA.

### 2. Polling Status OTP

```bash
POST /query_whatsapp_reply_otp_status
{ "serial_num": "<dari langkah 1>" }
```

Status sukses → lanjut ambil token.

### 3. Ambil Token

```bash
POST /get_access_token
{ "phone": "00628118144330" }   # format 0062..., hardcoded contoh di app: "00628118144330"
```

Respons `data.token` → simpan, dipakai header `authorization`.

## Akun & Poin

| Endpoint | Body | Fungsi |
|---|---|---|
| `POST /home` | `{}` | info akun: phone, membership, `membership_qr_code`, poin |
| `POST /visit` | `{ "scenario": ... }` | catat kunjungan (tracking) |
| `POST /get_membership_details` | `{}` | detail tier membership |
| `POST /get_membership_history` | `{}` | riwayat perubahan tier |
| `POST /get_points_history` | `{}` | riwayat poin |

## Voucher

| Endpoint | Fungsi |
|---|---|
| `POST /vouchers` | daftar voucher milik akun |
| `POST /search_voucher` `{ "code": ... }` | klaim/cari voucher via kode |
| `POST /promotion_detail` | detail promo/voucher |

## Order History

| Endpoint | Fungsi |
|---|---|
| `POST /query_orders` `{ "page_num":1, "page_size":10, ... }` | riwayat pesanan |
| `POST /query_one_order` `{ "guest_token": token, "language":"id" }` | satu pesanan terakhir |

## Catatan

- Header `language: id|en` dan `time_zone: 7` selalu dikirim wrapper `post()`.
- `error_code 444` = auth error → kembali ke landing.
- OTP type `1004` = web login. Bug keamanan: `otp_code` ikut dikirim di response `whatsapp_reply_otp` — tapi verifikasi tetap butuh balasan WA nyata, jadi OTP tetap tidak bisa dipakai pihak lain tanpa akses WA.
