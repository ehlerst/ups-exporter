# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.0] - 2026-12-25

### Added
- GitHub Pages documentation site in `docs/` (`index.html`, `styles.css`, `sitemap.xml`, `robots.txt`, `.nojekyll`) with OpenGraph, JSON-LD, and Google SEO metadata ([#2](https://github.com/ehlerst/ups-exporter/pull/2)).
- `documentation`, `keywords`, and `categories` metadata in `Cargo.toml` for crates.io discoverability ([#2](https://github.com/ehlerst/ups-exporter/pull/2)).
- `CHANGELOG.md` and automated GitHub release notes generation.
- Added `[profile.release]` (`opt-level = "z"`, `lto = true`, `codegen-units = 1`, `strip = true`, `trim-paths = "all"`) in `Cargo.toml`.

### Changed
- **MSRV & Toolchain:** Updated to Rust `1.101.0` across `rust-toolchain.toml`, `Cargo.toml` (`rust-version`), and `.github/workflows/release.yml`.
- **Rust 1.101.0 Optimizations:** Added per-function `#[optimize(speed)]` / `#[optimize(size)]` attributes on hot vs. cold paths.
- **CI:** Updated `actions/checkout` (`v6` → `v7.0.1`), `actions/upload-artifact` (`v6` → `v7.0.2`), and `dtolnay/rust-toolchain` (`v1`).
- **Default label:** Replaced host-specific `gamer` / `da-core` default `-ups-label` and LAN IP examples with generic `default` and `localhost` values ([#2](https://github.com/ehlerst/ups-exporter/pull/2)).

## [1.2.0] - 2026-12-19

### Added
- Pinned Rust toolchain to `1.100.1` via `rust-toolchain.toml`, `Cargo.toml` (`rust-version`), and `.github/workflows/release.yml` ([#1](https://github.com/ehlerst/ups-exporter/pull/1)).
- Added `crates-io` publish job and required `Cargo.toml` metadata (`license`, `description`, `repository`).

### Changed
- **MSRV & Edition:** Updated to Rust `1.100.1` and Rust Edition `2024` ([#1](https://github.com/ehlerst/ups-exporter/pull/1)).
- Updated dependencies: `ureq` (`2.9.7` → `3.6.0`), `serde` (`1.0` → `1.0.230`), `serde_json` (`1.0` → `1.0.157`), and refreshed `Cargo.lock` ([#1](https://github.com/ehlerst/ups-exporter/pull/1)).
- Migrated OTLP HTTP POST client call to the `ureq` 3.x API ([#1](https://github.com/ehlerst/ups-exporter/pull/1)).

## [1.1.0] - 2026-06-11

### Added
- Native `TcpStream` NUT (`upsd`) protocol client replacing external `upsc` subprocess calls, with 5-second connect/read/write timeouts.
- Unit tests for Prometheus metrics calculations, mock TCP integration test for the NUT client, and CI test job.
- Grafana dashboard (`grafana/ups-exporter-dashboard.json`) including Total Cost (Span) panel and README dashboard section.

### Fixed
- Allow `0%` load values in active power and cost calculations without skipping metrics.

### Changed
- Upgraded GitHub Actions workflow dependencies to Node 24 native versions.

## [1.0.2] - 2026-06-11

### Added
- NUT (`upsd`) installation and configuration instructions in `README.md`.

## [1.0.1] - 2026-06-11

### Changed
- Updated `README.md` with measured Raspberry Pi Zero resource usage (~1.0 MB RSS, <0.2% CPU, ~600 KiB static binary).

## [1.0.0] - 2026-06-11

### Added
- Initial Rust implementation of `ups-exporter` with Prometheus `/metrics` endpoint and OTLP HTTP JSON push.
- Active power and hourly/daily/yearly electricity cost forecasting metrics.
- Systemd service unit, `/etc/default/ups-exporter` template, and `Makefile`.
- Multi-architecture release build matrix (`x86_64`, `arm`, `armv7`, `aarch64` GNU and MUSL targets).

[Unreleased]: https://github.com/ehlerst/ups-exporter/compare/v1.3.0...HEAD
[1.3.0]: https://github.com/ehlerst/ups-exporter/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/ehlerst/ups-exporter/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/ehlerst/ups-exporter/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/ehlerst/ups-exporter/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/ehlerst/ups-exporter/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/ehlerst/ups-exporter/releases/tag/v1.0.0
