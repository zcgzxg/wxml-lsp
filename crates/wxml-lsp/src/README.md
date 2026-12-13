# wxml-lsp/src

## Overview
LSP 服务器二进制与库：JSON-RPC 2.0 传输、有界单 worker 调度器（scheduler）、内存文档工作区、工作区包发现、`ProjectState`/`ProjectHost` 视图装配、WXML 格式化/大纲/静态语义/样式，以及 `backend_tsrs`/`completion`/`handlers`/`metadata`/`semantics` 子系统。

## Interface
- `pub mod bench_support`（`feature = "bench-support"`）、`configuration`、`project_host`；`pub use server::{ServerError, ServerOutcome, run_stdio, run_stdio_with_host, run_with_host}`；`pub use backend_tsrs::{EngineDiscoveryError, EnvironmentLoadError, NativeStartupError, run_stdio_host_only, run_stdio_native, run_stdio_native_default}`；`version()` [lib.rs:ServerError, lib.rs:run_stdio_native_default]
- `main::main` 命令行（`--version`、`--help`、`--stdio`、`--backend native`、`--mock`） [main.rs:parse_args]
- `InitializationOptions`、`AppConfig`、`ConfigurationError`（`MAX_PACKAGE_JSON_BYTES = 256 KiB`、`MAX_PACKAGE_EXPORTS = 512`） [configuration.rs:InitializationOptions]
- `Server`、`Dispatch`、`Lifecycle`、`log`、`DEFAULT_DIAGNOSTICS_DEBOUNCE`（120 ms）、`MAX_DEBOUNCED_DIAGNOSTICS`（256）、`EVENT_QUEUE_CAPACITY`（8） [server.rs:Server]
- `Scheduler`、`Job`、`JobKind`、`WorkDone`、`Outcome`、`MAX_PENDING_JOBS`（128）、`MAX_PENDING_DIAGNOSTICS`（8）、`MAX_INTERACTIVE_BURST`（8） [scheduler.rs:Scheduler]
- `read_frame`、`write_frame`、`parse`、`Incoming`、`Outgoing`、`RequestKey`、`MAX_MESSAGE_BYTES`（8 MiB） [jsonrpc.rs:read_frame, jsonrpc.rs:parse]
- `Workspace`、`Document`、`AnalysisStamp`、`ContentChange`、`MAX_URI_BYTES`（8 KiB）、`MAX_QUERY_FILES`（8）、`MAX_QUERY_INDEX_BYTES`（64 MiB）、`MAX_EDIT_WORK`（64 MiB）；`WorkspacePackages::discover` [workspace.rs:Workspace, workspace_packages.rs:WorkspacePackages::discover]
- `ProjectHost`、`ProjectState`、`NullHost`、`PreparedView`、`ViewTarget`、`ViewComponent`、`HostError`、`DocumentRoute`、`MAX_PROJECT_VIEWS`（512）、`MAX_PREPARED_EVENTS`（1024） [project_host.rs:ProjectHost, project_host.rs:ProjectState]
- `DependencyIndex`、`format_document`、`format_range`、`StructureFacts`、`static_semantics::{hover, definition, completion, wxs_source_hover}`、`styles::{class_site_at, class_tokens, resource_sites}`、`metadata::{target_at, hover, definition}` [dependencies.rs:DependencyIndex, formatting.rs:format_document, structure.rs:StructureFacts, static_semantics.rs:hover, styles.rs:class_site_at, metadata.rs:target_at]
- 子目录：`./backend_tsrs/README.md`、`./completion/README.md`、`./handlers/README.md`、`./metadata/README.md`、`./semantics/README.md`

## Invariants
- 在 `--stdio` 模式下，stdout 只承载 JSON-RPC 帧；`log` 严格只写入 stderr [main.rs:USAGE, server.rs:log]。
- `jsonrpc` 限制头部（`8 KiB`，16 个头）和消息体（`8 MiB`），要求 `"2.0"`，并从返回给客户端的错误中去除内部路径 [jsonrpc.rs:read_frame, jsonrpc.rs:ResponseError::message]。
- `Workspace` 使用合成的 `documents/<n>.wxml` `FileId`，强制 `version > client_version`，并以 `MAX_EDIT_WORK` 限制编辑扫描工作量；`WorkspacePackages` 跳过 `symlink` 和 `EXCLUDED_DIRECTORIES` [workspace.rs:Workspace::open, workspace.rs:Workspace::change, workspace_packages.rs:scan_children]。
- `Scheduler` 按 `stamp.file` 合并诊断任务；最多连续运行 `MAX_INTERACTIVE_BURST`（8）个交互任务后再让位给诊断；用 `catch_unwind` 包裹 `Backend` 调用；关闭时 `2s` 后分离 [scheduler.rs:Scheduler::submit, scheduler.rs:worker_loop, scheduler.rs:Scheduler::shutdown]。
- `ProjectState` 会恢复中毒的锁；强制 `writable_target`（拒绝 `.d.ts`、被排除目录、`symlink` 及项目根之外的目标）；重新发现时为未受影响的视图保留 `view_revision`；并过滤 `compilerOptions`（含 `..` 或绝对路径的 `baseUrl` 被丢弃，`types` 中确保包含 `miniprogram-api-typings`） [project_host.rs:ProjectState::read, project_host.rs:writable_target, project_host.rs:filter_compiler_options]。
- 解析被截断时，`format_scope` 和 `StructureFacts::parse` 返回空值/`None`；`static_semantics` 将访问的 `<import>`/`<wxs src>` 文件数上限设为 `MAX_STATIC_FILES`（32） [formatting.rs:format_scope, structure.rs:StructureFacts::parse, static_semantics.rs:MAX_STATIC_FILES]。

## Side Effects
- `main` / `run_server` 读取命令行参数和 `WXML_DIAGNOSTICS_DEBOUNCE_MS`，启动 `"wxml-lsp-reader"` 和 `"wxml-lsp-worker"` 两个操作系统线程，并通过 stdio 读写 JSON-RPC 帧 [main.rs:run, server.rs:run_server]。
- `ProjectState`、`WorkspacePackages` 和 `InitializationOptions::resolve` 执行只读的文件系统规范化、`read_dir`、`symlink_metadata` 和文件读取，同时修改内存中的 `ProjectState` / `StyleStore` / `Workspace` 缓存 [project_host.rs:ProjectState::open_root_with_options, workspace_packages.rs:WorkspacePackages::discover, configuration.rs:InitializationOptions::resolve]。

## Verification
- Run: `cargo test -p wxml-lsp`
