# Jadwal Password WiFi "Teman Kenangan"

Username WiFi: **`kopikenangan`**

Jadwal 27 hari ini tampil publik di jasdorkopi.id (fitur "Password WiFi Hari Ini" — jadwal password WiFi outlet 31 hari). Sumber: https://jasdorkopi.id/order, dibaca 2026-09-03. Tanggal 28-31 tidak tersedia di halaman saat dicrawl.

| Tanggal | Password |
|---|---|
| 01 | `TemanKenangan#01` |
| 02 | `SelaluSeru@02` |
| 03 | `WorkFromKenangan+03` |
| 04 | `SahabatSetia=4` |
| 05 | `PaduanPas!05` |
| 06 | `AndalanMantan#06` |
| 07 | `NyantaiNgopi@07` |
| 08 | `KenanganNyaman+08` |
| 09 | `SepenuhHati=09` |
| 10 | `AsliAsik!10` |
| 11 | `KopiKenanganMantan#11` |
| 12 | `CafeMaltLatte@12` |
| 13 | `SparksAmericano+13` |
| 14 | `KenanganFrappe=14` |
| 15 | `SusuGrassJelly!15` |
| 16 | `AdamAyam#16` |
| 17 | `FriendChip@17` |
| 18 | `CoklatKlasik+18` |
| 19 | `SaudiSpicy=19` |
| 20 | `ChiMateNikmat!20` |
| 21 | `ColorpopBubble#21` |
| 22 | `TwinsTumbler@22` |
| 23 | `CuteCapybara+23` |
| 24 | `BaliKintamani=24` |
| 25 | `JuwaraBeans!25` |
| 26 | `SelfRewardDulu#26` |
| 27 | `WorkLifeNgopi@27` |

## Implementasi

```js
// ponytail: tabel statis 27 entri; scrape ulang kalau KK ganti jadwal
const WIFI = {
  1:"TemanKenangan#01",2:"SelaluSeru@02",3:"WorkFromKenangan+03",4:"SahabatSetia=4",
  5:"PaduanPas!05",6:"AndalanMantan#06",7:"NyantaiNgopi@07",8:"KenanganNyaman+08",
  9:"SepenuhHati=09",10:"AsliAsik!10",11:"KopiKenanganMantan#11",12:"CafeMaltLatte@12",
  13:"SparksAmericano+13",14:"KenanganFrappe=14",15:"SusuGrassJelly!15",16:"AdamAyam#16",
  17:"FriendChip@17",18:"CoklatKlasik+18",19:"SaudiSpicy=19",20:"ChiMateNikmat!20",
  21:"ColorpopBubble#21",22:"TwinsTumbler@22",23:"CuteCapybara+23",24:"BaliKintamani=24",
  25:"JuwaraBeans!25",26:"SelfRewardDulu#26",27:"WorkLifeNgopi@27"
};
const today = new Date().getDate();
const pw = WIFI[today] ?? "Tanya kasir";
```

Tidak ada endpoint API KK untuk WiFi — jadwal ini distribusi manual pihak ketiga (kemungkinan dari materi promo outlet).
