# wxml-lsp/benches/queries

## Overview
Criterion 基准套件，通过进程内 `UnixStream` 服务器会话，针对 `tests/fixtures/bench-queries` 测量热/冷启动 LSP 查询延迟（`tag`、`class`、`type` 和 `first_query`）。

## Interface
- `main::main`、`main::install_root` [main.rs:main]
- `groups::tag`、`groups::class`、`groups::r#type`、`groups::first_query` [groups.rs:tag]
- `scenario::Fixture`（`load`、`page_uri`、`class_mixed_offset`、`print_scale`、`type_cases`、`tag_cases`、`class_cases`）、`scenario::Case`（`run`、`verify`、`check`） [scenario.rs:Fixture, scenario.rs:Case]
- `session::Session`（`start`、`open`、`request`、`notify`、`call`、`shutdown`）、`uri_for`、`position_params` [session.rs:Session]

## Invariants
- 当 `backend_from_install` 失败且 `WXML_REQUIRE_REAL_ENGINE != "1"` 时，跳过 `query/type/*` 和 `first-query/type`；`WXML_REQUIRE_REAL_ENGINE == "1"` 则断言存在已安装的 typings 布局 [main.rs:WXML_REQUIRE_REAL_ENGINE]。
- `Fixture::class_cases` 要求 `"hover"` 保持在首位，供 `first_query` 使用；`groups::warm` 和 `groups::cold` 在基准测试前运行 `Case::verify` 作为正确性门禁 [scenario.rs:Fixture::class_cases, groups.rs:warm]。
- `Session::start` 设置 `debounceMs = 0` 和 `60s` 的套接字读超时，并断言 `Content-Length` 帧有效且 JSON-RPC 响应无错误 [session.rs:Session::start, session.rs:TIMEOUT, session.rs:Session::call]。

## Side Effects
- 读取 `WXML_BENCH_INSTALL_ROOT`、`HOME`、`WXML_REQUIRE_REAL_ENGINE`；从磁盘读取 `tests/fixtures/bench-queries`；向 stdout/stderr 打印规模和基准摘要 [main.rs:main, scenario.rs:Fixture::load]。
- 每个 `Session` 在 `UnixStream::pair()` 上启动一个运行 `wxml_lsp::run_with_host` 的操作系统线程 [session.rs:Session::start]。

## Verification
- Run: `cargo test -p wxml-lsp`
