# wxml-syntax/src/expr

## Overview
mustache 表达式词法分析器、AST 和 Pratt 风格递归下降解析器，产出带绝对文档字节偏移的不可变 `Expr` 树。

## Interface
- `pub(crate) mod lexer`（`lex(text, base) -> LexResult`, `Token`, `TokenKind`, `Punct`, `Keyword`） [mod.rs:lexer, lexer.rs:lex]
- `pub use ast::{BinaryOp, Expr, ExprKind, ExprParseResult, LogicalOp, ObjectEntry, ObjectKey, UnaryOp, Walk}` [mod.rs:pub use ast]
- `pub use parser::parse_expression(text: &str, base: u32) -> ExprParseResult` [mod.rs:parse_expression, parser.rs:parse_expression]
- `pub const MAX_EXPRESSION_DEPTH: usize = 256` [mod.rs:MAX_EXPRESSION_DEPTH]
- `pub const MAX_EXPRESSION_TOKENS: usize = 4096` [mod.rs:MAX_EXPRESSION_TOKENS]
- `Expr`（`new`, `kind`, `range`, `is_missing`, `children`, `walk`）和 `Walk<'a>` [ast.rs:Expr, ast.rs:Walk]
- `ExprParseResult`（`is_clean`）、`ObjectEntry`、`ObjectKey`、`UnaryOp`、`BinaryOp`、`LogicalOp` [ast.rs:ExprParseResult]

## Invariants
- `Expr` 不可变，保存指向原始 WXML 文档的绝对字节 `TextRange`，该范围相对 `base` 偏移 [ast.rs:Expr, parser.rs:parse_expression]。
- `ExprKind::Member.optional` 目前始终为 `false`；`ExprKind::String.content` 原样保留转义序列，不做反转义 [ast.rs:ExprKind::Member, ast.rs:ExprKind::String]。
- `MAX_EXPRESSION_DEPTH` 为 `256`，`MAX_EXPRESSION_TOKENS` 为 `4096` [mod.rs:MAX_EXPRESSION_DEPTH]。
- 当 `tokens.len() >= MAX_EXPRESSION_TOKENS` 时，`Lexer::run` 停止词法分析并记录 `ParseErrorKind::ExpressionTooManyTokens`；`Lexer::finish` 始终在 `absolute(text.len())` 处追加 `TokenKind::Eof` [lexer.rs:Lexer::run, lexer.rs:Lexer::finish]。
- `Lexer::absolute` 将偏移饱和到 `u32::MAX`，并通过 `saturating_add` 加上 `base` [lexer.rs:Lexer::absolute]。
- `Lexer::scan_operator` 先匹配最长的多字符运算符（`===`, `!==`, `==`, `!=`, `<=`, `>=`, `&&`, `||`），再匹配单字符运算符 [lexer.rs:Lexer::scan_operator]。
- `parse_expression` 始终返回 `Expr`；格式错误或缺失的结构变为 `ExprKind::Missing` 节点，其空范围位于 `peek().range.start()` [parser.rs:parse_expression, parser.rs:Parser::missing_here]。
- 当 `depth >= MAX_EXPRESSION_DEPTH` 时，`Parser::enter` 设置 `too_deep = true`，只发出一次 `ParseErrorKind::ExpressionTooDeep`，并短路后续的解析和错误发出 [parser.rs:Parser::enter, parser.rs:Parser::parse_expr]。
- 二元/逻辑运算符优先级固定（`* / %` = 10 > `+ -` = 9 > `< <= > >=` = 8 > `== != === !==` = 7 > `&&` = 6 > `||` = 5）且左结合；`? :` 右结合，优先级最低；一元运算符（`!`, `-`, `+`）的结合力弱于后缀运算符（`.`, `[]`, `()`），强于二元运算符 [parser.rs:binary_operator, parser.rs:Parser::parse_binary, parser.rs:Parser::parse_expr, parser.rs:Parser::parse_unary, parser.rs:Parser::parse_postfix]。
- `Parser::bump` 永不越过 `TokenKind::Eof`；逗号分隔的循环（`parse_arguments`, `parse_array`, `parse_object`）在 `index == before` 时通过 `bump()` 强制前进 [parser.rs:Parser::bump, parser.rs:Parser::parse_arguments]。

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-syntax`
