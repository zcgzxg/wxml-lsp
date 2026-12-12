# wxml-text/benches

## Overview
Criterion benchmarks for `LineIndex` construction and byte/UTF-16 position conversions.

## Interface
- `fn document(lines: usize) -> String` [line_index.rs:document]
- `fn bench_build(c: &mut Criterion)` (registers `"line_index/build"`) [line_index.rs:bench_build]
- `fn bench_position(c: &mut Criterion)` (registers `"line_index/position"`) [line_index.rs:bench_position]
- `fn bench_offset(c: &mut Criterion)` (registers `"line_index/offset"`) [line_index.rs:bench_offset]
- `criterion_group!(benches, ...)` / `criterion_main!(benches)` [line_index.rs:benches]

## Invariants
- Sampled byte offsets in `bench_position` are filtered with `text.is_char_boundary(offset)` before calling `index.position(offset)` [line_index.rs:bench_position].

## Side Effects
- Registers benchmark routines on `&mut Criterion` via `c.bench_function` and generates benchmark entry point via `criterion_main!(benches)` [line_index.rs:bench_build].

## Verification
- Run: `cargo test -p wxml-text`
