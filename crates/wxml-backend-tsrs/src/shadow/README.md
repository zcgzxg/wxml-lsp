# wxml-backend-tsrs/src/shadow

## Overview
In-place TypeScript/JavaScript shadow-view builder, mustache/contract expression validator and rewriter, `wx:for` local scope and `wx:if`/`wx:elif`/`wx:else` guard renderer, and bidirectional UTF-8/UTF-16 source mapping.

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
- `expression` lexing/validation fails closed with `ShadowError::BadExpression` on unbalanced delimiters, depth `> MAX_EXPRESSION_DEPTH` (256), assignments, arrows, update operators, postfix `!`, type syntax, and unsupported keywords; `is_binding_identifier` excludes `RESERVED_WORDS` and `__wxml_`/`__WxmlProps_` prefixes [expression.rs:validate_expression, expression.rs:is_binding_identifier].
- `apply_edits` rejects duplicate edit IDs, overlapping or same-offset edits, out-of-range edits, and surrogate-splitting UTF-16 positions [rewrite.rs:apply_edits].
- `ShadowMap` rejects derived offsets inside inserted edits (`MappingInsertedText`), original offsets at `edit.at_byte` (`MappingAmbiguous`), original offsets inside replaced text (`MappingRemovedText`), ranges crossing edits (`MappingCrossesEdit`), and `Template`/`ExpressionCopy` layers (`MappingUnsupportedLayer`) [mapping.rs:ShadowMap].
- `render_guards_planned` renders up to `chain.selected.min(conditions.len())` and fails closed (`unresolved: true`) when `rewrite_condition` returns `None` or `contains_logical_or && contains_member_access` [guards.rs:render_guards_planned_with].
- `group_local_levels` enforces `levels.len() <= MAX_LOCAL_DEPTH` (32); `render_locals` emits `/** @type {any} */ (undefined)` in `Syntax::JavaScript` and captures shadowed outer bindings in `Syntax::TypeScript` to avoid TDZ [locals.rs:group_local_levels, locals.rs:render_locals].
- `build_in_place_shadow_inner` requires `fragment.wxml_range.len() == expr.len()`, unique non-empty `fragment.id`, valid `probe_placement`, and `probe` edit presence; component own properties precede behavior properties [layout.rs:validate_fragment_range, layout.rs:build_in_place_shadow_inner, layout.rs:merge_behavior_properties].

## Side Effects
- None (pure in-memory string/map construction; `guards` and `locals` invoke caller-supplied rewrite closures).

## Verification
- Run: `cargo test -p wxml-backend-tsrs`
