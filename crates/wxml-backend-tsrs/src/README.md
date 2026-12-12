# wxml-backend-tsrs/src

## Overview
In-process `tsrs` type-engine adapter crate: pinned engine/typings configuration, validated `AnalysisInput` & `TypeAssets`, asset loader, `native` session/VFS/AST transport, `query` mappers, `script` syntactic analyzer, and `shadow` view builder.

## Interface
- `pub mod asset_loader`, `backend`, `config`, `input`, `native`, `query`, `script`, `shadow` [lib.rs:20-27]
- `pub use backend::BackendError`, `pub use config::{AST_HEADER_BYTES, AST_PROTOCOL_VERSION, ENGINE_VERSION, PinnedEngine}` [lib.rs:29-30]
- `pub use input::{AnalysisInput, DocumentRevision, InputError, InputProvider, ProjectKey, SnapshotRevision, SourceFile}` [lib.rs:31-34]
- `ENGINE_VERSION` (`"7.1.0-beta"`), `AST_PROTOCOL_VERSION` (9), `AST_HEADER_BYTES` (64), `AST_NODE_STRIDE_BYTES` (28), `MAX_REQUEST_BODY_BYTES` (32 MiB), `MAX_AST_NODES` (1M), `MAX_AST_STRINGS` (1M), `MAX_LIVE_SNAPSHOTS` (8), `ALLOWED_METHODS` (26), `FORBIDDEN_METHODS` (29), `PinnedEngine::pinned()` [config.rs:PinnedEngine]
- `TypeAssets::load_pinned`, `load_trusted`, `load_pinned_typings`, `load_trusted_typings`, `load_trusted_typings_type_assets`, `load_trusted_type_assets`, `MAX_ASSET_ENTRIES` (4096) [asset_loader.rs:TypeAssets::load_pinned]
- `CompilerOptions`, `AssetPath`, `TypeAssetFile`, `TypeAssetsPin`, `TypeAssets`, `TypeEnvironmentIdentity`, `ProjectKey`, `ProjectRoot`, `Language`, `SourceFile`, `AnalysisInput`, `InputProvider`, `PINNED_TYPINGS_VERSION` (`"5.3.1"`) [input.rs:AnalysisInput, input.rs:TypeAssetsPin]
- Subdirectory: `./native/README.md` (In-process `tsrs` session, VFS, AST v9 decoder, and handle binding)
- Subdirectory: `./query/README.md` (Pure query result mapping and `CapabilityStatus` classification)
- Subdirectory: `./script/README.md` (Syntactic-only `Page`/`Component`/`Behavior` script analysis)
- Subdirectory: `./shadow/README.md` (In-place shadow-view builder, expression rewriter, and source map)

## Invariants
- `PinnedEngine` can only be constructed via `PinnedEngine::pinned()`, enforcing `ENGINE_VERSION = "7.1.0-beta"`, AST v9/64/28, and the 26-method allow-list [config.rs:PinnedEngine, config.rs:ALLOWED_METHODS].
- `TypeAssets::load_pinned` / `load_pinned_typings` enforce `PINNED_TYPINGS_VERSION = "5.3.1"`, exact file counts, byte totals, and SHA-256 bundle digests (`MAX_TYPE_ASSET_FILES = 256`, `MAX_TYPE_ASSET_BYTES = 8 MiB`); `asset_loader` rejects symlinks, hardlinks (`nlink != 1` on Unix), and case-insensitive collisions [input.rs:TypeAssets::build, asset_loader.rs:Walk::read_asset].
- `ProjectRoot` and `AssetPath` require leading `'/'`, no `'\\'`, `'//'`, control chars, `'.'`, or `'..'`; `SourceFile` paths are project-relative and `Language::from_path` accepts only `ts`/`mts`/`cts`/`js`/`mjs`/`cjs` [input.rs:validate_root, input.rs:validate_file_path, input.rs:Language::from_path].
- `AnalysisInput` rejects duplicate file paths and restricts `CompilerOptions` keys to `COMPILER_OPTION_KEYS` (33 keys) [input.rs:AnalysisInput::build, input.rs:option_kind].

## Side Effects
- `asset_loader` performs read-only filesystem traversal (`symlink_metadata`, `read_dir`) and opens/reads `.d.ts` files (with `O_NOFOLLOW | O_NONBLOCK` and `fstat` verification on Unix) under `engine_root` / `typings_root` [asset_loader.rs:Walk::read_dir, asset_loader.rs:open_asset].

## Verification
- Run: `cargo test -p wxml-backend-tsrs`
