# Database and Diffing

Every scan writes rows to a local SQLite database (`identity_graph.db`).

## Schema: `observations`
| Column | Type | Description |
|---|---|---|
| `id` | `INTEGER PRIMARY KEY AUTOINCREMENT` | Row identifier |
| `scan_id` | `TEXT` | Unique scan key (`<username>:<UTC timestamp>`) |
| `username` | `TEXT` | Target handle scanned |
| `site` | `TEXT` | Site name from the manifest |
| `url` | `TEXT` | Resolved profile URL |
| `confidence` | `REAL` | Computed score (`0.00–1.00`) |
| `signals` | `TEXT` | Comma-separated signal names |
| `body_sha256` | `TEXT` | First 16 hex chars of SHA-256 hash of response body |
| `seen_at` | `TEXT` | ISO-8601 UTC timestamp |

## Diff Logic
`diff_against_previous_scan()` compares only candidates with `confidence >= 0.40` against the most recent prior `scan_id` for that username:
- **New**: Present in the current scan, absent in the previous scan.
- **Missing**: Present in the previous scan, absent in the current scan.
- **Changed**: Present in both scans, with a different `body_sha256` digest.