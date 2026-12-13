# wxml-lsp/src/completion

## Overview
WXML 补全上下文检测、静态标签/属性/值/片段目录、基于模式的属性过滤，以及静态补全与异步 `backend_tsrs` 表达式/事件处理函数任务之间的路由。

## Interface
- `pub(crate) mod catalog`、`context`、`expression`、`rules`、`snippets`、`static_items`、`user_snippets` [mod.rs:catalog]
- `detect`、`static_completion`、`Server::completion`、`Server::completion_done` [mod.rs:Server::completion]
- `Context`、`Site`（`Tag`、`AttributeName`、`AttributeValue`、`Mustache`）、`AttributeOccurrence`、`context::detect` [context.rs:Context]
- `catalog::{tag, all_tags, docs_url, values_for, directive, tag_attribute, global_attribute, event_attribute, is_event_attribute, is_event_prefix, is_event_value_attribute, classify_event_attribute}` [catalog.rs:tag]
- `rules::{ModeRule, ModeCase, ModeValue, rule, mode_value, is_hidden}` [rules.rs:is_hidden]
- `expression::{Route, route, EventValueRoute, event_value_route}` [expression.rs:route]
- `static_items::{items_with_snippets, matches}` [static_items.rs:items_with_snippets]
- `snippets::{SnippetEnv, SnippetContext, items}`、`user_snippets::{Store, Catalog, UserSnippet, Scope, DEFAULT_CONFIG_PATH}` [snippets.rs:items, user_snippets.rs:Store]

## Invariants
- 静态的标签/属性/值/class/资源/片段补全从不启动类型后端；只有 `Route::Backend(_)` 会调度后端任务，后端不可用时降级为空列表 [mod.rs:Server::completion, expression.rs:route]。
- 仅当 `result.truncated` 为 `true`，或某个条目的 `item_value` 范围映射失败时，`isIncomplete` 才为 `true`（仅 `CapabilityStatus::Partial` 不会设置它）；过期的修订版本或非 Supported/非 Partial 的结果返回空列表 [mod.rs:completion_list, mod.rs:Server::completion_done]。
- `context::detect` 在偏移量无效或不在字符边界时返回 `None`，并跳过注释、`<!...>`、`<{`、正文中的 `<` 以及 `<wxs>` 内容体；光标位于 `{{ ... }}` 内时返回 `Site::Mustache` [context.rs:detect, context.rs:scan_mustache]。
- `catalog::classify_event_attribute` 拒绝 `"bindex"`（`ConflictingAttribute`）、仅有前缀的属性（`MissingEventName`）、`"prefix:"`（`EmptyEventName`）以及含无效后缀字节的属性；`event_value_route` 对格式错误的事件值 fail-closed（失败即拒绝），不回退到静态补全 [catalog.rs:classify_event_attribute, expression.rs:event_value_route]。
- `items_with_snippets` 对条目排序并以 `MAX_COMPLETION_ITEMS` 为上限；`user_snippets::Store` 强制 `MAX_CONFIG_BYTES`（256 KiB），拒绝含 `'..'` 的路径，并在文件缺失/无效时回退到 `Catalog::default()` [static_items.rs:items_with_snippets, user_snippets.rs:load_file]。

## Side Effects
- `Server::completion` / `schedule_completion` 修改 `self.inflight`，向 `self.dispatch` 提交 `JobKind::Completion`，并通过 `crate::server::log` 记录日志 [mod.rs:Server::schedule_completion]。
- `user_snippets::Store` 从磁盘读取 `.wxml-lsp/snippets.json`（或配置的路径），修改 `Mutex<State>`，并记录加载/解析错误 [user_snippets.rs:Store::catalog, user_snippets.rs:load_file]。

## Verification
- Run: `cargo test -p wxml-lsp`
