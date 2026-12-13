# wxml-lsp/src/backend_tsrs/query

## Overview
轻量的 `pub(crate)` 重新导出门面，向 `wxml-lsp` 的 `backend_tsrs` 适配层暴露 `wxml_backend_tsrs::query` 的 DTO（`completion`、`definition`、`diagnostics`、`document_symbol`、`hover`、`type_info`）。

## Interface
- `pub(crate) use wxml_backend_tsrs::query::{completion, definition, diagnostics, document_symbol, hover, type_info}` [mod.rs:16-18]

## Invariants
- 从不调用原生方法，也不直接发布 LSP 结果；每个结果都携带 `wxml_types::CapabilityStatus` [mod.rs:4-7]。

## Side Effects
- 无

## Verification
- Run: `cargo test -p wxml-lsp`
