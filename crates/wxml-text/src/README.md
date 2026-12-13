# wxml-text/src

## Overview
`wxml-text` 的核心文本坐标、字节偏移、UTF-16 LSP 位置和带类型范围原语。

## Interface
- `pub mod line_index`, `pub mod range`, `pub mod source_range` [lib.rs:line_index]
- `pub use line_index::{LineIndex, Position}` [lib.rs:LineIndex]
- `pub use range::{RangeError, TextRange}` [lib.rs:TextRange]
- `pub use source_range::{FragmentRange, SourceRange}` [lib.rs:SourceRange]
- `Position::new(line, character)`（字段为 `u32`） [line_index.rs:Position]
- `LineIndex::new(text)`, `text()`, `line_count()`, `position(offset)`, `offset(position)` [line_index.rs:LineIndex]
- `TextRange::new(start, end)`, `start()`, `end()`, `len()`, `is_empty()`, `contains(offset)` [range.rs:TextRange]
- `RangeError::start()`, `end()` [range.rs:RangeError]
- `SourceRange` 和 `FragmentRange`（`new`, `from_bounds`, `range`, `start`, `end`, `len`, `is_empty`, `contains`） [source_range.rs:SourceRange]

## Invariants
- `TextRange` 强制 `start <= end`（`start > end` 时返回 `RangeError`），避免 `len()` 下溢 [range.rs:TextRange::new]。
- `SourceRange::from_bounds` 和 `FragmentRange::from_bounds` 通过 `TextRange::new` 强制 `start <= end`，在类型层面区分原始源码范围与生成的片段范围 [source_range.rs:SourceRange::from_bounds]。
- `LineIndex` 持有不可变的 `Arc<str>` 快照；`line_starts` 始终以 `0` 开头，之后每个 `'\n'` 字节对应一项 `offset + 1` [line_index.rs:LineIndex::new]。
- `LineIndex::position` 在 `offset > text.len()`、`!text.is_char_boundary(offset)` 或行/字符溢出 `u32` 时返回 `None`；位于 `\r\n` 或 `\n` 内部的偏移被钳制到 `content_end` [line_index.rs:LineIndex::position]。
- `LineIndex::offset` 在行或字符越界，或落在 UTF-16 代理对中间时返回 `None` [line_index.rs:LineIndex::offset]。
- `LineIndex::content_end` 去掉行尾的 `\n` 和 `\r\n`，单独的 `\r` 仍视为普通内容 [line_index.rs:LineIndex::content_end]。

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-text`
