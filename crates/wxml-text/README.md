# wxml-text

## Overview
`wxml-lsp` 的文本坐标 crate，提供字节/UTF-16 `LineIndex` 和带类型的 `TextRange`/`SourceRange`/`FragmentRange`。

## Subdirectories & Boundaries
- `src`: [./src/README.md](./src/README.md) - 核心 `LineIndex`、`Position`、`TextRange`、`SourceRange` 和 `FragmentRange` 实现
- `benches`: [./benches/README.md](./benches/README.md) - 针对 `LineIndex` 构建、位置查找和偏移查找的 Criterion 基准测试
