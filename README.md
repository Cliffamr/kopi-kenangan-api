# Kopi Kenangan Unofficial API Documentation

Dokumentasi tidak resmi (reverse-engineered) API web ordering **Kopi Kenangan** — hasil analisis bundle JS publik di `order.kopikenangan.com`. Dibuat sebagai referensi agar temuan tidak hilang. Repo ini milik penelitian pribadi; tidak berafiliasi dengan Kopi Kenangan.

> ⚠️ **Disclaimer**: Gunakan untuk pembelajaran. Endpoint bisa berubah kapan saja tanpa pemberitahuan (bundle JS di-hash, contoh `api-59050c08.js`). Jangan untuk spam/abuse. Ikuti ToS Kopi Kenangan.

## Base

```
https://order.kopikenangan.com
```

Semua request: `POST`, `Content-Type: application/json`.

## Header Umum

| Header | Wajib | Contoh | Keterangan |
|---|---|---|---|
| `Accept` | ya | `application/json` | |
| `language` | ya | `id` / `en` | |
| `time_zone` | ya | `7` (WIB) | offset jam |
| `authorization` | sebagian | token dari `create_web_token` / `get_access_token` | guest order pakai `web_order_session_token` |
| `token` / `guest_token` | order create | token sesi | lihat `order/create` |
| `credentials` | opsional | `include` | |

## Sumber Temuan

Bundle yang dianalisis (2026-09-02):
- `https://order.kopikenangan.com/sk/asset/api-iqBu4Ynb.js` — Satu Kenangan (loyalty) API
- `https://order.kopikenangan.com/wo/asset/api-59050c08.js` — Web Order API (60 fungsi)
- `https://order.kopikenangan.com/wo/asset/view.Checkout-48b16d13.js` — struktur body order/create
- `https://order.kopikenangan.com/wo/asset/collect-7e25a252.js` — struktur order_items
- `https://order.kopikenangan.com/wo/asset/view.Init-37ed0299.js` — flow init (cipher/short_token/param)

## Dokumen

- [`docs/satu-kenangan-api.md`](docs/satu-kenangan-api.md) — 13 endpoint loyalty (login OTP WhatsApp, voucher, poin, membership)
- [`docs/web-order-api.md`](docs/web-order-api.md) — 60 endpoint web ordering (menu, outlet, cart, order, payment)
- [`docs/order-create-flow.md`](docs/order-create-flow.md) — struktur body `order/create` lengkap + flow end-to-end
- [`docs/wifi-schedule.md`](docs/wifi-schedule.md) — jadwal password WiFi outlet "Teman Kenangan" (public, dari jasdorkopi.id)
- [`docs/verified-examples.md`](docs/verified-examples.md) — contoh request/response yang sudah ditest live (curl)

## Quick Start

```bash
# 1. Dapatkan guest token (tanpa login)
curl -s -X POST https://order.kopikenangan.com/web_order/api/create_web_token \
  -H "Content-Type: application/json" -H "language: id" -H "time_zone: 7" \
  -d '{"phone":"62XXXXXXXXXX"}'
# → {"error_code":0,"data":{"customer_name":"...","web_order_session_token":"..."}}

# 2. Ambil menu outlet
curl -s -X POST https://order.kopikenangan.com/web_order/api/product/query_web_order_product_menu \
  -H "Content-Type: application/json" -H "language: id" -H "time_zone: 7" \
  -H "Authorization: <web_order_session_token>" \
  -d '{"store_code":"DPK.APTKROXY","sales_type":10402}'
```

## Catatan Penting

1. **CORS**: API same-origin saja — browser domain lain tidak bisa panggil langsung. Butuh server-side proxy.
2. **Sales type**: `10402` = pickup/delivery web order ID. `10401` = dine-in (butuh `table_code`). `10430` = khusus.
3. **Payment channel**: `order/create` butuh `order_pay_methods[0].transaction_payment_type_code` (contoh QRIS) — daftar kanal didapat dari `pay_query_payment`.
4. **Error code**: `0` = sukses, `444` = auth error (token invalid/expired), `-1` = param salah.
5. **QRIS flow**: setelah `order/create`, respons berisi info payment; status dicek via `pay_query_payment` / `order_query_status`.

## License

MIT — data publik, dokumentasi komunitas.
