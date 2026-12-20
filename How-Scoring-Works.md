# How Scoring Works

Instead of relying solely on HTTP `200 OK` status codes, `extract_signals()` combines multiple lightweight checks to rank candidates:

| Signal | Score Impact | Meaning |
|---|---|---|
| `reachable_200` | `+0.35` (base) | Endpoint responded without a `404`/`410` |
| `handle_in_body` | `+0.25` | The target username appears in the HTML body |
| `rel_me:N` | `+0.25` | Found `N` outbound `rel="me"` identity cross-links |
| `og_profile` | `+0.15` | Page declares OpenGraph `og:type` with `profile` |
| `soft_404_suspected` | `0.05` (override) | Short page (< 25 KB) containing missing-account phrasing |
| `waf_or_ratelimit` | `0.10` (override) | Returned HTTP `403`, `429`, or `503` |
| `status_<code>` | `× 0.5` | Non-200 HTTP response other than `403`/`404`/`410`/`429`/`503` |

Scores are capped at `1.00`.

## Known Limitations
- **Single-page apps (SPAs):** Some platforms return generic `200 OK` HTML shells with echoed usernames or default OpenGraph tags even when a profile does not exist. Treat `0.60–0.75` hits as *candidates to verify*, not guaranteed matches.
- **WAF / Rate limits:** Protected sites are flagged as `waf_or_ratelimit` (`0.10`) so they are not silently dropped.