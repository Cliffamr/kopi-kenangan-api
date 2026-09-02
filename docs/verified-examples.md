# Contoh Request yang Sudah Ditest Live (2026-09-02/03)

Semua dijalankan via curl dari VPS. Response dipotong untuk keringkasan.

## 1. create_web_token ✅

```bash
curl -s -X POST https://order.kopikenangan.com/web_order/api/create_web_token \
  -H "Content-Type: application/json" -H "language: id" -H "time_zone: 7" \
  -d '{"phone":"6281234567890"}'
```

```json
{
  "error_code": 0,
  "msg": "OK",
  "data": {
    "customer_name": "arithmox",
    "web_order_session_token": "3fd035e6493d3604dc906603fe370308b40d9d2d"
  }
}
```

## 2. store/query_store (tanpa auth) ✅

```bash
curl -s -X POST https://order.kopikenangan.com/web_order/api/store/query_store \
  -H "Content-Type: application/json" -H "language: id" -H "time_zone: 7" \
  -d '{"page_num":1,"page_size":5,"keyword":"","store_type":0}'
```

```json
{
  "error_code": 0,
  "data": {
    "all_brand_and_image": [
      {"brand_code":8,"brand_name":"Chigo x Flip","url":"https://cdn.kopikenangan.com/image/new_home/chigoxflip.png"},
      {"brand_code":1,"brand_name":"Kopi Kenangan","url":"..."},
      {"brand_code":4,"brand_name":"Chigo","url":"..."},
      {"brand_code":6,"brand_name":"Kenangan Heritage","url":"..."},
      {"brand_code":9,"brand_name":"Flip Burger","url":"..."}
    ]
    // + list outlet terpaginasi
  }
}
```

## 3. store/get_store (tanpa auth) ✅

```bash
curl -s -X POST https://order.kopikenangan.com/web_order/api/store/get_store \
  -H "Content-Type: application/json" -H "language: id" -H "time_zone: 7" \
  -d '{"store_code":"DPK.APTKROXY"}'
```

```json
{
  "error_code": 0,
  "data": {
    "address": "Apotek Roxy Nusantara Depok (Container), Jalan Nusantara Raya, Beji, Kecamatan Beji, Kota Depok, Jawa Barat 16421",
    "close": "23:49:00",
    "code": "DPK.APTKROXY",
    "dine_in": 0,
    "id": 2542,
    "is_open": true,
    "name": "  Apotik Roxy Depok",
    "open": "00:01:00",
    "time_zone": 7
  }
}
```

## 4. product/query_web_order_product_menu (auth) ✅

```bash
curl -s -X POST https://order.kopikenangan.com/web_order/api/product/query_web_order_product_menu \
  -H "Content-Type: application/json" -H "language: id" -H "time_zone: 7" \
  -H "Authorization: 3fd035e6493d3604dc906603fe370308b40d9d2d" \
  -d '{"store_code":"DPK.APTKROXY","sales_type":10402}'
```

Response 79 KB. Grup menu:
```
Promo & Combo, Baru!, Coffee, Non Coffee, Oatside Series, Kenangan Frappe, Food, Special Merchandise
```

Contoh item:
```json
{
  "name": "2 KKM Hanya 29RBan",
  "product_code": "1762943_001",
  "price": 29900,
  "orig_price": 38000,
  "bundle_code": "1762943",
  "is_combo_v2": true,
  "type_code": 4004,
  "image": "https://cdn.kopikenangan.com/ID/release/pub/b/m/624201ff-37ca-4893-a1f6-56814ed0f2da?"
}
```

## 5. cart/cart_price ✅ (item dibuang karena SKU tidak cocok outlet)

```bash
curl -s -X POST https://order.kopikenangan.com/web_order/api/cart/cart_price \
  -H "Content-Type: application/json" -H "language: id" -H "time_zone: 7" \
  -H "authorization: 3fd035e6493d3604dc906603fe370308b40d9d2d" \
  -d '{"order_items":[{"idx":1,"title":"Kopi Kenangan Mantan","final_price":18000,"original_price":18000,"price_dec":18000,"orig_price_dec":18000,"quantity":1,"bundle_code":"","is_inactive":false,"id":11826,"note":"","combo_item_id":0,"addon_items":[],"name":"Kopi Kenangan Mantan","sku":"1762943_001","children":null,"is_combo":0}],"store_code":"DPK.APTKROXY","sales_type_code":10402,"store_id":1234,"channel_code":10103,"language":"id","time_zone":7}'
```

```json
{
  "error_code": 0,
  "data": {
    "display_packaging_fee": "1000",
    "is_packaging_option_available": true,
    "transaction_grand_total": "0",
    "transaction_tax": "0",
    "invalid_cart_items": null
    // item di-nolkan: SKU combo "1762943_001" bukan SKU produk biasa outlet ini
  }
}
```

Pelajaran: SKU harus dari `product_options` varian (bukan `product_code` menu level). Item salah tidak error — hanya di-nolkan.

## 6. init/brief_cipher — cipher salah ✅ (negatif test)

```bash
curl -s -X POST https://order.kopikenangan.com/web_order/api/init/brief_cipher \
  -H "Content-Type: application/json" -H "language: id" -H "time_zone: 7" \
  -d '{"phone":"","sales_type":"10402","cipher":"weborder"}'
```

```json
{"error_code": -1, "msg": "not suppported cipher 177", "data": null}
```

## 7. whatsapp_reply_otp (Satu Kenangan) ✅

```bash
curl -s -X POST https://order.kopikenangan.com/web_order/api/satu_kenangan/whatsapp_reply_otp \
  -H "Content-Type: application/json" -H "language: id" -H "time_zone: 7" \
  -d '{"device_id":"testdebug123","device_type":"Android","otp_type":1004}'
```

```json
{
  "error_code": 0,
  "data": {
    "serial_num": "9d390d68-d91d-9cd5-a9e8-03857c5be807",
    "reply_to_phone": "6287785308205",
    "otp_code": "78678",
    "whatsapp_content": "Halo Satu Kenangan! aku mau login ke akun Satu Kenangan dong! 9d390d68-.... OTP 78678.",
    "expired_at": "2026-09-02T20:07:02.806333176Z"
  }
}
```

## Yang belum ditest (butuh kondisi nyata)

- `order/create` end-to-end dengan SKU valid (perlu SKU varian dari `get_web_order_product_options` + `transaction_payment_type_code` dari `pay_query_payment`) — *jangan test buat-buat order nyata ke outlet live.*
- `pay_query_payment`, `order_query_status` — butuh order_id valid.
- Dine-in `init/brief_cipher` dengan QR outlet asli (cipher dari QR fisik outlet).
