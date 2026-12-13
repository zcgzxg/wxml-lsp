# wxml-lsp/src/handlers

## Overview
`Server` 上的 LSP 请求与通知处理器：生命周期（`initialize`、`initialized`、`shutdown`、`exit`、`didSave`、`didChangeWatchedFiles`、`didChangeWorkspaceFolders`、`$/cancelRequest`）、诊断（`didOpen`、`didChange`、`didClose`、防抖/刷新、模板与脚本诊断）、hover/definition、本地样式/资源/documentLink，以及模式诊断。

## Interface
- `pub(crate) mod diagnostics`、`hover`、`lifecycle`、`mode_diagnostics`、`styles` [mod.rs:diagnostics]
- `Server::{on_request, on_notification, did_save, did_change_watched_files, did_change_workspace_folders}` [lifecycle.rs:Server::on_request]
- `Server::{did_open, did_change, did_close, apply_host_update, debounce_diagnostics, cancel_debounced_diagnostics, flush_due_diagnostics, schedule_diagnostics, schedule_script_diagnostics, diagnostics_done, script_diagnostics_done, refresh_style_diagnostics}`、`script_diagnostics_path` [diagnostics.rs:Server::did_open]
- `Server::{hover, definition, hover_done, definition_done, cancel_document_requests}` [hover.rs:Server::hover]
- `Server::{local_hover_response, local_definition_response, class_completion_value, resource_completion_value, document_link}` [styles.rs:Server::document_link]
- `mode_diagnostics::diagnostics` [mode_diagnostics.rs:diagnostics]
- 协议/清理辅助函数：`template_document`、`source_range_value`、`line_index_range_value`、`sanitized_reason`、`sanitized_message`、`markdown_escape`、`markdown_doc`、`log_safe_text`、`backend_available` [mod.rs:sanitized_message]

## Invariants
- `Lifecycle::Uninitialized` 拒绝除 `initialize` 之外的所有请求；`ShuttingDown` 以 `INVALID_REQUEST` 拒绝所有请求；`initialize_result` 强制 `positionEncoding: "utf-16"` 与增量同步（`change: 2`），并且除非 `client.document_changes` 为 true，否则省略 `renameProvider`/`codeActionProvider` [lifecycle.rs:Server::on_request, lifecycle.rs:initialize_result]。
- `source_range_value` 和 `line_index_range_value` 从不截断无效边界；`sanitized_reason`（200 字符）和 `sanitized_message`（512 字符）去除控制字符/双向文本字符并折叠空白 [mod.rs:source_range_value, mod.rs:sanitized_reason]。
- `script_diagnostics_path` 仅接受 `.ts`/`.mts`/`.cts`/`.js`/`.mjs`/`.cjs`；`debounced_diagnostics` 将跟踪的 URI 数上限设为 `MAX_DEBOUNCED_DIAGNOSTICS`；`failure_diagnostic` 从不暴露详细的 `BackendError` 文本 [diagnostics.rs:script_diagnostics_path, diagnostics.rs:debounce_diagnostics, diagnostics.rs:failure_diagnostic]。
- `definition_value` 和 `Targets::load` 强制 `MAX_QUERY_FILES` 和 `MAX_QUERY_INDEX_BYTES`；`hover_done`/`definition_done` 在被取消时返回 `REQUEST_CANCELLED`，在 epoch/stamp 过期时返回 `Value::Null` [hover.rs:definition_value, hover.rs:Server::definition_done, styles.rs:Targets::load]。
- `did_change_watched_files` 跳过已打开的工作区缓冲区，并在激活项目之前解析所有文件的归属；`did_change_workspace_folders` 仅在移除当前活动的 `workspace_root` 时才关闭/替换 [lifecycle.rs:Server::did_change_watched_files, lifecycle.rs:Server::did_change_workspace_folders]。

## Side Effects
- 修改 `Server` 状态（`lifecycle`、`workspace`、`inflight`、`semantic_pending`、`debounced_diagnostics`、`diagnostics_cancel`、`backend_diagnostics`、`script_diagnostics_*`、`host` 快照/根），并向 `self.dispatch` 提交 `Job` [lifecycle.rs:Server::initialize, diagnostics.rs:Server::did_open, hover.rs:Server::schedule_point]。
- 通过 `server.host.file_text` 读取目标文件，并经由 `crate::server::log` 向 stderr 记录已清理的诊断/事件 [hover.rs:definition_value, styles.rs:Targets::load, mod.rs:sanitized_reason]。

## Verification
- Run: `cargo test -p wxml-lsp`
