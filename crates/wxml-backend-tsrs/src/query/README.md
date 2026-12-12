# wxml-backend-tsrs/src/query

## Overview
Pure mapping and status-classification layer converting raw `tsrs` native query evidence into `wxml-types` / backend results (`CapabilityStatus`, diagnostics, hover, completion, definition, references, symbols, document symbols).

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
- Query modules never invoke native methods or publish LSP results directly; every result carries a `wxml_types::CapabilityStatus` [mod.rs:mod].
- `map_completions_with` maps `None` to empty `Partial`, caps entries at `MAX_COMPLETION_ITEMS`, drops snippet `insertText` (empty or containing `'$'`), and marks non-empty lists `Partial` due to missing documentation/auto-import context [completion.rs:map_completions_with].
- `map_diagnostics_for_file` caps diagnostics at `MAX_DIAGNOSTICS` (1,000), deduplicates by `(file_identity, code, start, end, message)`, excludes `FileOwner::Other` entries with a path-free reason, and drops diagnostics whose line/column vs UTF-16 offsets mismatch `text` [diagnostics.rs:map_diagnostics_impl, diagnostics.rs:map_diagnostics_for_file, diagnostics.rs:map_one].
- `map_definition` requires non-empty path and valid UTF-16/UTF-8 spans; `map_references` caps handles at `MAX_REFERENCE_HANDLES` (1,000) and marks non-empty groups `Partial` [definition.rs:valid_target, references.rs:map_references].
- `HoverEvidence::finalize_status` adds `HoverGap::Blocked` when `TypeQuality::Missing` has symbol/declaration evidence, never exposes external declaration paths in `HoverGap::reason`, and `compose_hover_markdown` renders `(ts fence, verbatim comment, @name tags)` [hover.rs:HoverEvidence::finalize_status, hover.rs:HoverGap::reason, hover.rs:compose_hover_markdown].
- `map_document_symbols` and `to_backend_result` enforce `MAX_DOCUMENT_SYMBOL_DEPTH`, `MAX_DOCUMENT_SYMBOLS`, `MAX_DOCUMENT_SYMBOL_GAPS`, range containment, and exact UTF-16/UTF-8 round-trips, downgrading to `Partial` on any drop or gap [document_symbol.rs:MappingState::map_node, document_symbol.rs:verified_range].

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-backend-tsrs`
