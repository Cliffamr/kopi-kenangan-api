# Web Order API (60 Endpoint)

Base: `https://order.kopikenangan.com/web_order/api/`

Sumber: `/wo/asset/api-59050c08.js`. Semua `POST` JSON. Header umum: `Accept`, `language`, `time_zone`. Endpoint sensitif butuh header `authorization` (guest token) atau `token`.

## Inisialisasi Sesi

| Endpoint | Body | Fungsi |
|---|---|---|
| `/init/brief_cipher` | `{ "phone":"", "sales_type":"10402", "cipher":"<dari QR outlet>" }` | init via scan QR outlet (dine-in/pickup). Response `error_code:-1 "not suppported cipher"` bila cipher salah. |
| `/init/brief_short_token` | `{ "short_token": "..." }` | init via link WhatsApp (access=whatsapp) |
| `/init/brief_param` | `{ "param": "..." }` | init via native app param |
| `/create_web_token` | `{ "phone": "628...", "customer_name?" : "..." }` | **guest token** — kunci utama. Response: `web_order_session_token` |
| `/create_web_token_tw` | `{ "phone": "..." }` | varian Taiwan (`0060` prefix) |
| `/session/get` | `{}` | info sesi berjalan |
| `/maintain/is_maintaining` | `{}` | cek maintenance window |

`web_order_session_token` dipakai sebagai header `authorization` di endpoint menu/cart/order.

## Outlet (Store)

| Endpoint | Body | Fungsi |
|---|---|---|
| `/store/query_store` | `{ "page_num":1, "page_size":10, "keyword":"", "store_type":0 }` | daftar outlet + brand list. **Tanpa auth.** |
| `/store/get_store` | `{ "store_code": "DPK.APTKROXY" }` | 1 outlet: id, buka/tutup, `is_open`. **Tanpa auth.** |
| `/store/get_store_detail` | `{ ... }` | detail lengkap |
| `/store/get_store_and_distance` | `{ ... }` | + jarak (butuh lat/long) |
| `/store/add_favorite_store` | `{ ... }` | favorit outlet |

## Produk & Menu

| Endpoint | Body | Fungsi |
|---|---|---|
| `/product/query_web_order_product_menu` | `{ "store_code":"DPK.APTKROXY", "sales_type":10402 }` | **menu penuh** (grup: Promo & Combo, Baru!, Coffee, Non Coffee, dst). Butuh auth. |
| `/product/query_web_order_menu_promotion_product` | `{ "store_code", "sales_type" }` | menu promo |
| `/product/get_web_order_product_options` | `{ ... }` | varian SKU (size, temperature, sweetness) |
| `/product/get_web_order_combo_items` | `{ ... }` | isi paket combo |
| `/product/product_info` | `{ ... }` | detail 1 produk |
| `/product/get_product_by_sales_type` | `{ ... }` | produk per sales type |
| `/product/pd_menu` / `/product/pd_campaign` | `{ ... }` | menu delivery / kampanye |
| `/product/digital_product_menu` / `/product/digital` | `{ ... }` | produk digital (e-voucher) |
| `/product/query_voucher_product` | `{ ... }` | produk voucher |

## Keranjang & Harga

| Endpoint | Fungsi |
|---|---|
| `/cart/cart_price` | hitung harga final: subtotal, pajak (PPN 11% saat itu), packaging fee, rounding. Item invalid otomatis dinolkan — cek `invalid_cart_items`. |
| `/voucher/cart_voucher_list` | voucher yang berlaku utk isi keranjang |
| `/voucher/search` | cari voucher |
| `/voucher/voucher_detail` / `/voucher/voucher_term_cond` | detail & syarat voucher |
| `/get_wallet_balance` | saldo wallet |

## Order

| Endpoint | Fungsi |
|---|---|
| `/order/create` | **buat pesanan** — struktur lengkap lihat [order-create-flow.md](order-create-flow.md) |
| `/order/query_one` | detail 1 order |
| `/order/query_status` | status order |
| `/order/query_ongoing` | order berjalan |
| `/order/query_histories` | riwayat |
| `/order/customer_confirm_order` | konfirmasi customer |
| `/order/notify_payment_status` | notifikasi status bayar |
| `/order/cancel_order` | batalkan order |

## Payment

| Endpoint | Fungsi |
|---|---|
| `/pay/query_payment` | daftar kanal pembayaran (QRIS, OVO, dkk) per order |
| `/pay/query_amount` | rincian jumlah tagihan |
| `/pay/repay_one` | ulang pembayaran order gagal |
| `/pay/fpx_bank_list` | daftar bank FPX (Malaysia) |
| `/order/create_virtual_order` / `/order/validate_virtual_order` / `/order/query_virtual_order_status` / `/order/cancel_virtual_order` | virtual order (pre-order tanpa store, mis. pickup via TikTok) |
| `/pay/query_virtual_payment` / `/pay/repay_virtual_order` | payment virtual order |
| `/message/get_web_order_qr_reply_message` | pesan QR reply |
| `/credit_card/supported_issuers` / `/credit_card/add_anonymous` | kartu kredit |
| `/api/payment/jenius_cashtag` | Jenius |

## TikTok (marketplace)

`/tiktok/get_prefilled_phone`, `/tiktok/send_otp`, `/tiktok/verify_phone`, `/tiktok/bind_open_id`, `/tiktok/get_kk_access_token`, `/tiktok/refresh_kk_access_token`, `/tiktok/product`, `/tiktok/order_vouchers`, `/tiktok/create_virtual_order` — integrasi mini-app TikTok. `marketplace_id` ID = `90002`.

## QR Code

`/qrcode/encipher` / `/qrcode/decipher` — encode/decode isi QR outlet (dipakai `init/brief_cipher`).

## Kode Konstanta

| Kode | Arti |
|---|---|
| `sales_type 10401` | dine-in (butuh `table_code`) |
| `sales_type 10402` | web order ID (pickup) |
| `sales_type 10430` | reset khusus (digital?) |
| `channel_code 10103` | H5 web ordering |
| `marketplace_id 90002` | ID marketplace |
| `payment_channel 10309` | kartu kredit |
| `payment_channel 10343` | transfer bank (butuh `bank` di pay method) |
| `error_code 0` | OK |
| `error_code 444` | auth error |
| `error_code -1` | parameter salah |
