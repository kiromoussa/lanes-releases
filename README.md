# Lanes — Releases

Public download and auto-update endpoint for Lanes.

This repository holds release artifacts only; the source lives in a private repository.
The app reads `latest.json` from the latest release to discover updates.

- `Lanes_<version>_aarch64.dmg` — installer (Apple Silicon)
- `Lanes.app.tar.gz` + `.sig` — auto-update payload
- `latest.json` — update manifest
