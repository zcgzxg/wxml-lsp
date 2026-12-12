# wxml-backend-tsrs/src/script

## Overview
Syntactic-only Mini Program `Page(...)` / `Component(...)` / `Behavior(...)` script analyzer, behavior/property/data-path/event-handler resolver, `setData` occurrence scanner, `this`-scope reference scanner, and symbol/rename fact builder.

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
- Syntactic-only boundary: never invokes `tsrs`, Node, or host filesystem reads; unprovable types collapse to `any` (`exact = false`) with `CapabilityStatus::Partial` [mod.rs:analyze_script].
- Registration selection prefers top-level canonical > top-level alias > nested canonical > first remaining; `Page` falls back to `Component` in the same file, while `Component`/`Behavior` require exact kind; shadowed or non-literal registrations mark incomplete [registration.rs:select, registration.rs:scan, mod.rs:analyze_script].
- Behavior, data-path, and value recursion depths are capped at `MAX_DEPTH` / `MAX_VALUE_DEPTH` (16) with cycle detection (`BTreeSet`), and field/reference/occurrence lists are capped at `MAX_SYMBOL_ENTRIES` [behavior.rs:MAX_DEPTH, data_path.rs:MAX_DEPTH, values.rs:MAX_VALUE_DEPTH, occurrences.rs:scan_set_data, references.rs:Scanner::finish].
- Component own `data`/`properties` override behavior members; `ScriptSymbol::rename_edit` requires `rename_safe`, `is_binding_identifier(new_name)`, and `DefinitionOrigin::Original` [properties.rs:build_data, symbols.rs:ScriptSymbol::rename_edit].
- `resolve_events` processes at most `MAX_EVENT_RESULTS` (1024) bindings and emits an error diagnostic only when `table.status.is_supported()`, `handler` is a valid identifier, and `handler` is absent from both `methods` and `opaque` [events.rs:resolve_events, events.rs:resolve_one].
- `SymbolFacts::into_symbol_result` never clamps ranges; unmappable paths or invalid bounds drop the token/insertion and downgrade `Supported` to `Partial` [symbol_facts.rs:SymbolFacts::into_symbol_result].

## Side Effects
- None

## Verification
- Run: `cargo test -p wxml-backend-tsrs`
