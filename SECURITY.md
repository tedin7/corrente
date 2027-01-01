# Security Policy

## Reporting a Vulnerability

Please report security issues privately via GitHub Security Advisories:
<https://github.com/tedin7/corrente/security/advisories/new>.

Never include live Miniflux API keys or private feed URLs in public issues or pull requests.

## Security Model

- Zero `unsafe` and zero FFI.
- All HTTP traffic flows through Blood's `http.Client` service seam (allowing `http.Client.Stub` in offline tests).
- Query parameters are percent-encoded via `percent_encode`.
- Requires Blood's `http` package capabilities: `[.Clock, .Fs, .Net, .Process, .Random, .Scheduler]`.
