# wxml-lsp/src/semantics

## Overview
Template-wide semantic analysis, cross-file reference/rename/code-action resolution, edit planning, semantic tokens, inlay hints, signature help, code lens, workspace symbols, and event diagnostics/definitions.

## Interface
- `pub(crate) mod edit_plan`, `event_definition`, `event_diagnostics`, `facts`, `handlers`, `hints`, `position`, `target`, `tokens`, `tsconfig_paths` [mod.rs:edit_plan]
- `SemanticToolsConfig` (`inlay_hints`, `code_lens`) [mod.rs:SemanticToolsConfig]
- `Server::{prepare_rename, references, rename, symbols_done, code_action, semantic_tokens_full, workspace_symbol, inlay_hint, signature_help, code_lens, execute_command}` [handlers.rs:Server::prepare_rename, handlers.rs:Server::execute_command]
- `ViewFacts`, `view_facts`, `view_facts_for_file`, `project_views`, `collect_includes`, `ImportCache`, `TemplateIndex`, `QueryDoc`, `LoopInfo`, `scan_expression` [facts.rs:view_facts]
- `Target`, `Tokens`, `SymbolToken`, `TokenStyle`, `target_at`, `collect_data_refs`, `collect_event_refs`, `collect_class_refs`, `collect_template_refs`, `collect_property_refs`, `collect_loop_refs` [target.rs:target_at]
- `EditPlan`, `EditRule`, `PlanError`, `is_identifier` [edit_plan.rs:EditPlan]
- `Utf16Cursor`, `tokens::{legend, semantic_tokens}`, `TsconfigPaths` [position.rs:Utf16Cursor, tokens.rs:semantic_tokens, tsconfig_paths.rs:TsconfigPaths]
- `event_definition::{event_handler_sites, analyze}`, `event_diagnostics::diagnostics`, `hints::{workspace_symbols, inlay_hints, signature_help, code_lens}` [event_diagnostics.rs:diagnostics, hints.rs:workspace_symbols]

## Invariants
- `EditPlan` requires same-project targets, rejects `.d.ts`/`.d.mts`/`.d.cts` and excluded directories, validates replacements against `EditRule`, checks `expected` text, and forbids overlapping or duplicate zero-width edits [edit_plan.rs:EditPlan::add, edit_plan.rs:EditPlan::document_changes].
- `handlers` requires `view.source_complete` and unchanged FNV-1a file fingerprints for script-backed `References`/`Rename`; `node_rename_plan` and `local_rename_plan` require `complete == true` and reject cross-view script references or conflicting names [handlers.rs:snapshot_files, handlers.rs:Server::symbols_done, handlers.rs:node_rename_plan].
- `facts` caps `ImportCache` at `MAX_IMPORT_DOCS` (64) and `collect_includes` at `MAX_INCLUDED_DOCS` (32), and rejects truncated `SyntaxTree`s [facts.rs:ImportCache::load, facts.rs:parse_doc, facts.rs:collect_includes].
- `event_diagnostics` emits missing-handler errors only when `analysis.dropped == 0 && analysis.view.source_complete` [event_diagnostics.rs:diagnostics].
- `semantic_tokens` skips overlapping, multiline, or zero-length tokens; `Utf16Cursor::position` requires non-decreasing char-boundary offsets [tokens.rs:encode, position.rs:Utf16Cursor::position].

## Side Effects
- `Server::schedule_symbol_query` mutates `self.inflight` / `self.semantic_pending` and submits `JobKind::Symbols` to `self.dispatch` [handlers.rs:Server::schedule_symbol_query].
- `facts`, `edit_plan`, and `hints::workspace_symbols` query `server.host` (`file_id_in`, `file_text`, `view_for_file`, `activate_project`) and log via `crate::server::log` [facts.rs:view_facts_from, edit_plan.rs:ClosedTarget::load, hints.rs:workspace_symbols].

## Verification
- Run: `cargo test -p wxml-lsp`
