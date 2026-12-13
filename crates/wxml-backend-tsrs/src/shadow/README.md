# wxml-backend-tsrs/src/shadow

## Overview
原位 TypeScript/JavaScript shadow 视图构造器、mustache/契约表达式校验与重写器、`wx:for` 局部作用域与 `wx:if`/`wx:elif`/`wx:else` 守卫渲染器，以及双向 UTF-8/UTF-16 源码映射。

## Interface
- `pub mod expression`, `guards`, `layout`, `locals`, `mapping`, `rewrite` [mod.rs:expression]
- `ShadowError` (`BudgetExceeded`, `Unsupported`, `Invalid`, `BadExpression`, `EditOverlap`, `DuplicateEditId`, `EditOutOfRange`, `PositionOutOfRange`, `NotCharBoundary`, `MappingInsertedText`, `MappingRemovedText`, `MappingAmbiguous`, `MappingCrossesEdit`, `MappingSourceMismatch`, `MappingUnsupportedLayer`) [mod.rs:ShadowError]
- `lex_expression`, `lex_script`, `collect_value_identifiers`, `is_identifier_name`, `is_binding_identifier`, `describe_expression`, `matching_pairs`, `matching_pairs_for_script`, `MAX_EXPRESSION_DEPTH` (256), `MAX_SCRIPT_DEPTH` (1,024) [expression.rs:lex_expression, expression.rs:collect_value_identifiers]
- `rewrite_expression`, `rewrite_contract_expression`, `apply_edits`, `RewriteOptions`, `RewrittenExpression`, `MountedSegment`, `HoverTarget`, `ShadowEdit`, `AppliedEdit`, `Assembled`, `EditKind` [rewrite.rs:rewrite_expression, rewrite.rs:apply_edits]
- `render_guards`, `render_guards_planned`, `GuardChain`, `GuardCondition`, `GuardKind`, `RenderedGuards`, `PlannedGuards` [guards.rs:render_guards_planned]
- `group_local_levels`, `render_locals`, `local_declarations`, `local_helpers`, `indent_lines`, `LocalBinding`, `LocalLevel`, `LocalRole`, `Syntax`, `MAX_LOCAL_DEPTH` (32) [locals.rs:render_locals]
- `ShadowMapper`, `ShadowMap`, `MountRecord`, `MappedSpan`, `MappingLayer`, `SourceRange`, `map_span_to_source`, `utf16_to_byte`, `byte_to_utf16` [mapping.rs:ShadowMap, mapping.rs:map_span_to_source]
- `build_in_place_shadow`, `build_in_place_shadow_with_behavior`, `ShadowRequest`, `FragmentSpec`, `ContractSpec`, `ContractKind`, `BuiltShadow`, `DerivedView`, `ProbeAnchors`, `PropertyScan`, `DeclaredProperty`, `BehaviorPropertyOverlay`, `RootKind`, `BuildStatus`, `JsCheckPolicy`, `JsCheckApplied`, `DataRootKind` [layout.rs:build_in_place_shadow]

## Invariants
- `expression` 的词法分析/校验以 fail-closed 方式处理，遇到括号不平衡、深度 `> MAX_EXPRESSION_DEPTH` (256)、赋值、箭头函数、自增自减运算符、后缀 `!`、类型语法与不支持的关键字时返回 `ShadowError::BadExpression`；`is_binding_identifier` 排除 `RESERVED_WORDS` 以及 `__wxml_`/`__WxmlProps_` 前缀 [expression.rs:validate_expression, expression.rs:is_binding_identifier]。
- `apply_edits` 拒绝重复的编辑 ID、重叠或同偏移的编辑、越界编辑，以及切开代理对的 UTF-16 位置 [rewrite.rs:apply_edits]。
- `ShadowMap` 拒绝落在插入编辑内部的派生偏移（`MappingInsertedText`）、位于 `edit.at_byte` 的原始偏移（`MappingAmbiguous`）、落在被替换文本内部的原始偏移（`MappingRemovedText`）、跨越编辑的范围（`MappingCrossesEdit`），以及 `Template`/`ExpressionCopy` 层（`MappingUnsupportedLayer`） [mapping.rs:ShadowMap]。
- `render_guards_planned` 最多渲染 `chain.selected.min(conditions.len())` 个条件，并在 `rewrite_condition` 返回 `None` 或 `contains_logical_or && contains_member_access` 时 fail-closed（`unresolved: true`） [guards.rs:render_guards_planned_with]。
- `group_local_levels` 强制 `levels.len() <= MAX_LOCAL_DEPTH` (32)；`render_locals` 在 `Syntax::JavaScript` 中输出 `/** @type {any} */ (undefined)`，在 `Syntax::TypeScript` 中捕获被遮蔽的外层绑定以避免 TDZ [locals.rs:group_local_levels, locals.rs:render_locals]。
- `build_in_place_shadow_inner` 要求 `fragment.wxml_range.len() == expr.len()`、唯一且非空的 `fragment.id`、有效的 `probe_placement`，以及存在 `probe` 编辑；组件自身属性先于 behavior 属性 [layout.rs:validate_fragment_range, layout.rs:build_in_place_shadow_inner, layout.rs:merge_behavior_properties]。

## Side Effects
- None（纯内存字符串/映射构造；`guards` 与 `locals` 会调用调用方提供的重写闭包）。

## Verification
- Run: `cargo test -p wxml-backend-tsrs`
