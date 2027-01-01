# corrente

[![BloodPkg](https://bloodpkg.org/badge/tedin7/corrente.svg)](https://bloodpkg.org/pkg/tedin7/corrente/)

[![CI](https://github.com/tedin7/corrente/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/corrente/actions/workflows/ci.yml) &nbsp; [Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [llms.txt](llms.txt)

Pure-Blood Miniflux v1 REST API client built over Blood's `http.Client` service seam.

An independent project, not part of Blood. Built with AI assistance.

## Features

- Typed Miniflux v1 models (`Entry`, `Feed`, `Category`, `Enclosure`, `EntriesResponse`) derived with `std.Json`.
- Full paginated `unread_entries` (starred-first, deduplicated, optional feed exclusion), `entry`, `feed_entries`, `search_entries`, `fetch_content`, batched `mark_read` / `mark_unread` (500 IDs per request), `toggle_bookmark`, `categories`, `create_category`, `feeds`, `create_feed`, `update_feed`, and `refresh_feed`.
- Zero `unsafe`, zero FFI; uses Blood's `http.Client` service so callers can plug in `http.Client.Live` in production and `http.Client.Stub` in offline tests.

## Capabilities and Grants

Depends on Blood's official `http` package:

- `caps`: `[.Clock, .Fs, .Net, .Process, .Random, .Scheduler]`
- `grants`:
  - `Grant { source: .Blood, via: ["corrente", "http", "schedule"], caps: [.Clock] }` (or direct `http` grants when your package also depends on `http`)
  - `Grant { source: .Blood, via: ["corrente", "http", "tls"], caps: [.Fs] }`
  - `Grant { source: .Blood, via: ["corrente", "http", "tls.io"], caps: [.Fs, .Net] }`

## Installation

```sh
blood pkg add github:tedin7/corrente@v0.1.0 --caps Clock,Fs,Net,Process,Random,Scheduler
```

## Quickstart

```blood
let mf = corrente.Client.new("http://127.0.0.1:8085", api_key)
let unread = mf.unread_entries(100, .None, "")?
mf.mark_read([unread[0].id])?
```

## Limits

- Covers the core Miniflux v1 entries, feeds, and categories endpoints; does not yet wrap user administration, OPML import/export, or API key management endpoints.

## License

MIT
