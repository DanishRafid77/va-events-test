# VA events — test service

Static test data for the VA app's "Add an event" feature (D36). **All events, booths, speakers and documents here are fictional.**

Served with GitHub Pages. `codes/<CODE>.json` → `events/<id>/manifest.json` → files with SHA-256 checksums.

Demo events from the VA Events website (`AIROBO27`, `KLFIN27`, `PGSW27`, `KSIU27`) are exported with `va-events-web/web/scripts/export-static.mjs` (website layout: `codes/<CODE>.json` → `events/<id>/v<n>/manifest.json` → `files/`). Public events only.
