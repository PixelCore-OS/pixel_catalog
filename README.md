# PixelCore OS Pixel Fingerprint Catalog

Hosts `catalog.json`, the online Pixel build profile catalog consumed by
PixelCore OS (`PixelDeviceRepository` / `PixelParts`) via `config_pifCatalogRepo`:

```xml
<string name="config_pifCatalogRepo" translatable="false">PixelCore-OS/pixel_catalog</string>
```

Raw URL:
`https://raw.githubusercontent.com/PixelCore-OS/pixel_catalog/main/catalog.json`

## Contents

- `catalog.json` — device metadata (`default_codename`, `default_initial_sdk`, `tablet_codename`, `generation_order`, `picker_order`, `models`, `initial_sdk`), preview/beta/canary entries (`profiles`), and latest stable entries (`stable`).
- `update_catalog.py` — refreshes `catalog.json` from Google's public Pixel build pages (`developer.android.com`) and the Flash Station API (`flash.android.com`). Preserves device tables read from `catalog.json` and leaves the file unchanged if nothing new is found.
- `.github/workflows/update.yml` — runs `update_catalog.py` daily at `04:17 UTC` (and on manual `workflow_dispatch`) and commits changes back to `main`.

## Manual update

```bash
python3 update_catalog.py
```

## License

Apache License 2.0 (see SPDX headers in scripts).
