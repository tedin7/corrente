# Roadmap — `corrente`

> Pure-Blood Miniflux v1 REST API client built over Blood's injectable http.Client service seam.

## What It Does Today

- Typed `std.Json`-derived Miniflux v1 structs for entries, feeds, categories, and enclosures.
- Core entries/feeds/categories endpoints including starred-first deduplicated `unread_entries` and 500-ID batched read/unread updates.
- 100% offline-testable via `http.Client.Stub` with zero `unsafe` and zero FFI.

**Capabilities & safety:** caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] via Blood's official http package (zero unsafe, zero FFI; offline tests use http.Client.Stub)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `corrente.blood` | Typed Miniflux v1 models (`Entry`, `Feed`, `Category`, `Enclosure`, `EntriesResponse`), `Client`, and endpoint wrappers. |
| `corrente_tests.blood` | Offline deterministic unit tests using `http.Client.Stub`. |

## How We're Expanding It

### OPML & Discovery Endpoints

- Add `export_opml`, `import_opml`, and feed discovery (`/v1/discover`).

### Admin & API Key Endpoints

- Wrap `/v1/me`, `/v1/users`, `/v1/api-keys`, and `/v1/feeds/{id}/icon` with typed models and stub tests.

### Pagination & Error Context

- Expose reusable query-builder tests for pagination/filters (`order`, `direction`, `published_after`, `starred`) and richer `Error.Status` message parsing.

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/corrente/issues) or start a thread in [Discussions](https://github.com/tedin7/corrente/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.
