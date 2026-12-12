# wxml-syntax/src/expr

## Overview
Mustache expression lexer, AST, and Pratt-style recursive-descent parser producing immutable `Expr` trees with absolute document byte offsets.

## Interface
- `pub(crate) mod lexer` (`lex(text, base) -> LexResult`, `Token`, `TokenKind`, `Punct`, `Keyword`) [mod.rs:lexer, lexer.rs:lex]
- `pub use ast::{BinaryOp, Expr, ExprKind, ExprParseResult, LogicalOp, ObjectEntry, ObjectKey, UnaryOp, Walk}` [mod.rs:pub use ast]
- `pub use parser::parse_expression(text: &str, base: u32) -> ExprParseResult` [mod.rs:parse_expression, parser.rs:parse_expression]
- `pub const MAX_EXPRESSION_DEPTH: usize = 256` [mod.rs:MAX_EXPRESSION_DEPTH]
- `pub const MAX_EXPRESSION_TOKENS: usize = 4096` [mod.rs:MAX_EXPRESSION_TOKENS]
- `Expr` (`new`, `kind`, `range`, `is_missing`, `children`, `walk`) and `Walk<'a>` [ast.rs:Expr, ast.rs:Walk]
- `ExprParseResult` (`is_clean`), `ObjectEntry`, `ObjectKey`, `UnaryOp`, `BinaryOp`, `LogicalOp` [ast.rs:ExprParseResult]

## Invariants
- `Expr` is immutable and stores an absolute byte `TextRange` into the original WXML document offset from `base` [ast.rs:Expr, parser.rs:parse_expression].
- `ExprKind::Member.optional` is currently always `false`; `ExprKind::String.content` keeps escapes verbatim without unescaping [ast.rs:ExprKind::Member, ast.rs:ExprKind::String].
- `MAX_EXPRESSION_DEPTH` is `256` and `MAX_EXPRESSION_TOKENS` is `4096` [mod.rs:MAX_EXPRESSION_DEPTH].
- `Lexer::run` stops lexing and records `ParseErrorKind::ExpressionTooManyTokens` when `tokens.len() >= MAX_EXPRESSION_TOKENS`; `Lexer::finish` always appends `TokenKind::Eof` at `absolute(text.len())` [lexer.rs:Lexer::run, lexer.rs:Lexer::finish].
- `Lexer::absolute` saturates offsets at `u32::MAX` and adds `base` via `saturating_add` [lexer.rs:Lexer::absolute].
- `Lexer::scan_operator` matches longest multi-character operators (`===`, `!==`, `==`, `!=`, `<=`, `>=`, `&&`, `||`) before single-character operators [lexer.rs:Lexer::scan_operator].
- `parse_expression` always returns an `Expr`; malformed or missing constructs become `ExprKind::Missing` nodes with empty span at `peek().range.start()` [parser.rs:parse_expression, parser.rs:Parser::missing_here].
- When `depth >= MAX_EXPRESSION_DEPTH`, `Parser::enter` sets `too_deep = true`, emits `ParseErrorKind::ExpressionTooDeep` once, and short-circuits further parsing/error emission [parser.rs:Parser::enter, parser.rs:Parser::parse_expr].
- Binary/logical precedence is fixed (`* / %` = 10 > `+ -` = 9 > `< <= > >=` = 8 > `== != === !==` = 7 > `&&` = 6 > `||` = 5) and left-associative; `? :` is right-associative and lowest precedence; unary (`!`, `-`, `+`) binds looser than postfix (`.`, `[]`, `()`) and tighter than binary [parser.rs:binary_operator, parser.rs:Parser::parse_binary, parser.rs:Parser::parse_expr, parser.rs:Parser::parse_unary, parser.rs:Parser::parse_postfix].
- `Parser::bump` never advances past `TokenKind::Eof`; comma-separated loops (`parse_arguments`, `parse_array`, `parse_object`) force forward progress via `bump()` if `index == before` [parser.rs:Parser::bump, parser.rs:Parser::parse_arguments].

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-syntax`
