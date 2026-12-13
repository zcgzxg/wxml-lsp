# wxml-lsp/src/backend_tsrs/environment

## Overview
`backend_tsrs` 的测试接缝替身、固定版本的 typings fixture，以及 `TSRS_TYPINGS_ROOT` / `WXML_REQUIRE_REAL_ENGINE` 环境门控检查。

## Interface
- `TestViews`、`TestFactory`、`TestSession`、`Counts`、`TempDir`、`trusted_adapter`、`plan_with`、`hover_request`、`prepared_view`、`prepared_view_with_files`、`context`、`offset_of` [fakes.rs:TestFactory, fakes.rs:TestSession]
- `TYPINGS_ROOT`（`"/typings"`）、`fake_assets(typings_root: &str) -> Arc<TypeAssets>` [fixtures.rs:fake_assets]
- 环境门控测试（`optional_real_*`、`optional_gate_*`、`required_gate_*`） [gate.rs:optional_real_adapter_hover_matches_legacy_without_assets]

## Invariants
- `TestSession::environment_degradation` 仅在 `open_project`/`update_project` 之后才返回 `Some`；`TestSession::type_query` 始终返回 `Err(NativeError::Unsupported)` [fakes.rs:TestSession::environment_degradation, fakes.rs:TestSession::type_query]。
- `fake_assets` 为版本 `"5.3.1"` 构建仅含 typings 的 20 文件 `TypeAssets` 包，附带排序后的 SHA-256 包摘要 [fixtures.rs:fake_assets]。
- 仅当 `WXML_REQUIRE_REAL_ENGINE` 为 `"1"` 或 `"true"` 时，`required_engine` 才为 true；`real_typings_root` 将 `TSRS_TYPINGS_ROOT` 规范化为 `miniprogram-api-typings` 的父目录；`assert_pinned_assets` 强制 20 个文件 / 2,522,752 字节 [gate.rs:required_engine, gate.rs:real_typings_root, gate.rs:assert_pinned_assets]。

## Side Effects
- `TempDir::new` 和 `gate.rs` 辅助函数在磁盘上创建临时目录并写入 `.json`/`.wxml`/`.ts`/`.js` fixture 文件；`gate.rs` 启动/关闭 `NativeSession`/`TsrsBackendAdapter`，并向 stderr 记录日志 [fakes.rs:TempDir::new, gate.rs:real_project, gate.rs:open_trusted_session]。

## Verification
- Run: `cargo test -p wxml-lsp`
