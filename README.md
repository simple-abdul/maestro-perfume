# Maestro Perfume — sayt

Andijondagi Maestro Perfume do'konining sayti: 300 dan ortiq atir, fasl/obraz/no'ta bo'yicha filtr, atir tanlash testi, Telegram orqali buyurtma.

## Fayllar
- `index.html` — saytning o'zi (dizayn, sahifalar, matnlar).
- `prices.js` — hamma narxlar, hajm (ml) bo'yicha.
- `catalog.js` — do'kon katalogi: har bir atirning brendi, nomi, no'talari, fasli, obrazi.
- `img/` — barcha suratlar. Katalog atirining surati: `img/p-<atir-id>.jpg`.

## Tez-tez o'zgartiriladigan joylar
- **Narxlar:** `prices.js`. `NARX_TURLARI` da bitta sonni o'zgartirsangiz, shu turdagi hamma atir narxi o'zgaradi.
- **Telegram nomi, telefon:** `index.html` ichida `const CONFIG = {` qismida `TG: ""` ga Telegram nomini (@ belgisiz) yozing.
- **Yangi atir qo'shish yoki o'chirish:** `catalog.js` dagi `MP_RAW` ro'yxati.

O'zgartirib, GitHub'ga saqlasangiz (Commit), sayt 1–2 daqiqada o'zi yangilanadi.
