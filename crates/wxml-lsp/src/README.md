# wxml-lsp/src

## Overview
LSP server binary and library: JSON-RPC 2.0 transport, bounded single-worker scheduler, in-memory document workspace, workspace-package discovery, `ProjectState`/`ProjectHost` view assembly, WXML formatting/outline/static semantics/styles, and `backend_tsrs`/`completion`/`handlers`/`metadata`/`semantics` subsystems.

## Interface
- `pub mod bench_support` (`feature = "bench-support"`), `configuration`, `project_host`; `pub use server::{ServerError, ServerOutcome, run_stdio, run_stdio_with_host, run_with_host}`; `pub use backend_tsrs::{EngineDiscoveryError, EnvironmentLoadError, NativeStartupError, run_stdio_host_only, run_stdio_native, run_stdio_native_default}`; `version()` [lib.rs:ServerError, lib.rs:run_stdio_native_default]
- `main::main` CLI (`--version`, `--help`, `--stdio`, `--backend native`, `--mock`) [main.rs:parse_args]
- `InitializationOptions`, `AppConfig`, `ConfigurationError` (`MAX_PACKAGE_JSON_BYTES = 256 KiB`, `MAX_PACKAGE_EXPORTS = 512`) [configuration.rs:InitializationOptions]
- `Server`, `Dispatch`, `Lifecycle`, `log`, `DEFAULT_DIAGNOSTICS_DEBOUNCE` (120 ms), `MAX_DEBOUNCED_DIAGNOSTICS` (256), `EVENT_QUEUE_CAPACITY` (8) [server.rs:Server]
- `Scheduler`, `Job`, `JobKind`, `WorkDone`, `Outcome`, `MAX_PENDING_JOBS` (128), `MAX_PENDING_DIAGNOSTICS` (8), `MAX_INTERACTIVE_BURST` (8) [scheduler.rs:Scheduler]
- `read_frame`, `write_frame`, `parse`, `Incoming`, `Outgoing`, `RequestKey`, `MAX_MESSAGE_BYTES` (8 MiB) [jsonrpc.rs:read_frame, jsonrpc.rs:parse]
- `Workspace`, `Document`, `AnalysisStamp`, `ContentChange`, `MAX_URI_BYTES` (8 KiB), `MAX_QUERY_FILES` (8), `MAX_QUERY_INDEX_BYTES` (64 MiB), `MAX_EDIT_WORK` (64 MiB); `WorkspacePackages::discover` [workspace.rs:Workspace, workspace_packages.rs:WorkspacePackages::discover]
- `ProjectHost`, `ProjectState`, `NullHost`, `PreparedView`, `ViewTarget`, `ViewComponent`, `HostError`, `DocumentRoute`, `MAX_PROJECT_VIEWS` (512), `MAX_PREPARED_EVENTS` (1024) [project_host.rs:ProjectHost, project_host.rs:ProjectState]
- `DependencyIndex`, `format_document`, `format_range`, `StructureFacts`, `static_semantics::{hover, definition, completion, wxs_source_hover}`, `styles::{class_site_at, class_tokens, resource_sites}`, `metadata::{target_at, hover, definition}` [dependencies.rs:DependencyIndex, formatting.rs:format_document, structure.rs:StructureFacts, static_semantics.rs:hover, styles.rs:class_site_at, metadata.rs:target_at]
- Subdirectories: `./backend_tsrs/README.md`, `./completion/README.md`, `./handlers/README.md`, `./metadata/README.md`, `./semantics/README.md`

## Invariants
- In `--stdio` mode, stdout carries JSON-RPC frames only; `log` writes strictly to stderr [main.rs:USAGE, server.rs:log].
- `jsonrpc` caps headers (`8 KiB`, 16 headers) and bodies (`8 MiB`), requires `"2.0"`, and strips internal paths from client errors [jsonrpc.rs:read_frame, jsonrpc.rs:ResponseError::message].
- `Workspace` uses synthetic `documents/<n>.wxml` `FileId`s, enforces `version > client_version`, and bounds edit scan work by `MAX_EDIT_WORK`; `WorkspacePackages` skips symlinks and `EXCLUDED_DIRECTORIES` [workspace.rs:Workspace::open, workspace.rs:Workspace::change, workspace_packages.rs:scan_children].
- `Scheduler` coalesces diagnostics per `stamp.file`, runs up to `MAX_INTERACTIVE_BURST` (8) interactive jobs before yielding to diagnostics, wraps `Backend` calls in `catch_unwind`, and detaches after `2s` on shutdown [scheduler.rs:Scheduler::submit, scheduler.rs:worker_loop, scheduler.rs:Scheduler::shutdown].
- `ProjectState` recovers poisoned locks, enforces `writable_target` (rejecting `.d.ts`/excluded/symlinks/outside-root), preserves `view_revision` for unaffected views across rediscovery, and filters `compilerOptions` (`baseUrl` with `..` or absolute paths dropped, `miniprogram-api-typings` ensured in `types`) [project_host.rs:ProjectState::read, project_host.rs:writable_target, project_host.rs:filter_compiler_options].
- `format_scope` and `StructureFacts::parse` return empty/`None` on truncated parses; `static_semantics` caps visited `<import>`/`<wxs src>` files at `MAX_STATIC_FILES` (32) [formatting.rs:format_scope, structure.rs:StructureFacts::parse, static_semantics.rs:MAX_STATIC_FILES].

## Side Effects
- `main` / `run_server` reads CLI args and `WXML_DIAGNOSTICS_DEBOUNCE_MS`, spawns `"wxml-lsp-reader"` and `"wxml-lsp-worker"` OS threads, and reads/writes JSON-RPC frames over stdio [main.rs:run, server.rs:run_server].
- `ProjectState`, `WorkspacePackages`, and `InitializationOptions::resolve` perform read-only filesystem canonicalization, `read_dir`, `symlink_metadata`, and file reads, while mutating in-memory `ProjectState` / `StyleStore` / `Workspace` caches [project_host.rs:ProjectState::open_root_with_options, workspace_packages.rs:WorkspacePackages::discover, configuration.rs:InitializationOptions::resolve].

## Verification
- Run: `cargo test -p wxml-lsp`
