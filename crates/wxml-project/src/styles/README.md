# wxml-project/src/styles

## Overview
Fault-tolerant WXSS/CSS/SCSS stylesheet scanner and parser extracting class selectors, nested `&` expansions, and `@import` specifiers.

## Interface
- `pub fn parse_style_sheet(path: &ProjectPath, text: &str) -> StyleSheet` [parse.rs:parse_style_sheet]
- `pub(super) const fn is_class_name_byte(byte: u8) -> bool` [parse.rs:is_class_name_byte]

## Invariants
- `MAX_SELECTOR_EXPANSIONS = 8` bounds expanded selectors per nested selector; exceeding it sets `truncated` and marks the sheet incomplete with `StyleIssueKind::Truncated` [parse.rs:MAX_SELECTOR_EXPANSIONS, parse.rs:expand_parent_references, parse.rs:expand_selector].
- `is_class_name_byte` allows ASCII alphanumeric, `'_'`, `'-'`, or bytes `>= 0x80` [parse.rs:is_class_name_byte].
- `push_class` rejects empty class names or names longer than `MAX_CLASS_NAME_BYTES` and marks the sheet incomplete [parse.rs:push_class].
- `mark_incomplete` sets `sheet.complete = false` and `sheet.reason` only on the first transition from `complete == true` [parse.rs:mark_incomplete].
- SCSS `//` line comments are active only when `path.extension()` equals `'scss'` (ASCII case-insensitive) and `paren_depth == 0` [parse.rs:is_scss, parse.rs:run].
- Unterminated `url(...)` marks the sheet incomplete with `StyleIssueKind::Malformed` and breaks out of scanning; unterminated strings mark incomplete with `StyleIssueKind::Malformed` and skip to the next `'\n'`; `';'` resets `paren_depth` to `0` [parse.rs:run].
- Dynamic SCSS constructs (`#{...}`, `@extend`, `@include`, `@each`/`@for`/`@while`/`@if`/`@else`, `@mixin`/`@function`, `@at-root` with selectors, unsupported `@`-rules) mark the sheet incomplete and emit `StyleIssueKind::DynamicConstruct` [parse.rs:run, parse.rs:handle_at_statement, parse.rs:handle_at_block].
- Grouping at-rules (`@media`, `@supports`, `@container`, `@layer`, `@scope`, `@starting-style`, `@document`, control directives) push `Frame { selectors: None }` to inherit parent selectors; non-selector at-rules push `skip: true` [parse.rs:handle_at_block, parse.rs:current_selectors].
- `expand_parent_references` and `top_level_ampersands` only expand `'&'` outside strings, block comments, parentheses, and brackets; `'&'` without a parent selector marks the sheet incomplete [parse.rs:expand_selector, parse.rs:expand_parent_references, parse.rs:top_level_ampersands].
- `scan_selector_classes` only records literal `.class` tokens (`rename_safe: true`) at `paren_depth == 0` and `bracket_depth == 0`, skipping escaped identifiers (`\`) and `#{...}`, and records `&suffix` composites (`rename_safe: false`) only for single-class parents [parse.rs:scan_selector_classes, parse.rs:composite_names].
- `push_import` ignores empty trimmed specifiers or offsets failing `u32::try_from` / `SourceRange::from_bounds`, and classifies `'sass:'` as `StyleImportKind::Builtin`, `resources::is_remote_specifier` as `StyleImportKind::Remote`, otherwise `StyleImportKind::Local` [parse.rs:push_import].
- `parse_style_sheet` records `sheet.bytes = text.len()` and `sheet.estimated_bytes = super::estimate_sheet_bytes(&parser.sheet)` [parse.rs:parse_style_sheet].

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-project`
