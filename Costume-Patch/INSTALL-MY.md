# Arahan Ujian GenZRO Costume Patch (Malaysia)

**Jangan pasang pada client pemain dahulu. Ini ujian untuk owner/server sahaja.**

1. Backup folder client GenZRO dan fail server `item_db.yml` sebelum mengganti apa-apa.
2. Pastikan versi client dan rAthena yang digunakan sama dengan build GenZRO.
3. Uji `itemInfo_C.lua` pada client salinan dahulu; jangan terus replace fail live.
4. Jika menguji `item_db.yml`, merge hanya entri yang diperlukan ke `db/import/item_db.yml`; jangan overwrite keseluruhan database tanpa semakan.
5. Log masuk menggunakan akaun ujian dan cuba equip costume satu per satu.
6. Semak sama ada icon dipaparkan, item boleh dipakai, sprite watak kelihatan betul, dan tiada error dalam client/map-server.
7. Catat ID, nama item, hasil equip, hasil paparan sprite, dan sebarang error.

## Yang sudah disahkan

- Vesper Headgear — ID `15838`: owner melaporkan berjaya equip tanpa error.

## Yang belum disahkan

- Semua costume lain dalam senarai audit.
- Character sprite `.spr` / `.act` dan accessory mapping untuk setiap costume.
- Keserasian penuh dengan semua versi client.

Jangan kongsi fail ujian sebagai patch awam sehingga semua aset dan mapping yang diperlukan dimasukkan serta diuji.