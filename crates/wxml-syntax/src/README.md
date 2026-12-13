# wxml-syntax/src

## Overview
偏移无损的 WXML 标记词法分析器、基于 arena 的容错解析器、带类型 AST 包装、解析诊断和源码映射片段构建器；嵌套的 mustache 表达式解析见 `./expr/README.md`。

## Interface
- `pub mod ast`, `error`, `expr`, `lexer`, `parser`, `source_map` [lib.rs:ast]
- `pub use ast::{Attribute, AttributeValue, Comment, Document, Element, Mustache, Node as AstNode, Text}` [lib.rs:ast]
- `pub use error::{MAX_ERRORS, ParseError, ParseErrorKind}` [lib.rs:error]
- `pub use expr::{BinaryOp, Expr, ExprKind, ExprParseResult, LogicalOp, MAX_EXPRESSION_DEPTH, MAX_EXPRESSION_TOKENS, ObjectEntry, ObjectKey, UnaryOp, parse_expression}` [lib.rs:expr]
- `pub use lexer::{Token, TokenKind}` [lib.rs:lexer]
- `pub use parser::{MAX_ELEMENT_DEPTH, MAX_MARKUP_TOKENS, MAX_NODES, Node, NodeId, NodeKind, ParseResult, SyntaxTree, parse}` [lib.rs:parser]
- `pub use source_map::{FragmentBuilder, SegmentKind, SourceMap, SourceMapError, SourceMapSegment}` [lib.rs:source_map]
- `SyntaxTree::document(&self) -> Document<'_>`, `SyntaxTree::ast(&self, NodeId) -> Option<Node<'_>>`, `SyntaxTree::{text, root, node, kind, text_range, children, parent, name_range, name, source_text, expr, nodes, descendants, mustaches}` [ast.rs:SyntaxTree::document, parser.rs:SyntaxTree]
- `SourceMap`（`push`, `segment_at_source`, `segment_at_fragment`, `source_to_fragment`, `fragment_to_source`, `source_offset_to_fragment`, `fragment_offset_to_source`）和 `FragmentBuilder`（`push_synthetic`, `push_verbatim`, `finish`） [source_map.rs:SourceMap, source_map.rs:FragmentBuilder]
- 子目录：`./expr/README.md`（mustache 表达式词法分析器、AST 和 Pratt 解析器）

## Invariants
- 超过 `u32::MAX` 字节的输入在分配 `Arc<str>` 之前由 `input_too_large()` 拒绝，返回仅含根节点的树、`ParseErrorKind::InputTooLarge` 和 `truncated = true` [parser.rs:parse_with_limits]。
- 词法切分受 `MAX_MARKUP_TOKENS`（500,000）限制，节点数受 `MAX_NODES`（100,000）限制，元素嵌套受 `MAX_ELEMENT_DEPTH`（256）限制；更深的 `<tag>` token 降级为 `NodeKind::Text` [parser.rs:parse_with_limits, parser.rs:finish_node, parser.rs:parse_node]。
- `NodeId(0)` 始终是跨越 `0..text_len` 的 `Document` 根节点；`NodeId` 不携带树代数检查 [parser.rs:finish_root, parser.rs:NodeId]。
- 只有小写的 `<wxs>` 元素会进入 `Mode::RawText` / `parse_wxs_content`，以消费单个 `TokenKind::RawText`，不做嵌套标记解析 [lexer.rs:Lexer::ends_tag, parser.rs:parse_element]。
- `Typed` AST 包装（`Document`, `Element`, `Attribute`, `AttributeValue`, `Text`, `Comment`, `Mustache`）在构造时校验 `NodeKind`，并跳过结构性的 `StartTag`、`EndTag` 和 `MustacheExpr` 节点 [ast.rs:Element::new, ast.rs:Node::new]。
- `ErrorSink` 将常规诊断数量限制为 `MAX_ERRORS`（128），超出时只发出一个 `ParseErrorKind::TooManyErrors` 哨兵；`span(start, end)` 把反向边界折叠为 `TextRange::new(end, end)` [error.rs:ErrorSink::push, error.rs:span]。
- `SourceMap::push` 强制片段非空、字节长度相等，且在源码空间和片段空间中都不重叠并按递增顺序排列；`FragmentBuilder::push_verbatim` 在修改状态之前先校验边界和长度 [source_map.rs:SourceMap::push, source_map.rs:FragmentBuilder::push_verbatim]。

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-syntax`
