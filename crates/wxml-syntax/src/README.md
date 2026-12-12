# wxml-syntax/src

## Overview
Lossless-offset WXML markup lexer, arena-based fault-tolerant parser, typed AST wrappers, parse diagnostics, and source-map fragment builder, with nested mustache expression parsing in `./expr/README.md`.

## Interface
- `pub mod ast`, `error`, `expr`, `lexer`, `parser`, `source_map` [lib.rs:ast]
- `pub use ast::{Attribute, AttributeValue, Comment, Document, Element, Mustache, Node as AstNode, Text}` [lib.rs:ast]
- `pub use error::{MAX_ERRORS, ParseError, ParseErrorKind}` [lib.rs:error]
- `pub use expr::{BinaryOp, Expr, ExprKind, ExprParseResult, LogicalOp, MAX_EXPRESSION_DEPTH, MAX_EXPRESSION_TOKENS, ObjectEntry, ObjectKey, UnaryOp, parse_expression}` [lib.rs:expr]
- `pub use lexer::{Token, TokenKind}` [lib.rs:lexer]
- `pub use parser::{MAX_ELEMENT_DEPTH, MAX_MARKUP_TOKENS, MAX_NODES, Node, NodeId, NodeKind, ParseResult, SyntaxTree, parse}` [lib.rs:parser]
- `pub use source_map::{FragmentBuilder, SegmentKind, SourceMap, SourceMapError, SourceMapSegment}` [lib.rs:source_map]
- `SyntaxTree::document(&self) -> Document<'_>`, `SyntaxTree::ast(&self, NodeId) -> Option<Node<'_>>`, `SyntaxTree::{text, root, node, kind, text_range, children, parent, name_range, name, source_text, expr, nodes, descendants, mustaches}` [ast.rs:SyntaxTree::document, parser.rs:SyntaxTree]
- `SourceMap` (`push`, `segment_at_source`, `segment_at_fragment`, `source_to_fragment`, `fragment_to_source`, `source_offset_to_fragment`, `fragment_offset_to_source`) and `FragmentBuilder` (`push_synthetic`, `push_verbatim`, `finish`) [source_map.rs:SourceMap, source_map.rs:FragmentBuilder]
- Subdirectory: `./expr/README.md` (Mustache expression lexer, AST, and Pratt parser)

## Invariants
- Inputs exceeding `u32::MAX` bytes are rejected before `Arc<str>` allocation via `input_too_large()`, returning a root-only tree, `ParseErrorKind::InputTooLarge`, and `truncated = true` [parser.rs:parse_with_limits].
- Tokenization is bounded by `MAX_MARKUP_TOKENS` (500,000), node count by `MAX_NODES` (100,000), and element nesting by `MAX_ELEMENT_DEPTH` (256); deeper `<tag>` tokens degrade to `NodeKind::Text` [parser.rs:parse_with_limits, parser.rs:finish_node, parser.rs:parse_node].
- `NodeId(0)` is always the `Document` root spanning `0..text_len`; `NodeId` carries no tree generation check [parser.rs:finish_root, parser.rs:NodeId].
- Only lowercase `<wxs>` elements enter `Mode::RawText` / `parse_wxs_content` to consume a single `TokenKind::RawText` without nested markup parsing [lexer.rs:Lexer::ends_tag, parser.rs:parse_element].
- `Typed` AST wrappers (`Document`, `Element`, `Attribute`, `AttributeValue`, `Text`, `Comment`, `Mustache`) validate `NodeKind` on construction and skip structural `StartTag`, `EndTag`, and `MustacheExpr` nodes [ast.rs:Element::new, ast.rs:Node::new].
- `ErrorSink` caps regular diagnostics at `MAX_ERRORS` (128) and emits a single `ParseErrorKind::TooManyErrors` sentinel when exceeded; `span(start, end)` collapses inverted bounds to `TextRange::new(end, end)` [error.rs:ErrorSink::push, error.rs:span].
- `SourceMap::push` enforces non-empty segments, equal byte lengths, and non-overlapping increasing order in both source and fragment spaces; `FragmentBuilder::push_verbatim` validates bounds and length before mutating [source_map.rs:SourceMap::push, source_map.rs:FragmentBuilder::push_verbatim].

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-syntax`
