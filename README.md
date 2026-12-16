# Unraid templates by orohde

[Community Applications](https://ca.unraid.net) templates for:

| App | What it does | Image | Support |
|---|---|---|---|
| **[Ordnung!](https://github.com/orohde/Ordnung)** | Document archive on your existing folders: full-text search, OCR, inbox for scans, rules learnt from your folder structure, PDF editor, areas and accounts | `ghcr.io/orohde/ordnung` | [Issues](https://github.com/orohde/Ordnung/issues) |
| **[Augenblick!](https://github.com/orohde/Augenblick)** | Photo library on your existing folders: timeline, map, local face recognition, duplicates, memories, lossless rotating, phone upload into an inbox; changes are written into the photo files | `ghcr.io/orohde/augenblick` | [Issues](https://github.com/orohde/Augenblick/issues) |
| **[Wissen!](https://github.com/orohde/Wissen)** | Knowledge archive for documentation and manuals on your existing folders: Markdown pages and PDFs, full-text search with OCR, formatted editor, versions, Mermaid diagrams, REST API and MCP | `ghcr.io/orohde/wissen` | [Issues](https://github.com/orohde/Wissen/issues) |
| **[Funk!](https://github.com/orohde/Funk)** | MQTT listener for the smart home: topic tree, devices from Zigbee2MQTT, Frigate and Tasmota with a watch for offline, battery and silence, a live log you can rewind, sending with templates | `ghcr.io/orohde/funk` | [Issues](https://github.com/orohde/Funk/issues) |
| **[CutStock](https://cutstock.app)** | Cut optimisation for bars and panels with stock management, cut plans and labels | `ghcr.io/orohde/cutstock` | [Issues](https://github.com/orohde/CutStock/issues) |

## Install

Search for *Ordnung*, *Augenblick*, *Wissen*, *Funk* or *CutStock* in the **Apps** tab of your Unraid server.

Before the templates are listed there, you can add this repository by hand:
*Docker → Template repositories*, add `https://github.com/orohde/unraid-templates`, save,
then *Add Container* and pick the template.

### Ordnung!

| Field | Container | Notes |
|---|---|---|
| WebUI port | 8000 | default host port 8440 |
| Archive | `/archiv` | the share with your documents, e.g. `/mnt/user/Dokumente`; each top-level folder becomes an area |
| Data | `/data` | index, settings, accounts, trash; back it up |
| Inbox (scanner) | `/eingang/scanner` | optional; add it as an inbox in the settings |
| Administrator name / password | | only used for the first account |

The app runs as `nobody:users` (PUID 99, PGID 100), the owner Unraid uses for shares; empty folders created on install are handed over to it, existing ones are left alone.
Advanced settings: PUID/PGID/UMASK, API token, OCR on/off and languages, rescan interval, starter template.

### Augenblick!

| Field | Container | Notes |
|---|---|---|
| WebUI port | 8000 | default host port 8450 |
| Photos | `/fotos` | the share with your pictures, e.g. `/mnt/user/Fotos`; each top-level folder becomes an area |
| Data | `/data` | index, previews, accounts, settings, journal; back it up |
| Read-only | `AUGENBLICK_READONLY` | `true` by default: it only looks. Set `false` to let it write into the photos (back them up first) |

The app runs as `nobody:users` (PUID 99, PGID 100); `/data` is handed over to it, the photo folders are never re-owned.
Advanced settings: PUID/PGID/UMASK, rescan interval.

### Wissen!

| Field | Container | Notes |
|---|---|---|
| WebUI port | 8000 | default host port 8460 |
| Pages | `/wissen` | the share with your pages and PDFs, e.g. `/mnt/user/Wissen`; each top-level folder becomes an area |
| Data | `/data` | index, settings, accounts, versions; back it up |

The app runs as `nobody:users` (PUID 99, PGID 100); empty folders created on install are handed over to it, existing ones are left alone.
Advanced settings: PUID/PGID/UMASK.

### Funk!

| Field | Container | Notes |
|---|---|---|
| WebUI port | 8000 | default host port 8500 |
| Data | `/data` | stored messages, number history, brokers, accounts, settings; back it up |
| MQTT URL | `FUNK_MQTT_URL` | optional first broker, taken over once; afterwards *Settings → Broker* |

The app runs as `nobody:users` (PUID 99, PGID 100); `/data` is handed over to it.
Advanced settings: PUID/PGID/UMASK.

### CutStock

| Field | Container | Notes |
|---|---|---|
| WebUI port | 8000 | default host port 8420 |
| Data | `/data` | SQLite database and settings |

The web interface has no login. Keep it inside your network or put it behind a reverse proxy with authentication.

## Check the templates

```bash
python3 scripts/validate-template.py --check-urls ca_profile.xml templates/*.xml
```

`scripts/validate-template.py` comes from the [unraid-apps starter](https://github.com/unraid-apps/template) (MIT).

## License

The templates in this repository are MIT licensed. The apps have their own licenses:
Ordnung!, Augenblick!, Wissen! and Funk! are AGPL-3.0, CutStock has its own license (see its repository).
