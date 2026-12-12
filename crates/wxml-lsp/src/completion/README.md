# wxml-lsp/src/completion

## Overview
WXML completion context detection, static tag/attribute/value/snippet catalog, mode-based attribute filtering, and routing between static completion and async `backend_tsrs` expression/event-handler jobs.

## Interface
- `pub(crate) mod catalog`, `context`, `expression`, `rules`, `snippets`, `static_items`, `user_snippets` [mod.rs:catalog]
- `detect`, `static_completion`, `Server::completion`, `Server::completion_done` [mod.rs:Server::completion]
- `Context`, `Site` (`Tag`, `AttributeName`, `AttributeValue`, `Mustache`), `AttributeOccurrence`, `context::detect` [context.rs:Context]
- `catalog::{tag, all_tags, docs_url, values_for, directive, tag_attribute, global_attribute, event_attribute, is_event_attribute, is_event_prefix, is_event_value_attribute, classify_event_attribute}` [catalog.rs:tag]
- `rules::{ModeRule, ModeCase, ModeValue, rule, mode_value, is_hidden}` [rules.rs:is_hidden]
- `expression::{Route, route, EventValueRoute, event_value_route}` [expression.rs:route]
- `static_items::{items_with_snippets, matches}` [static_items.rs:items_with_snippets]
- `snippets::{SnippetEnv, SnippetContext, items}`, `user_snippets::{Store, Catalog, UserSnippet, Scope, DEFAULT_CONFIG_PATH}` [snippets.rs:items, user_snippets.rs:Store]

## Invariants
- Static tag/attribute/value/class/resource/snippet completions never start the type backend; only `Route::Backend(_)` schedules a backend job, and unavailable backend degrades to an empty list [mod.rs:Server::completion, expression.rs:route].
- `isIncomplete` is `true` only when `result.truncated` is `true` or an item fails `item_value` range mapping (`CapabilityStatus::Partial` alone does not set it); stale revisions or non-Supported/non-Partial results return empty lists [mod.rs:completion_list, mod.rs:Server::completion_done].
- `context::detect` returns `None` on invalid/non-boundary offsets and skips comments, `<!...>`, `<{`, prose `<`, and `<wxs>` bodies; cursor inside `{{ ... }}` returns `Site::Mustache` [context.rs:detect, context.rs:scan_mustache].
- `catalog::classify_event_attribute` rejects `"bindex"` (`ConflictingAttribute`), bare prefixes (`MissingEventName`), `"prefix:"` (`EmptyEventName`), and invalid suffix bytes; `event_value_route` fails closed on malformed event values without falling back to static completion [catalog.rs:classify_event_attribute, expression.rs:event_value_route].
- `items_with_snippets` sorts items and caps at `MAX_COMPLETION_ITEMS`; `user_snippets::Store` enforces `MAX_CONFIG_BYTES` (256 KiB), rejects `'..'` paths, and falls back to `Catalog::default()` on missing/invalid files [static_items.rs:items_with_snippets, user_snippets.rs:load_file].

## Side Effects
- `Server::completion` / `schedule_completion` mutates `self.inflight`, submits `JobKind::Completion` to `self.dispatch`, and logs via `crate::server::log` [mod.rs:Server::schedule_completion].
- `user_snippets::Store` reads `.wxml-lsp/snippets.json` (or configured path) from disk, mutates `Mutex<State>`, and logs load/parse errors [user_snippets.rs:Store::catalog, user_snippets.rs:load_file].

## Verification
- Run: `cargo test -p wxml-lsp`
