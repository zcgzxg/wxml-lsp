# WXML Zed 扩展源码（`editors/zed/src`）

## Overview
实现面向 Zed 的 `WxmlExtension` Rust WASM 适配器（`zed_extension_api::Extension`）：从 `WXML_LSP_BIN` 解析并校验与宿主机操作系统对应的 `wxml-lsp` 二进制，返回带 `--stdio` 的启动命令，转发的环境变量为空。

## Interface
- `WxmlExtension` 结构体，通过 `zed::register_extension!(WxmlExtension)` 注册并实现 `zed::Extension` [`editors/zed/src/lib.rs:WxmlExtension`]
- `WxmlExtension::new() -> Self` [`editors/zed/src/lib.rs:WxmlExtension::new`]
- `WxmlExtension::language_server_command(&mut self, language_server_id: &LanguageServerId, worktree: &Worktree) -> Result<Command>`，返回 `Command { command, args: ["--stdio"], env: [] }` [`editors/zed/src/lib.rs:WxmlExtension::language_server_command`]
- `WxmlExtension::language_server_initialization_options(&mut self, &LanguageServerId, &Worktree) -> Result<Option<zed::serde_json::Value>>`，返回 `Ok(Some({}))` [`editors/zed/src/lib.rs:WxmlExtension::language_server_initialization_options`]
- `WxmlExtension::language_server_workspace_configuration(&mut self, &LanguageServerId, &Worktree) -> Result<Option<zed::serde_json::Value>>`，返回 `Ok(Some({}))` [`editors/zed/src/lib.rs:WxmlExtension::language_server_workspace_configuration`]
- 常量 `LANGUAGE_SERVER_ID = "wxml-lsp"`、`BINARY_ENV = "WXML_LSP_BIN"`、`FORWARDED_ENV: [&str; 0] = []` [`editors/zed/src/lib.rs:LANGUAGE_SERVER_ID`, `editors/zed/src/lib.rs:BINARY_ENV`, `editors/zed/src/lib.rs:FORWARDED_ENV`]
- 内部辅助函数：`resolve_binary`、`validate_configured_binary`、`path_requirement`、`is_absolute_host_path`、`is_windows_drive_absolute`、`is_unc_path`、`ends_with_separator`、`has_parent_dir`、`display_name`、`env_lookup`、`forwarded_env`、`log` [`editors/zed/src/lib.rs:resolve_binary`]

## Invariants
- 只接受 `LANGUAGE_SERVER_ID`（`"wxml-lsp"`）；其他任何 `language_server_id` 都返回 `Err` [`editors/zed/src/lib.rs:WxmlExtension::language_server_command`]
- `BINARY_ENV`（`"WXML_LSP_BIN"`）必须出现在 `shell_env` 中（通过反向迭代，最后一个匹配的键生效）；不回退到 `PATH`，也不探测 worktree [`editors/zed/src/lib.rs:resolve_binary`, `editors/zed/src/lib.rs:env_lookup`]
- 配置的 `BINARY_ENV` 值与 `worktree.which` 返回的路径都必须通过 `validate_configured_binary`：非空；不以宿主机分隔符结尾（Linux/Mac 为 `/`；Windows 为 `/` 或 `\\`）；符合宿主机操作系统对应的绝对路径形态（Windows：`[A-Za-z]:[/\\]`，或至少 `>= 2` 段的 UNC；Linux/Mac：以 `/` 开头且不是 UNC）；按 `/` 和 `\\` 切分后不含 `".."` 段 [`editors/zed/src/lib.rs:validate_configured_binary`, `editors/zed/src/lib.rs:is_absolute_host_path`, `editors/zed/src/lib.rs:is_windows_drive_absolute`, `editors/zed/src/lib.rs:is_unc_path`, `editors/zed/src/lib.rs:ends_with_separator`, `editors/zed/src/lib.rs:has_parent_dir`, `editors/zed/src/lib.rs:resolve_binary`]
- 因为 `FORWARDED_ENV` 为空，`forwarded_env` 始终生成空 `Vec` [`editors/zed/src/lib.rs:FORWARDED_ENV`, `editors/zed/src/lib.rs:forwarded_env`]
- 日志与错误消息只通过 `display_name` 暴露路径的最后一段（回退为 `BINARY_ENV`），不暴露完整目录路径 [`editors/zed/src/lib.rs:display_name`, `editors/zed/src/lib.rs:validate_configured_binary`, `editors/zed/src/lib.rs:resolve_binary`, `editors/zed/src/lib.rs:WxmlExtension::language_server_command`]

## Side Effects
- 通过 `zed::current_platform()` 查询宿主机操作系统，通过 `worktree.shell_env()` 读取 shell 环境 [`editors/zed/src/lib.rs:WxmlExtension::language_server_command`]
- 通过 `worktree.which(path)` 检查二进制是否存在且可执行 [`editors/zed/src/lib.rs:WxmlExtension::language_server_command`, `editors/zed/src/lib.rs:resolve_binary`]
- 在 `log` 中通过 `eprintln!` 向 stderr 写入 `"[wxml] starting language server binary \`<display_name>\`"` [`editors/zed/src/lib.rs:log`, `editors/zed/src/lib.rs:WxmlExtension::language_server_command`]
- 通过 `zed::register_extension!(WxmlExtension)` 向 Zed 扩展宿主注册 `WxmlExtension` [`editors/zed/src/lib.rs:WxmlExtension`]

## Verification
- Run: `cargo test --locked`（在 `editors/zed` 下执行）
