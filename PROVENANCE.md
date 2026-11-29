# Provenance: Louisiana 2025 Regular Session

This repo is the archive of one finished legislative session: **Louisiana 2025 Regular Session**
(OpenStates session id `2025`, 2025-04-14 to 2025-06-12). It holds only that session's folder:

    country:us/state:la/sessions/2025/

| | |
|---|---|
| Bills | 1,695 |
| Files | 4,247 |
| Bills with roll-call votes | 857 |
| OpenStates' count when copied | 1,695 (API 2026-11-28) |
| Source | windy-civi V1: [`windy-civi-pipelines-V1-archived/la-data-pipeline`](https://github.com/windy-civi-pipelines-V1-archived/la-data-pipeline) |
| Source commit | [`beef7a2eb9451b2d4733a494a3c68531fa0abdef`](https://github.com/windy-civi-pipelines-V1-archived/la-data-pipeline/tree/beef7a2eb9451b2d4733a494a3c68531fa0abdef) (2025-07-28T18:53:25+00:00) |
| Built on | 2026-11-29 |

**How it was built**

- The source commit above is the last scrape that held this session. Its `_data/la/` was formatted
  by Govbot's formatter (`actions/format/main.py`, govbot main at [`27ee8a42253c2d55c18ce97b36779dc29caac2fa`](https://github.com/chihacknight/govbot/tree/27ee8a42253c2d55c18ce97b36779dc29caac2fa)) into an empty repo.
- `backfill_logs.py` then replayed every scrape in the source repo (2 scrapes), so
  **`first_seen` = the date of the first scrape that had the item**.
- The V1 scrapes end in late July 2025, so nothing after that date is here.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
