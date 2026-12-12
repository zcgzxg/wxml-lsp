# wxml-types/src

## Overview
Shared type-backend contracts, project/request/symbol wire types, template semantic analysis, and WXS static summarization for `wxml-types`.

## Interface
- `pub mod backend`, `check`, `context`, `contract`, `document_symbols`, `mock`, `status`, `symbols`, `template`, `template_semantics`, `wxs` [lib.rs:backend]
- `pub use wxml_text::SourceRange` [lib.rs:SourceRange]
- `Backend` trait (`epoch`, `hover`, `diagnostics`, `script_diagnostics`, `definition`, `completion`, `symbols`, `document_symbols`, `invalidate`, `capabilities`), `BackendCapabilities`, `BackendError`, `HoverRequest`/`HoverResult`, `DiagnosticsRequest`/`DiagnosticsResult`, `DefinitionRequest`/`DefinitionResult`, `CompletionRequest`/`CompletionResult` (`MAX_COMPLETION_ITEMS = 256`) [backend.rs:Backend]
- `CapabilityStatus` (`Supported`, `Partial`, `Unsupported`, `Disabled`, `Unavailable`, `Unknown`; `is_supported`, `reason`) [status.rs:CapabilityStatus]
- `ProjectId`, `BackendId`, `FileId` (`new`, `project`, `path`, `as_str`), `FileIdError`, `SourceRevision`, `SnapshotId`, `ViewRevision`, `ClientVersion`, `ProjectRevision`, `BackendEpoch` [contract.rs:FileId]
- `SourceSnapshot` (`new`, `from_index`, `source_range`) and `RequestContext` (`new`, `project_revision`, `view_revision`, `backend_epoch`, `source`, `file`) [context.rs:SourceSnapshot, context.rs:RequestContext]
- `SymbolQuery`, `SymbolRequest`, `SymbolResult` (`MAX_SYMBOL_ENTRIES = 4096`), `SymbolToken`, `SymbolReference`, `SymbolOccurrence`, `HandlerInsertion`, `SymbolField` [symbols.rs:SymbolRequest]
- `DocumentSymbolsRequest`, `DocumentSymbolsResult` (`MAX_DOCUMENT_SYMBOLS = 256`, `MAX_DOCUMENT_SYMBOL_DEPTH = 32`, `MAX_DOCUMENT_SYMBOL_GAPS = 16`), `DocumentSymbol`, `DocumentSymbolGap` [document_symbols.rs:DocumentSymbolsResult]
- `TemplateAnalyzer` (`MAX_FRAGMENTS = 2048`), `analyze_template`, `loop_bindings_at`, `TemplateAnalysis`, `CheckFragment`, `ComponentUsage`, `EventHandler`, `GuardChain`, `LocalBinding`, `UnsupportedFeature` [template.rs:TemplateAnalyzer, check.rs:TemplateAnalysis]
- `analyze_template_semantics`, `resolve_static_specifier`, `wxs_body_range`, `summarize_wxs_block`, `TemplateSemantics`, `TemplateDefinition`, `TemplateCall`, `StaticImport`, `WxsBlock`, `StaticIssue` [template_semantics.rs:analyze_template_semantics]
- `summarize_wxs`, `WxsSummary`, `WxsMember`, `WxsMemberKind`, `WxsRequire` [wxs.rs:summarize_wxs]
- `MockBackend`, `BackendCall` [mock.rs:MockBackend]

## Invariants
- `RequestContext::new` enforces `project_revision.project() == source.file().project()`, returning `ContextError::ProjectMismatch` on mismatch [context.rs:RequestContext::new].
- `SourceSnapshot::source_range` rejects any `TextRange` where `end > text.len()` or `start`/`end` is not a UTF-8 char boundary without clamping [context.rs:SourceSnapshot::source_range].
- `FileId::new` normalizes `'\\'` to `'/'`, strips leading `'./'`, formats as `"{project}:{path}"`, and rejects empty paths, NUL bytes, absolute paths, empty components, `'.'`, and `'..'` [contract.rs:FileId::new].
- `CapabilityStatus::is_supported` returns `true` only for `CapabilityStatus::Supported`; empty diagnostics/locations/items only mean checked-clean when `status` is `Supported` [status.rs:CapabilityStatus::is_supported, backend.rs:DiagnosticsResult].
- `Backend` is `Send + Sync` and synchronous/blocking; caching implementations must override `invalidate` to make cached analyses unreachable and advance `epoch` without resetting failure backoff counters [backend.rs:Backend].
- `TemplateAnalyzer` caps fragments at `MAX_FRAGMENTS` (2048), sorts fragments by `(wxml_range.start(), wxml_range.end())` with IDs `f0`, `f1`, ..., tracks `wx:for` and `wx:if`/`wx:elif`/`wx:else` scopes in source order, and skips traversal inside `<wxs>`, `<template>`, `<import>`, and `<include>` [template.rs:MAX_FRAGMENTS, template.rs:Engine::finish, template.rs:Engine::analyze_element].
- `analyze_template_semantics` uses first-definition-wins for duplicate `<template name=...>`, strips declared WXS module names from `TemplateDefinition::data_uses`, and `resolve_static_specifier` rejects empty/absolute/URL/root-escaping paths [template_semantics.rs:TemplateSemantics::definition, template_semantics.rs:Engine::finish, template_semantics.rs:resolve_static_specifier].
- `summarize_wxs` performs a read-only static scan, prefers exported members in `WxsSummary::member`, and records the first dynamic/unproven form in `WxsSummary::dynamic` [wxs.rs:summarize_wxs, wxs.rs:WxsSummary::member, wxs.rs:Parser::mark_dynamic].
- `MockBackend` recovers from `Mutex` poisoning via `PoisonError::into_inner` and records every call before returning any injected error [mock.rs:MockBackend::lock, mock.rs:MockBackend::hover].

## Side Effects
- `MockBackend` mutates its in-memory `Mutex<MockState>` (`calls` log and preset/error fields); no I/O or external side effects [mock.rs:MockBackend::hover].

## Verification
- Run: `cargo test -p wxml-types`
