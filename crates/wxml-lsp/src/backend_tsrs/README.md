# wxml-lsp/src/backend_tsrs

## Overview
`wxml-lsp` adapter over `wxml-backend-tsrs`: package/typings discovery and environment loading, `RequestPlan` / `ShadowLayout` construction, contract probe planning, and `wxml_types::Backend` execution for hover, diagnostics, definition, completion, document symbols, and script symbols.

## Interface
- `pub(crate) mod completion`, `component_bindings`, `component_facts`, `contracts`, `definition`, `diagnostics`, `document_symbol`, `engine`, `environment`, `event_completion`, `hover`, `input`, `mapping`, `query`, `runtime`, `session`, `symbols` [mod.rs:completion..symbols]
- `engine::{DiscoveredInstall, EngineDiscoveryError, discover_from_current_exe}`, `environment::{Environment, EnvironmentLoadError, load_environment, degradation_reason}` [engine.rs:discover_from_current_exe, environment.rs:load_environment]
- `runtime::{VirtualSessionFactory, virtual_cwd}`, `session::{QuerySession, SessionFactory, NativeSessionFactory, HostOnlySessionFactory}` [runtime.rs:VirtualSessionFactory, session.rs:QuerySession]
- `input::{ViewProvider, HostViewProvider, RequestPlan, ScriptRequestPlan, OpenPlan, build_request_plan, build_point_request_plan, build_completion_request_plan}` [input.rs:build_request_plan]
- `mapping::{ShadowLayout, FragmentMap, NativeRange, MappingError}` [mapping.rs:ShadowLayout]
- `contracts::{ContractPlan, plan, needs_methods, has_ts_check}` [contracts.rs:plan]
- `component_facts::{ComponentFactsCache, ComponentUsageFacts, ScriptPropertyFacts, analysis_input}`, `component_bindings::{ComponentBindingDiagnostics, diagnostics}` [component_facts.rs:ComponentFactsCache, component_bindings.rs:diagnostics]
- `hover::hover`, `diagnostics::{diagnostics, script_diagnostics}`, `definition::definition`, `document_symbol::document_symbols`, `symbols::symbols`, `completion::{completion, root_completion, member_root, expression_site}`, `event_completion::{completion, declared_event_items, EventCandidateCache}` [hover.rs:hover, diagnostics.rs:diagnostics, definition.rs:definition, completion.rs:completion, event_completion.rs:completion]
- Subdirectories: `./environment/README.md` (Fakes, fixtures, and `TSRS_TYPINGS_ROOT` gate tests), `./query/README.md` (Re-exported query DTOs)

## Invariants
- `discover_from_current_exe` requires `<package_root>/bin/wxml-lsp` and non-symlink directories with safe Unix permissions; `HostOnlySessionFactory::start` fails closed with `MissingAsset` [engine.rs:discover, engine.rs:validate_package_directory, session.rs:HostOnlySessionFactory::start].
- `RequestIdentity` and `ScriptIdentity` fingerprint sorted input files via FNV-1a and record `TypeEnvironmentIdentity` so snapshot reuse requires unchanged files and environment; `Environment::Trusted` validates compiler options before session start [input.rs:RequestIdentity, input.rs:RequestPlan::input].
- `ShadowLayout` never clamps invalid or boundary-crossing native ranges, returning `MappingError::MappingGap` instead [mapping.rs:ShadowLayout::map_native_range].
- `diagnostics` merges host syntax diagnostics with native semantic/syntactic diagnostics, suppresses synthetic noise `[6133, 6196, 2353]` on contract hits, deduplicates contract assignment probes `[2322, 2345, 2739, 2741]`, and excludes `NativeRange::Script` diagnostics [diagnostics.rs:diagnostics].
- `component_bindings` caps checked tags at `MAX_TAGS` (64), per-tag diagnostics at `MAX_DIAGNOSTICS_PER_TAG` (8), and never diagnoses unproven (`proven == false`) properties [component_bindings.rs:Pass::run, component_bindings.rs:LiteralContract::from_property].
- `event_completion` and `symbols` analyze scripts syntactically without opening a native session; `document_symbol` queries only the owning script [event_completion.rs:completion, symbols.rs:symbols, document_symbol.rs:document_symbols].

## Side Effects
- `engine::discover_from_current_exe` and `environment::load_environment` inspect `current_exe()`, filesystem metadata, and pinned `.d.ts` files on disk [engine.rs:discover_from_current_exe, environment.rs:load_environment].
- `NativeSessionFactory::start` / `VirtualSessionFactory::start` start and shut down in-process `NativeSession` instances; query handlers invoke `QuerySession` RPCs and `event_completion` updates `Mutex<Option<EventCandidateCache>>` [session.rs:NativeSessionFactory::start, event_completion.rs:completion].

## Verification
- Run: `cargo test -p wxml-lsp`
