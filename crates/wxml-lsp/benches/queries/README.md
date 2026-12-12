# wxml-lsp/benches/queries

## Overview
Criterion benchmark suite measuring warm and cold LSP query latencies (`tag`, `class`, `type`, and `first_query`) over `tests/fixtures/bench-queries` via an in-process `UnixStream` server session.

## Interface
- `main::main`, `main::install_root` [main.rs:main]
- `groups::tag`, `groups::class`, `groups::r#type`, `groups::first_query` [groups.rs:tag]
- `scenario::Fixture` (`load`, `page_uri`, `class_mixed_offset`, `print_scale`, `type_cases`, `tag_cases`, `class_cases`), `scenario::Case` (`run`, `verify`, `check`) [scenario.rs:Fixture, scenario.rs:Case]
- `session::Session` (`start`, `open`, `request`, `notify`, `call`, `shutdown`), `uri_for`, `position_params` [session.rs:Session]

## Invariants
- When `backend_from_install` fails and `WXML_REQUIRE_REAL_ENGINE != "1"`, `query/type/*` and `first-query/type` are skipped; `WXML_REQUIRE_REAL_ENGINE == "1"` asserts an installed typings layout [main.rs:WXML_REQUIRE_REAL_ENGINE].
- `Fixture::class_cases` requires `"hover"` to remain first for `first_query`; `groups::warm` and `groups::cold` run `Case::verify` as a correctness gate before benchmarking [scenario.rs:Fixture::class_cases, groups.rs:warm].
- `Session::start` sets `debounceMs = 0` and `60s` socket read timeout, asserting valid `Content-Length` frames and error-free JSON-RPC responses [session.rs:Session::start, session.rs:TIMEOUT, session.rs:Session::call].

## Side Effects
- Reads `WXML_BENCH_INSTALL_ROOT`, `HOME`, `WXML_REQUIRE_REAL_ENGINE`; reads `tests/fixtures/bench-queries` from disk; prints scale and benchmark summaries to stdout/stderr [main.rs:main, scenario.rs:Fixture::load].
- Spawns an OS thread running `wxml_lsp::run_with_host` over `UnixStream::pair()` per `Session` [session.rs:Session::start].

## Verification
- Run: `cargo test -p wxml-lsp`
