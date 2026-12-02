# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Deprecated
- This package is retired in favor of bright-sdk-downloader-rs. The repository
  is archived after this change.

## [2.0.0] - 2026-12-01

### Security
- BREAKING: `fetch_sdk` fails closed when the release config has no SHA-256 for
  the requested version. Use `allow_unverified` / `--allow-unverified` to
  override. Platforms without a published hash (`node`, `unity`) and pinned
  older versions need the override.
- The config SHA-256 applies to `last_version` only, not to pinned versions.

### Changed
- Bump `unzipper` to 0.12.5 and `prettier` to 3.9.4.

## [1.1.0] - 2026-10-20

### Changed
- Scope package under `@brightdata/bright-sdk-downloader` to prevent npm dependency confusion attacks
- Mark package as private to prevent accidental public registry publish

## [1.0.2] - 2026-10-12

### Fixed
- Verify SHA-256 checksum of downloaded SDK archives before extraction
- Delete downloaded archive and abort extraction on hash mismatch

## [1.0.1] - 2026-05-29

### Added
- Real-time progress bar with ETA during `fetch` (via progress-tracker-cli)
- Step-based progress: resolve (0→5%) → download (5→90%) → extract (90→100%)
- History-based ETA that improves accuracy on repeat runs
- Timing summary after download completes

### Changed
- `fetch_sdk()` accepts optional `on_step` callback for progress hooks

## [1.0.0] - 2026-05-29

### Added
- `resolve` command — resolve latest version and download URL for any platform
- `fetch` command — download and extract SDK archive (zip/tar.gz)
- `platforms` command — list all available platform keys
- HTTPS-only downloads with `follow-redirects`
- Zip Slip and symlink escape protection in custom unzip
- Unix file mode preservation from zip central directory
- Timeout on all HTTP requests (10s API, 60s downloads)
- Pre-built binaries: linux-x64, macos-x64, macos-arm64, win-x64
- ESLint + Prettier with pre-commit hooks (husky + lint-staged)
- GitHub Actions workflows (lint, test, e2e, release)
- Dependabot for npm and GitHub Actions updates
- E2E tests against live BrightSDK API
- README with CLI usage examples and badges
