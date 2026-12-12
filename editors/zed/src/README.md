# WXML Zed Extension Source (`editors/zed/src`)

## Overview
Implements the `WxmlExtension` Rust WASM adapter (`zed_extension_api::Extension`) for Zed, resolving and validating the host-specific `wxml-lsp` binary from `WXML_LSP_BIN` and returning `--stdio` launch commands with empty forwarded environment variables.

## Interface
- `WxmlExtension` struct registered via `zed::register_extension!(WxmlExtension)` implementing `zed::Extension` [`editors/zed/src/lib.rs:WxmlExtension`]
- `WxmlExtension::new() -> Self` [`editors/zed/src/lib.rs:WxmlExtension::new`]
- `WxmlExtension::language_server_command(&mut self, language_server_id: &LanguageServerId, worktree: &Worktree) -> Result<Command>` returning `Command { command, args: ["--stdio"], env: [] }` [`editors/zed/src/lib.rs:WxmlExtension::language_server_command`]
- `WxmlExtension::language_server_initialization_options(&mut self, &LanguageServerId, &Worktree) -> Result<Option<zed::serde_json::Value>>` returning `Ok(Some({}))` [`editors/zed/src/lib.rs:WxmlExtension::language_server_initialization_options`]
- `WxmlExtension::language_server_workspace_configuration(&mut self, &LanguageServerId, &Worktree) -> Result<Option<zed::serde_json::Value>>` returning `Ok(Some({}))` [`editors/zed/src/lib.rs:WxmlExtension::language_server_workspace_configuration`]
- Constants `LANGUAGE_SERVER_ID = "wxml-lsp"`, `BINARY_ENV = "WXML_LSP_BIN"`, `FORWARDED_ENV: [&str; 0] = []` [`editors/zed/src/lib.rs:LANGUAGE_SERVER_ID`, `editors/zed/src/lib.rs:BINARY_ENV`, `editors/zed/src/lib.rs:FORWARDED_ENV`]
- Internal helpers: `resolve_binary`, `validate_configured_binary`, `path_requirement`, `is_absolute_host_path`, `is_windows_drive_absolute`, `is_unc_path`, `ends_with_separator`, `has_parent_dir`, `display_name`, `env_lookup`, `forwarded_env`, `log` [`editors/zed/src/lib.rs:resolve_binary`]

## Invariants
- Only `LANGUAGE_SERVER_ID` (`"wxml-lsp"`) is accepted; any other `language_server_id` returns `Err` [`editors/zed/src/lib.rs:WxmlExtension::language_server_command`]
- `BINARY_ENV` (`"WXML_LSP_BIN"`) must be present in `shell_env` (last matching key wins via reverse iteration); no fallback to `PATH` or worktree probing [`editors/zed/src/lib.rs:resolve_binary`, `editors/zed/src/lib.rs:env_lookup`]
- Both the configured `BINARY_ENV` value and the path returned by `worktree.which` must pass `validate_configured_binary`: non-empty, not ending with a host separator (`/` on Linux/Mac; `/` or `\\` on Windows), matching host-specific absolute path shape (Windows: `[A-Za-z]:[/\\]` or UNC with `>= 2` segments; Linux/Mac: leading `/` and not UNC), and containing no `".."` segment when split on `/` and `\\` [`editors/zed/src/lib.rs:validate_configured_binary`, `editors/zed/src/lib.rs:is_absolute_host_path`, `editors/zed/src/lib.rs:is_windows_drive_absolute`, `editors/zed/src/lib.rs:is_unc_path`, `editors/zed/src/lib.rs:ends_with_separator`, `editors/zed/src/lib.rs:has_parent_dir`, `editors/zed/src/lib.rs:resolve_binary`]
- `forwarded_env` always produces an empty `Vec` because `FORWARDED_ENV` is empty [`editors/zed/src/lib.rs:FORWARDED_ENV`, `editors/zed/src/lib.rs:forwarded_env`]
- Logs and error messages expose only the final path segment via `display_name` (falling back to `BINARY_ENV`) rather than full directory paths [`editors/zed/src/lib.rs:display_name`, `editors/zed/src/lib.rs:validate_configured_binary`, `editors/zed/src/lib.rs:resolve_binary`, `editors/zed/src/lib.rs:WxmlExtension::language_server_command`]

## Side Effects
- Queries host OS via `zed::current_platform()` and reads shell environment via `worktree.shell_env()` [`editors/zed/src/lib.rs:WxmlExtension::language_server_command`]
- Checks binary existence and executability via `worktree.which(path)` [`editors/zed/src/lib.rs:WxmlExtension::language_server_command`, `editors/zed/src/lib.rs:resolve_binary`]
- Writes `"[wxml] starting language server binary \`<display_name>\`"` to stderr via `eprintln!` in `log` [`editors/zed/src/lib.rs:log`, `editors/zed/src/lib.rs:WxmlExtension::language_server_command`]
- Registers `WxmlExtension` with the Zed extension host via `zed::register_extension!(WxmlExtension)` [`editors/zed/src/lib.rs:WxmlExtension`]

## Verification
- Run: `cargo test --locked` (from `editors/zed`)
