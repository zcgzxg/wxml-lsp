# wxml-lsp/src/metadata

## Overview
Markdown hover and completion documentation formatter for built-in WXML tags, shared/tag attributes, custom component properties, and declared events.

## Interface
- `pub(super) fn tag_document(components: &[ViewComponent], name: &str) -> Option<String>` [docs.rs:tag_document]
- `pub(super) fn attribute_document(components: &[ViewComponent], tag: &str, name: &str) -> Option<String>` [docs.rs:attribute_document]
- `pub(super) fn value_document(components: &[ViewComponent], tag: &str, attribute: &str, value: &str) -> Option<String>` [docs.rs:value_document]

## Invariants
- `tag_document` checks `catalog::tag` before custom components and returns an unresolved-path notice when `component.wxml` is missing [docs.rs:tag_document].
- `attribute_document` resolves built-in tags via `shared_attribute_document`, and custom components in order: `property_facts.properties` (`component_name_eq`), `declared_event_document`, `shared_attribute_document`, returning `None` when `component.wxml.is_some() && component.property_facts.complete` and none match [docs.rs:attribute_document].
- `declared_event_document` escapes `` ` `` and newlines inside fenced `ts` blocks and notes unproven detail types; `escape` truncates to 1,024 chars, strips control/bidi chars (`is_unsafe`), and escapes Markdown punctuation [docs.rs:declared_event_document, docs.rs:escape, docs.rs:is_unsafe].

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-lsp`
