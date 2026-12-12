# crates

## Overview
Workspace crates for the native WXML language server, layered per ADR-0001: text coordinates (`wxml-text`), syntax/AST (`wxml-syntax`), shared type/template contracts (`wxml-types`), project discovery and style/script indexing (`wxml-project`), in-process `tsrs` backend (`wxml-backend-tsrs`), and LSP server/handlers (`wxml-lsp`).

## Subdirectories & Boundaries
- `wxml-text`: [./wxml-text/README.md](./wxml-text/README.md) - UTF-8 byte / UTF-16 `LineIndex` and typed `TextRange` / `SourceRange` / `FragmentRange` primitives
- `wxml-syntax`: [./wxml-syntax/README.md](./wxml-syntax/README.md) - WXML markup & mustache expression lexer/parser, typed AST, and `SourceMap`
- `wxml-types`: [./wxml-types/README.md](./wxml-types/README.md) - `Backend` trait, `CapabilityStatus`, `RequestContext`, `TemplateAnalyzer`, `TemplateSemantics`, `summarize_wxs`, and `MockBackend`
- `wxml-project`: [./wxml-project/README.md](./wxml-project/README.md) - Sandboxed `ProjectPath`/`Overlay`, `app.json`/`tsconfig.json` discovery, `SourceSet`, script/typing extraction, resource resolution, and `StyleIndex`
- `wxml-backend-tsrs`: [./wxml-backend-tsrs/README.md](./wxml-backend-tsrs/README.md) - Pinned `tsrs_api::Session` transport, read-only `VirtualFileSystem`, AST v9 decoder, `shadow` view builder, `script` analyzer, and `query` mappers
- `wxml-lsp`: [./wxml-lsp/README.md](./wxml-lsp/README.md) - LSP server binary/library, JSON-RPC transport, `Scheduler`, `Workspace`, `ProjectState`, handlers, completion, and cross-file semantics
