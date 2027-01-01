# Agent Instructions

## Software Craft

Software is art. There is beauty and elegance in code.

## Working in `corrente`

- Keep zero `unsafe` and zero FFI; route all HTTP through Blood's `http.Client` service seam so offline tests run with `http.Client.Stub`.
- Keep `mark_read` / `mark_unread` chunking at 500 IDs per request and preserve deduplication in `unread_entries`.
- Before opening a PR, read `JOIN.md`, `docs/ROADMAP.md`, and `llms.txt`, and run:
  ```sh
  blood check --all-errors
  blood lint
  BLOOD_NO_VERDICT_CACHE=1 blood test
  ```
- Inspect exports with `blood map --sig`. Keep diffs minimal and never commit API keys.
