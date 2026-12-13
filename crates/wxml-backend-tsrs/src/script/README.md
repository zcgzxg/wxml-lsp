# wxml-backend-tsrs/src/script

## Overview
纯语法的小程序 `Page(...)` / `Component(...)` / `Behavior(...)` 脚本分析器，包含 behavior/属性/数据路径/事件处理函数解析器、`setData` 出现位置扫描器、`this` 作用域引用扫描器，以及符号/重命名事实构造器。

## Interface
- `pub mod behavior`, `data_path`, `events`, `insertion`, `occurrences`, `properties`, `references`, `registration`, `scanner`, `snapshot`, `symbol_facts`, `symbols`, `values`; `pub(crate) mod members` [mod.rs:pub mod]
- `analyze_script(request: &ScriptRequest<'_>) -> Result<ScriptAnalysis, ScriptError>`, `ModuleResolver`, `ScriptRequest`, `RegistrationSelection`, `ScriptAnalysis`, `ScriptError` [mod.rs:analyze_script]
- `Snapshot`, `Script`, `signature_of`, `Members`, `Member`, `MemberKind`, `scan_members`, `object_bounds`, `doc_before`, `unquote` [snapshot.rs:Snapshot, scanner.rs:Script, members.rs:scan_members]
- `registration::scan`, `select`, `RegistrationKind`, `RegistrationFact`, `UnsupportedRegistration`, `RegistrationScan` [registration.rs:RegistrationKind]
- `behavior::resolve`, `expand_static_fields`, `BehaviorResolution`, `BehaviorUnitFact`, `BehaviorDataMember`, `BehaviorProperty`, `BehaviorMethod` [behavior.rs:resolve]
- `properties::build`, `DataOverlay`, `PropertyOverlay`, `DataField`, `PropertyFact`, `DataRootKind` [properties.rs:build]
- `events::parse_event_attribute`, `events::build_table`, `events::resolve_events`, `EventBinding`, `EventBindingForm`, `MethodTable`, `EventMethod`, `EventCollection`, `MAX_EVENT_RESULTS` (1024) [events.rs:resolve_events]
- `data_path::resolve`, `DataPathResolution` [data_path.rs:resolve]
- `occurrences::scan_set_data`, `other_script_conflict`, `observer_escape`, `OccurrenceScan` [occurrences.rs:scan_set_data]
- `references::scan_data_references`, `scan_handler_references`, `ReferenceScan`, `this_scope::{collect_aliases, collect_scopes, ThisScopes}` [references.rs:scan_data_references, this_scope.rs:collect_scopes]
- `query_symbol_facts`, `SymbolFacts`, `SymbolTokenFact`, `SymbolReferenceFact`, `SymbolOccurrenceFact`, `HandlerInsertionFact`, `SymbolFieldFact`, `ScriptSymbol`, `SymbolEdit`, `RenameSafety`, `RenameBlock`, `ScriptRange`, `Utf16Range` [symbol_query.rs:query_symbol_facts, symbol_facts.rs:SymbolFacts, symbols.rs:ScriptSymbol]
- `insertion::build`, `values::{infer_initializer, resolve_binding_in, resolve_export, union_text}` [insertion.rs:build, values.rs:infer_initializer]

## Invariants
- 纯语法边界：从不调用 `tsrs`、Node 或读取宿主机文件系统；无法证明的类型退化为 `any`（`exact = false`），并带 `CapabilityStatus::Partial` [mod.rs:analyze_script]。
- 注册选择的优先级为：顶层规范名 > 顶层别名 > 嵌套规范名 > 其余的第一个；`Page` 在同一文件中可回退到 `Component`，而 `Component`/`Behavior` 要求类别完全一致；被遮蔽或非字面量的注册会标记为不完整 [registration.rs:select, registration.rs:scan, mod.rs:analyze_script]。
- behavior、数据路径与值的递归深度上限为 `MAX_DEPTH` / `MAX_VALUE_DEPTH` (16)，并带环检测（`BTreeSet`）；字段/引用/出现位置列表的上限为 `MAX_SYMBOL_ENTRIES` [behavior.rs:MAX_DEPTH, data_path.rs:MAX_DEPTH, values.rs:MAX_VALUE_DEPTH, occurrences.rs:scan_set_data, references.rs:Scanner::finish]。
- 组件自身的 `data`/`properties` 覆盖 behavior 成员；`ScriptSymbol::rename_edit` 要求 `rename_safe`、`is_binding_identifier(new_name)` 以及 `DefinitionOrigin::Original` [properties.rs:build_data, symbols.rs:ScriptSymbol::rename_edit]。
- `resolve_events` 最多处理 `MAX_EVENT_RESULTS` (1024) 个绑定，并且仅当 `table.status.is_supported()`、`handler` 是有效标识符、且 `handler` 同时不在 `methods` 与 `opaque` 中时，才发出错误诊断 [events.rs:resolve_events, events.rs:resolve_one]。
- `SymbolFacts::into_symbol_result` 从不截断范围；无法映射的路径或无效边界会丢弃该 token/插入点，并将 `Supported` 降级为 `Partial` [symbol_facts.rs:SymbolFacts::into_symbol_result]。

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-backend-tsrs`
