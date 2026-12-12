# wxml-lsp/src/handlers

## Overview
LSP request and notification handlers on `Server`: lifecycle (`initialize`, `initialized`, `shutdown`, `exit`, `didSave`, `didChangeWatchedFiles`, `didChangeWorkspaceFolders`, `$/cancelRequest`), diagnostics (`didOpen`, `didChange`, `didClose`, debounce/flush, template & script diagnostics), hover/definition, local style/resource/documentLink, and mode diagnostics.

## Interface
- `pub(crate) mod diagnostics`, `hover`, `lifecycle`, `mode_diagnostics`, `styles` [mod.rs:diagnostics]
- `Server::{on_request, on_notification, did_save, did_change_watched_files, did_change_workspace_folders}` [lifecycle.rs:Server::on_request]
- `Server::{did_open, did_change, did_close, apply_host_update, debounce_diagnostics, cancel_debounced_diagnostics, flush_due_diagnostics, schedule_diagnostics, schedule_script_diagnostics, diagnostics_done, script_diagnostics_done, refresh_style_diagnostics}`, `script_diagnostics_path` [diagnostics.rs:Server::did_open]
- `Server::{hover, definition, hover_done, definition_done, cancel_document_requests}` [hover.rs:Server::hover]
- `Server::{local_hover_response, local_definition_response, class_completion_value, resource_completion_value, document_link}` [styles.rs:Server::document_link]
- `mode_diagnostics::diagnostics` [mode_diagnostics.rs:diagnostics]
- Protocol/sanitization helpers: `template_document`, `source_range_value`, `line_index_range_value`, `sanitized_reason`, `sanitized_message`, `markdown_escape`, `markdown_doc`, `log_safe_text`, `backend_available` [mod.rs:sanitized_message]

## Invariants
- `Lifecycle::Uninitialized` rejects all requests except `initialize`; `ShuttingDown` rejects all requests with `INVALID_REQUEST`; `initialize_result` enforces `positionEncoding: "utf-16"`, incremental sync (`change: 2`), and omits `renameProvider`/`codeActionProvider` unless `client.document_changes` is true [lifecycle.rs:Server::on_request, lifecycle.rs:initialize_result].
- `source_range_value` and `line_index_range_value` never clamp invalid bounds; `sanitized_reason` (200 chars) and `sanitized_message` (512 chars) strip control/bidi chars and collapse whitespace [mod.rs:source_range_value, mod.rs:sanitized_reason].
- `script_diagnostics_path` accepts only `.ts`/`.mts`/`.cts`/`.js`/`.mjs`/`.cjs`; `debounced_diagnostics` caps tracked URIs at `MAX_DEBOUNCED_DIAGNOSTICS`; `failure_diagnostic` never exposes detailed `BackendError` text [diagnostics.rs:script_diagnostics_path, diagnostics.rs:debounce_diagnostics, diagnostics.rs:failure_diagnostic].
- `definition_value` and `Targets::load` enforce `MAX_QUERY_FILES` and `MAX_QUERY_INDEX_BYTES`; `hover_done`/`definition_done` return `REQUEST_CANCELLED` if cancelled and `Value::Null` on stale epoch/stamp [hover.rs:definition_value, hover.rs:Server::definition_done, styles.rs:Targets::load].
- `did_change_watched_files` skips open workspace buffers and resolves all file owners before activating projects; `did_change_workspace_folders` only closes/replaces when removing the active `workspace_root` [lifecycle.rs:Server::did_change_watched_files, lifecycle.rs:Server::did_change_workspace_folders].

## Side Effects
- Mutates `Server` state (`lifecycle`, `workspace`, `inflight`, `semantic_pending`, `debounced_diagnostics`, `diagnostics_cancel`, `backend_diagnostics`, `script_diagnostics_*`, `host` snapshots/roots) and submits `Job`s to `self.dispatch` [lifecycle.rs:Server::initialize, diagnostics.rs:Server::did_open, hover.rs:Server::schedule_point].
- Reads target files via `server.host.file_text` and logs sanitized diagnostics/events to stderr via `crate::server::log` [hover.rs:definition_value, styles.rs:Targets::load, mod.rs:sanitized_reason].

## Verification
- Run: `cargo test -p wxml-lsp`
