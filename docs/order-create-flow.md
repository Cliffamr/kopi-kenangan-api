# Order Create Flow (End-to-End)

`POST https://order.kopikenangan.com/web_order/api/order/create`

Headers:
```
Accept: application/json
guest_token: <web_order_session_token>
authorization: <web_order_session_token>
token: <web_order_session_token>
language: id
time_zone: 7
credentials: include
Content-Type: application/json
```

Sumber: `view.Checkout-48b16d13.js` + `collect-7e25a252.js`.

## Struktur Body

```json
{
  "order_pay_methods": [{
    "transaction_payment_type_code": 10301,
    "transaction_payment_type": "<nama kanal>",
    "amount": "47000",
    "payment_account": "628XXXXXXXXXX",
    "card_id": null,
    "card_number": null,
    "payment_token": null,
    "card_issuer": null
  }],
  "customer_name": "Nama",
  "customer_phone": "628XXXXXXXXXX",
  "customer_email": "email@x.id",
  "order_items": [ /* lihat bawah */ ],
  "transaction_cashier": null,
  "guest_pay_account": "628XXXXXXXXXX",
  "guest_token": "<token>",
  "channel_code": 10103,
  "notes": null,
  "device_id": null,
  "time_zone": 7,
  "language": "id",
  "latitude": null,
  "longitude": null,
  "marketplace_id": 90002,
  "sales_type_code": 10402,
  "store_id": 2542
}
```

Opsional ( kondisional dari kode asli ):
- `voucher_id` — bila pakai voucher siap pakai (`useVoucherData.is_ready_to_use`)
- `need_packaging: true` — bila minta kemasan
- `table_code` — bila `sales_type_code == 10401` (dine-in)
- `drive_in_ext: { car_plate, car_notes }` — bila pathname `dv` (drive thru)
- `order_pay_methods[0].bank` — bila `payment_channel == 10343` (bank transfer)

## Struktur `order_items[]` (produk biasa)

Dari `Collect.prototype.listCheckout` → `extractProductItem`:

```json
{
  "data": {
    "idx": 0,
    "title": "Regular",
    "image": "https://cdn.kopikenangan.com/...",
    "desc": "Less Sugar, Hot",
    "desc2": "Less Sugar, Hot",
    "product_notes": null,
    "original_price": 24000,
    "final_price": 24000,
    "extra_price": 0,
    "price_dec": 24000,
    "orig_price_dec": 24000,
    "quantity": 1,
    "bundle_code": "",
    "is_inactive": false,
    "id": 11826,
    "note": "",
    "combo_item_id": 0,
    "addon_items": [],
    "name": "Kopi Kenangan Mantan",
    "attribution_flag": 0,
    "sku": "4701583000",          // product_code varian terpilih
    "descriptions": []
  },
  "children": null,
  "is_combo": 0
}
```

### Combo (paket)

```json
{
  "data": {
    "title": "<combo_name>",
    "bundle_code": "<combo_code>",
    "combo_code": "<combo_code>",
    "combo_item_id": "<combo_bundle_id>",
    "sku": "<product_code>",
    "final_price": 47000,
    "main": {},
    "...": "field sama seperti produk biasa"
  },
  "children": [ /* array item produk, struktur sama dengan data produk biasa */ ],
  "is_combo": 1
}
```

### addon_items / toppings

```json
{ "title": "...", "desc": "", "sku": "<product_code>", "quantity": 1 }
```

## Flow Lengkap

1. `create_web_token {phone}` → `web_order_session_token`
2. `store/query_store` → pilih outlet → dapat `store_code` + `id`
3. `product/query_web_order_product_menu {store_code, sales_type:10402}` → pilih produk, SKU, quantity
4. *(opsional)* `product/get_web_order_product_options` → varian size/temperature/sweetness
5. `cart/cart_price` → validasi harga + item; lihat `transaction_grand_total`
6. `pay/query_payment` → daftar kanal → pilih `transaction_payment_type_code`
7. `order/create` → response `order_id` + info payment (QRIS: qr string / url)
8. Polling `order/query_status` / `pay/query_payment` sampai paid
9. Pickup di outlet

## Catatan Penting

- `guest_token: config.shotToken()` — di kode asli guest_token berisi token sesi (sama dgn header token).
- Harga di `order_pay_methods[0].amount` = `transaction_grand_total` dari `cart_price` (string).
- Semua ID numerik (`id`, `store_id`) wajib sesuai data menu/outlet; SKU salah → item di-nolkan server (bukan error).
- `latitude`/`longitude` string atau null.
- Pajak & packaging fee dihitung server di `cart_price`; jangan hardcode.
