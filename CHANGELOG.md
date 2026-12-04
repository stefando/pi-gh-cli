# Changelog

## [Unreleased]

### Changed

- Validated against Pi 1.8.0 (lockfile peers `@earendil-works/pi-coding-agent` and `@earendil-works/pi-tui` updated to 1.8.0). No code changes were needed: the extension does not use `getShellConfig()`, `SessionManager.open()`, or the OpenRouter image APIs that 1.8.0 changed.

## [0.4.0] - 2026-11-29

### Changed

- Updated Pi peer dependencies (`@earendil-works/pi-coding-agent`, `@earendil-works/pi-tui`) to 1.7.0 and `@types/node` to 26.6.11.
- Marked `gh_search` and `gh_auth_status` with `executionMode: "parallel"` and passed `blockedKind: "permission"` to `ctx.ui.confirm`.
- Propagated tool `execute` `AbortSignal` alongside `ctx.signal` to `gh` subprocesses.
- Modernized `renderCall`/`renderResult` to reuse `lastComponent`, render `keyHint`, and report `isError`, `durationMs`, and `fullOutputError`.

### Fixed

- Preserved truncated `gh` output with `fullOutputError` when the full-output temp file cannot be written, matching Pi 1.7.0 bash semantics.

## [0.3.1] - 2026-11-21

### Changed

- Updated the Pi peer dependencies to 1.6 and the latest TypeBox release.
- Added MCP-style tool annotations so read-only and destructive GitHub tools can be identified by Pi permission integrations.
