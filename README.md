# curadesk-assets

Static datasets and assets for **Curadesk** (served via static CDN with Netlify `_headers` caching rules).

> **Public repository notice:** Only commit assets and datasets explicitly approved for public distribution. Never commit proprietary/licensed fonts (such as Apple SF Pro), patient data, clinic-specific inventory, or secrets.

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
│   │   ├── generics.json
│   │   ├── indian_pharma_catalog.csv.gz
│   │   └── medicine_data_2.csv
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

## Drug Datasets (`medical/drugs/`)

| File | Rows / Items | Format | Size | Notes |
| --- | --- | --- | --- | --- |
| `latest.json` | — | JSON | < 2 KB | Metadata, counts, URLs, byte sizes, SHA-256 checksums |
| `brands.json` | 249,751 | JSON (columnar) | 40.23 MB | Compact `{ columns, count, rows }` generated from `indian_pharma_catalog.csv.gz` |
| `generics.json` | 11,796 | JSON array | 0.40 MB | Sorted unique active compositions |
| `indian_pharma_catalog.csv.gz` | 249,751 | gzipped CSV | 17.48 MB | Enriched Indian pharmaceutical catalog |
| `medicine_data_2.csv` | 253,973 | CSV | 30.58 MB | Legacy medicine dataset |

### `brands.json` Column Order

`["external_id", "name", "composition", "manufacturer", "price", "pack_size", "medicine_type", "dosage_form", "primary_strength", "therapeutic_class", "is_discontinued", "clinical_priority"]`

## Fonts

| Path | Size | Usage |
| --- | --- | --- |
| `website/fonts/dx-display-400_900-normal.woff2` | 88.0 KB | Marketing homepage display font |
| `website/fonts/dx-serif-400-normal.woff2` | 20.5 KB | Marketing homepage serif font |
| `website/fonts/dx-serif-400-italic.woff2` | 21.6 KB | Marketing homepage serif italic |
| `frontend/fonts/bricolage-500_800-normal.woff2` | 40.3 KB | App display font |
| `frontend/fonts/switzer-400-normal.woff2` | 16.3 KB | App body font (400) |
| `frontend/fonts/switzer-500-normal.woff2` | 19.1 KB | App body font (500) |
| `frontend/fonts/switzer-600-normal.woff2` | 19.2 KB | App body font (600) |

*(Proprietary Apple `SF-Pro-*.otf` files are intentionally excluded from this public repository.)*

## Delivery Architecture

- **Primary (Client):** IndexedDB + in-memory cache in the Curadesk web app, checking `/manifest.json` (`max-age=60`) and `/medical/drugs/latest.json` for dataset version/checksum updates.
- **Static CDN:** Serves versioned public datasets, terminology, open-licensed fonts, icons, and images with CORS headers.
- **Fallback:** Curadesk FastAPI backend backed by PostgreSQL (`medicine_catalog` with `pg_trgm`) and Redis query cache (`/api/v1/medicines/search`).
