# Troubleshooting

### `RuntimeError: asyncio.run() cannot be called from a running event loop`
Occurs in Spyder, IPython, or Jupyter because an event loop is already active. The script falls back to `nest_asyncio` or a dedicated worker thread (`ThreadPoolExecutor`). Running from a standard terminal (`python scanner.py`) avoids this completely.

### `OperationalError: no such column: scan_id`
Occurs if an older `identity_graph.db` file exists without the `scan_id` column. Either delete `identity_graph.db` or keep the `PRAGMA table_info(observations)` auto-migration block in `init_db()`.

### `AttributeError: 'str' object has no attribute 'get'`
Upstream `data.json` includes metadata keys (e.g., `$schema`) whose values are strings rather than dictionaries. Ensure `site_items` filters with `isinstance(cfg, dict) and not site.startswith("$")`.

### Empty or Failed Manifest Fetch
If GitHub is unreachable or rate-limits raw requests, `manifest_resp.raise_for_status()` raises an HTTP error. Retry after a short wait or cache `data.json` locally.