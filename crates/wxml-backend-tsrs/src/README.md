# wxml-backend-tsrs/src

## Overview
进程内 `tsrs` 类型引擎适配 crate：固定版本的引擎/typings 配置、经校验的 `AnalysisInput` 与 `TypeAssets`、资源加载器、`native` 会话/VFS/AST 传输、`query` 映射器、`script` 纯语法分析器与 `shadow` 视图构造器。

## Interface
- `pub mod asset_loader`, `backend`, `config`, `input`, `native`, `query`, `script`, `shadow` [lib.rs:20-27]
- `pub use backend::BackendError`, `pub use config::{AST_HEADER_BYTES, AST_PROTOCOL_VERSION, ENGINE_VERSION, PinnedEngine}` [lib.rs:29-30]
- `pub use input::{AnalysisInput, DocumentRevision, InputError, InputProvider, ProjectKey, SnapshotRevision, SourceFile}` [lib.rs:31-34]
- `ENGINE_VERSION` (`"7.1.0-beta"`), `AST_PROTOCOL_VERSION` (9), `AST_HEADER_BYTES` (64), `AST_NODE_STRIDE_BYTES` (28), `MAX_REQUEST_BODY_BYTES` (32 MiB), `MAX_AST_NODES` (1M), `MAX_AST_STRINGS` (1M), `MAX_LIVE_SNAPSHOTS` (8), `ALLOWED_METHODS` (26), `FORBIDDEN_METHODS` (29), `PinnedEngine::pinned()` [config.rs:PinnedEngine]
- `TypeAssets::load_pinned`, `load_trusted`, `load_pinned_typings`, `load_trusted_typings`, `load_trusted_typings_type_assets`, `load_trusted_type_assets`, `MAX_ASSET_ENTRIES` (4096) [asset_loader.rs:TypeAssets::load_pinned]
- `CompilerOptions`, `AssetPath`, `TypeAssetFile`, `TypeAssetsPin`, `TypeAssets`, `TypeEnvironmentIdentity`, `ProjectKey`, `ProjectRoot`, `Language`, `SourceFile`, `AnalysisInput`, `InputProvider`, `PINNED_TYPINGS_VERSION` (`"5.3.1"`) [input.rs:AnalysisInput, input.rs:TypeAssetsPin]
- 子目录：`./native/README.md`（进程内 `tsrs` 会话、VFS、AST v9 解码器与句柄绑定）
- 子目录：`./query/README.md`（纯查询结果映射与 `CapabilityStatus` 分类）
- 子目录：`./script/README.md`（纯语法的 `Page`/`Component`/`Behavior` 脚本分析）
- 子目录：`./shadow/README.md`（原位 shadow 视图构造器、表达式重写器与源码映射）

## Invariants
- `PinnedEngine` 只能通过 `PinnedEngine::pinned()` 构造，强制 `ENGINE_VERSION = "7.1.0-beta"`、AST v9/64/28 以及 26 个方法的允许列表 [config.rs:PinnedEngine, config.rs:ALLOWED_METHODS]。
- `TypeAssets::load_pinned` / `load_pinned_typings` 强制 `PINNED_TYPINGS_VERSION = "5.3.1"`、精确的文件数、字节总数与 SHA-256 包摘要（`MAX_TYPE_ASSET_FILES = 256`、`MAX_TYPE_ASSET_BYTES = 8 MiB`）；`asset_loader` 拒绝 symlink、硬链接（Unix 上 `nlink != 1`）与不区分大小写的冲突 [input.rs:TypeAssets::build, asset_loader.rs:Walk::read_asset]。
- `ProjectRoot` 与 `AssetPath` 要求以 `'/'` 开头，且不含 `'\\'`、`'//'`、控制字符、`'.'` 或 `'..'`；`SourceFile` 路径相对于项目，`Language::from_path` 仅接受 `ts`/`mts`/`cts`/`js`/`mjs`/`cjs` [input.rs:validate_root, input.rs:validate_file_path, input.rs:Language::from_path]。
- `AnalysisInput` 拒绝重复的文件路径，并将 `CompilerOptions` 的键限制在 `COMPILER_OPTION_KEYS`（33 个键）内 [input.rs:AnalysisInput::build, input.rs:option_kind]。

## Side Effects
- `asset_loader` 对 `engine_root` / `typings_root` 下的内容执行只读文件系统遍历（`symlink_metadata`、`read_dir`），并打开/读取 `.d.ts` 文件（Unix 上使用 `O_NOFOLLOW | O_NONBLOCK` 并做 `fstat` 校验） [asset_loader.rs:Walk::read_dir, asset_loader.rs:open_asset]。

## Verification
- Run: `cargo test -p wxml-backend-tsrs`
