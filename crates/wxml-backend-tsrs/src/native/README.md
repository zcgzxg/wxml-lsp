# wxml-backend-tsrs/src/native

## Overview
In-process `tsrs_api::Session` transport, read-only virtual filesystem (`VirtualFileSystem` / `VfsHandle`), binary AST v9 decoder, UTF-8/UTF-16 coordinate helpers, epoch-bound handle validation, wire protocol types, and stateful `NativeSession` lifecycle/query manager.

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
- Compile-time check requires `TSRS_TS_VERSION` to be unset; `validate_version` requires `tsrs_core::version() == "7.1.0-beta"`; AST v9 requires protocol 9, header 64 bytes, and node stride 28 bytes [inproc.rs:TSRS_TS_VERSION, inproc.rs:validate_version, ast.rs:AstHeader::parse].
- `VirtualFileSystem` and `VfsHandle` are strictly in-memory and read-only (`writeFile`/`removeFile` are no-op or error, `realpath` normalizes without host FS access), answering missing/out-of-root probes fail-closed [vfs.rs:VirtualFileSystem::answer, inproc.rs:VfsHandle].
- `NativeSession::start` runs a full startup RPC/capability probe before returning; `open_project`/`update_project` keep `VfsHandle`, `SnapshotLedger`, and `epoch` synchronized and roll back or poison on protocol/snapshot-reuse errors [session.rs:NativeSession::start, session.rs:NativeSession::open_project_inner, session.rs:NativeSession::update_project].
- `BoundNodeHandle`, `SymbolBinding`, `SymbolReferenceBinding`, and `BoundSymbol` have `pub(crate)` constructors and bind to `(session_generation, engine_snapshot_id, path, content_hash)` to prevent cross-epoch handle reuse [handles.rs:BoundNodeHandle::is_current, session.rs:NativeSession::bind_handle].
- `hover_evidence` and `document_symbols` verify epoch and file content hash remained unchanged across queries (`StaleSnapshot` otherwise); `references` and `definition` require `IDENTIFIER_KIND` handles [session.rs:NativeSession::hover_evidence, session.rs:NativeSession::document_symbols, session.rs:NativeSession::require_identifier_kind].

## Side Effects
- `NativeSession::start` constructs an in-process `tsrs_api::Session` (via `InProcTransport` inside `catch_unwind`), advances `SessionGeneration::next()`, installs `VfsHandle` snapshots, and executes synchronous engine RPCs (`Initialize`, `CreateSnapshot`, `UpdateSnapshot`, `Release`, diagnostics/type/symbol/hover/definition/completion queries) [inproc.rs:InProcTransport, session.rs:NativeSession::start].
- `InProcTransport::poison` sets `AtomicBool` poisoned state on `ErrorKind::Internal` or protocol violations; `shutdown` closes the session [inproc.rs:InProcTransport::poison, inproc.rs:InProcTransport::shutdown].

## Verification
- Run: `cargo test -p wxml-backend-tsrs`
