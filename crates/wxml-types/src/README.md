# wxml-types/src

## Overview
`wxml-types` 的共享类型后端契约、项目/请求/符号的传输类型、模板语义分析和 WXS 静态摘要。

## Interface
- `pub mod backend`, `check`, `context`, `contract`, `document_symbols`, `mock`, `status`, `symbols`, `template`, `template_semantics`, `wxs` [lib.rs:backend]
- `pub use wxml_text::SourceRange` [lib.rs:SourceRange]
- `Backend` trait（`epoch`, `hover`, `diagnostics`, `script_diagnostics`, `definition`, `completion`, `symbols`, `document_symbols`, `invalidate`, `capabilities`）、`BackendCapabilities`、`BackendError`、`HoverRequest`/`HoverResult`、`DiagnosticsRequest`/`DiagnosticsResult`、`DefinitionRequest`/`DefinitionResult`、`CompletionRequest`/`CompletionResult`（`MAX_COMPLETION_ITEMS = 256`） [backend.rs:Backend]
- `CapabilityStatus`（`Supported`, `Partial`, `Unsupported`, `Disabled`, `Unavailable`, `Unknown`；`is_supported`, `reason`） [status.rs:CapabilityStatus]
- `ProjectId`, `BackendId`, `FileId`（`new`, `project`, `path`, `as_str`）, `FileIdError`, `SourceRevision`, `SnapshotId`, `ViewRevision`, `ClientVersion`, `ProjectRevision`, `BackendEpoch` [contract.rs:FileId]
- `SourceSnapshot`（`new`, `from_index`, `source_range`）和 `RequestContext`（`new`, `project_revision`, `view_revision`, `backend_epoch`, `source`, `file`） [context.rs:SourceSnapshot, context.rs:RequestContext]
- `SymbolQuery`, `SymbolRequest`, `SymbolResult`（`MAX_SYMBOL_ENTRIES = 4096`）, `SymbolToken`, `SymbolReference`, `SymbolOccurrence`, `HandlerInsertion`, `SymbolField` [symbols.rs:SymbolRequest]
- `DocumentSymbolsRequest`, `DocumentSymbolsResult`（`MAX_DOCUMENT_SYMBOLS = 256`, `MAX_DOCUMENT_SYMBOL_DEPTH = 32`, `MAX_DOCUMENT_SYMBOL_GAPS = 16`）, `DocumentSymbol`, `DocumentSymbolGap` [document_symbols.rs:DocumentSymbolsResult]
- `TemplateAnalyzer`（`MAX_FRAGMENTS = 2048`）, `analyze_template`, `loop_bindings_at`, `TemplateAnalysis`, `CheckFragment`, `ComponentUsage`, `EventHandler`, `GuardChain`, `LocalBinding`, `UnsupportedFeature` [template.rs:TemplateAnalyzer, check.rs:TemplateAnalysis]
- `analyze_template_semantics`, `resolve_static_specifier`, `wxs_body_range`, `summarize_wxs_block`, `TemplateSemantics`, `TemplateDefinition`, `TemplateCall`, `StaticImport`, `WxsBlock`, `StaticIssue` [template_semantics.rs:analyze_template_semantics]
- `summarize_wxs`, `WxsSummary`, `WxsMember`, `WxsMemberKind`, `WxsRequire` [wxs.rs:summarize_wxs]
- `MockBackend`, `BackendCall` [mock.rs:MockBackend]

## Invariants
- `RequestContext::new` 强制 `project_revision.project() == source.file().project()`，不一致时返回 `ContextError::ProjectMismatch` [context.rs:RequestContext::new]。
- `SourceSnapshot::source_range` 拒绝任何 `end > text.len()`，或 `start`/`end` 不在 UTF-8 字符边界上的 `TextRange`，且不做钳制 [context.rs:SourceSnapshot::source_range]。
- `FileId::new` 将 `'\\'` 规范化为 `'/'`，去掉开头的 `'./'`，格式化为 `"{project}:{path}"`，并拒绝空路径、NUL 字节、绝对路径、空组件、`'.'` 和 `'..'` [contract.rs:FileId::new]。
- `CapabilityStatus::is_supported` 仅对 `CapabilityStatus::Supported` 返回 `true`；只有当 `status` 为 `Supported` 时，空的诊断/位置/条目才表示已检查且无问题 [status.rs:CapabilityStatus::is_supported, backend.rs:DiagnosticsResult]。
- `Backend` 是 `Send + Sync` 且同步/阻塞的；带缓存的实现必须覆写 `invalidate`，使缓存的分析结果不可达并推进 `epoch`，且不重置失败退避计数器 [backend.rs:Backend]。
- `TemplateAnalyzer` 将片段数量限制为 `MAX_FRAGMENTS`（2048），按 `(wxml_range.start(), wxml_range.end())` 对片段排序并分配 ID `f0`, `f1`, ...，按源码顺序跟踪 `wx:for` 和 `wx:if`/`wx:elif`/`wx:else` 作用域，并跳过 `<wxs>`、`<template>`、`<import>` 和 `<include>` 内部的遍历 [template.rs:MAX_FRAGMENTS, template.rs:Engine::finish, template.rs:Engine::analyze_element]。
- `analyze_template_semantics` 对重复的 `<template name=...>` 采用先定义者优先，从 `TemplateDefinition::data_uses` 中剔除已声明的 WXS 模块名；`resolve_static_specifier` 拒绝空路径、绝对路径、URL 和逃出根目录的路径 [template_semantics.rs:TemplateSemantics::definition, template_semantics.rs:Engine::finish, template_semantics.rs:resolve_static_specifier]。
- `summarize_wxs` 执行只读静态扫描，在 `WxsSummary::member` 中优先选取导出成员，并在 `WxsSummary::dynamic` 中记录第一个动态/无法证明的形式 [wxs.rs:summarize_wxs, wxs.rs:WxsSummary::member, wxs.rs:Parser::mark_dynamic]。
- `MockBackend` 通过 `PoisonError::into_inner` 从 `Mutex` 中毒中恢复，并在返回任何注入的错误之前记录每次调用 [mock.rs:MockBackend::lock, mock.rs:MockBackend::hover]。

## Side Effects
- `MockBackend` 修改其内存中的 `Mutex<MockState>`（`calls` 日志以及预设/错误字段）；没有 I/O 或外部副作用 [mock.rs:MockBackend::hover]。

## Verification
- Run: `cargo test -p wxml-types`
