# wxml-lsp/src/metadata

## Overview
面向内置 WXML 标签、共享/标签属性、自定义组件属性及已声明事件的 Markdown hover 与补全文档格式化器。

## Interface
- `pub(super) fn tag_document(components: &[ViewComponent], name: &str) -> Option<String>` [docs.rs:tag_document]
- `pub(super) fn attribute_document(components: &[ViewComponent], tag: &str, name: &str) -> Option<String>` [docs.rs:attribute_document]
- `pub(super) fn value_document(components: &[ViewComponent], tag: &str, attribute: &str, value: &str) -> Option<String>` [docs.rs:value_document]

## Invariants
- `tag_document` 先于自定义组件检查 `catalog::tag`，并在缺失 `component.wxml` 时返回未解析路径提示 [docs.rs:tag_document]。
- `attribute_document` 通过 `shared_attribute_document` 解析内置标签，并按以下顺序解析自定义组件：`property_facts.properties`（`component_name_eq`）、`declared_event_document`、`shared_attribute_document`；当 `component.wxml.is_some() && component.property_facts.complete` 且均不匹配时返回 `None` [docs.rs:attribute_document]。
- `declared_event_document` 会对围栏 `ts` 代码块内的 `` ` `` 与换行符进行转义，并标注未证实的 detail 类型；`escape` 将文本截断至 1,024 个字符，去除控制字符/双向文本字符（`is_unsafe`），并转义 Markdown 标点 [docs.rs:declared_event_document, docs.rs:escape, docs.rs:is_unsafe]。

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-lsp`
