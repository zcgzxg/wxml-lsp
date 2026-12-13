# wxml-backend-tsrs/src/query

## Overview
纯映射与状态分类层，将原始 `tsrs` 原生查询证据转换为 `wxml-types` / 后端结果（`CapabilityStatus`、诊断、hover、补全、定义、引用、符号、文档符号）。

## Interface
- `pub mod completion`, `definition`, `diagnostics`, `document_symbol`, `documentation`, `hover`, `references`, `symbol`, `type_info` [mod.rs:completion]
- `map_completions`, `map_completions_with`, `CompletionResult`, `CompletionEntry`, `CompletionGap`, `AutoImportContext`, `CompletionQueryOptions` [completion.rs:map_completions_with]
- `map_definition`, `DefinitionResult`, `DefinitionTarget` [definition.rs:map_definition]
- `map_diagnostics`, `map_diagnostics_for_file`, `DiagnosticsResult`, `NativeDiagnostic`, `DiagnosticSeverity`, `MAX_DIAGNOSTICS` (1,000) [diagnostics.rs:map_diagnostics_for_file]
- `map_documentation`, `DocumentationResult`, `JsDocTagInfo` [documentation.rs:map_documentation]
- `HoverEvidence` (`finalize_status`), `compose_hover_markdown`, `insert_declaration`, `HoverDeclaration`, `HoverSymbolFacts`, `HoverGap`, `MAX_HOVER_DECLARATIONS` (16) [hover.rs:HoverEvidence, hover.rs:compose_hover_markdown]
- `map_references`, `ReferencesResult`, `ReferenceGroup`, `MAX_REFERENCE_HANDLES` (1,000) [references.rs:map_references]
- `map_symbol`, `SymbolResult`, `SymbolInfo` [symbol.rs:map_symbol]
- `map_type_query`, `TypeResult`, `TypeInfo`, `TypeQuality` [type_info.rs:map_type_query]
- `map_document_symbols`, `DocumentSymbolResult` (`to_backend_result`), `DocumentSymbol`, `DocumentSymbolKind` [document_symbol.rs:map_document_symbols]

## Invariants
- 查询模块从不调用原生方法，也不直接发布 LSP 结果；每个结果都带有 `wxml_types::CapabilityStatus` [mod.rs:mod]。
- `map_completions_with` 将 `None` 映射为空的 `Partial`，将条目数上限设为 `MAX_COMPLETION_ITEMS`，丢弃 snippet `insertText`（为空或含 `'$'`），并因缺少文档/自动导入上下文而将非空列表标记为 `Partial` [completion.rs:map_completions_with]。
- `map_diagnostics_for_file` 将诊断数上限设为 `MAX_DIAGNOSTICS` (1,000)，按 `(file_identity, code, start, end, message)` 去重，以不含路径的原因排除 `FileOwner::Other` 条目，并丢弃行/列与 UTF-16 偏移同 `text` 不一致的诊断 [diagnostics.rs:map_diagnostics_impl, diagnostics.rs:map_diagnostics_for_file, diagnostics.rs:map_one]。
- `map_definition` 要求路径非空且 UTF-16/UTF-8 范围有效；`map_references` 将句柄数上限设为 `MAX_REFERENCE_HANDLES` (1,000)，并将非空分组标记为 `Partial` [definition.rs:valid_target, references.rs:map_references]。
- 当 `TypeQuality::Missing` 带有符号/声明证据时，`HoverEvidence::finalize_status` 添加 `HoverGap::Blocked`，从不在 `HoverGap::reason` 中暴露外部声明路径，且 `compose_hover_markdown` 渲染 `(ts fence, verbatim comment, @name tags)` [hover.rs:HoverEvidence::finalize_status, hover.rs:HoverGap::reason, hover.rs:compose_hover_markdown]。
- `map_document_symbols` 与 `to_backend_result` 强制 `MAX_DOCUMENT_SYMBOL_DEPTH`、`MAX_DOCUMENT_SYMBOLS`、`MAX_DOCUMENT_SYMBOL_GAPS`、范围包含关系以及精确的 UTF-16/UTF-8 往返；出现任何丢弃或缺口时降级为 `Partial` [document_symbol.rs:MappingState::map_node, document_symbol.rs:verified_range]。

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-backend-tsrs`
