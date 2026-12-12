# wxml-lsp/src/backend_tsrs/query

## Overview
Thin `pub(crate)` re-export facade exposing `wxml_backend_tsrs::query` DTOs (`completion`, `definition`, `diagnostics`, `document_symbol`, `hover`, `type_info`) to the `wxml-lsp` `backend_tsrs` adapter.

## Interface
- `pub(crate) use wxml_backend_tsrs::query::{completion, definition, diagnostics, document_symbol, hover, type_info}` [mod.rs:16-18]

## Invariants
- Never invokes native methods or publishes LSP results directly; every result carries `wxml_types::CapabilityStatus` [mod.rs:4-7].

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-lsp`
