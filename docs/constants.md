# Konstanta yang sudah teridentifikasi

| Kode | Nilai | Konteks |
|---|---|---|
| sales_type | 10401 | dine-in (butuh table_code) |
| sales_type | 10402 | web order Indonesia (pickup/delivery) |
| sales_type | 10430 | khusus — kode reset localStorage (digital voucher?) |
| channel_code | 10103 | H5 web ordering |
| marketplace_id | 90002 | Indonesia |
| marketplace_id | (90001?) | Malaysia — runtime_region "my" |
| payment_channel | 10309 | credit card |
| payment_channel | 10343 | bank transfer (butuh field bank) |
| otp_type | 1004 | login OTP WhatsApp web |
| product type_code | 4004 | combo/promo |
| region | id / my / in | Indonesia / Malaysia / India |
| phone prefix | 0062 | Indonesia (contoh "00628118144330") |
| phone prefix | 0060 | Malaysia |
| phone prefix | 0091 | India |
| brand_code | 1 | Kopi Kenangan |
| brand_code | 4 | Chigo |
| brand_code | 6 | Kenangan Heritage |
| brand_code | 8 | Chigo x Flip |
| brand_code | 9 | Flip Burger |
| brand_code | 10 | (ada di query_store response) |

## error_code

| Kode | Arti |
|---|---|
| 0 | sukses |
| 444 | auth error (token invalid/kedaluwarsa) |
| -1 | parameter tidak valid |

## Bundle Hash (2026-09-02)

Vite build — hash berubah tiap deploy:

- `/sk/asset/satu_kenangan-BiKgLHwO.js`
- `/sk/asset/api-iqBu4Ynb.js`
- `/wo/asset/web_order-55cd94ba.js`
- `/wo/asset/api-59050c08.js`
- `/wo/asset/view.Checkout-48b16d13.js`
- `/wo/asset/collect-7e25a252.js`
- `/wo/asset/view.Init-37ed0299.js`

Cara temukan ulang: `curl -s https://order.kopikenangan.com/sk/ | grep -oE 'asset/[^"]+\.js'` (dan `/order/` untuk `/wo/`).
