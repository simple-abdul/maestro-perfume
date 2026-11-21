# Maestro Perfume — sayt

Andijondagi Maestro Perfume do'konining sayti: 370 ta atir, fasl/obraz/no'ta bo'yicha filtr, atir tanlash testi, Telegram orqali buyurtma.

## Fayllar
- `index.html` — saytning o'zi (dizayn, sahifalar, matnlar).
- `catalog.js` — do'kon katalogi: har bir atirning brendi, nomi, no'talari, fasli, obrazi.
- `img/` — barcha suratlar. Katalog atirining surati: `img/p-<atir-id>.jpg`.

## Tez-tez o'zgartiriladigan joylar
- **Telegram nomi, telefon:** `index.html` ichida `const CONFIG = {` qismida `TG: ""` ga Telegram nomini (@ belgisiz) yozing.
- **Yangi atir qo'shish yoki o'chirish:** `catalog.js` dagi `MP_RAW` ro'yxati.

O'zgartirib, GitHub'ga saqlasangiz (Commit), sayt 1–2 daqiqada o'zi yangilanadi.
