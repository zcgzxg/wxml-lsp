# wxml-lsp/src/backend_tsrs/environment

## Overview
Test-seam fakes, pinned typings fixtures, and `TSRS_TYPINGS_ROOT` / `WXML_REQUIRE_REAL_ENGINE` environment-gate checks for `backend_tsrs`.

## Interface
- `TestViews`, `TestFactory`, `TestSession`, `Counts`, `TempDir`, `trusted_adapter`, `plan_with`, `hover_request`, `prepared_view`, `prepared_view_with_files`, `context`, `offset_of` [fakes.rs:TestFactory, fakes.rs:TestSession]
- `TYPINGS_ROOT` (`"/typings"`), `fake_assets(typings_root: &str) -> Arc<TypeAssets>` [fixtures.rs:fake_assets]
- Environment gate tests (`optional_real_*`, `optional_gate_*`, `required_gate_*`) [gate.rs:optional_real_adapter_hover_matches_legacy_without_assets]

## Invariants
- `TestSession::environment_degradation` returns `Some` only after `open_project`/`update_project`; `TestSession::type_query` always returns `Err(NativeError::Unsupported)` [fakes.rs:TestSession::environment_degradation, fakes.rs:TestSession::type_query].
- `fake_assets` builds a 20-file typings-only `TypeAssets` bundle for version `"5.3.1"` with sorted SHA-256 bundle digest [fixtures.rs:fake_assets].
- `required_engine` is true only when `WXML_REQUIRE_REAL_ENGINE` is `"1"` or `"true"`; `real_typings_root` normalizes `TSRS_TYPINGS_ROOT` to the parent of `miniprogram-api-typings`; `assert_pinned_assets` enforces 20 files / 2,522,752 bytes [gate.rs:required_engine, gate.rs:real_typings_root, gate.rs:assert_pinned_assets].

## Side Effects
- `TempDir::new` and `gate.rs` helpers create temporary directories and write `.json`/`.wxml`/`.ts`/`.js` fixture files on disk; `gate.rs` starts/shuts down `NativeSession`/`TsrsBackendAdapter` and logs to stderr [fakes.rs:TempDir::new, gate.rs:real_project, gate.rs:open_trusted_session].

## Verification
- Run: `cargo test -p wxml-lsp`
