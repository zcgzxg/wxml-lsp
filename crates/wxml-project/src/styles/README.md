# wxml-project/src/styles

## Overview
容错的 WXSS/CSS/SCSS 样式表扫描器与解析器，提取 class 选择器、嵌套 `&` 展开结果与 `@import` 说明符。

## Interface
- `pub fn parse_style_sheet(path: &ProjectPath, text: &str) -> StyleSheet` [parse.rs:parse_style_sheet]
- `pub(super) const fn is_class_name_byte(byte: u8) -> bool` [parse.rs:is_class_name_byte]

## Invariants
- `MAX_SELECTOR_EXPANSIONS = 8` 限制每个嵌套选择器展开后的选择器数；超出时设置 `truncated`，并以 `StyleIssueKind::Truncated` 将样式表标记为不完整 [parse.rs:MAX_SELECTOR_EXPANSIONS, parse.rs:expand_parent_references, parse.rs:expand_selector]。
- `is_class_name_byte` 允许 ASCII 字母数字、`'_'`、`'-'`，或 `>= 0x80` 的字节 [parse.rs:is_class_name_byte]。
- `push_class` 拒绝空 class 名或长度超过 `MAX_CLASS_NAME_BYTES` 的名称，并将样式表标记为不完整 [parse.rs:push_class]。
- `mark_incomplete` 仅在首次从 `complete == true` 转换时设置 `sheet.complete = false` 与 `sheet.reason` [parse.rs:mark_incomplete]。
- SCSS `//` 行注释仅在 `path.extension()` 等于 `'scss'`（ASCII 不区分大小写）且 `paren_depth == 0` 时生效 [parse.rs:is_scss, parse.rs:run]。
- 未终止的 `url(...)` 以 `StyleIssueKind::Malformed` 将样式表标记为不完整并中断扫描；未终止的字符串以 `StyleIssueKind::Malformed` 标记不完整并跳到下一个 `'\n'`；`';'` 将 `paren_depth` 重置为 `0` [parse.rs:run]。
- 动态 SCSS 构造（`#{...}`、`@extend`、`@include`、`@each`/`@for`/`@while`/`@if`/`@else`、`@mixin`/`@function`、带选择器的 `@at-root`、不支持的 `@` 规则）会将样式表标记为不完整，并产生 `StyleIssueKind::DynamicConstruct` [parse.rs:run, parse.rs:handle_at_statement, parse.rs:handle_at_block]。
- 分组 at-rule（`@media`、`@supports`、`@container`、`@layer`、`@scope`、`@starting-style`、`@document`、控制指令）压入 `Frame { selectors: None }` 以继承父选择器；非选择器 at-rule 压入 `skip: true` [parse.rs:handle_at_block, parse.rs:current_selectors]。
- `expand_parent_references` 与 `top_level_ampersands` 仅展开位于字符串、块注释、圆括号和方括号之外的 `'&'`；没有父选择器的 `'&'` 会将样式表标记为不完整 [parse.rs:expand_selector, parse.rs:expand_parent_references, parse.rs:top_level_ampersands]。
- `scan_selector_classes` 仅在 `paren_depth == 0` 且 `bracket_depth == 0` 时记录字面 `.class` 标记（`rename_safe: true`），跳过转义标识符（`\`）与 `#{...}`，并且仅对单 class 父选择器记录 `&suffix` 复合名（`rename_safe: false`） [parse.rs:scan_selector_classes, parse.rs:composite_names]。
- `push_import` 忽略去除空白后为空的说明符，或偏移量无法通过 `u32::try_from` / `SourceRange::from_bounds` 的说明符；将 `'sass:'` 归类为 `StyleImportKind::Builtin`，`resources::is_remote_specifier` 归类为 `StyleImportKind::Remote`，其余为 `StyleImportKind::Local` [parse.rs:push_import]。
- `parse_style_sheet` 记录 `sheet.bytes = text.len()` 与 `sheet.estimated_bytes = super::estimate_sheet_bytes(&parser.sheet)` [parse.rs:parse_style_sheet]。

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-project`
