# wxml-lsp/src/semantics

## Overview
模板级语义分析、跨文件引用/重命名/代码操作解析、编辑计划（edit planning）、语义 token、内联提示（inlay hints）、签名帮助（signature help）、代码镜头（code lens）、工作区符号，以及事件诊断/定义。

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
- `EditPlan` 要求目标属于同一项目，拒绝 `.d.ts`/`.d.mts`/`.d.cts` 与排除目录，依据 `EditRule` 校验替换内容、检查 `expected` 文本，并禁止重叠或重复的零宽度编辑 [edit_plan.rs:EditPlan::add, edit_plan.rs:EditPlan::document_changes]。
- `handlers` 对脚本支持的 `References`/`Rename` 要求 `view.source_complete` 且 FNV-1a 文件指纹未变化；`node_rename_plan` 与 `local_rename_plan` 要求 `complete == true`，并拒绝跨视图脚本引用或冲突名称 [handlers.rs:snapshot_files, handlers.rs:Server::symbols_done, handlers.rs:node_rename_plan]。
- `facts` 将 `ImportCache` 上限设为 `MAX_IMPORT_DOCS` (64)，将 `collect_includes` 上限设为 `MAX_INCLUDED_DOCS` (32)，并拒绝被截断的 `SyntaxTree` [facts.rs:ImportCache::load, facts.rs:parse_doc, facts.rs:collect_includes]。
- `event_diagnostics` 仅在 `analysis.dropped == 0 && analysis.view.source_complete` 时发出缺少处理函数的错误 [event_diagnostics.rs:diagnostics]。
- `semantic_tokens` 跳过重叠、多行或零长度的 token；`Utf16Cursor::position` 要求非递减的字符边界偏移量 [tokens.rs:encode, position.rs:Utf16Cursor::position]。

## Side Effects
- `Server::schedule_symbol_query` 修改 `self.inflight` / `self.semantic_pending` 并向 `self.dispatch` 提交 `JobKind::Symbols` [handlers.rs:Server::schedule_symbol_query]。
- `facts`、`edit_plan` 与 `hints::workspace_symbols` 查询 `server.host`（`file_id_in`、`file_text`、`view_for_file`、`activate_project`），并通过 `crate::server::log` 记录日志 [facts.rs:view_facts_from, edit_plan.rs:ClosedTarget::load, hints.rs:workspace_symbols]。

## Verification
- Run: `cargo test -p wxml-lsp`
