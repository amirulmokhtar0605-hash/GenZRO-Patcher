# GenZRO Costume Patch

**Status: PRE-RELEASE — data overlay untuk ujian, bukan installer lengkap untuk pemain.**

Folder ini disediakan untuk bahan patch costume GenZRO, berasingan daripada fail patcher utama.

## Kandungan release staging
Pakej staging mengandungi:
- `Client/System/itemInfo_C.lua` — overlay item-info client.
- `Server/item_db.yml` — rekod costume untuk rAthena.
- `Costume-List/` — senarai calon audit dan senarai ujian dalam game.
- `Audit/` — laporan audit dan log pembaikan.
- Panduan pemasangan Bahasa Melayu dan checksum SHA-256.

**Nota status GitHub:** setakat commit ini, folder GitHub mengandungi dokumentasi sahaja. Fail data dan arkib ZIP belum berjaya dimuat naik ke GitHub melalui sambungan yang tersedia. Arkib staging disediakan berasingan untuk semakan sebelum release.

## Status audit
Jumlah calon data ialah **2,568 rekod**: 2,169 rekod audit-clean dan 399 pembaikan resource icon berdasarkan padanan rujukan. Ini bukan bukti bahawa semua costume boleh dipakai atau dipaparkan dengan betul.

**Vesper Headgear (ID 15838)** sahaja direkodkan sebagai berjaya diuji equip berdasarkan pengesahan pemilik server.

## Batasan penting
Pakej ini belum mengandungi atau mengesahkan kelengkapan aset grafik `.spr`, `.act`, `.bmp` dan mapping accessory/view. Icon item tidak membuktikan sprite watak tersedia.

## Pengecualian
Costume Blazing Angel Wings (ID 15836) dikecualikan.

## Pemasangan
Ikut [INSTALL-MY.md](INSTALL-MY.md). Backup fail dahulu, uji pada salinan client/server, dan semak konflik ID sebelum menggabungkan YAML.

## Hak pengedaran
Jangan tambah atau edar aset grafik, GRF atau fail client pihak ketiga melainkan hak pengedaran membenarkannya.
