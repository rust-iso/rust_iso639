# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-06-25

### Added
- Optional `serde` support: `Serialize`/`Deserialize` for `LanguageCode`, behind
  the new `serde` feature. A value serializes to its canonical code string
  (preferring 639-3, then 639-2/T, 639-2/B, 639-1) and deserializes
  case-insensitively via the existing `from_code_*` lookups. Enable with
  `cargo add rust_iso639 -F serde`.
- `scripts/build-wasm.sh` and `scripts/publish.sh` for building the
  WebAssembly/npm package and releasing to crates.io + npm.
- `LICENSE` file (Apache-2.0).
- `rust-version` (MSRV) `1.85` and a `[lints.rust]` `unexpected_cfgs` check for
  the `direct_wasm` cfg.

### Changed
- The `#[wasm_bindgen]` code paths are now gated behind
  `all(direct_wasm, target_arch = "wasm32")` instead of plain
  `target_arch = "wasm32"`. By default the crate now exposes a plain Rust struct
  (with public fields) even on `wasm32`, so it can be used as a normal
  dependency in WebAssembly projects. Build the JS/npm bindings with
  `scripts/build-wasm.sh` (which sets `RUSTFLAGS="--cfg direct_wasm"`).
- Upgraded dependencies: `phf` `0.11` → `0.14`, `wasm-bindgen` `0.2.83` →
  `0.2.100`, `js-sys` `0.3.60` → `0.3.77`.

### Removed
- Dropped the unused `prettytable-rs` dependency (it was declared but never
  used; there is no CLI in this crate).
- Removed stray `untitled.txt` scratch files.
