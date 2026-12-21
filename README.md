# curadesk-assets

Static datasets and assets for **Curadesk** (served via static CDN with Netlify `_headers` caching rules).

> **Public repository notice:** Only commit assets and datasets explicitly approved for public distribution. Never commit proprietary/licensed fonts (such as Apple SF Pro), patient data, clinic-specific inventory, secrets, or unvetted third-party datasets.

## Structure

```text
curadesk-assets/
├── index.html
├── _headers
├── manifest.json
├── medical/
│   ├── drugs/
│   │   ├── latest.json
│   │   ├── brands.json
│   │   └── generics.json
│   ├── terminology/
│   └── clinical-codes/
├── frontend/
│   ├── fonts/
│   ├── icons/
│   └── images/
└── website/
    ├── images/
    └── fonts/
```

## Delivery Architecture

- **Primary (Client):** IndexedDB + in-memory cache in the Curadesk web app, checking `/manifest.json` (`max-age=60`) for dataset version updates.
- **Static CDN:** Serves versioned public datasets, terminology, open-licensed fonts, icons, and images with CORS headers.
- **Fallback:** Curadesk FastAPI backend backed by PostgreSQL (`medicine_catalog` with `pg_trgm`) and Redis cache (`/api/v1/medicines/search`).
