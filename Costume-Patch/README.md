# GenZRO Costume Patch

**Status: PRE-RELEASE — data overlay untuk ujian, bukan installer lengkap untuk pemain.**

Folder ini menyimpan bahan audit dan overlay data costume GenZRO secara berasingan daripada fail patcher utama.

## Kandungan pakej
- `Client/System/itemInfo_C.lua` — overlay item-info costume.
- `Server/item_db.yml` — rekod costume untuk rAthena.
- `Costume-List/` — senarai calon audit dan senarai yang disahkan melalui ujian equip.
- `Audit/` — laporan audit dan log pembaikan.
- `INSTALL-MY.md` — panduan pemasangan ujian dalam Bahasa Melayu.
- `CHANGELOG.md` — sejarah perubahan.

## Status audit
Sebanyak **2,568 rekod** dimasukkan sebagai calon data: 2,169 rekod audit-clean dan 399 pembaikan resource icon berdasarkan padanan rujukan. Angka ini bukan bukti semua costume boleh dipakai atau dipaparkan dengan betul.

**Vesper Headgear (ID 15838)** sahaja direkodkan sebagai berjaya diuji equip berdasarkan pengesahan pemilik server.

## Batasan penting
Pakej ini belum mengandungi atau mengesahkan kelengkapan aset grafik `.spr`, `.act`, `.bmp` dan mapping accessory/view. Icon item tidak membuktikan sprite watak tersedia.

## Pengecualian
Costume Blazing Angel Wings (ID 15836) dikecualikan.

## Pemasangan
Ikut [INSTALL-MY.md](INSTALL-MY.md). Backup fail dahulu, uji pada salinan client/server, dan semak konflik ID sebelum menggabungkan YAML.

## Hak pengedaran
Jangan tambah atau edar aset grafik, GRF atau fail client pihak ketiga melainkan hak pengedaran membenarkannya.
