# Identity Graph Scanner Wiki

Welcome to the **Identity Graph Scanner** documentation.

This tool is an asynchronous Python username scanner that fetches a live site manifest (from the upstream Sherlock project), probes candidate profile URLs with per-domain rate limiting, scores each response using HTML/metadata signals, and stores historical snapshots in SQLite to track changes over time.

## Wiki Pages
- [[Installation-and-Usage]] — Setup, running via CLI or Spyder/IPython, and reading output
- [[How-Scoring-Works]] — Signal weights, confidence tiers, and soft-404 filtering
- [[Database-and-Diffing]] — SQLite schema, `scan_id` snapshots, and diff logic
- [[Troubleshooting]] — Common errors (`RuntimeError`, `OperationalError`, `AttributeError`) and fixes

## Scope & Responsible Use
- Only probes **publicly reachable** profile URLs.
- Does not bypass logins, private profiles, or paywalls.
- Respect platform terms of service, rate limits, and local privacy laws.