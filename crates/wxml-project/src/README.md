# wxml-project/src

## Overview
Mini Program project discovery, path/URI sandboxing, in-memory overlay management, `tsconfig.json` loading, source collection, script property/hint extraction, `.d.ts` component typing, resource resolution, and style indexing (`./styles/README.md`).

## Interface
- `pub mod config`, `discovery`, `files`, `overlay`, `resources`, `script`, `sources`, `styles`, `typing`, `typing_contract`, `typings` [lib.rs:pub_mods]
- `Project`, `ProjectSnapshot`, `ProjectError` (`open`, `open_with_app_json`, `open_with_config`, `open_with_config_scoped`, `open_uri`, `set_overlay`, `remove_overlay`, `read`, `read_optional`, `rediscover`, `refresh_component_properties`, `snapshot`) [lib.rs:Project, lib.rs:ProjectSnapshot]
- `ProjectPath`, `FileKey`, `PathError`, `UriError`, `FileError`, `MAX_FILE_BYTES` (16 MiB), `project_path_from_uri`, `root_path_from_uri`, `uri_for_project_path`, `read_file`, `is_file`, `is_dir`, `absolute_path` [files.rs:ProjectPath, files.rs:read_file]
- `Overlay`, `OverlayError` (`set`, `remove`, `text`, `revision`, `read_text`) [overlay.rs:Overlay]
- `TsConfig`, `ConfigError`, `load_ts_config` (`MAX_EXTENDS_DEPTH = 8`, `MAX_CONFIG_LOADS = 64`, `MAX_CONFIG_BYTES = 8 MiB`, `MAX_MERGED_OPTION_BYTES = 2 MiB`) [config.rs:load_ts_config]
- `discover`, `parse_app_config`, `parse_page_config`, `AppConfig`, `PageConfig`, `Page`, `Component`, `UsingComponent`, `Discovery`, `DiscoveryIssue`, `DiscoveryError` [discovery.rs:discover]
- `Project::collect_sources`, `SourceSet`, `SourceFile`, `SourceKind`, `SourceLimits`, `SourceIssue`, `EXCLUDED_DIRECTORIES` [sources.rs:Project::collect_sources]
- `resolve_script`, `registration_style_hints`, `extract_data_roots`, `extract_component_properties`, `extract_component_property_facts`, `merge_declared_properties`, `DataRoot`, `ComponentPropertyFacts`, `ScriptStyleHints` [script.rs:extract_data_roots]
- `parse_component_typing_facts`, `ComponentTypingFacts`, `TypingComponent`, `TypingProperty`, `TypingEvent`, `TypeText`, `PrimitiveType`, `canonical_component_name`, `component_name_eq` [typing.rs:parse_component_typing_facts]
- `expected_signature`, `DECLARATION_FILE_NAME`, `declaration_path`, `resolve_declaration`, `DeclarationSource`, `DeclarationIssue` [typing_contract.rs:expected_signature, typings.rs:resolve_declaration]
- `resolve_resource`, `resource_candidates`, `ResourceResolution`, `ResourceCandidates` (`MAX_RESOURCE_CANDIDATES = 256`, `MAX_RESOURCE_SCAN_ENTRIES = 4096`) [resources.rs:Project::resolve_resource]
- `StyleIndex`, `StyleViewFacts`, `StyleSheet`, `StyleConfig`, `StyleScope`, `StyleIsolation`, `StyleDiagnosticsPolicy`, `parse_style_sheet` [styles.rs:StyleIndex]
- Subdirectory: `./styles/README.md` (WXSS/CSS/SCSS scanner and parser)

## Invariants
- `ProjectPath` is non-empty, normalizes `'\\'` to `'/'`, strips `'./'`, and rejects NUL, control/bidi/zero-width format chars, absolute/drive paths, and `'.'`/`'..'`/`''` components; `read_file` and `project_path_from_uri` reject symlink escapes outside `root` via `std::fs::canonicalize` and cap reads at `MAX_FILE_BYTES` (16 MiB) [files.rs:ProjectPath::new, files.rs:read_file, files.rs:project_path_from_uri].
- `Overlay::set` rejects `text > MAX_FILE_BYTES` and `revision <= entry.revision`; `Overlay::read_text` always prefers in-memory overlay text over disk [overlay.rs:Overlay::set, overlay.rs:Overlay::read_text].
- `load_ts_config` scopes memoization/visiting state per call, enforces extends depth/count/byte budgets, and rebases `baseUrl`/`paths`/`typeRoots` to project-root-relative [config.rs:Loader, config.rs:rewrite_compiler_options, config.rs:rewrite_type_roots].
- `discover` bounds JSON/script bytes and component counts (`MAX_COMPONENTS = 20_000`, `MAX_ISSUES = 1_000`), shadows global `usingComponents` with local entries in `PageConfig`, and resolves `plugin://`, local, and `miniprogram_npm` package components [discovery.rs:discover_with_limits, discovery.rs:PageConfig::get, discovery.rs:classify_component].
- `collect_sources` skips `EXCLUDED_DIRECTORIES` and symlinks, bounds entries at `MAX_SCANNED_ENTRIES` (100,000), and never accepts WXML templates as project overlays [sources.rs:collect_candidates_with_limit, sources.rs:Project::accepts_overlay].
- `resolve_script` prefers `.ts` over `.js` (setting `conflict = true` if both exist); `merge_declared_properties` replaces script properties with `PropertySource::Typing` only when `declared.complete` is true [script.rs:resolve_script, script.rs:merge_declared_properties].
- `parse_component_typing_facts` processes `SourceKind::Dts` sorted by `ProjectPath` with first-tag-wins; `TypeText::parse` requires full input consumption [typing.rs:parse_component_typing_facts, typing.rs:TypeText::parse].
- `StyleIndex::sheet` clears the cache when `MAX_CACHED_SHEETS` or `MAX_CACHED_STYLE_BYTES` would be exceeded; `StyleDiagnosticsPolicy::undefined_classes` returns empty when `!facts.complete` [styles.rs:StyleIndex::sheet, styles.rs:StyleDiagnosticsPolicy::undefined_classes].

## Side Effects
- Performs read-only filesystem operations (`std::fs::canonicalize`, `metadata`, `read_dir`, `File::open`, `read_to_end`) during project open, discovery, source collection, resource resolution, and style indexing [lib.rs:Project::open_with_config_scoped, files.rs:read_file, sources.rs:collect_candidates_with_limit, resources.rs:ProjectSnapshot::resource_candidates, styles.rs:StyleIndex::parse].
- Mutates in-memory `Project` state (`overlay` via `Arc::make_mut`, `discovery`, `tsconfig`, `typing`) and `StyleIndex` cache (`sheets`, `cached_bytes`) [lib.rs:Project::set_overlay, lib.rs:Project::rediscover, styles.rs:StyleIndex::sheet].

## Verification
- Run: `cargo test -p wxml-project`
