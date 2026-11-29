# GenZRO Costume Patch

**Status: PRE-RELEASE — not ready for public player installation.**

This folder contains the documentation for the GenZRO costume data overlay. The prepared ZIP package is currently maintained separately and has not yet been uploaded as a repository asset.

## Audit snapshot

- 3,142 costume records were included in the audit.
- 2,169 records had no issue in the original data audit.
- 399 Group A records received icon-resource repairs using reference matches.
- Vesper Headgear (item ID `15838`) is the only costume explicitly reported as tested in-game by the server owner.
- Blazing Angel Wings (item ID `15836`) is explicitly excluded.

These figures describe data-audit status, **not** proof that every costume sprite renders or equips correctly.

## Important limitations

The client icon resources (`identifiedResourceName` / `unidentifiedResourceName`) are not character sprite files. The `.spr` / `.act` assets and accessory mapping files still need to be checked and packaged. Do not distribute this as a complete working costume patch yet.

## Files

See `INSTALL-MY.md` for the server owner's test procedure and `CHANGELOG.md` for the current scope.