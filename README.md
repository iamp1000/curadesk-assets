# curadesk-assets

Static datasets and assets for **Curadesk**, served free with unlimited bandwidth on **Cloudflare Pages** (`https://assets.cuuradesk.in`).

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
│   │   ├── brands/
│   │   │   ├── index.json
│   │   │   └── a.json .. z.json, other.json
│   │   ├── brands.json.gz
│   │   ├── generics.json
│   │   ├── indian_pharma_catalog.csv.gz
│   │   └── medicine_data_2.csv.gz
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

All files stay under Cloudflare Pages' **25 MiB per-file limit**.

| File | Rows / Items | Format | Size | Notes |
| --- | --- | --- | --- | --- |
| `latest.json` | — | JSON | < 2 KB | Metadata, counts, URLs, byte sizes, SHA-256 checksums |
| `brands/index.json` + `brands/{a..z,other}.json` | 249,751 | 27 JSON shards | 0.00–4.06 MB each | Prefix-sharded drug lookup (largest shard `a.json` = 4.06 MB raw) |
| `brands.json.gz` | 249,751 | gzipped columnar JSON | 7.02 MB | Compact `{ columns, count, rows }` (40.23 MB uncompressed) |
| `generics.json` | 11,796 | JSON array | 0.40 MB | Sorted unique active compositions |
| `indian_pharma_catalog.csv.gz` | 249,751 | gzipped CSV | 17.48 MB | Enriched Indian pharmaceutical catalog |
| `medicine_data_2.csv.gz` | 253,973 | gzipped CSV | 6.26 MB | Legacy medicine dataset (30.33 MB uncompressed) |

### `brands.json.gz` Column Order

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
- **Static CDN (Cloudflare Pages):** Unlimited free bandwidth on `assets.cuuradesk.in` with CORS and long-lived immutable cache headers.
- **Fallback:** Curadesk FastAPI backend backed by PostgreSQL (`medicine_catalog` with `pg_trgm`) and Redis query cache (`/api/v1/medicines/search`).
