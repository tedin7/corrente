---
name: corrente
description: Pure-Blood Miniflux v1 REST API client built over Blood's `http.Client` service seam with typed std.Json models, starred-first deduplicated pagination, and 500-ID batched mark_read/mark_unread. Use when integrating or extending tedin7/corrente.
---

# corrente

Pure-Blood Miniflux v1 REST API client with zero `unsafe` and zero FFI.

## Install

```sh
blood pkg add github:tedin7/corrente@v0.1.0 --caps Clock,Fs,Net,Process,Random,Scheduler
```

Required grants when consuming `corrente` (because it depends on `http`):
- `Grant { source: .Blood, via: ["corrente", "http", "schedule"], caps: [.Clock] }`
- `Grant { source: .Blood, via: ["corrente", "http", "tls"], caps: [.Fs] }`
- `Grant { source: .Blood, via: ["corrente", "http", "tls.io"], caps: [.Fs, .Net] }`

## Quick API

Inspect signatures anytime with `blood map --sig`.

```blood
let mf = corrente.Client.new("http://127.0.0.1:8085", api_key)
let unread = mf.unread_entries(100, .None, "")?
mf.mark_read([unread[0].id])?
```

Exported methods in `corrente.blood`:
- `Client.new`, `Client.with_config`, `percent_encode`
- `entry`, `entries_page`, `unread_entries`, `feed_entries`, `search_entries`, `fetch_content`
- `set_entries_status`, `mark_read`, `mark_unread` (batched at 500 IDs), `toggle_bookmark`
- `categories`, `create_category`, `feeds`, `create_feed`, `update_feed`, `refresh_feed`

Models: `Error`, `Config`, `Category`, `Feed`, `Enclosure`, `Entry`, `EntriesResponse`.

## Verify

```sh
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

Use `http.Client.Live` in production and `http.Client.Stub` in offline tests.
