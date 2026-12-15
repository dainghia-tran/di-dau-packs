# Đi Đâu city packs

The place data the Đi Đâu app downloads on first launch. Each release holds two files:

- `hcmc.sqlite.gz`: food and drink places in Ho Chi Minh City, as a gzipped SQLite file.
- `manifest.json`: the pack's version, size and SHA-256, which the app checks before using it.

The app always reads the newest release:

```
https://github.com/dainghia-tran/di-dau-packs/releases/latest/download/manifest.json
https://github.com/dainghia-tran/di-dau-packs/releases/latest/download/hcmc.sqlite.gz
```

This repository holds no code. The files are attached to its releases.

## Data credits and licences

Place data from Overture Maps Foundation (overturemaps.org). Rows sourced from Meta, Microsoft
and others are under CDLA-Permissive-2.0 (https://cdla.dev/permissive-2-0/); rows sourced from
Foursquare are under Apache-2.0, Copyright 2024 Foursquare Labs, Inc.; AllThePlaces rows are CC0.
