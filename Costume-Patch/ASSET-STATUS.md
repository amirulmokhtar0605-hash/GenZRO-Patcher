# Asset verification status

Status: INCOMPLETE — do not distribute as a complete player patch.

The current DATA OVERLAY ZIP contains client item-info Lua, rAthena YAML, audit files, and costume lists. Inspection of the ZIP archive confirms it does **not** contain:
- character sprite files: `.spr` and `.act`
- item icon files: `.bmp`
- accessory/view mapping files such as `accessoryid.lub`, `accname.lub`, or related mapping tables

The item-info resource names alone do not prove these assets exist in the target client GRF. A clean-client visual/equip test is still required.

Only Vesper Headgear (ID 15838) is recorded as user-confirmed equip-tested. This is not a verification of the other 2,567 candidates.

Next requirement: inspect/extract the user's client GRF or source archive, locate the matching sprites/icons/mappings, then test the resulting patch on a clean client. Do not include third-party copyrighted assets in public distribution without permission.
