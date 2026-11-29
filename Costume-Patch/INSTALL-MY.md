# Cara pasang — ujian sahaja

**Ini overlay data costume, bukan installer grafik lengkap.** Buat backup sebelum ubah apa-apa.

## Server rAthena
1. Backup database item semasa.
2. Semak rekod dalam `Server/item_db.yml` dan gabungkan ke `db/import/item_db.yml` server GenZRO.
3. Semak ID bertindih dengan item custom sedia ada. Jangan overwrite rekod tanpa semakan.
4. Restart map-server dan periksa log untuk ralat YAML/item.

## Client
1. Backup `System/itemInfo_C.lua` sedia ada.
2. Jangan overwrite fail client secara membuta tuli. Gabungkan overlay `tbl_custom` dengan struktur fail client yang digunakan GenZRO, kekalkan entri sedia ada dan elakkan definisi bercanggah.
3. Uji pada salinan client dahulu.

## Batasan yang diketahui
- Belum mengandungi aset `.spr`, `.act`, `.bmp` atau mapping accessory/view yang lengkap.
- Icon item tidak menjamin rupa costume pada watak.
- Hanya Vesper Headgear (ID 15838) direkodkan sebagai berjaya diuji equip berdasarkan pengesahan pemilik server.
- Blazing Angel Wings (ID 15836) dikecualikan.

Jangan edarkan sebagai patch lengkap atau pasang pada live server sebelum ujian client/server selesai.
