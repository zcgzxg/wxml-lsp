# wxml-text/benches

## Overview
针对 `LineIndex` 构建以及字节/UTF-16 位置转换的 Criterion 基准测试。

## Interface
- `fn document(lines: usize) -> String` [line_index.rs:document]
- `fn bench_build(c: &mut Criterion)`（注册 `"line_index/build"`） [line_index.rs:bench_build]
- `fn bench_position(c: &mut Criterion)`（注册 `"line_index/position"`） [line_index.rs:bench_position]
- `fn bench_offset(c: &mut Criterion)`（注册 `"line_index/offset"`） [line_index.rs:bench_offset]
- `criterion_group!(benches, ...)` / `criterion_main!(benches)` [line_index.rs:benches]

## Invariants
- `bench_position` 中采样的字节偏移，在调用 `index.position(offset)` 之前先用 `text.is_char_boundary(offset)` 过滤 [line_index.rs:bench_position]。

## Side Effects
- 通过 `c.bench_function` 在 `&mut Criterion` 上注册基准例程，并通过 `criterion_main!(benches)` 生成基准入口点 [line_index.rs:bench_build]。

## Verification
- Run: `cargo test -p wxml-text`
