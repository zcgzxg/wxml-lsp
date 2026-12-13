# wxml-backend-tsrs/src/native

## Overview
进程内 `tsrs_api::Session` 传输、只读虚拟文件系统（`VirtualFileSystem` / `VfsHandle`）、二进制 AST v9 解码器、UTF-8/UTF-16 坐标辅助函数、绑定 epoch 的句柄校验、线协议类型，以及有状态的 `NativeSession` 生命周期/查询管理器。

## Interface
- `pub mod ast`, `document_symbol`, `handles`, `inproc`, `protocol`, `session`, `strings`, `vfs`, `wire` [mod.rs:ast]
- `UnavailableReason`, `NativeError` [mod.rs:UnavailableReason, mod.rs:NativeError]
- `NativeMethod` (26 allow-listed methods), `ShapeError`, `InitializeResult`, `SnapshotProject`, `SnapshotResult`, `SourceFileNames`, `TypeHandle`, `TextResponse` [protocol.rs:NativeMethod]
- `InProcTransport`, `VfsHandle`, `Deadline`, `FrameLimits`, `ShutdownReport`, `HANDSHAKE_DEADLINE_MS` (10,000), `RELEASE_DEADLINE_MS` (1,000) [inproc.rs:InProcTransport, inproc.rs:VfsHandle]
- `VirtualFileSystem`, `VirtualFile`, `DirectoryEntries`, `EnvironmentDegradation`, `CallbackError`, `VfsError`, `environment_degradations_for` [vfs.rs:VirtualFileSystem]
- `AstSchema`, `AST_V9`, `AstHeader`, `AstError`, `AstNode`, `AstName`, `AstNameSlot`, `AstTree`, `AstRange`, `find_identifier`, `find_declaration_name`, `node_span`, `decode_base64` [ast.rs:AstTree]
- `document_symbols`, `DocumentSymbolsEvidence`, `DocumentSymbolEvidence`, `DocumentSymbolGap` [document_symbol.rs:document_symbols]
- `Utf8Offset`, `Utf16Offset`, `Utf16Position`, `StringPoolIndex`, `TextConversionError`, `utf16_len`, `utf16_slice`, `position_to_offset`, `offset_to_position`, `utf16_to_utf8`, `utf8_to_utf16` [strings.rs:utf16_len]
- `SessionGeneration`, `EngineSnapshotId`, `NodeHandle`, `BoundNodeHandle`, `SymbolBinding`, `SymbolReferenceBinding`, `BoundSymbolReference`, `BoundSymbol`, `HandleError` [handles.rs:BoundNodeHandle, handles.rs:BoundSymbol]
- `SnapshotChanges`, `SnapshotFileSystem`, `RawDiagnostic`, `RawType`, `RawSymbol`, `RawSymbolReference`, `RawCompletionList`, `RawSourceFile`, `parse_response`, `parse_optional`, `file_uri` [wire.rs:SnapshotChanges, wire.rs:parse_response]
- `NativeSession`, `SessionOptions`, `NativeEpoch`, `AutoImportPreparation`, `TypeQuery`, `DocumentationQuery`, `ReferencesQuery`, `DefinitionEvidence`, `DiagnosticsEvidence`, `MAX_DEFINITION_TARGETS` (16) [session.rs:NativeSession]

## Invariants
- 编译期检查要求 `TSRS_TS_VERSION` 未设置；`validate_version` 要求 `tsrs_core::version() == "7.1.0-beta"`；AST v9 要求协议 9、头部 64 字节、节点步长 28 字节 [inproc.rs:TSRS_TS_VERSION, inproc.rs:validate_version, ast.rs:AstHeader::parse]。
- `VirtualFileSystem` 与 `VfsHandle` 严格只在内存中且只读（`writeFile`/`removeFile` 为空操作或报错，`realpath` 仅做规范化而不访问宿主机文件系统），对缺失/根目录之外的探测以 fail-closed 方式应答 [vfs.rs:VirtualFileSystem::answer, inproc.rs:VfsHandle]。
- `NativeSession::start` 在返回前执行完整的启动 RPC/能力探测；`open_project`/`update_project` 保持 `VfsHandle`、`SnapshotLedger` 与 `epoch` 同步，并在协议/快照复用错误时回滚或中毒 [session.rs:NativeSession::start, session.rs:NativeSession::open_project_inner, session.rs:NativeSession::update_project]。
- `BoundNodeHandle`、`SymbolBinding`、`SymbolReferenceBinding` 与 `BoundSymbol` 的构造函数为 `pub(crate)`，并绑定到 `(session_generation, engine_snapshot_id, path, content_hash)`，以防跨 epoch 复用句柄 [handles.rs:BoundNodeHandle::is_current, session.rs:NativeSession::bind_handle]。
- `hover_evidence` 与 `document_symbols` 校验查询前后 epoch 与文件内容哈希保持不变（否则返回 `StaleSnapshot`）；`references` 与 `definition` 要求 `IDENTIFIER_KIND` 句柄 [session.rs:NativeSession::hover_evidence, session.rs:NativeSession::document_symbols, session.rs:NativeSession::require_identifier_kind]。

## Side Effects
- `NativeSession::start` 构造进程内 `tsrs_api::Session`（通过 `catch_unwind` 内的 `InProcTransport`），推进 `SessionGeneration::next()`，安装 `VfsHandle` 快照，并执行同步引擎 RPC（`Initialize`、`CreateSnapshot`、`UpdateSnapshot`、`Release`，以及诊断/类型/符号/hover/定义/补全查询） [inproc.rs:InProcTransport, session.rs:NativeSession::start]。
- 遇到 `ErrorKind::Internal` 或协议违规时，`InProcTransport::poison` 设置 `AtomicBool` 中毒状态；`shutdown` 关闭会话 [inproc.rs:InProcTransport::poison, inproc.rs:InProcTransport::shutdown]。

## Verification
- Run: `cargo test -p wxml-backend-tsrs`
