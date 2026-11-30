# GTL - Game Tuning Launcher (update channel)

This repository holds only the newest GTL build for the in-app updater:

- `GTL.exe` - the latest build (UI, renderers and everything else embedded).
- `latest.json` - `{ "version", "sha256", "notes", "date" }`.

GTL checks `latest.json` on start, and when a newer version is listed it downloads `GTL.exe`,
verifies its SHA-256, replaces itself and restarts. Settings stay in `%LOCALAPPDATA%\GTL`.
