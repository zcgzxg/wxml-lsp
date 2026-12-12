# wxml-text/src

## Overview
Core text coordinate, byte-offset, UTF-16 LSP position, and typed range primitives for `wxml-text`.

## Interface
- `pub mod line_index`, `pub mod range`, `pub mod source_range` [lib.rs:line_index]
- `pub use line_index::{LineIndex, Position}` [lib.rs:LineIndex]
- `pub use range::{RangeError, TextRange}` [lib.rs:TextRange]
- `pub use source_range::{FragmentRange, SourceRange}` [lib.rs:SourceRange]
- `Position::new(line, character)` (`u32` fields) [line_index.rs:Position]
- `LineIndex::new(text)`, `text()`, `line_count()`, `position(offset)`, `offset(position)` [line_index.rs:LineIndex]
- `TextRange::new(start, end)`, `start()`, `end()`, `len()`, `is_empty()`, `contains(offset)` [range.rs:TextRange]
- `RangeError::start()`, `end()` [range.rs:RangeError]
- `SourceRange` and `FragmentRange` (`new`, `from_bounds`, `range`, `start`, `end`, `len`, `is_empty`, `contains`) [source_range.rs:SourceRange]

## Invariants
- `TextRange` enforces `start <= end` (returning `RangeError` on `start > end`), preventing `len()` underflow [range.rs:TextRange::new].
- `SourceRange::from_bounds` and `FragmentRange::from_bounds` enforce `start <= end` via `TextRange::new`, keeping original source ranges and generated fragment ranges distinct at the type level [source_range.rs:SourceRange::from_bounds].
- `LineIndex` owns an immutable `Arc<str>` snapshot; `line_starts` always begins with `0` followed by `offset + 1` for every `'\n'` byte [line_index.rs:LineIndex::new].
- `LineIndex::position` returns `None` when `offset > text.len()`, `!text.is_char_boundary(offset)`, or line/character overflows `u32`, and clamps offsets inside `\r\n` or `\n` to `content_end` [line_index.rs:LineIndex::position].
- `LineIndex::offset` returns `None` when line or character is out of bounds or splits a UTF-16 surrogate pair [line_index.rs:LineIndex::offset].
- `LineIndex::content_end` strips trailing `\n` and `\r\n` while keeping lone `\r` as ordinary content [line_index.rs:LineIndex::content_end].

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-text`
